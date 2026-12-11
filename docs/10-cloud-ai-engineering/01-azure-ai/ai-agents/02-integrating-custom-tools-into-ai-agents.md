---
title: "Integrating Custom Tools into AI Agents"
description: >
  Learn how custom functions connect agent reasoning to application capabilities.
  Define JSON Schema contracts, validate and dispatch tool calls, correlate results,
  handle failures, and choose between client-side functions, Azure Functions,
  OpenAPI tools, and workflow integrations.
keywords:
  - AI agents
  - custom tools
  - function calling
  - Microsoft Foundry
  - JSON Schema
  - function dispatch
  - input validation
  - structured tool results
  - Azure Functions
  - OpenAPI tools
  - agent integration testing
  - enterprise AI architecture
---

# 02. Integrating Custom Tools into AI Agents

> **Visual production note:** Screenshot callouts in this chapter are intentional capture placeholders. The original source transcript identifies some specific screenshots, but the supplied image packages do not contain verified matching captures for these workflows. Capture the real current interface before publication.

A model can explain a business process, but it cannot query an inventory database, retrieve a live value, or call an internal API unless the application exposes a capability for it. **Custom tools form the execution boundary between what an agent decides to do and what an application or service is allowed to do.**

This chapter follows the supplied Microsoft Learn material, *Integrate custom tools into your agent*. It uses the lesson's `recent_snowfall` function as a compact example, then makes the execution contract explicit: define the tool, validate its arguments, dispatch only to approved implementations, return a structured result, and test both success and failure paths.

After this chapter, you should be able to:

- Distinguish a tool definition from its implementation.
- Trace a function call from model request through host dispatch and back.
- Define a tool contract with JSON Schema and validate runtime input.
- Return predictable output and controlled errors.
- Preserve tool-call IDs when a model requests multiple functions.
- Choose between client-side functions, Azure Functions, OpenAPI integrations, and workflow services.

## 1. The custom-tool lifecycle

A custom tool has two related parts:

- **Definition:** the name, description, and parameter schema exposed to the model.
- **Implementation:** the application code or remote service that performs the requested operation.

In client-side function calling, the model does not execute a Python function directly. It returns a structured request. The host application interprets that request, checks it, invokes an allow-listed implementation, and submits the result to the model.

```mermaid
sequenceDiagram
    actor User
    participant Model as Agent / Model
    participant Host as Host Application
    participant Tool as Function or API
    User->>Model: Ask for information or an action
    Model-->>Host: Tool name + arguments + call ID
    Host->>Host: Validate name, schema, and policy
    Host->>Tool: Execute approved operation
    Tool-->>Host: Result or controlled error
    Host->>Host: Serialize and correlate output
    Host-->>Model: Tool result for the call ID
    Model-->>User: Final response
```

The model proposes an operation; it does not authorize it. The host and the service that owns the data remain responsible for input validation, authentication, authorization, business rules, execution limits, and auditing.

## 2. Select the integration boundary

The source introduces several ways to connect tools:

| Approach | Where execution happens | When it can fit |
|---|---|---|
| Client-side function calling | In the host application's process | Small application-specific operations where the host needs direct control of dispatch. |
| Azure Functions | In a server-side Azure Function | Compute or integration logic that should not run in the client process. |
| OpenAPI specification tool | Through an HTTP API described by an OpenAPI contract | Existing REST APIs with a maintained contract. |
| Azure Logic Apps | In a configured workflow | Workflow-oriented integration across services with less custom code. |

The primary implementation below uses client-side dispatch because it makes the security and reliability responsibilities visible. The other options are architectural alternatives, not extra steps that every solution must combine.

## 3. Define the tool contract

> **Screenshot placeholder — 02-01: recent_snowfall function implementation.**  
> **Capture:** Capture the Python function implementation in the editor, including its supported sample locations.  
> **Purpose:** Shows the implementation behind the tool contract.  
> **Asset filename:** `images/02-01-recent-snowfall-function-implementation.png`  
> **Status:** Awaiting genuine capture; do not replace with an illustrative mock-up.

> **Screenshot placeholder — 02-02: Function tool schema.**  
> **Capture:** Capture the FunctionTool definition and JSON Schema parameters, including required fields and strict setting.  
> **Purpose:** Makes the model-facing contract visible.  
> **Asset filename:** `images/02-02-function-tool-schema.png`  
> **Status:** Awaiting genuine capture; do not replace with an illustrative mock-up.


The lesson's sample function returns recent snowfall for a location using a small in-memory dataset:

