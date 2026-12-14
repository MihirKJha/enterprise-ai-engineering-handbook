---
description: |
  Understand when multi-agent systems are justified and how to select an
  orchestration pattern. Compare sequential and concurrent execution,
  explore handoff, group chat, and Magentic coordination, and build a
  customer-feedback pipeline with Microsoft Agent Framework.
keywords:
- multi-agent systems
- multi-agent architecture
- Microsoft Agent Framework
- agent roles
- agent delegation
- agent coordination
- multi-agent design patterns
- sequential orchestration
- concurrent orchestration
- handoff orchestration
- group chat orchestration
- Magentic orchestration
- SequentialBuilder
- ConcurrentBuilder
- Azure AI agents
- Microsoft Foundry
- enterprise AI architecture
title: 07. Multi-Agent Systems
---

# 07. Multi-Agent Systems

*Designing and orchestrating specialist agents with Microsoft Agent Framework*

A multi-agent system is useful when a task benefits from several bounded areas of expertise, independent analysis, dynamic specialist routing, or iterative review. It is not inherently more capable than a well-designed single agent. Every additional agent introduces model calls, coordination logic, latency, cost, failure modes, and another boundary to test.

The engineering goal is therefore not to maximize the number of agents. It is to choose the smallest collaboration model that reliably meets the task requirements.

## 1. Decide whether multiple agents are justified

Start by identifying the work, its dependencies, and the decisions that must be made. Then choose the simplest execution model:

| Requirement | Suitable design | Reason |
|---|---|---|
| One bounded responsibility with a clear toolset | Single agent | Avoids coordination overhead. |
| Known stages where later work depends on earlier output | Sequential | Makes dependencies explicit. |
| Independent analyses over the same input | Concurrent | Allows independent work to proceed in parallel. |
| The appropriate specialist is determined at runtime | Handoff | Transfers control based on the request or discovered context. |
| Iterative critique or collaborative refinement | Group chat | A manager coordinates contributions in a shared conversation. |
| Open-ended work whose plan must evolve | Magentic | A manager plans, delegates, tracks progress, and adapts. |

A useful agent role defines four things: **responsibility**, **input**, **output contract**, and **permitted capabilities**. “Research agent” is too vague. “Extract the three most relevant evidence-backed findings from the supplied incident reports and return each with a source reference” is testable and bounded.

```mermaid
flowchart TD
    A[Incoming task] --> B{What does the task require?}
    B -->|One bounded responsibility| S[Single agent]
    B -->|Ordered dependent stages| Q[Sequential]
    B -->|Independent analyses| C[Concurrent]
    B -->|Runtime specialist selection| H[Handoff]
    B -->|Iterative collaboration| G[Group chat]
    B -->|Adaptive planning and delegation| M[Magentic]
    S --> V[Validate result]
    Q --> V
    C --> V
    H --> V
    G --> V
    M --> V
```

**Design rule:** use application code for deterministic control flow, validation, authorization, retries, and side effects. Use agents where language understanding, synthesis, or context-sensitive reasoning adds value. Do not delegate a simple `if/else` decision to another model call.

## 2. Understand the orchestration patterns

### Sequential orchestration

A sequential pipeline runs participants in a defined order. The output from one stage becomes context for the next. It fits document processing, content transformation, and multi-stage classification where dependencies are known before execution.

```mermaid
flowchart LR
    I[Customer feedback] --> S[Summarizer]
    S --> C[Classifier]
    C --> R[Action recommender]
    R --> O[Validated result]
```

The advantage is predictable data flow. The main risk is error propagation: if the summarizer omits a key detail, later stages may classify or recommend based on incomplete information. Validate intermediate outputs when errors would be expensive.

### Concurrent orchestration

Concurrent execution fans the same task or separate subtasks out to independent agents, then collects their results. It is useful for independent reviews—for example, asking security, operations, and customer-experience agents to assess a proposed change.

```mermaid
flowchart TD
    I[Change proposal] --> F[Fan out]
    F --> S[Security review]
    F --> O[Operations review]
    F --> C[Customer impact review]
    S --> A[Aggregate and reconcile]
    O --> A
    C --> A
    A --> V[Validate conclusions]
```

