---
title: "Orchestrating AI Agents with Microsoft Foundry Workflows"
description: >
  Learn how Microsoft Foundry workflows coordinate AI agents, deterministic
  control flow, shared variables, loops, structured outputs, and human review.
  Explore a support-ticket triage architecture, code-based invocation, runtime
  observability, and production design considerations for dependable workflows.
keywords:
  - Microsoft Foundry workflows
  - Azure AI agents
  - agent workflow orchestration
  - multi-step AI workflows
  - workflow nodes and edges
  - agent control flow
  - structured agent outputs
  - Power Fx expressions
  - human-in-the-loop AI
  - Azure AI Projects SDK
  - AI workflow observability
  - enterprise AI architecture
  - customer support automation
---

# 05. Orchestrating AI Agents with Microsoft Foundry Workflows (Legacy)

An agent can classify a request, use tools, or draft a response. When a process must sequence steps, branch on results, iterate over a collection, or pause for review, prompt instructions alone are not a reliable control plane.

Microsoft Foundry workflows provide a visual, declarative way to coordinate agents with explicit control flow. A workflow connects execution nodes, passes data through variables, evaluates conditions, and can include user interaction. The ContosoPay example demonstrates these ideas through a customer-support triage process.

> **Lifecycle status — retired:** Microsoft states that Microsoft Foundry workflows are being retired on **December 1, 2026**. As of this handbook revision (December 14, 2026), treat this chapter as a legacy architecture reference for understanding existing implementations. Do not start a new production workflow on this feature. For new orchestration, use Microsoft Agent Framework and follow the official migration guidance.

This chapter explains the workflow model and the migration considerations for existing workflows.

## 1. Why use a workflow instead of putting everything in one agent?

A common design trap occurs when an agent is expected to execute complex nested business rules as though it were a deterministic logic engine. Represent stable branching explicitly so it can be inspected and tested.

A workflow separates agent reasoning, control flow, data transformation, human interaction, and application integration. Agents interpret tickets or draft responses; workflow logic determines the next step and moves data between nodes.

Do not split every task into multiple agents. Choose the simplest design that makes business rules observable and testable; a single agent with a tool remains appropriate for simpler tasks.

## 2. The workflow execution model

> **Screenshot placeholder — `ch05-fig01-workflow-designer.png`**
> Capture: Microsoft Foundry workflow designer and available node types. Add the genuine current product screenshot here, then replace this placeholder with the relative image reference.

>
> _Figure 5.1 — The Foundry workflow designer showing the canvas and available node types._
>
> **Capture requirement:** Capture the current portal UI; do not substitute a generated mock-up.

A workflow is a graph of nodes connected by edges. The node performs work; the edge determines where execution proceeds.

### Nodes / executors

Each node is an executor with a particular responsibility. Common node families include:

| Node family | Role | Examples in the framework |
|---|---|---|
| Invoke | Run an agent and capture its output | Triage agent, resolution agent |
| Flow | Control the next execution path | If/Else, Go To, For Each |
| Data transformation | Store or reshape data | Set Variable, Reset Variable, Parse Value |
| Basic chat | Communicate with the user | Deliver a message or ask a question |
| End | Finish the workflow | Return a final result or status |

Variables pass values between nodes. Agent output can be stored as message text or, with a structured response format, as JSON for downstream conditions.

### Edges and control flow

Connect steps in several ways:

- **Direct edge:** always continue to the next node.
- **Conditional edge:** follow a path only when a condition is true.
- **Switch-style branching:** select among multiple possible outcomes.
- **For Each / fan-out and fan-in:** repeat work across a list, potentially distributing work and then collecting results where the workflow pattern supports it.

The visual layout helps developers inspect the intended execution path, but the layout itself is not the specification. Review the configured conditions, variable mappings, and node settings as well as the canvas.

### Power Fx expressions

