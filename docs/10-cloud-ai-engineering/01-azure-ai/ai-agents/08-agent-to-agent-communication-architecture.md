---
title: "Agent-to-Agent (A2A) Communication Architecture"
description: >
  Understand Agent-to-Agent (A2A) communication for independently hosted AI
  agents. Learn how Agent Cards describe capabilities, how A2A servers expose
  agents, and how a routing agent discovers and delegates requests to remote
  agents using a Microsoft Foundry Python implementation.
keywords:
  - Agent-to-Agent protocol
  - A2A agents
  - Agent Card
  - remote agent discovery
  - agent interoperability
  - A2A routing agent
  - Microsoft Foundry agents
  - AgentExecutor
  - distributed AI agents
  - multi-agent communication
  - A2A server
  - agent discovery and registry
  - A2A task lifecycle and artifacts
  - A2A security and reliability
  - enterprise AI architecture
---

# 08. Agent-to-Agent (A2A) Communication Architecture

*Discovering, connecting, and integrating independently hosted agents*

A2A is useful when an agent must delegate work to another agent across a service boundary. The remote agent may be built with a different framework, hosted by another team, or operated independently. Rather than exposing its internal implementation, it publishes a capability contract and accepts standardized agent-oriented requests.

A2A does not replace every form of integration. A local function is simpler for an operation owned by the calling application; MCP is designed for connecting clients to tools and resources; workflow orchestration controls known process steps. A2A addresses interoperability between agents.

## 1. When A2A is the right boundary

| Requirement | Starting point | Why |
|---|---|---|
| Execute a bounded operation inside the application | Function or tool call | Lowest overhead when the caller owns the implementation. |
| Discover and invoke tools exposed by a tool server | MCP | Standardized tool access and context exchange. |
| Delegate work to a separately hosted agent | A2A | The remote endpoint exposes agent capabilities and task-oriented interaction. |
| Coordinate known steps, branches, and approvals | Workflow orchestration | Makes process control explicit and testable. |

A2A enables independently implemented agents to collaborate, but it does not guarantee that a remote agent is trustworthy, available, authorized, or correct. Those properties must be established by the client and server implementations.

## 2. Reference architecture

The example architecture contains a routing agent, a title-generation agent, and an outline-generation agent. The router sends a request to the title agent, uses the resulting title as input to the outline agent, and returns the combined result.

```mermaid
flowchart TD
    U[User / client] --> R[Routing agent]
    R -->|Discover capability| TC[Title Agent Card]
    R -->|A2A request over HTTP| TS[Title agent server]
    TS --> TE[Title agent executor]
    TE --> TL[Title generation logic]
    TL --> R
    R -->|A2A request over HTTP| OS[Outline agent server]
    OS --> OE[Outline agent executor]
    OE --> OL[Outline generation logic]
    OL --> R
    R --> U
```

The key boundary is the remote agent's published contract. The router should not need to know whether the remote agent uses Microsoft Agent Framework, another SDK, or custom application code.

> **Screenshot placeholder — A2A project topology**
>
> `images/08-01-a2a-project-topology.png`
>
> Capture the project structure showing the title agent, outline agent, routing agent, and server entry points. The image should make the separation between agent logic and protocol hosting visible.

## 3. Agent Card: the discoverable contract

An **Agent Card** describes an agent's identity, endpoint, capabilities, supported data modes, and skills. A client uses it to decide whether the remote agent appears suitable for a task and how to connect.

Common elements include:

- **Identity:** name, description, and version.
- **Endpoint:** the service URL used for A2A communication.
- **Capabilities:** supported protocol features, such as streaming or push notifications.
- **Input and output modes:** supported formats, such as text or structured content.
- **Skills:** named capabilities with identifiers, descriptions, tags, and examples.
- **Security information:** authentication schemes or requirements supported by the service.

A well-known discovery path such as `/.well-known/agent-card.json` can expose a card, depending on the server and protocol version. A client still needs a trusted way to locate the service or its card. A card is descriptive metadata; it is not proof of identity, authorization, or health.

### Example: title-generation skill

The following excerpt illustrates the skill and card structure used by the title-agent implementation. Exact model classes and constructor fields vary by A2A SDK version; use the installed SDK's schema and examples when implementing the server.

```python
skills = [
    AgentSkill(
        id="generate_blog_title",
        name="Generate Blog Title",
        description="Generates a blog title based on a topic.",
        tags=["title", "writing"],
        examples=["Create a title for an article about React programming."],
    ),
]

agent_card = AgentCard(
    name="Foundry Title Agent",
    description="Creates concise, relevant titles for article topics.",
    url=f"http://{host}:{port}/",
    version="1.0.0",
    default_input_modes=["text"],
    default_output_modes=["text"],
    capabilities=AgentCapabilities(),
    skills=skills,
)
```