Concurrency can reduce wall-clock time, but it does not guarantee a faster or cheaper request. Model rate limits, queueing, retries, and aggregation can dominate. Results may conflict, so define a synthesis step and retain each agent's evidence rather than flattening all outputs into an untraceable summary.

### Handoff orchestration

Handoff is appropriate when the next specialist is not known in advance. A general agent interprets the request and transfers control to a specialist such as billing, identity, or technical support. Bound the number of handoffs, detect loops, and define a fallback when no specialist can handle the request.

### Group chat orchestration

A group-chat manager selects which participant speaks next while agents share a conversation history. This is useful for brainstorming, critique, and iterative problem solving. It is not a requirement for agents to execute simultaneously; a manager may invoke one participant at a time. Define who can speak, what constitutes a useful contribution, and when the conversation must stop.

### Magentic orchestration

Magentic coordination is designed for open-ended tasks where the execution plan cannot be fully specified up front. A manager creates and revises a plan, delegates work to agents, tracks progress, and decides what to do next. For example, an incident investigation might begin with connectivity checks, then request log analysis based on the first findings, and finally ask for a remediation proposal.

This flexibility has a cost. Set budgets for model calls, elapsed time, tool execution, and delegation depth. Require approval before consequential actions. Keep an auditable record of plans, assignments, evidence, and decisions.

## 3. Sequential versus concurrent execution

| Dimension | Sequential | Concurrent |
|---|---|---|
| Execution | Fixed order | Independent branches run in parallel |
| Data dependency | Later stages consume earlier outputs | Branches usually start from shared input or separate subtasks |
| Latency | Stage durations accumulate | Can reduce elapsed time when work is truly independent |
| Cost | Cost of each stage | Often higher aggregate cost due to multiple simultaneous calls |
| Main risk | Early errors propagate | Conflicting or incomplete branch results |
| Best fit | Ordered transformations | Independent analysis or alternatives |

If stage B requires stage A's result, use a sequential dependency. If A, B, and C can work independently, consider concurrency. A hybrid design can run independent reviews in parallel and then pass their validated outputs to a synthesis stage.

## 4. Build a sequential customer-feedback pipeline

Consider feedback about a dashboard: it works well overall, but the bright screen is uncomfortable at night and the customer requests a dark-mode option. Three focused agents can transform this feedback:

1. **Summarizer** — produces one neutral sentence describing the request.
2. **Classifier** — labels it as Positive, Negative, or Feature request.
3. **Action recommender** — suggests a next step using the summary and classification.

The following example illustrates the orchestration shape used by Microsoft Agent Framework. It assumes `chat_client` is already configured for the selected Foundry project and the SDK version provides the shown orchestration API. Pin and verify package versions before running it in an application.

```python
from agent_framework import AgentResponseUpdate
from agent_framework.orchestrations import SequentialBuilder

summarizer_agent = chat_client.as_agent(
    name="summarizer",
    instructions=(
        "Summarize the customer feedback in one short, neutral sentence. "
        "Preserve the requested change and its reason."
    ),
)

classifier_agent = chat_client.as_agent(
    name="classifier",
    instructions=(
        "Classify the feedback as Positive, Negative, or Feature request. "
        "Return the label and a brief justification."
    ),
)

action_agent = chat_client.as_agent(
    name="action_recommender",
    instructions=(
        "Recommend one practical next action based on the summary "
        "and classification. Do not claim that the action was completed."
    ),
)

workflow = SequentialBuilder(
    participants=[summarizer_agent, classifier_agent, action_agent],
    intermediate_output_from=[summarizer_agent, classifier_agent],
).build()

feedback = (
    "The dashboard works well, but the bright screen is harsh at night. "
    "A dark mode option would make it more comfortable."
)

async for event in workflow.run(
    f"Customer feedback: {feedback}",
    stream=True,
):
    if event.type in ("intermediate", "output") and isinstance(
        event.data, AgentResponseUpdate
    ):
        update = event.data
        print(f"[{event.type}] {update.author_name}: {update.text}")
```

