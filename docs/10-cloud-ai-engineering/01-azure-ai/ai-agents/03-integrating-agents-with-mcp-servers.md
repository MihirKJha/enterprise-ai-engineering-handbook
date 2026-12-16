---
title: "Integrating Agents with MCP Servers"
description: >
  Learn how Model Context Protocol servers publish tools, how agents discover and
  invoke them, and how to choose between Microsoft Foundry-managed remote MCP
  integration and a client-managed MCP session. Covers approvals, identity,
  schemas, local inventory tools, and production security.
keywords:
  - Model Context Protocol
  - MCP tools for AI agents
  - MCP server architecture
  - MCP client
  - Microsoft Foundry agents
  - dynamic tool discovery
  - MCP authentication
  - MCP approval workflow
  - FastMCP
  - Python MCP client
  - stdio transport
  - remote MCP server
  - tool invocation security
---

# 03. Integrating Agents with MCP Servers

Model Context Protocol (MCP) standardizes how a client connects to a server that exposes tools. For an agent application, this creates a reusable integration boundary: **the server publishes a tool catalog, the client discovers the available operations, and the agent can request a selected tool** when it is relevant to the task.

In this chapter we shall understand **Integrate MCP Tools with Azure AI Agents**. Two paths will be explained here: connecting a Foundry agent to a remote MCP server through the Foundry MCP tool integration, and building a local FastMCP inventory server that a Python client starts and connects to over stdio.

By the end, you should be able to:

- Explain the roles of the MCP server, MCP client, agent, and host application.
- Trace discovery and invocation of a server-published tool.
- Distinguish Foundry-managed remote MCP from a client-managed MCP session.
- Explain how the remote MCP approval requests are handled.
- Build the shape of a local FastMCP server and discover its tools.
- Separate authentication, authorization, approval, and input validation.

## 1. MCP architecture

| Component | Responsibility | Important boundary |
|---|---|---|
| MCP server | Publishes tool names,resources, descriptions, input schemas, and handles tool execution. | Must enforce authorization and business rules for its operations. |
| MCP client | Establishes a session, discovers tools and resources, and invokes selected tools. | Controls the connection and how tools are adapted to the host runtime. |
| Agent runtime | Uses the available tool descriptions to decide whether a tool may help. | Model-selected intent is not permission to execute. |
| Host application / Foundry | Creates the agent, manages the conversation, routes calls, and handles approval responses where configured. | Must enforce application policy rather than blindly trust model output. |
| Downstream service | Performs the actual operation, such as retrieving documentation or inventory. | Should enforce resource-level authorization and audit requirements. |

MCP standardizes discovery and invocation; it does not automatically make **a tool safe, authorize a user, or guarantee that a server's output is trustworthy**.

```mermaid
sequenceDiagram
    autonumber
    actor U as User
    participant A as Agent / Host
    participant C as MCP Client
    participant S as MCP Server
    participant D as Downstream Service
    U->>A: Ask a question or request an action
    C->>S: Connect and initialize session
    C->>S: List tools
    S-->>C: Names, descriptions, input schemas
    C-->>A: Register or adapt available tools
    A->>A: Select a relevant tool
    A->>C: Invoke with arguments
    C->>S: Call tool
    S->>D: Execute operation
    D-->>S: Result
    S-->>C: Tool result
    C-->>A: Return result
    A-->>U: Explain result in context
```

This is the logical sequence. In a Azure Foundry-managed remote integration, Foundry handles the MCP invocation and the host handles approval requests.

In the client-managed integration, application code explicitly lists tools, wraps them, dispatches function calls, and sends results back to the model.

### Why dynamic discovery helps

Dynamic tool discovery is a mechanism that allows an AI agent to discover available external tools without needing hardcoded knowledge of each one.

It provides several benefits:

- **Scalability:** Easily add new tools or update existing ones without redeploying agents.
- **Modularity:** Agents can remain simple, focusing on delegation rather than managing tool details.
- **Maintainability:** Centralized tool management reduces duplication and errors.
- **Flexibility:** Supports diverse tool types and complex workflows by aggregating capabilities.

A MCP server can own and update its tool catalog without requiring every consuming agent to duplicate each implementation. The MCP client can discover the available operations and adapt them to its runtime. The complexity of managing tools shifts away from the agent and into a dedicated service.

That flexibility also creates a governance requirement. **Do not automatically expose every discovered tool.** Review the catalog, apply an allow-list appropriate to the agent's task, and enforce access again when the server receives a call.

## 2. Choose between the two source integration patterns