Keep descriptions specific and truthful. If the card advertises a skill, the server should implement it and enforce the corresponding access rules. Do not expose internal endpoints, secrets, or confidential implementation details in public metadata.

> **Screenshot placeholder — Agent Card**
>
> `images/08-02-agent-card-definition.png`
>
> Capture the Agent Card definition in the code editor and, if available, its served JSON representation. Ensure the endpoint, skill, supported modes, and capability fields can be read.

## 4. Host the agent: executor, request handler, and server

A hosted A2A agent typically separates three responsibilities:

1. **Agent executor:** connects protocol requests to the agent's domain logic. It processes incoming work and emits messages, task updates, or artifacts.
2. **Request handler and task store:** routes protocol operations to the executor and tracks task state, progress, and results.
3. **Server application:** exposes the Agent Card and request handler over HTTP. A Python implementation can use an ASGI web application and server such as Starlette and Uvicorn.

The following excerpt shows the server composition pattern. In the A2A Python SDK 1.0 API, `DefaultRequestHandler` requires the `agent_card` argument directly; older 0.3-era examples passed the card only to the Starlette application wrapper. Pin the SDK and follow its migration guide when upgrading, because constructor signatures and streaming rules changed.

```python
agent_executor = create_foundry_agent_executor(agent_card)

request_handler = DefaultRequestHandler(
    agent_executor=agent_executor,
    task_store=InMemoryTaskStore(),
    agent_card=agent_card,
)

a2a_app = A2AStarletteApplication(
    agent_card=agent_card,
    http_handler=request_handler,
)
```

The executor's `execute` operation handles incoming work. Depending on the implementation, it may inspect a request context, report a working state, invoke the underlying agent, emit updates, and mark the task complete. A2A SDK 1.0 also enforces stricter streaming response patterns: an executor must follow the protocol's task/message event rules rather than mixing event shapes arbitrarily. Cancellation is a separate capability; clients must not assume that every remote agent supports it.

An in-memory task store is convenient for a local demonstration. A production service must consider process restarts, horizontal scaling, task retention, concurrency, and whether task state needs durable storage. The task store and server configuration must match the deployment model.

> **Screenshot placeholder — A2A server composition**
>
> `images/08-03-a2a-server-composition.png`
>
> Capture the code where the executor, request handler, task store, and server application are wired together. Include the server startup command or terminal output in a separate image if needed.

## 5. Discover and call a remote agent

A client needs a trusted endpoint, a card or equivalent capability information, a connection, and a request. In the title-and-outline scenario, the router sends the writing topic to the title agent and then passes the generated title to the outline agent.

The following request excerpt shows the shape of a text message and the asynchronous send operation. The exact request model and field names depend on the A2A SDK version.

```python
payload = {
    "message": {
        "role": "user",
        "parts": [{"kind": "text", "text": task}],
        "messageId": message_id,
    },
}

message_request = SendMessageRequest(
    id=message_id,
    params=MessageSendParams.model_validate(payload),
)

send_response = await client.send_message(
    message_request=message_request
)
```

The request is only one part of a client implementation. Connection registration, discovery, authentication, response parsing, and routing decisions must also be implemented. Do not treat a hard-coded local connection as proof of a production discovery service.

### Example end-to-end flow

1. The user asks for a title and outline about React programming.
2. The routing agent selects the title-generation skill.
3. The title agent returns a candidate title.
4. The router sends the title to the outline agent with the desired outline constraints.
5. The outline agent returns a structured outline.
6. The router validates and combines the results before responding.

The title and outline agents can be hosted as separate services. The local development setup may run multiple processes on one machine; production independence requires separate deployment, identity, network, and operational boundaries.

## 6. Messages, tasks, artifacts, and streaming

A2A interactions can be immediate or task-oriented. A **Message** carries communication. A **Task** tracks work that may take time. An **Artifact** carries produced output. Context can associate related exchanges. Depending on the service capabilities and protocol version, clients may receive a direct response, task status updates, a final result, or a failure.

A robust client should:

- correlate requests and responses with unique identifiers;
- distinguish progress from completion;
- handle non-streaming and streaming paths where supported;
- retrieve task results or artifacts when the protocol requires it;
- treat cancellation and push notifications as optional capabilities;
- apply connection and overall task timeouts;
- handle remote errors without assuming the business task succeeded.

A successful HTTP exchange does not necessarily mean the agent completed the requested work correctly. Validate the returned content against the caller's requirements.

## 7. Build and run the local implementation

The example solution uses three components: a title agent, an outline agent, and a routing agent. A local runner starts the services and coordinates the request. The following setup is a practical development sequence; check the repository README and dependency file for the exact versions and commands used by the project.