The important framework operations are `chat_client.as_agent(...)` to create focused participants, `SequentialBuilder(...)` to define their order, and `build()` to construct the workflow. `intermediate_output_from` marks the first two agents' results as intermediate events; the final participant emits the terminal output. Streaming exposes both event types so the application can display the complete pipeline. Confirm the installed package version and provider behavior before relying on this snippet in production.

> **Screenshot placeholder — Sequential agent execution**
>
> `images/07-01-sequential-agent-execution.png`
>
> Capture the terminal output showing intermediate events from the summarizer and classifier followed by the action recommender's final output. Redact project endpoints, credentials, and personal information.

### Why this pipeline is sequential

The action recommendation depends on the classification and summary. The order is known, and the agents do not need to negotiate which specialist should act next. A sequential pipeline expresses the dependency directly. Group chat or Magentic orchestration would add complexity without a clear benefit.

## 5. Production engineering considerations

**Contracts and context**

- Give each participant a narrow responsibility and a structured output contract where possible.
- Pass only the context needed for the next stage; do not forward entire histories by default.
- Validate model-produced fields before using them in code or passing them to tools.
- Preserve provenance so a final answer can be traced to the contributing agent and evidence.

**Reliability and observability**

- Set per-agent timeouts and an overall workflow deadline.
- Define retry rules for transient failures and avoid retrying non-idempotent actions blindly.
- Record correlation IDs, agent names, model/deployment identifiers, duration, token usage where available, tool calls, and failure categories.
- Make partial failure behavior explicit: fail the workflow, continue with a marked missing result, or request human review.
- Measure end-to-end quality, latency, and cost—not just each agent's individual response.

**Security and side effects**

- Give each agent only the tools and data permissions it needs.
- Treat all model output as untrusted input. Validate arguments and enforce authorization in application code.
- Separate recommendation from execution. Require approval for actions that change data, send communications, or affect infrastructure.
- Prevent delegation loops and cap the number of participants, turns, and tool invocations.

## 6. Test the collaboration, not just the agents

Test individual agents and the complete orchestration. Include normal inputs, ambiguous requests, missing context, contradictory evidence, tool failures, timeouts, and malicious instructions embedded in user-provided content. For sequential flows, test whether an early-stage omission propagates. For concurrent flows, test disagreement and missing branches. For handoff, test incorrect routing and loops. For group chat and Magentic, test termination and budget enforcement.

Use deterministic fixtures for application-level tests where possible, and evaluate model-dependent behavior with representative datasets and explicit acceptance criteria. A successful run on one prompt is not evidence of reliable orchestration.

## 7. Relationship to workflow orchestration

Agent Framework orchestration coordinates agents in application code. A workflow engine is better suited to explicit process control such as fixed branches, approvals, and deterministic business steps. Choose based on the requirement, not on a desire to use agents everywhere. A hybrid architecture can use a workflow for control and invoke an agent team for a bounded reasoning task.

## Quick Revision

- Multi-agent systems are justified by distinct responsibilities, independent work, dynamic routing, or iterative review—not by agent count.
- Sequential orchestration models ordered dependencies; concurrent orchestration models independent branches.
- Handoff transfers control to a specialist selected at runtime.
- Group chat uses a manager to coordinate iterative contributions in shared context.
- Magentic orchestration adapts its plan as work progresses and needs strict budgets and termination controls.
- Define agent roles, inputs, outputs, permissions, and failure behavior explicitly.
- Validate every agent boundary and test the complete workflow for cost, latency, quality, and security.

## Related chapters

- [**05. Control Multi-Step Execution with Foundry Workflows**](05-orchestrating-ai-agents-with-microsoft-foundry-workflows.md) — deterministic workflow control and approval steps.
- [**06. AI Agents with Agent Framework**](06-ai-agents-with-agent-framework.md) — creating code-first agents and connecting them to models and tools.
- [**08. Agent-to-Agent Communication Architecture**](08-agent-to-agent-communication-architecture.md) — communicating with independently hosted agents.

> **Enterprise AI Engineering Handbook**
>
> *Building Production-Grade Enterprise AI Systems — One Chapter at a Time.*