| Decision | Foundry-managed remote MCP | Client-managed MCP session |
|---|---|---|
| Example Scenario | Remote Microsoft Learn MCP endpoint | Local inventory server started by the client over stdio |
| Discovery and invocation | Configured through Foundry's MCP tool integration | Application calls `session.list_tools()` and `session.call_tool()` |
| Agent registration | Add an `MCPTool` to the agent definition | Adapt discovered MCP tools into function-tool definitions and wrappers |
| Approval | Host processes MCP approval requests returned by the response | Function-call wrapper is client-managed; it does not automatically provide a human approval system |
| Main concern | Server URL, headers, approval policy, allowed tools, and service access | Schema mapping, dispatch, result conversion, process/session lifecycle, and errors |

These are alternatives for different execution boundaries, not consecutive stages that every application must implement.

## 3. Path A — connect to a remote MCP server through Foundry


### Configuration

Remote MCP server registration uses a `server_label` such as `api-specs`, the URL `https://learn.microsoft.com/api/mcp`, `require_approval="always"`, `DefaultAzureCredential`, and `AIProjectClient` with its associated OpenAI-compatible client.

**Foundry authentication and MCP-server authentication are different trust boundaries**. A successful `DefaultAzureCredential` flow to the Foundry project does not prove that an arbitrary remote MCP server will accept the request. For some MCP server we might need to add custom headers for server-specific API keys or tokens.

### Register the remote tool

Illustrative registration pattern; verify imports and parameter names against your installed SDK before execution.

```python
from azure.identity import DefaultAzureCredential
from azure.ai.projects import AIProjectClient
from azure.ai.projects.models import PromptAgentDefinition, MCPTool

project_endpoint = "<FOUNDRY_PROJECT_ENDPOINT>"
model_deployment = "<MODEL_DEPLOYMENT_NAME>"

with (
    DefaultAzureCredential() as credential,
    AIProjectClient(endpoint=project_endpoint, credential=credential) as project_client,
):
    mcp_tool = MCPTool(
        server_label="api-specs",
        server_url="https://learn.microsoft.com/api/mcp",
        require_approval="always",
    )

    agent = project_client.agents.create_version(
        agent_name="mcp-documentation-agent",
        definition=PromptAgentDefinition(
            model=model_deployment,
            instructions=(
                """ You are a helpful agent that can use MCP tools to assist users. Use the available MCP tools to answer questions and perform tasks.
                Explain the source of factual answers.""" 
            ),
            tools=[mcp_tool],
        ),
    )
```

This registers the tool and create the agent; To make it a complete chat application we cam continues by creating a conversation, sending a request through the Responses API, inspecting the response for approval requests, and submitting the corresponding approval response.

### Handle approval requests explicitly

In the remote example, the host inspects response items for `mcp_approval_request`. It then submits an `mcp_approval_response` containing the matching approval request ID and an `approve` decision.

Since a response may contain multiple approval requests across tool steps, we need to loop through them and handle each request individually.

The core control flow is:

```python
# Illustrative decision flow; obtain_human_decision is application code.
for item in response.output:
    if item.type == "mcp_approval_request":
        if item.server_label != "api-specs":
            raise RuntimeError("Unexpected MCP server")

        approved = obtain_human_decision(
            server_label=item.server_label,
            request_id=item.id,
        )

        approval_input.append(
            McpApprovalResponse(
                type="mcp_approval_response",
                approval_request_id=item.id,
                approve=approved,
            )
        )
```

`obtain_human_decision` is intentionally a placeholder. A real application needs a user interface or policy service that presents enough context for an informed decision.

 Automatically approving every request removes the intended review boundary. Use an explicit, narrowly scoped policy; log the decision; and fail closed if the approval decision cannot be obtained.

### Approval is not authorization

`require_approval` can have two values: `always` and `never`. Treat the accepted values and defaults as SDK-version-dependent and check the actual version you deploy.

Even when a user approves a request, the MCP server and downstream system must still verify that the caller is allowed to perform the operation.

Approval records a decision; **authorization evaluates access rights**. Neither replaces input validation or business-rule enforcement.

### Headers and secrets

`update_headers` can be used to supply credentials required by remote MCP servers. Apply standard secret-handling practices:

- Store tokens in a secret store or supported managed identity flow; do not commit them to source control.
- Redact authorization headers from logs.
- Scope credentials to the smallest set of servers and operations.
- Handle token expiry and renewal according to the identity provider's contract.
- Do not forward a user's bearer token to another server without an explicit delegation design.
- Validate the server endpoint and TLS configuration.

`DefaultAzureCredential` in the code authenticates the Python application to Azure/Foundry. It is not a universal credential for every remote MCP server.

