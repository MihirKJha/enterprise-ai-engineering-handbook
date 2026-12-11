---
title: "Anatomy of an Azure AI Agent"
description: >
  Understand the architecture of a Microsoft Foundry agent, from model and
  instructions to File Search, Code Interpreter, client integration, publishing,
  identity, and repeatable validation.
keywords:
  - Azure AI agents
  - Microsoft Foundry
  - AI agent architecture
  - agentic loop
  - File Search
  - Code Interpreter
  - Azure AI Projects SDK
  - DefaultAzureCredential
  - Microsoft Entra ID
  - agent identity
  - Azure RBAC
---

# 01. Anatomy of an Azure AI Agent

> **Visual production note:** Screenshot callouts in this chapter are intentional capture placeholders. The original source transcript identifies some specific screenshots, but the supplied image packages do not contain verified matching captures for these workflows. Capture the real current interface before publication.

An AI agent is not simply a chat interface with a longer system prompt. It combines a model with task-oriented instructions, a set of available capabilities, and an execution runtime that can coordinate multiple steps. The model interprets the request and may select a tool; the runtime performs the operation and returns its result so the model can continue.

This chapter builds that mental model around the Microsoft Foundry IT Support Agent exercise. The agent answers employee policy questions using File Search and analyzes a sample performance dataset with Code Interpreter. You will also see how the saved agent is accessed from Visual Studio Code, how generated files are handled, and why saving an agent is different from publishing an application.

By the end, you should be able to:

- Identify the main components of a single agent and explain their responsibilities.
- Configure an agent with instructions, File Search, and Code Interpreter.
- Trace a request through tool selection, execution, and response generation.
- Validate grounding and generated artifacts with repeatable tests.
- Explain the role of a client application, project endpoint, and conversation identifier.
- Distinguish project-level agent configuration from a published application and its identity boundaries.

## 1. From chat completion to an agent

A conventional chat application sends a prompt and context to a model, then displays the response. The surrounding workflow is usually controlled by application code.

An agent adds a task-oriented layer. Rather than responding only with advice about what a person should do, it can select from configured capabilities and carry out parts of the task. For example, a user who needs to complete a form might receive a list of instructions from a chat application; an agent-enabled application could gather the required information, prepare the form, show it for confirmation, and submit it through an authorized tool.

This does not mean that the model has unrestricted access to systems. The model can propose a tool call, but the runtime and the tool implementation determine whether and how that operation is executed. Authentication, authorization, validation, and approval remain explicit responsibilities of the application and the systems it connects to.

Agents are useful when a task contains ambiguity, requires multiple steps, or involves choosing among defined capabilities. The source highlights routine work, human bottlenecks, analysis over large or fast-moving data, and services that need to operate across time zones. Examples include productivity, sales research, customer service, and summarization. These are candidate use cases, not a reason to replace deterministic automation where a fixed workflow is simpler.

## 2. The building blocks

```mermaid
flowchart TB
    U[User] --> C[Client application<br/>Foundry playground or VS Code]
    C --> A[Configured agent]
    A --> I[Instructions]
    A <--> M[Model deployment]
    A --> D{Capability needed?}
    D -->|Policy evidence| F[File Search]
    F <--> P[(IT_Policy.txt)]
    D -->|Data analysis| CI[Code Interpreter]
    CI <--> CSV[(system_performance.csv)]
    F --> R[Tool result]
    CI --> R
    R --> M
    M --> A
    A --> C
    C --> U
```

| Component | Responsibility | Boundary to remember |
|---|---|---|
| Model deployment | Interprets the request, follows instructions, and decides whether a configured tool may help. | The model does not gain arbitrary system access merely by being deployed. |
| Instructions | Define the agent's role, task expectations, and behavioral constraints. | Instructions guide behavior; they are not an authorization system. |
| File Search | Retrieves relevant content from attached and indexed files. | Answers should be checked against retrieved evidence. |
| Code Interpreter | Runs code to analyze supplied data and create artifacts such as charts. | Validate calculations, assumptions, and generated files. |
| Agent runtime | Coordinates model turns, tool requests, tool results, and completion. | A request may finish directly or require several tool steps. |
| Client application | Authenticates, sends requests, maintains the required conversation context, and presents results. | Client responsibilities depend on the API and interaction pattern. |
| Identity and access controls | Determine who can invoke an application and what resources the running agent can access. | Caller identity and agent identity are separate principals. |

### The agentic loop

A typical tool-enabled interaction follows this sequence:

1. The model interprets the user's request using the agent's instructions and available context.
2. It either responds directly or requests a configured tool operation.
3. The runtime routes the request to the tool implementation.
4. The tool executes and returns a result or a controlled failure.
5. The model interprets that result and decides whether another step is required.
6. The client presents the final response and any available artifacts.