the framework introduces Power Fx as the expression language used to manipulate values and evaluate workflow conditions. Expressions connect structured agent output to deterministic control flow. For example, the implementation checks whether a triage confidence value exceeds `0.6`, and separately checks whether the category equals `Billing`.

Treat expressions as business logic: name variables clearly, check that the referenced fields exist, and test boundary cases such as a score equal to the threshold or an unexpected category.

## 3. Choose a workflow pattern deliberately

Three recurring workflow patterns are useful starting points.

### Sequential workflow

Steps execute in a defined order, with earlier outputs passed to later steps. It fits pipelines such as classify → enrich → draft → review. This is usually the easiest pattern to debug because the expected path is explicit.

### Human-in-the-loop workflow

The workflow performs automated work and then pauses to request input, confirmation, or approval. Use it when missing context, low confidence, or the impact of an action means that fully automatic continuation is inappropriate. A human-review step should be a real control boundary, not just a message that says a human will be involved.

### Group chat workflow

> **Screenshot placeholder — `ch05-fig02-group-chat-workflow.png`**
> Capture: Group chat workflow in Microsoft Foundry. Add the genuine current product screenshot here, then replace this placeholder with the relative image reference.

>
> _Figure 5.2 — A group-chat workflow illustrating coordination among multiple agents._
>
> **Capture requirement:** Show a group-chat workflow with clearly labelled participants and control flow. Label the image as an example workflow, not as the ContosoPay implementation unless it shows that exact workflow.

An orchestrator coordinates multiple agents and selects which participant should contribute. Use group chat only when distinct agent roles or context boundaries justify the added coordination complexity.

## 4. Worked architecture: ContosoPay support-ticket triage

The ContosoPay example uses three tickets for a fictional payments platform:

1. An API returns a 403 error when creating invoices.
2. A user asks how to export invoices as CSV.
3. A customer reports a duplicate charge and duplicate receipts.

The workflow iterates through tickets, classifies each one, checks confidence, routes billing cases to support, and drafts responses for confident non-billing cases.

```mermaid
flowchart TD
    A[Start] --> B[Set SupportTickets array]
    B --> C[For Each CurrentTicket]
    C --> D[Triage Agent]
    D --> E{Confidence > 0.6?}
    E -- No --> F[Request more details]
    E -- Yes --> G{Category = Billing?}
    G -- Yes --> H[Route billing case for human support]
    G -- No --> I[Resolution Agent]
    I --> J[Draft response]
    J --> L{Consequential action?}
    L -- No --> M[Return draft for review]
    L -- Yes --> N[Human approval gate]
    N -- Approved --> O[Execute authorized action]
    N -- Rejected / revise --> P[Stop or return for correction]
    F --> K[Next ticket / End]
    H --> K
    M --> K
    O --> K
    P --> K
```

### Step A — Initialize and iterate

A `Set Variable` node creates `Local.SupportTickets`, containing the sample ticket strings. A `For Each` node iterates over that array and assigns each item to `Local.CurrentTicket`.

The loop makes the unit of processing explicit: each ticket goes through the same triage and routing logic. In a real application, the array would normally come from an input payload, queue, database, or service rather than being hard-coded in the workflow.

### Step B — Classify with a structured result

> **Screenshot placeholder — `ch05-fig03-structured-output-schema.png`**
> Capture: Invoke agent node structured response schema. Add the genuine current product screenshot here, then replace this placeholder with the relative image reference.

>
> _Figure 5.3 — Configuring the Invoke agent node to return a structured JSON response._
>
> **Capture requirement:** Show the response-format/schema configuration and the required properties used by the triage workflow.

The Triage Agent must classify each ticket into exactly one of three categories:

- `Billing`: charges, refunds, duplicate payments, or incorrectly charged invoices.
- `Technical`: API errors, integrations, webhooks, or platform behavior.
- `General`: how-to questions, feature avaiexampleility, data exports, reports, or UI navigation.

