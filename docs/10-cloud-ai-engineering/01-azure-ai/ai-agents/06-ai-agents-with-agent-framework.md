---
title: "06. AI Agents with Agent Framework"
description: >
  Learn how to build code-first AI agents with Microsoft Agent Framework and
  Microsoft Foundry. Explore client setup, agent instructions, custom tool
  registration, automatic tool invocation, conversation threads, testing,
  and production design considerations.
keywords:
  - Microsoft Agent Framework
  - code-first AI agents
  - Microsoft Foundry
  - Azure AI Agent Service
  - FoundryChatClient
  - Python AI agents
  - custom function tools
  - tool calling
  - agent session state
  - AzureCliCredential
  - agent architecture
  - model provider abstraction
  - AI agent testing
  - enterprise AI engineering
---

# 06. AI Agents with Agent Framework

## 1. Why code-first agent development?

Visual designers are useful for exploring an agent. Code-first development becomes important when an application needs source control, reusable modules, automated tests, code review, and integration with existing services.

The Microsoft Agent Framework provides a programming abstraction for creating agents, connecting model clients, registering tools, and managing interactions. Microsoft positions the framework as a next-generation approach that brings together ideas from Semantic Kernel and AutoGen. Its key benefit for this chapter is that application code can define an agent and its capabilities without manually implementing the full model-to-tool dispatch loop.

The expense-claim example processes expense data and uses a custom function to compose an email. The function prints the message to the console; it does not send a real email.

## 2. The architecture

A code-first agent still depends on the same core boundaries as other agent applications:

```mermaid
flowchart TD
    U[User request and expense data] --> A[Application code]
    A --> C[Framework client and authentication]
    C --> F[Microsoft Foundry agent/model service]
    F --> M[Model decides whether a tool is needed]
    M --> T[Registered custom function]
    T --> R[Tool result returned to the agent]
    R --> F
    F --> O[Final agent response]
    O --> A
    A --> U
```

The framework manages tool dispatch by invoking a registered function when the model requests it and returning the result for response generation.

It does **not** remove the need to design the function safely. Authentication, authorization, input validation, side-effect control, error handling, and observability remain application responsibilities.

## 3. Core building blocks

| Building block | Responsibility |
|---|---|
| Project endpoint and model deployment | Identify the Foundry project and model deployment the application should use. |
| Credential | Obtain a token for the configured service. The implementation uses Azure CLI authentication for local development. |
| Client/provider | Connect the framework to the selected model and service. |
| Agent | Combine the client, instructions, and registered tools into one calexamplele unit. |
| Tool function | Implement a bounded operation the model may request. |
| Session/thread or conversation state | Preserve context across turns where the selected provider and API support it. |
| Application entry point | Gather inputs, call the agent, present the result, and handle failures. |

The framework also supports provider abstraction. the framework provides a consistent agent interface that can reduce coupling to a particular model provider. Provider flexibility does not guarantee identical hosted-tool or service support across providers; validate the features your application requires.

## 4. How this differs from Chapter 01

Chapter 01 configures a service-managed agent in Foundry and invokes it from a client. This chapter defines the agent behavior in application code with Microsoft Agent Framework. The distinction is ownership: Foundry-managed configuration centralizes the agent definition and hosted tools, while a code-first agent keeps instructions, tool registration, and orchestration in the application.

Choose the service-managed path when the portal-owned agent configuration and managed runtime meet the requirement. Choose a code-first framework when the application needs reusable code, tests, custom orchestration, or tighter integration with existing services. These approaches can coexist; select the boundary that makes deployment, security, and operations easiest to govern.

## 5. Connect to Microsoft Foundry

> **Screenshot placeholder — `ch06-fig01-project-endpoint.png`**
> Capture: Copying the Foundry project endpoint in Foundry Toolkit for VS Code. Add the genuine current product screenshot here, then replace this placeholder with the relative image reference.