```python
import json

def recent_snowfall(location: str) -> str:
    """Fetch recent snowfall totals for a location."""
    mock_snow_data = {
        "Seattle": "0 inches",
        "Denver": "2 inches",
    }
    snow = mock_snow_data.get(location, "Data not available.")
    return json.dumps({"location": location, "snowfall": snow})
```

This is useful for understanding the function shape, but it has no runtime validation and returns an untyped JSON string. An unknown location is also represented as a normal-looking result. The following refinement keeps the same sample data while making the contract clearer. It is engineering guidance built around the lesson's example, not a verbatim transcript implementation.

```python
from dataclasses import asdict, dataclass

@dataclass(frozen=True)
class SnowfallResult:
    location: str
    snowfall: str
    source: str = "sample-data"

SNOW_DATA = {
    "Seattle": "0 inches",
    "Denver": "2 inches",
}

class ToolInputError(ValueError):
    pass

def recent_snowfall(location: str) -> SnowfallResult:
    normalized = location.strip()
    if not normalized:
        raise ToolInputError("location must not be empty")

    snowfall = SNOW_DATA.get(normalized)
    if snowfall is None:
        raise ToolInputError("unsupported location")

    return SnowfallResult(
        location=normalized,
        snowfall=snowfall,
    )
```

The dataclass documents the result shape. Type annotations help readers and static-analysis tools, but they do not validate untrusted JSON at runtime. The dispatcher must still validate decoded arguments. The sample only supports Seattle and Denver; a real implementation needs an authoritative source, defined units, and a freshness policy.

## 4. Describe the function with JSON Schema

The tool definition tells the model which function is available and what arguments it accepts. The source demonstrates a `FunctionTool` with a name, description, required parameter, `additionalProperties=False`, and strict mode.

```python
SNOWFALL_TOOL_SCHEMA = {
    "type": "object",
    "properties": {
        "location": {
            "type": "string",
            "description": "City name to check recent snowfall for.",
        }
    },
    "required": ["location"],
    "additionalProperties": False,
}
```

The corresponding SDK definition follows this pattern:

```python
function_tool = FunctionTool(
    name="recent_snowfall",
    description="Get recent snowfall totals for a supported location.",
    parameters=SNOWFALL_TOOL_SCHEMA,
    strict=True,
)
```

Use the import path and constructor supported by the SDK version installed in your project. The important contract elements are:

- **Name:** maps to a known implementation.
- **Description:** explains what the function does and when it should be used.
- **Properties and types:** define the argument structure.
- **Required fields:** identify mandatory inputs.
- **`additionalProperties: False`:** rejects extra keys under this schema.
- **Strict mode:** requests conformance to the supported strict-schema behavior.

A schema helps constrain model-generated arguments; it does not prove that the request is valid for the business or that the caller is authorized.

## 5. Validate and dispatch at the host boundary

> **Screenshot placeholder — 02-03: Tool-call dispatch and execution result.**  
> **Capture:** Capture the application handling the returned function call, validating arguments, invoking the implementation and returning the result. Redact environment variables and secrets.  
> **Purpose:** Shows that function execution occurs at the host/application boundary.  
> **Asset filename:** `images/02-03-tool-call-dispatch-and-execution-result.png`  
> **Status:** Awaiting genuine capture; do not replace with an illustrative mock-up.


The dispatcher should accept only known tool names and validate arguments before execution. It should return a stable result envelope and avoid exposing internal exception details to the model.

```python
import json
from dataclasses import asdict


def validate_snowfall_arguments(arguments: object) -> str:
    if not isinstance(arguments, dict):
        raise ToolInputError("arguments must be an object")
    if set(arguments) != {"location"}:
        raise ToolInputError("expected only the location field")

    location = arguments["location"]
    if not isinstance(location, str):
        raise ToolInputError("location must be a string")

    location = location.strip()
    if not location or len(location) > 100:
        raise ToolInputError("location is invalid")
    return location


def dispatch_tool(name: str, arguments_json: str) -> str:
    if name != "recent_snowfall":
        return json.dumps({
            "ok": False,
            "error": {"code": "unknown_tool", "message": "Tool is not available."},
        })

    try:
        arguments = json.loads(arguments_json)
        location = validate_snowfall_arguments(arguments)
        result = recent_snowfall(location)
        return json.dumps({"ok": True, "result": asdict(result)})
    except json.JSONDecodeError:
        return json.dumps({
            "ok": False,
            "error": {"code": "invalid_json", "message": "Arguments must be valid JSON."},
        })
    except ToolInputError:
        return json.dumps({
            "ok": False,
            "error": {"code": "invalid_arguments", "message": "Tool arguments are invalid."},
        })
    except Exception:
        # Log detailed diagnostics internally with a correlation ID.
        return json.dumps({
            "ok": False,
            "error": {"code": "tool_failed", "message": "The tool could not complete the request."},
        })
```