the implementation includes an important disambiguation rule: questions about exporting, viewing, or downloading invoices are `General`, not `Billing`; billing applies when money was charged or paid incorrectly.

The agent is configured with a strict JSON Schema containing `customer_issue`, `category`, and `confidence`. The schema requires all three properties and disallows additional properties. The workflow saves both the agent's output text (`TriageOutputText`) and structured object (`TriageOutputJson`). The text can be passed to a later agent, while the JSON fields are used by workflow logic.

Illustrative schema shape from the agent configuration:

```json
{
  "type": "object",
  "properties": {
    "customer_issue": { "type": "string" },
    "category": { "type": "string" },
    "confidence": { "type": "number" }
  },
  "additionalProperties": false,
  "required": ["customer_issue", "category", "confidence"]
}
```

the implementation's schema also supplies a name and strict-mode setting in the Foundry response-format configuration. Follow the schema format expected by the current Foundry interface rather than assuming this abbreviated shape can be pasted unchanged into every SDK or API.

**Architecture point:** structured output is an interface contract between probabilistic reasoning and deterministic workflow logic. It reduces ambiguity, but it does not prove the classification is correct. Validate values and test classification quality separately.

### Step C — Branch on confidence

> **Screenshot placeholder — `ch05-fig04-agent-output-variable.png`**
> Capture: Workflow variable mapping for agent output. Add the genuine current product screenshot here, then replace this placeholder with the relative image reference.

>
> _Figure 5.4 — Mapping the agent's output into a variable for downstream workflow logic._
>
> **Capture requirement:** Show the Invoke agent node's Action settings or equivalent current UI where output is stored in a variable.

The first `If/Else` node evaluates:

```text
Local.TriageOutputJson.confidence > 0.6
```

If the condition is false, the workflow delivers a message asking for more details about the issue. If true, the workflow continues to category-based routing.

The value `0.6` is a demonstration threshold, not a universally appropriate production threshold. Calibrate a threshold against representative tickets and the cost of misrouting. Also decide what should happen when confidence is missing, malformed, or outside the expected range.

### Step D — Route billing cases

A second condition checks whether:

```text
Local.TriageOutputJson.category = "Billing"
```

the implementation's intended behavior is to escalate billing cases and keep them out of the automated response path. Confident Technical and General cases proceed to the Resolution Agent.

A message saying “escalating to humans” is a teaching demonstration of the branch; the implementation does not implement an actual human-approval interaction or a downstream case-management integration. In production, escalation should create or update a real case, queue item, or task through an authorized tool/API, and the workflow should capture the operation's result. Do not claim that a ticket was escalated unless the downstream operation succeeded.

### Add an explicit human-review gate before consequential actions

**Production design consideration:** the ContosoPay example routes billing cases to human support but does not implement an approval gate before a consequential operation. Treat the following as an architecture pattern to implement and verify in the current Foundry workflow capabilities—not as a claim that the example already contains these nodes.

For actions such as issuing a refund, changing account permissions, publishing content, or sending a binding customer commitment, separate *drafting or recommending* from *executing*. The workflow should:

1. Prepare a proposed action and a compact review package (request context, evidence, proposed action, and expected impact).
2. Pause for an identified human reviewer to approve, reject, or request changes.
3. Resume only after an explicit approval decision has been received and validated.
4. Invoke the authorized business API only on the approved path; enforce authorization again at the service boundary.
5. Record the decision and operation outcome, including rejection, timeout, or downstream failure.

A workflow message that says “sent for approval” is not itself approval, and an agent's confidence score is not authorization. If the deployed workflow pattern cannot reliably pause and resume with a recorded decision, implement the approval boundary in the calling application or an established workflow/approval service instead. Confirm the current Foundry interface and runtime behavior before choosing the implementation mechanism.

### Step E — Draft a response