## 4. Path B — client managed MCP session using FastMCP

A client-managed MCP session can be implemented using a small retail inventory server built with `FastMCP`.

The server exposes two tools:

- **`get_inventory_levels`** — Returns sample stock levels.
- **`get_weekly_sales`** — Returns sample weekly sales statistics.

The MCP client starts the server process directly and communicates with it using standard input/output (**stdio**) transport.

Using stdio simplifies local development by allowing the client to manage the server process and communicate with it directly.

**Production consideration:** In a production environment, an MCP server would commonly run as a separate process or service rather than being started and managed by the consuming client. Stdio is used here to simplify local development.

### Define the server tools

`FastMCP` provides a simple way to define and expose server-side tools. Functions are registered as MCP tools using the `@mcp.tool()` decorator.

A simplified implementation looks like this:

```python
from fastmcp import FastMCP

mcp = FastMCP(name="Inventory")

INVENTORY = {
    "Moisturizer": 6,
    "Shampoo": 8,
    "Skin Serum": 9,
    "Body Spray": 28,
    "Cleanser": 31,
}

WEEKLY_SALES = {
    "Moisturizer": 18,
    "Shampoo": 22,
    "Skin Serum": 19,
    "Body Spray": 3,
    "Cleanser": 4,
}

@mcp.tool()
def get_inventory_levels() -> dict:
    """Return sample inventory quantities by product."""
    return INVENTORY

@mcp.tool()
def get_weekly_sales() -> dict:
    """Return sample weekly sales by product."""
    return WEEKLY_SALES

if __name__ == "__main__":
    mcp.run(show_banner=False)
```

The sample values and business thresholds are instructional data, not a real inventory policy.

In the stdio example, `show_banner=False` prevents startup text from being written to stdout, where it could interfere with MCP protocol messages.

Send diagnostic messages to stderr or a structured logging destination instead of stdout to keep the communication channel dedicated to protocol messages.

### Connect and discover tools

The client uses `ClientSession`, `StdioServerParameters`, and `stdio_client` to establish a client-managed MCP session.

It starts the local server process, creates an MCP client session, initializes the connection, and retrieves the list of available tools.

```python
from mcp import ClientSession, StdioServerParameters
from mcp.client.stdio import stdio_client

# Inside an async function and an AsyncExitStack-managed lifecycle:
stdio_transport = await exit_stack.enter_async_context(
    stdio_client(server_params)
)
read_stream, write_stream = stdio_transport

session = await exit_stack.enter_async_context(
    ClientSession(read_stream, write_stream)
)
await session.initialize()

response = await session.list_tools()
tools = response.tools
print("Discovered tools:", [tool.name for tool in tools])
```

This fragment assumes that `server_params` and `exit_stack` have already been created and that the code runs inside an asynchronous function.

It demonstrates the MCP connection and tool discovery sequence rather than a complete application.

### Adapt MCP tools to the agent runtime

The client wraps each discovered MCP tool in an asynchronous Python function that invokes `session.call_tool()`.

It then creates function-tool definitions for the agent and maps the returned function calls to their corresponding Python wrappers.

Conceptually:

```python
# Illustrative adapter pattern; map the actual discovered input schema.
def make_tool_func(session, tool_name):
    async def tool_func(**kwargs):
        return await session.call_tool(tool_name, kwargs)

    tool_func.__name__ = tool_name
    return tool_func

functions_dict = {
    tool.name: make_tool_func(session, tool.name)
    for tool in tools
}
```

### Build Function Tools and Handle Tool Calls

The client builds `FunctionTool` definitions and processes model `function_call` items. For each call, it reads the function name and JSON arguments, invokes the corresponding wrapper, and then returns a `FunctionCallOutput` using the original `call_id`.

**Important limitation:** The displayed function-tool schema uses an empty `properties` object. This is only suitable for a tool that truly takes no arguments.

A reusable adapter must translate the discovered MCP input schema into the agent runtime's function schema and validate the arguments before invoking the server. Do not discard real tool parameters during adaptation.

The client must also handle the actual MCP result structure. Do not assume every result has a non-empty `content[0].text`. Validate content types and handle tool errors, empty responses, and structured content deliberately.

## 5. Security and operational boundaries

| Concern | What it means | Where to enforce it |
|---|---|---|
| Authentication | Establishes the identity connecting to Foundry or the MCP server. | Client, identity provider, and server connection. |
| Authorization | Determines which operations and data that identity may access. | MCP server and downstream service, with host policy as an additional layer. |
| Approval | Records whether a person or policy permits a proposed invocation. | Host application / approval workflow. |
| Input validation | Checks that arguments conform to the expected contract and business rules. | Host adapter and server implementation. |
| Output handling | Ensures results are safe, bounded, and understandable to the model. | Client/host before returning data to the agent. |