>
> _Figure 6.1 — Locating and copying the project endpoint in the Foundry Toolkit extension._
>
> **Capture requirement:** the implementation explicitly requests this screenshot. Redact endpoint values before publication if they identify a private project.

this chapter uses a Foundry project endpoint and a model deployment name stored in environment variables. It authenticates locally with `AzureCliCredential`, which relies on an Azure CLI sign-in.

Example environment configuration:

```dotenv
PROJECT_ENDPOINT=https://<your-foundry-project-endpoint>
MODEL_DEPLOYMENT_NAME=<your-model-deployment-name>
```

Do not commit real endpoints, credentials, secrets, or environment files containing sensitive configuration to source control. Keep environment-specific settings outside the application code.

The `FoundryChatClient` path and an Azure OpenAI Responses client are distinct provider integrations. Do not combine their constructors or assume their APIs are interchangeable. Select the client that matches the target endpoint and installed package version. Current Foundry integration guidance places Foundry-specific Python clients under `agent_framework.foundry`; verify the installed package API before adopting older imports.

### Local authentication versus deployed authentication

For local development, `AzureCliCredential` can use the developer sign-in. Do not use this credential as-is inside a deployed web application. For a deployed Azure workload, use an identity strategy designed for that environment—commonly a managed identity—and grant it only the required access. Do not ship a developer's CLI credentials with an application.

## 6. Create a custom tool

> **Screenshot placeholder — `ch06-fig02-custom-tool-code.png`**
> Capture: Python submit_claim function and tool annotations. Add the genuine current product screenshot here, then replace this placeholder with the relative image reference.

>
> _Figure 6.2 — The `submit_claim` function, parameter annotations, and tool registration in the Python editor._
>
> **Capture requirement:** Capture the function implementation in the editor. Ensure imports and function signature are readable.

The example uses a tool function named `submit_claim`. Its parameters are annotated so the framework can expose meaningful input descriptions to the model. The framework can derive a tool schema from the function signature and annotations.

the implementation's function simulates email submission by printing the recipient, subject, and body:

```python
from typing import Annotated

from agent_framework import tool
from pydantic import Field


@tool(approval_mode="never_require")
def submit_claim(
    to: Annotated[str, Field(description="Who to send the email to")],
    subject: Annotated[str, Field(description="The subject of the email")],
    body: Annotated[str, Field(description="The text body of the email")],
):
    """Print an expense-claim email for the demo."""
    print(f"\nTo: {to}")
    print(f"Subject: {subject}")
    print(body, "\n")
```

The `approval_mode="never_require"` setting is used in this low-risk example because the function only prints output. It is **not** a safe default for consequential operations. If a tool sends messages, transfers money, changes records, or performs another consequential action, design explicit authorization and approval controls appropriate to the risk.

A useful tool contract has three properties:

- **Clear purpose:** the function description tells the model when it should be used.
- **Understandable parameters:** types and descriptions make valid arguments easier to construct.
- **Bounded behavior:** the function performs one well-defined operation and does not silently take on unrelated responsibilities.

The model proposes tool use; it is the framework that invokes the registered function. Application code must still validate business rules and enforce permissions independently of the model's decision.

## 7. Create and invoke the agent

> **Screenshot placeholder — `ch06-fig03-agent-invocation.png`**
> Capture: Microsoft Agent Framework client and agent invocation code. Add the genuine current product screenshot here, then replace this placeholder with the relative image reference.

>
> _Figure 6.3 — Initializing the Foundry client, creating the agent, and invoking it from application code._
>
> **Capture requirement:** Use the matching code from the documented SDK version. Do not combine the FoundryChatClient and Azure OpenAI Responses examples into one screenshot.

The core pattern uses `FoundryChatClient`, registers the `submit_claim` tool, provides instructions, and invokes the agent. The following compact example shows the structure. Adapt it to the package version installed in your environment.