A successful result might look like:

```json
{
  "ok": true,
  "result": {
    "location": "Denver",
    "snowfall": "2 inches",
    "source": "sample-data"
  }
}
```

A controlled failure might look like:

```json
{
  "ok": false,
  "error": {
    "code": "invalid_arguments",
    "message": "Tool arguments are invalid."
  }
}
```

The model can use a controlled failure to explain that it could not complete the request or ask the user to correct an input. Keep stack traces, credentials, internal URLs, and sensitive diagnostics in application logs rather than tool output.

### Timeouts and retries

A production tool should have explicit connect, read, and overall execution deadlines. Configure deadlines in the downstream HTTP or database client; a timeout on a waiting thread does not necessarily stop the underlying operation. For work that cannot be safely interrupted, isolate it in a process or service with an enforceable execution limit.

Retries must be bounded and operation-aware. A read-only lookup may be safe to retry; a payment, ticket creation, or inventory update can succeed remotely even when the client times out. Side-effecting operations need idempotency keys or another duplicate-prevention strategy.

## 6. Return results to the correct calls

The supplied lesson demonstrates a Foundry Python SDK flow that creates an agent with function tools, sends a request, inspects the response for function-call items, executes the matching local function, and sends the output back to the model.

The host should:

1. Inspect every function-call item in the response.
2. Read its function name, JSON arguments, and call ID.
3. Dispatch only to an allow-listed implementation.
4. Build an output item associated with that exact call ID.
5. Submit all outputs using the current SDK/API contract.
6. Read the model's follow-up response, which may request additional calls.

The lesson notes that a response may contain multiple function calls. Do not assume one call per turn, and do not pair results by array position or function name alone. Preserve the call ID supplied by the response.

```python
# Version-neutral pseudocode; use the current SDK response/output types.
for call in response.function_calls:
    output = dispatch_tool(call.name, call.arguments)
    tool_outputs.append({
        "tool_call_id": call.id,
        "output": output,
    })

# Submit tool_outputs through the SDK/API's required continuation flow.
```

This is deliberately pseudocode, not a runnable SDK sample. Exact response item types and continuation methods are version-sensitive.

## 7. Test the tool boundary

A model's final answer is not sufficient evidence that the tool is correct. Test the function and dispatcher independently, then add integration tests for the actual Foundry/API boundary.

```python
import json
import pytest

from custom_tools import (
    ToolInputError,
    dispatch_tool,
    recent_snowfall,
    validate_snowfall_arguments,
)


def test_supported_location_returns_expected_result():
    result = recent_snowfall("Denver")
    assert result.snowfall == "2 inches"


@pytest.mark.parametrize("arguments", [
    None,
    [],
    {},
    {"location": 42},
    {"location": "   "},
    {"location": "Denver", "extra": True},
])
def test_invalid_arguments_are_rejected(arguments):
    with pytest.raises(ToolInputError):
        validate_snowfall_arguments(arguments)


def test_dispatch_returns_json_success():
    result = json.loads(
        dispatch_tool("recent_snowfall", '{"location": "Seattle"}')
    )
    assert result["ok"] is True
    assert result["result"]["snowfall"] == "0 inches"


def test_unknown_tool_is_rejected():
    result = json.loads(dispatch_tool("not_allowed", "{}"))
    assert result["error"]["code"] == "unknown_tool"


def test_malformed_json_is_controlled():
    result = json.loads(dispatch_tool("recent_snowfall", "{"))
    assert result["error"]["code"] == "invalid_json"
```

Run the tests with:

```bash
python -m pip install pytest
python -m pytest -q
```

For a real API or database integration, also test dependency failures, timeouts, malformed downstream responses, output schema and units, call-ID correlation for multiple calls, authorization, and retry behavior. Keep the tests deterministic by mocking external dependencies where appropriate.

## 8. Hosted integration options

> **Screenshot placeholder — 02-04: Azure Functions or OpenAPI configuration (if demonstrated).**  
> **Capture:** Capture the actual integration configuration only if the corresponding path is implemented in the lab. Otherwise omit this figure; do not substitute a generic portal screen.  
> **Purpose:** Optional evidence for the alternative integration patterns.  
> **Asset filename:** `images/02-04-azure-functions-or-openapi-configuration-if-demonstrated.png`  
> **Status:** Awaiting genuine capture; do not replace with an illustrative mock-up.


### Azure Functions