The Resolution Agent receives the triage output text and drafts a concise response. The implementation's instructions include category-specific guidance, a calm and professional tone, a short response for General issues, and a rule not to request credentials, logs, or sensitive information from customers.

Its output is saved to `Local.ResolutionOutputText`. The workflow then continues through the remaining tickets. This separation makes the triage result and response-generation responsibility independently inspectable.

## 5. Build and maintain workflows in Foundry

> **Screenshot placeholder — `ch05-fig05-workflow-preview.png`**
> Capture: Microsoft Foundry workflow preview and execution path. Add the genuine current product screenshot here, then replace this placeholder with the relative image reference.

>
> _Figure 5.5 — Previewing the workflow and inspecting the execution path for a sample support ticket._
>
> **Capture requirement:** Show the sample run and relevant node states. Use synthetic ticket data and hide identifiers.

the implementation creates a blank workflow in the Microsoft Foundry portal, adds nodes from the visualizer, configures variables and agent settings, saves the workflow, and previews it with an input such as `Start processing support tickets`.

Important operational details:

- Give the workflow a meaningful name so code can reference it.
- Save changes explicitly; the workflow designer does not automatically save every change.
- Inspect intermediate messages and branch behavior in Preview before integrating the workflow into an application.
- The implementation describes the workflow builder as a preview feature, so behavior and interface details may change.
- Workflow lifecycle features such as versioning, notes, and visual or YAML representations can vary by release. Confirm current portal controls before depending on a particular export or lifecycle operation.

Before deployment, review every branch, variable, agent input/output mapping, condition, and final result—not only the successful path.

### A practical execution and debugging loop

Use a repeatable debugging sequence rather than relying on the final chat response alone:

1. **Save and preview:** run one known input and confirm the expected nodes execute.
2. **Inspect the path:** check intermediate agent output, variables, and the condition that selected each branch.
3. **Exercise both outcomes:** test true and false branches, including the confidence boundary (`0.6` for the implementation's strict `> 0.6` condition).
4. **Check the data contract:** verify that the structured response contains the expected fields and values before downstream conditions consume them.
5. **Observe streamed events:** handle the completion and workflow-action events supported by the installed SDK. Capture identifiers that correlate a run with its business request.
6. **Test failures and recovery:** inspect behavior for agent errors, malformed output, timeouts, and a downstream operation that fails after a branch has been selected.
7. **Repeat after changes:** save the workflow and rerun the same small test set after modifying nodes, instructions, schemas, or expressions.

Workflow event names and payloads are SDK-version dependent. The application should handle completion and workflow-action events supported by its installed SDK and record failures through the documented error path. Do not assume every event is exposed in every SDK version without checking the current runtime documentation.


## Quick Revision

- Use a workflow when the process needs explicit sequencing, branching, iteration, or human review around model-driven steps.
- Agents handle interpretation and generation; workflow nodes and edges control execution order.
- Use structured outputs when downstream conditions depend on model-generated fields.
- Validate types, allowed values, and confidence thresholds before routing to consequential actions.
- Keep authorization and business policy outside the model; a confident response is not an access decision.
- Test every branch, including false conditions, malformed outputs, missing variables, and downstream failures.
- Inspect node-level execution and intermediate values rather than judging only the final response.
- Treat workflow definitions, agent instructions, schemas, and test cases as a versioned unit.

## Chapter navigation

- Previous: [04. Ground Agent Responses in Enterprise Knowledge with Foundry IQ](04-ground-agents-with-foundry-iq.md)
- Next: [05A. Invoke, Test, and Operate Existing Microsoft Foundry Workflows](05-workflow-invocation-testing-and-production.md)

## Further reading

- [Invoke, Test, and Operate Microsoft Foundry Workflows](05-workflow-invocation-testing-and-production.md)
- [Microsoft Foundry](https://ai.azure.com/)


> **Enterprise AI Engineering Handbook**
>
> *Building Production-Grade Enterprise AI Systems — One Chapter at a Time.*