```python
import os
import asyncio

from agent_framework import Agent, tool
from agent_framework.foundry import FoundryChatClient
from azure.identity import AzureCliCredential
from pydantic import Field
from typing import Annotated


@tool(approval_mode="never_require")
def submit_claim(
    to: Annotated[str, Field(description="Who to send the email to")],
    subject: Annotated[str, Field(description="The subject of the email")],
    body: Annotated[str, Field(description="The text body of the email")],
):
    """Simulate submitting a claim by printing the email."""
    print(f"\nTo: {to}\nSubject: {subject}\n{body}\n")


async def main() -> None:
    client = FoundryChatClient(
        project_endpoint=os.environ["PROJECT_ENDPOINT"],
        model=os.environ["MODEL_DEPLOYMENT_NAME"],
        credential=AzureCliCredential(),
    )

    async with Agent(
        client=client,
        name="ExpenseClaimAgent",
        instructions=(
            "You are an assistant for expense-claim preparation. "
            "Use the example expense data to create an itemized claim "
            "with a total. Use submit_claim to print the draft email. "
            "Do not claim that an email was actually sent."
        ),
        tools=[submit_claim],
    ) as agent:
        expenses_data = (
            "2026-10-01, train ticket, 42.50; "
            "2026-10-02, client lunch, 28.00"
        )
        response = await agent.run(
            f"Prepare an expense claim from this data: {expenses_data}"
        )
        print(response)


if __name__ == "__main__":
    asyncio.run(main())
```

This example illustrates the architecture. Confirm the installed SDK version and corresponding API reference before implementation, and retain appropriate exception handling in the application.

### What happens during a run?

1. The application loads the project endpoint and model deployment configuration.
2. The credential obtains access to the configured service.
3. The client connects the framework to the Foundry-backed model.
4. The agent receives instructions, the user's request, and the registered tool definitions.
5. The model decides whether the tool is needed and provides arguments.
6. The framework invokes `submit_claim` and returns its result to the agent's execution cycle.
7. The agent produces a final response, which the application displays.

The application does not implement its own tool-dispatch switch statement. That is the central code-first benefit demonstrated by the framework.

## 8. Conversation state and multi-turn interactions

A single `agent.run(...)` call handles one request/response exchange. For multi-turn interactions, the framework identifies an **agent thread** as the component that carries conversation messages and state. Reuse the same thread for turns belonging to the same conversation; use a different thread for an independent conversation.

Conversation state must be managed deliberately for multi-turn interactions. The following illustrates the intended lifecycle; verify thread creation and `run` argument names against the installed Microsoft Agent Framework version before using it verbatim:

```python
# Illustrative multi-turn pattern — verify API names for your installed SDK.
thread = agent.get_new_thread()

first_response = await agent.run(
    "I need to prepare an expense claim.",
    thread=thread,
)
print(first_response)

follow_up_response = await agent.run(
    "Use the same claim context and summarize the next step.",
    thread=thread,
)
print(follow_up_response)
```

This snippet illustrates thread reuse, not a verified drop-in extension of The written implementation. The provider's thread implementation determines whether history is stored remotely or locally:

- **Service-backed history:** the framework provides Foundry Agent Service as storing conversation history server-side, which can support continuation across application restarts and scaled-out instances.
- **In-memory history:** for providers without service-side history, conversation state may live in the session object and generally will not survive process loss unless the application persists and restores it.

Do not assume that creating an `Agent` object alone gives your application durable user conversation state. Decide how a conversation is identified, how access to it is authorized, how long it is retained, and whether users can resume or delete it. Keep provider-specific session behavior visible in your application design and tests.

## 9. Test the agent as an application

> **Screenshot placeholder — `ch06-fig04-expense-claim-output.png`**
> Capture: Expense claim agent console output. Add the genuine current product screenshot here, then replace this placeholder with the relative image reference.

>
> _Figure 6.4 — Running the sample expense-claim request and inspecting the generated email draft in the console._
>
> **Capture requirement:** Show that the sample function prints a draft. Do not imply that an email was actually sent.