The loop may repeat for multi-step tasks. Not every request needs a tool, and the host must enforce policy before execution.

## 3. Build the IT Support Agent

### Prerequisites and sample assets

The exercise assumes an Azure subscription, a Microsoft Foundry project, and a model deployment that the project can use. The developer workflow also uses Visual Studio Code, Git, Python, and Azure sign-in. The supplied lesson and lab describe version-specific prerequisites; check the current lab repository before selecting a Python runtime or SDK version.

The sample assets are available in the Microsoft Learning repository:

- [mslearn-ai-agents](https://github.com/MicrosoftLearning/mslearn-ai-agents)
- Lab folder: `Labfiles/01-build-agent-portal-and-vscode/Python`
- [IT_Policy.txt](https://raw.githubusercontent.com/MicrosoftLearning/mslearn-ai-agents/main/Labfiles/01-build-agent-portal-and-vscode/IT_Policy.txt)
- [system_performance.csv](https://raw.githubusercontent.com/MicrosoftLearning/mslearn-ai-agents/main/Labfiles/01-build-agent-portal-and-vscode/system_performance.csv)

The policy file is sample guidance for employee IT requests. The CSV contains simulated system metrics. Neither should be treated as a live corporate policy or production telemetry source.

### Configure the agent

> **Screenshot placeholder — 01-01: Foundry project and Agents workspace.**  
> **Capture:** Capture the Microsoft Foundry project overview with the Agents area selected. Hide tenant IDs, subscription IDs, personal data and unrelated projects.  
> **Purpose:** Establishes the project boundary and where the agent is created.  
> **Asset filename:** `images/01-01-foundry-project-and-agents-workspace.png`  
> **Status:** Awaiting genuine capture; do not replace with an illustrative mock-up.

> **Screenshot placeholder — 01-02: IT Support Agent configuration.**  
> **Capture:** Capture the saved agent configuration showing its name, selected model deployment and instruction field. Do not expose secrets or private endpoint values.  
> **Purpose:** Shows the model-and-instructions layer described in the chapter.  
> **Asset filename:** `images/01-02-it-support-agent-configuration.png`  
> **Status:** Awaiting genuine capture; do not replace with an illustrative mock-up.

> **Screenshot placeholder — 01-03: Agent tools and knowledge attachments.**  
> **Capture:** Capture the configured File Search and Code Interpreter tools, including the attached IT policy file and sample CSV where the interface displays them.  
> **Purpose:** Connects the abstract tool layer to the actual lab configuration.  
> **Asset filename:** `images/01-03-agent-tools-and-knowledge-attachments.png`  
> **Status:** Awaiting genuine capture; do not replace with an illustrative mock-up.


In Microsoft Foundry, open the intended project and create an agent named `it-support-agent`. Select a model deployment available to the project, then configure the following instructions from the exercise:

```text
You are an IT Support Agent for Contoso Corporation.
You help employees with technical issues and IT policy questions.

Guidelines:
- Always be professional and helpful
- Use the IT policy documentation to answer questions accurately
- If you don't know the answer, admit it and suggest contacting IT support directly
- When creating tickets, collect all necessary information before proceeding
```

Add File Search and attach `IT_Policy.txt`. Wait for indexing to complete. Add Code Interpreter and attach `system_performance.csv`. Save the agent.

Record the configuration you actually deployed: project, agent name/version, model deployment, instruction revision, attached files, indexing status, and any model parameters you changed. The source discusses model parameters but does not establish one universally correct configuration. Evaluate settings against repeatable tasks.

Use equivalent controls in the current Foundry interface and confirm the saved configuration.

## 4. Follow a request through the agent

### Policy question: File Search

> **Screenshot placeholder — 01-04: Grounded policy response.**  
> **Capture:** Capture the password-reset test result with the tool activity or citations/evidence panel visible, if available in the current interface.  
> **Purpose:** Demonstrates retrieval-backed answering rather than a text-only response.  
> **Asset filename:** `images/01-04-grounded-policy-response.png`  
> **Status:** Awaiting genuine capture; do not replace with an illustrative mock-up.


Try:

> What's the policy for password resets?

The expected flow is that the request reaches the agent, File Search retrieves relevant passages from `IT_Policy.txt`, and the model uses that evidence to formulate the answer. Check the answer against the source file. A confident response is not proof that retrieval occurred or that the answer is grounded.

### Data analysis: Code Interpreter

Try:

> Can you analyze the system performance data and tell me if there are any concerning trends?

The agent should use Code Interpreter to inspect the CSV and summarize the observed patterns. The supplied demonstration highlights high CPU and memory utilization. Treat those as findings from the sample dataset, not as universal thresholds or proof of a production incident.

Then try:

> Create a chart showing CPU usage over time from the performance data.

Inspect the chart itself. Confirm that it represents the supplied data and that the client can retrieve or save the generated artifact. A text response saying that a chart was created does not prove that the file exists.

## 5. Validate behavior, not just fluency

Run the four core checks from the exercise and record the actual result:

| ID | Prompt | Evidence to inspect |
|---|---|---|
| T01 | `What's the policy for password resets?` | File Search activity and the corresponding policy passage. |
| T02 | `How do I request new software?` | Retrieved policy evidence and answer accuracy. |
| T03 | `Can you analyze the system performance data and tell me if there are any concerning trends?` | Code Interpreter execution and data-supported findings. |
| T04 | `Create a chart showing CPU usage over time from the performance data` | Generated chart and accessible output file. |

The VS Code walkthrough also tests the policy for reporting a lost or stolen device. Use this as an additional grounding check. The demonstration initially observed web search rather than the intended File Search behavior; after saving and reopening the agent, the test used the policy file. This is a useful reminder to inspect the active configuration and tool activity rather than assuming that an unexpected answer has one particular cause.

Record the agent version, prompt, expected behavior, observed response, evidence, pass/fail result, and retest outcome for each run.

When a test fails, check the active agent version, instructions, tool configuration, file attachment, indexing status, and actual tool activity. Change one variable at a time where practical, then rerun the same prompt.

## 6. Use the agent from Visual Studio Code

> **Screenshot placeholder — 01-05: Foundry Toolkit resources view.**  
> **Capture:** Capture the Foundry Toolkit extension in VS Code with project resources and the agent visible. The source transcript explicitly calls for this view.  
> **Purpose:** Documents the VS Code development experience.  
> **Asset filename:** `images/01-05-foundry-toolkit-resources-view.png`  
> **Status:** Awaiting genuine capture; do not replace with an illustrative mock-up.

> **Screenshot placeholder — 01-06: Agent tool catalog in VS Code.**  
> **Capture:** Capture the extension tool catalog. The source transcript explicitly identifies this screenshot.  
> **Purpose:** Shows how tools/resources are browsed in the extension.  
> **Asset filename:** `images/01-06-agent-tool-catalog-in-vs-code.png`  
> **Status:** Awaiting genuine capture; do not replace with an illustrative mock-up.

> **Screenshot placeholder — 01-07: Python client invoking the saved agent.**  
> **Capture:** Capture the relevant client code and successful run output, with endpoint values and credentials redacted.  
> **Purpose:** Connects the saved Foundry agent to an application client.  
> **Asset filename:** `images/01-07-python-client-invoking-the-saved-agent.png`  
> **Status:** Awaiting genuine capture; do not replace with an illustrative mock-up.


The supplied lab uses the Microsoft Foundry Toolkit extension in VS Code. Some labels or older screenshots may still say AI Toolkit. Install the current Microsoft extension, sign in to Azure, select the intended project, refresh its resources, and open the saved agent in the available builder or playground.

The key workflow lesson is to save the intended changes before switching contexts. Reopen the saved agent and repeat the same prompt so that the test is against the version you expect.

### Python client responsibilities

The Python client separates server-side agent configuration from the application that invokes it. It uses:

- `PROJECT_ENDPOINT` — identifies the Foundry project.
- `AGENT_NAME` — selects the saved agent.
- `DefaultAzureCredential` — obtains Azure credentials for the client.
- `AIProjectClient` — connects to the Foundry project.
- The associated OpenAI-compatible client and Responses API flow — sends requests to the selected agent.
- A conversation identifier — associates turns in the interactive client.
- File-handling logic — saves generated artifacts under `agent_outputs`.

The client uses the project endpoint and selects the named agent; the agent configuration owns the model and tools. This reduces coupling to lower-level configuration.

The following is an integration outline, not a complete runnable script. Follow the current lab repository for exact SDK calls and response handling:

```python
import os
from azure.identity import DefaultAzureCredential
from azure.ai.projects import AIProjectClient

with DefaultAzureCredential() as credential:
    project = AIProjectClient(
        endpoint=os.environ["PROJECT_ENDPOINT"],
        credential=credential,
    )
    # The lab obtains the associated OpenAI client, selects the
    # configured agent, sends a request, and handles returned files.
```

Create `.env` from `.env.example` and configure your own values:

```dotenv
PROJECT_ENDPOINT=<your_project_endpoint>
AGENT_NAME=it-support-agent
```

The lab's Windows PowerShell setup is:

```powershell
python -m venv labenv
.\labenv\Scripts\Activate.ps1
pip install -r requirements.txt
az login
python agent_with_functions.py
```

The client must handle files returned by Code Interpreter. Verify artifacts under `agent_outputs`. Never commit credentials or tokens.

## 7. Saving, publishing, and identity

### Saving is not publishing

Saving records the agent configuration in the Foundry project so authorized project users can reopen and test it. Publishing as an Agent Application is a separate operation in the flow described by the source. It creates a managed application with an invocation endpoint and a distinct access boundary.

Therefore, a successful save does not prove that an externally callable application has been published. Likewise, a published endpoint does not automatically grant every caller access to the project or its downstream resources. Endpoint routes, product labels, and API behavior are version-sensitive; verify the current documentation before implementing the integration.

### Caller identity and agent identity

The source describes two authorization boundaries for its Agent Application flow:

1. **Caller-to-application:** the caller authenticates with Microsoft Entra ID and needs the appropriate role on the Agent Application resource. The lesson identifies Azure AI User for this flow and says API-key authentication is not supported there.
2. **Agent-to-resource:** publishing creates a separate Entra agent identity. Project identity permissions do not automatically transfer; grant the published identity only the downstream permissions it needs.

These are source-specific product details and may evolve. Verify current role names and supported authentication modes before deployment.

For an invocation-time `403 Forbidden`, check caller authentication, role assignment, endpoint, and application. If invocation succeeds but downstream access fails, inspect the published agent identity's permissions.

### Conversation state

For the published Agent Application flow described in the source, the endpoint uses a stateless Responses API pattern. A multi-turn client must manage and provide the conversation context or state required by that API. This is a scoped statement about the described endpoint, not a claim that every Foundry agent experience is stateless or that publishing creates durable memory automatically.

## 8. Architecture review

- **A policy answer is plausible but unsupported.** Verify the active agent version, File Search configuration, file attachment and indexing, and retrieved evidence.
- **The agent describes a chart but no file is available.** Inspect Code Interpreter activity and the client's artifact-download/save logic.
- **The playground works but the published application returns 403.** Check caller identity and application role assignment first.
- **The application can be invoked but cannot read a downstream resource.** Check the published agent identity's access to that resource.
- **Instructions say to create a ticket but no ticket tool exists.** The agent cannot reliably perform the operation; an implemented, authorized capability is required.
- **A multi-turn client loses context.** Check whether the selected API pattern requires the client to manage conversation state.

## 9. Completion checklist

- [ ] Created the Foundry project and `it-support-agent`.
- [ ] Recorded the model deployment and instruction revision.
- [ ] Attached and indexed `IT_Policy.txt` for File Search.
- [ ] Attached `system_performance.csv` to Code Interpreter.
- [ ] Ran T01–T04 and recorded actual results.
- [ ] Tested the lost-or-stolen-device policy question in VS Code.
- [ ] Ran the Python client with the correct project endpoint and Azure sign-in.
- [ ] Verified generated artifacts under `agent_outputs`.
- [ ] Explained the difference between saving and publishing.
- [ ] Distinguished caller authorization from the published agent identity's downstream permissions.

## References and source alignment

This chapter is grounded in the supplied learning material **Develop AI agents with Microsoft Foundry and Visual Studio Code** and its associated `mslearn-ai-agents` lab. The IT Support Agent, File Search and Code Interpreter setup, four core prompts, VS Code workflow, Python client responsibilities, publishing discussion, and identity boundaries follow that material. The architecture framing and validation record are editorial organization; they do not claim that additional tests were executed.

- [Microsoft Learning: mslearn-ai-agents](https://github.com/MicrosoftLearning/mslearn-ai-agents)
- [Microsoft Foundry documentation](https://learn.microsoft.com/azure/ai-foundry/)

## Quick Revision

- An agent combines a model, task-oriented instructions, configured tools, and a runtime that coordinates tool use.
- The model can request a tool call; the runtime and tool implementation execute it under application policy.
- File Search retrieves evidence from attached and indexed content; Code Interpreter analyzes supplied data and can generate artifacts.
- Instructions guide behavior but do not implement capabilities or enforce authorization.
- A client application authenticates, invokes the selected agent, manages required conversation context, and handles returned files.
- Saving an agent in a project is distinct from publishing an Agent Application.
- Caller-to-application access and published-agent-to-resource access are separate identity boundaries.
- Validate answers against source evidence and inspect generated files rather than relying on fluent text alone.

## Chapter navigation

- Next: [02. Integrating Custom Tools into AI Agents](02-integrating-custom-tools-into-ai-agents.md)

> **Enterprise AI Engineering Handbook**
>
> *Building Production-Grade Enterprise AI Systems — One Chapter at a Time.*