1. Install the supported Python version, Visual Studio Code, Git, and the Foundry development tools used by the project.
2. Create or select a Foundry project, deploy a compatible model, and record the project endpoint and deployment name.
3. Clone the project repository and open the A2A Python sample directory.
4. Create a virtual environment and install the pinned dependencies.

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

5. Configure the project endpoint and model deployment in the environment file. Keep credentials out of source control.
6. Implement the title agent's model call and the Agent Card, then connect its executor to the request handler and server.
7. Configure the outline agent with its own skill and execution logic.
8. Register the remote connections in the routing agent and implement the request sequence.
9. Authenticate with the configured Azure identity and start the local runner.
10. Submit a request such as “Create a title and outline for an article about React programming.” Inspect the title, outline, task updates, and errors.
11. Stop the processes and remove temporary cloud resources when they are no longer needed.

> **Screenshot placeholder — Local A2A execution**
>
> `images/08-04-a2a-end-to-end-run.png`
>
> Capture the terminal showing the local services starting and the router returning both the generated title and outline. Remove tokens, endpoints, and personal identifiers from the image.

## 8. Production architecture: trust, security, and resilience

The local example demonstrates protocol composition, not the full governance required between independently operated services. Production A2A requires explicit controls at each boundary.

### Discovery is a trust decision

Use configured endpoints, a trusted registry, or an approved discovery mechanism. Validate ownership and endpoint identity, refresh capability metadata, and define how stale or unavailable cards are handled. Do not allow arbitrary user-provided URLs to become trusted agent endpoints without validation.

### Separate authentication from authorization

Authentication establishes who is calling. Authorization determines whether that caller may invoke a skill, access supplied data, or trigger a consequential action. Enforce permissions on the server, not only in the routing agent. Use encrypted transport, protect credentials, validate tokens and audiences, and scope delegated access narrowly.

Treat Agent Cards, messages, artifacts, and model-generated content as untrusted input. Validate schemas, constrain payload size, sanitize content before downstream use, and require human approval for high-impact actions. A remote agent's description is not a security policy.

### Design for distributed failure

Set connection, read, and overall task timeouts. Use bounded retries with backoff for transient failures, and make side-effecting operations idempotent or protected by deduplication keys. Define behavior for unavailable agents, partial results, duplicate messages, and task expiry. Avoid retrying a non-idempotent action simply because the client did not receive a response.

### Observe the full request path

Propagate a correlation identifier across the router and remote services. Record endpoint identity, selected skill, task identifiers, status transitions, latency, retry count, and failure category. Redact sensitive content and credentials. Monitor both service health and task-level outcomes.

### Manage contract evolution

Version agent implementations and test compatibility when skills, payload schemas, authentication, or supported capabilities change. A client should handle unknown optional fields and unsupported features safely. Publish only capabilities the service actually supports.

## 9. A2A versus multi-agent orchestration

Multi-agent orchestration describes how several agents collaborate. A2A describes how an agent communicates with another agent across a protocol boundary. A system can use sequential or concurrent orchestration without A2A when all agents live inside one runtime. A2A becomes valuable when agents are separately hosted, independently managed, or built with different frameworks.

Use the protocol only when that interoperability boundary is real. Otherwise, a local framework abstraction or a normal API may be simpler to operate.

## Quick Revision

- A2A standardizes agent capability discovery and agent-oriented communication across service boundaries.
- An Agent Card describes identity, endpoint, capabilities, supported modes, and skills; it does not prove trust or authorization.
- The executor implements agent-specific behavior; the request handler manages protocol operations and task state; the server exposes the service.
- Clients must distinguish messages, tasks, progress, artifacts, and final outcomes.
- Streaming, cancellation, and push notifications depend on the remote service's advertised and implemented capabilities.
- MCP is primarily for tool access; A2A is for agent-to-agent interaction.
- Production systems need trusted discovery, server-side authorization, timeouts, bounded retries, observability, and contract versioning.

## Related chapters

- [**03. Integrating Agents with MCP Servers**](03-integrating-agents-with-mcp-servers.md) — connecting agents to external tools.
- [**07. Multi-Agent Systems**](07-multi-agent-systems.md) — selecting collaboration and orchestration patterns.
- [**06. AI Agents with Agent Framework**](06-ai-agents-with-agent-framework.md) — implementing code-first agents.

## Further reading

- [A2A Protocol project](https://a2a-protocol.org/)
- [A2A specification](https://a2a-protocol.org/latest/specification/)
- [Microsoft Agent Framework documentation](https://learn.microsoft.com/)

> **Enterprise AI Engineering Handbook**
>
> *Building Production-Grade Enterprise AI Systems — One Chapter at a Time.*