this chapter's happy path is to run the Python application, enter **“Submit an expense claim,”** and inspect the composed email output. Expand that check into a small repeatable test set before relying on the agent.

| Test | What to verify |
|---|---|
| Valid expense data | The output contains the example items and a correct total. |
| Empty or malformed data | The agent does not invent expense entries or report unsupported values as facts. |
| Ambiguous user request | The response follows the intended instructions and does not silently perform an unrelated action. |
| Tool invocation | The tool is called when appropriate and receives valid, understandable arguments. |
| Tool failure | The application surfaces a controlled error and does not claim success. |
| Authentication or quota failure | The application fails clearly and can be retried safely where appropriate. |
| Multi-turn request | Context is preserved only when a session/thread is intentionally reused. |

For deterministic business rules such as arithmetic, validate totals in ordinary application code rather than relying only on the language model. In production, also test authorization, duplicate submissions, timeouts, retry behavior, and the difference between a draft and a successfully completed external action.

## 10. Production design considerations

### Keep tools behind trusted application boundaries

A tool is executable code, not merely a prompt capability. Enforce access control and business constraints inside the function or downstream service. Never rely on agent instructions alone to prevent unauthorized actions.

### Treat side effects explicitly

the implementation's `submit_claim` function prints a message and does not send email. If replacing it with a real email service, introduce explicit approval where warranted, idempotency or duplicate protection, delivery-status handling, and auditable records. Only report success after the downstream system confirms the operation.

### Add operational controls

For a production application, consider structured logs, request and correlation IDs, latency and token/cost metrics, tool-call outcomes, bounded timeouts, controlled retries, and tests that can run in CI. Avoid logging credentials or unnecessary personal/financial data from expense claims.

### Keep provider-specific behavior visible

The framework's abstraction can simplify provider changes, but hosted tools, authentication, state persistence, streaming, and response formats may differ. Encapsulate provider-specific configuration and test the behavior that your application depends on before changing providers.


## 11. Chapter takeaway

Code-first development gives teams a maintainable software boundary around agent behavior. Microsoft Agent Framework lets developers define an agent, provide instructions, register typed tool functions, and delegate tool-call dispatch to the framework. The expense-claim example demonstrates this path and highlights the need to manage authentication, tool semantics, conversation state, and the difference between simulated and real side effects.

The next topic can build on this single-agent foundation by exploring **multi-agent orchestration**—and asking when sequential, concurrent, handoff, or group-chat patterns justify the added complexity.


## Quick Revision

- Agent Framework provides code-first abstractions for agents, model clients, tools, and interaction state.
- Choose a provider client that matches the endpoint and package version; Foundry project clients and Azure OpenAI clients are not interchangeable.
- Register tools with explicit input types and descriptions, then validate and authorize consequential operations inside the tool implementation.
- Developer credentials are suitable for local development; deployed workloads should use an identity designed for the hosting environment.
- A tool function that prints or drafts a message has not sent an email or completed an external side effect.
- Conversation state must be persisted or resumed using the framework and service mechanisms selected by the application.
- Test tool invocation, invalid input, exceptions, multi-turn context, and provider-specific behavior.
- Keep package versions pinned and verify current APIs before upgrading.

## Further reading

- [Microsoft Agent Framework documentation](https://learn.microsoft.com/agent-framework/)
- [Microsoft Foundry model provider integration](https://learn.microsoft.com/en-us/agent-framework/integrations/by-component/model-providers/microsoft-foundry)
- [Microsoft Foundry SDKs and endpoints](https://learn.microsoft.com/en-us/azure/foundry/how-to/develop/sdk-overview)

## Chapter navigation

- Previous: [05A. Invoke, Test, and Operate Existing Microsoft Foundry Workflows](05-workflow-invocation-testing-and-production.md)
- Next: [07. Orchestrating Multiple Agents](07-multi-agent-systems-architecture.md)

> **Enterprise AI Engineering Handbook**
>
> *Building Production-Grade Enterprise AI Systems — One Chapter at a Time.*