Apply defense in depth: allow-list discovered tools, preserve and validate their schemas, enforce resource-level authorization on every call, require approval for consequential operations, bound outputs, redact secrets from logs, close sessions and child processes, and use operation-aware retries.

## 6. Inventory example: interpret results carefully

The inventory agent uses two tools and simple business guidance:

- **Restock recommendation:** Recommend restocking when stock is below 10 and weekly sales exceed 15.
- **Clearance recommendation:** Recommend clearance when stock exceeds 20 and weekly sales are below 5.

These thresholds demonstrate how an agent can combine results from multiple tools to generate recommendations.

They are not a production decision model. A real inventory recommendation must account for:

- Lead time
- Order quantity
- Seasonality
- Forecast demand
- Profit margins
- Approved inventory policies

Keep this example read-only. Placing an order or changing a product price requires separate authorization, idempotency, and approval controls.

## 7. Common integration mistakes

- **Treating discovery as permission:** apply an allow-list and server-side authorization.
- **Automatically approving every call:** implement an explicit decision and deny when it is unavailable.
- **Reusing Foundry credentials for every server:** configure each authentication hop independently.
- **Replacing real schemas with empty objects:** translate the discovered input contract.
- **Assuming every result contains `content[0].text`:** validate result types and handle empty or structured content.
- **Losing call IDs:** pair each output with its originating request.
- **Leaking local processes:** manage the session and process lifecycle.
- **Retrying every failure:** use operation-aware retries and idempotency protection for side effects.

## 8. Completion checklist

- [ ] Selected the remote Foundry-managed or client-managed MCP pattern for a clear reason.
- [ ] Identified the server URL or local process and its owner.
- [ ] Discovered and reviewed the tool catalog.
- [ ] Applied an allow-list and preserved the real input schemas.
- [ ] Separated Foundry authentication from MCP-server authentication.
- [ ] Implemented an explicit approval policy where required.
- [ ] Validated arguments and results at the execution boundary.
- [ ] Preserved tool-call IDs when returning outputs.
- [ ] Managed connection/session/process lifecycle and deadlines.
- [ ] Tested connection, discovery, invocation, malformed input, and downstream failures.
- [ ] Confirmed that sample inventory rules are not being treated as production policy.

## References and Technical Coverage

This chapter covers **Integrate MCP Tools with Azure AI Agents**, based on the Microsoft Learn learning material for Azure AI.

It explores the remote Microsoft Learn MCP example, `MCPTool` registration and approval-response flow, custom server headers, the FastMCP `Inventory` server, `get_inventory_levels` and `get_weekly_sales`, stdio session setup, `list_tools()`, `call_tool()`, function-tool adaptation, and call-output correlation.

Schema translation, production approval, authorization, output handling, and operational checklists extend these concepts with additional engineering considerations for building secure, reliable, and production-ready MCP integrations.

### References

- [Microsoft Learning: mslearn-ai-agents](https://github.com/MicrosoftLearning/mslearn-ai-agents)
- [Microsoft Learning: AI-103T00](https://learn.microsoft.com/en-us/training/courses/ai-103t00)
- [Model Context Protocol documentation](https://modelcontextprotocol.io/)
- [Microsoft Foundry documentation](https://learn.microsoft.com/azure/ai-foundry/)
- [FastMCP documentation](https://gofastmcp.com/)

## Quick Revision

- MCP defines a client-server boundary for discovering and invoking tools.
- The server publishes the catalog and executes tools; the client connects, discovers, and invokes; the agent decides when a tool may help.
- The source demonstrates Foundry-managed remote MCP and a client-managed local stdio session as separate integration patterns.
- Foundry authentication and MCP-server authentication are distinct trust boundaries.
- Approval is a host decision; it does not replace server-side authorization or input validation.
- Use an allow-list and preserve each discovered tool's actual input schema.
- In client-managed dispatch, correlate each function output with its original call ID.
- Manage session/process lifecycle, result structure, output size, deadlines, and operation-aware retries.
- The inventory thresholds are sample heuristics, not production business policy.

## Chapter navigation

- Previous: [02. Integrating Custom Tools into AI Agents](02-integrating-custom-tools-into-ai-agents.md)
- Next: [04. Grounding Agents in Enterprise Knowledge with Foundry IQ](04-ground-agents-with-foundry-iq.md)

> **Enterprise AI Engineering Handbook**
>
> *Building Production-Grade Enterprise AI Systems — One Chapter at a Time.*