The source introduces Azure Functions as a way to host tool logic outside the client process. Its example uses queue-based input and output bindings to illustrate server-side execution. This can be appropriate when work should run independently of the client or when the tool needs a server-side integration boundary.

Before adopting the pattern, define who owns authentication, validation, retries, deadlines, observability, and the response contract. Confirm the current binding and Foundry integration requirements in the relevant Azure documentation.

### OpenAPI specification tools

OpenAPI describes HTTP operations, parameters, and request/response contracts. It can be a good fit when the capability already exists as a maintained REST API.

The supplied transcript contains a version discrepancy: its explanation refers to OpenAPI 3.0 support while the displayed example declares `openapi: 3.1.0`. Do not silently assume the sample is valid for every current platform configuration. Verify supported specification versions, authentication options, and schema limitations in the current Foundry documentation before deployment.

An OpenAPI document describes how to call an API; the API must still enforce its own authorization, business rules, validation, and rate limits.

### Azure Logic Apps

The source also presents Logic Apps as a low-code workflow option for connecting services and actions. It may fit integration processes that are better represented as a managed workflow than as custom code. The workflow's trigger, permissions, failure behavior, and approval steps still need to be designed explicitly.

## 9. Source exercise: astronomy assistant

The supplied lesson also demonstrates an astronomy-oriented assistant with multiple functions. Its purpose is to show that an agent can combine several capabilities rather than relying on one function. One tool can retrieve information, another can calculate or transform it, and a later operation can prepare a report.

The architectural lesson is to keep each tool narrow and explicit. Give each operation a clear name, description, input contract, output shape, and side-effect classification. If a tool writes a file or sends information to another system, treat it as a consequential operation: validate the destination, restrict permissions, and request confirmation where the business process requires it. Do not treat a successful demo as proof that the same workflow is safe for production data.

## 10. Production design checklist

- [ ] Each tool has a narrow purpose and a stable name/description.
- [ ] Input schemas specify types, required fields, and allowed properties.
- [ ] Runtime validation is performed before execution.
- [ ] The dispatcher uses an explicit allow-list.
- [ ] Authorization is checked by the host and the downstream service.
- [ ] Results use a predictable, versioned structure.
- [ ] Errors are controlled and do not expose secrets or stack traces.
- [ ] Connect/read/overall deadlines are configured.
- [ ] Retries are bounded and safe for the operation's side effects.
- [ ] Each result is correlated to the originating tool-call ID.
- [ ] Logs and metrics capture tool name, duration, outcome, and correlation ID without leaking sensitive data.
- [ ] Unit and integration tests cover success, invalid input, unknown tools, dependency failures, and multiple calls.

## References and source alignment

This chapter is grounded in the supplied **Integrate custom tools into your agent** learning material. It preserves the snowfall function, JSON-schema-based `FunctionTool` definition, client-side function dispatch, call-output correlation, Azure Functions, OpenAPI, Logic Apps, and the astronomy assistant exercise. Typed result contracts, runtime validation, structured error envelopes, testing, timeout/retry guidance, and the production checklist are editorial engineering enhancements and are identified as such.

- [Microsoft Foundry documentation](https://learn.microsoft.com/azure/ai-foundry/)
- [Azure Functions documentation](https://learn.microsoft.com/azure/azure-functions/)
- [OpenAPI Specification](https://spec.openapis.org/oas/latest.html)
- [Azure Logic Apps documentation](https://learn.microsoft.com/azure/logic-apps/)

## Quick Revision

- A custom tool has a model-facing definition and an implementation that executes in application code or a service.
- The model requests a tool call; the host validates, authorizes, dispatches, and returns the result.
- JSON Schema describes the expected argument structure but does not replace runtime validation or authorization.
- Use an explicit allow-list so model output cannot select arbitrary functions.
- Return structured results and controlled errors; keep stack traces and secrets in protected logs.
- Process every function call and pair each output with its originating call ID.
- Configure real downstream deadlines; a waiting-thread timeout does not necessarily cancel underlying work.
- Retry read-only operations more freely than side-effecting operations; use idempotency protection where needed.
- Azure Functions, OpenAPI, and Logic Apps are alternative integration boundaries with different operational trade-offs.

## Chapter navigation

- Previous: [01. Anatomy of an Azure AI Agent](01-anatomy-of-an-azure-ai-agent.md)
- Next: [03. Integrating Agents with MCP Servers](03-integrating-agents-with-mcp-servers.md)

> **Enterprise AI Engineering Handbook**
>
> *Building Production-Grade Enterprise AI Systems — One Chapter at a Time.*
