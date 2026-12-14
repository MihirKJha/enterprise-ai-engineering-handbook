---
title: "Invoke, Test, and Operate Microsoft Foundry Workflows"
description: >
  Integrate Foundry workflows into Python applications, observe streaming events,
  test routing behavior, and apply operational safeguards for reliable execution.
keywords:
  - Microsoft Foundry workflows
  - Azure AI Projects SDK
  - workflow invocation
  - workflow testing
  - workflow observability
  - human-in-the-loop
  - enterprise AI operations
---

# 05A. Invoke, Test, and Operate Existing Microsoft Foundry Workflows

A workflow is only useful when an application can invoke it reliably and the team can verify its behavior. This companion note covers the application boundary, streaming, test design, and operational controls. The core workflow model and ContosoPay design are covered in [Orchestrating AI Agents with Microsoft Foundry Workflows](05-orchestrating-ai-agents-with-microsoft-foundry-workflows.md).

> **Legacy guidance:** Foundry workflows were retired on December 1, 2026. Keep this material for understanding or maintaining existing implementations only. For new orchestration, use Microsoft Agent Framework and the official migration guidance.

## 1. Invoke an existing workflow from Python

The implementation demonstrates invoking a named workflow through the Azure AI Projects SDK and the OpenAI-compatible client returned by the project client. The key sequence is: authenticate, create the project client, create a conversation, invoke the workflow using an agent reference, process the stream, and clean up the conversation.

The core invocation pattern is:

```python
from azure.identity import DefaultAzureCredential
from azure.ai.projects import AIProjectClient

with (
    DefaultAzureCredential() as credential,
    AIProjectClient(
        endpoint=endpoint,
        credential=credential,
    ) as project_client,
    project_client.get_openai_client() as openai_client,
):
    conversation = openai_client.conversations.create()

    stream = openai_client.responses.create(
        conversation=conversation.id,
        extra_body={
            "agent_reference": {
                "name": "ContosoPay-Customer-Support-Triage",
                "type": "agent_reference",
            }
        },
        input="Start",
        stream=True,
    )

    for event in stream:
        if event.type == "response.completed":
            response = openai_client.responses.retrieve(event.response.id)
            print(response.output_text)

    openai_client.conversations.delete(
        conversation_id=conversation.id
    )
```

This is an abbreviated illustration of the implementation's flow, not a guarantee that the exact imports, workflow reference format, or SDK signatures will remain unchanged across package versions. Use the current starter repository and Foundry-generated configuration for the target environment. The implementation uses `DefaultAzureCredential`, an existing Foundry project endpoint, and a workflow name that must match the saved workflow.

### Streaming and event handling

the implementation also demonstrates processing stream events to observe completion and workflow-action status. Common events described include `response.completed` and `response.output_item.done`. Streaming can support progress indicators, intermediate output, and user interfaces that need to reflect workflow execution as it happens.

For an application integration, handle more than the happy path:

- Surface a clear failed or incomplete state if the workflow errors or ends unexpectedly.
- Treat streamed agent text as untrusted output until it passes the application's normal validation and policy checks.
- Correlate a workflow run with the business request and retain useful diagnostic identifiers.
- Close clients and conversations according to the SDK's current lifecycle guidance.
- For human-in-the-loop workflows, implement the required pause, response, and resume behavior; a simple completion-only loop is not sufficient for every workflow pattern.

## 2. Testing the workflow as a business process

A workflow can execute without being correct. Test its routing decisions and externally visible effects with a small, repeatable evaluation set.

| Test case | Expected behavior | What to verify |
|---|---|---|
| API 403 during invoice creation | Technical path if confidence clears threshold | Category, confidence, and response branch |
| Export invoices as CSV | General path | The explicit export-versus-billing rule is followed |
| Duplicate charge | Billing escalation path | Automated resolution is bypassed |
| Ambiguous issue description | Low-confidence branch when appropriate | More information is requested; no invented resolution |
| Confidence exactly `0.6` | False branch under the implementation's `> 0.6` condition | Threshold boundary behaves as configured |
| Unexpected category or missing field | Controlled failure or safe fallback | Workflow does not silently route invalid data as normal |
| One ticket fails mid-loop | Defined error behavior | Other tickets and overall run status match requirements |

Measure at least two different things: **classification quality** (whether the agent categorized the ticket correctly) and **workflow correctness** (whether the right branch and action followed). A correct branch based on a wrong classification is still a failed business outcome.

For any branch that triggers a consequential operation, test the downstream tool's failure, timeout, duplicate invocation, and retry behavior. The implementation's escalation message is not a substitute for verifying a real escalation integration.

## 3. Production architecture considerations

The following points extend beyond the implementation and are practical design guidance, not claims that the agent configuration implements them.

### Keep policy and authorization outside the model

An agent may recommend a category or next step, but trusted application logic should decide whether a requested action is permitted. Enforce authorization in the API or service that performs the action, not only in the prompt or workflow condition.

### Make side effects safe to retry

Workflow runs can fail after a downstream service has completed an operation but before the workflow records success. Use idempotency keys or business-level deduplication for actions such as creating a support case, issuing a refund, or sending a customer message. Retry only when the operation's semantics make it safe.

### Design explicit failure paths

Define behavior for agent timeouts, malformed structured output, missing variables, unavaiimplementationle downstream services, and partial completion of a loop. A workflow should distinguish “completed successfully,” “completed with items needing review,” and “failed,” instead of collapsing every outcome into a normal response.

### Observe the path, not only the final answer

Capture workflow/run identifiers, node-level outcomes where avaiimplementationle, branch decisions, latency, tool/service errors, and escalation outcomes. Avoid logging secrets or unnecessary customer data. Track metrics such as classification accuracy, low-confidence rate, human-escalation rate, completion rate, latency, and cost per processed ticket.

### Version workflow and agent contracts together

A change to the triage JSON schema can break a condition or a downstream agent input. Treat workflow configuration, agent instructions, response schemas, and test cases as a versioned unit. Re-run evaluations when any of them changes, and confirm the deployed workflow name/version or reference resolves to the intended configuration.

### Keep human review meaningful

Route high-impact or uncertain cases to a real reviewer with sufficient context and an explicit approve/reject or revise action. Make it clear whether a workflow is waiting, rejected, resumed, or timed out. Human review should not be bypassed simply because an agent emits a confident score. The ContosoPay implementation only demonstrates a billing-escalation message; a real approval gate is an additional design requirement, not a completed implementation feature.

## 4. Common failure modes

- **Too much branching in one agent prompt:** move stable business routing into explicit workflow conditions.
- **Free-form output used as a control signal:** prefer structured output and validate the required fields and allowed values.
- **Threshold chosen arbitrarily:** evaluate the threshold against representative cases and business risk.
- **Variable mapping is wrong:** inspect each agent node's input and output settings, not only its instructions.
- **Escalation is only text:** connect the branch to a real, authorized escalation mechanism and verify its result.
- **A preview works but the client fails:** verify project endpoint, authentication, package versions, workflow name/reference, and SDK contract.
- **No test for the false branch:** explicitly test low confidence, missing data, and condition boundaries.
- **No lifecycle cleanup:** close clients and delete temporary conversations/resources as appropriate; remove implementation resources when finished to avoid unnecessary cost.

## 5. Architecture takeaway

Foundry workflows are most useful when a business process needs visible, repeatable control flow around AI reasoning. Agents handle interpretation and generation; variables carry data; conditions and loops determine execution; human-in-the-loop steps provide oversight; and application code integrates the workflow into a larger system.

The ContosoPay implementation demonstrates the key pattern: **collect → iterate → classify with structured output → check confidence → route → draft or escalate**. For production, preserve that separation, add real downstream actions and explicit failure behavior, and test both the agent's decisions and the workflow's response to those decisions.


## Quick Revision

- Invoke workflows through the supported project endpoint and the SDK version pinned by the application.
- Reuse a conversation context only when the business interaction requires continuity.
- Inspect streamed events and node-level outcomes where the installed SDK exposes them.
- Test business outcomes, branches, malformed outputs, timeouts, and partial failures.
- Keep authorization, idempotency, and downstream side-effect controls in application services.
- Correlate workflow runs with business requests while avoiding sensitive data in logs.
- Version workflow definitions, agent instructions, structured schemas, and test cases together.

## Further reading

- [Microsoft Foundry workflow retirement and migration guidance](https://learn.microsoft.com/azure/foundry/agents/concepts/workflow)
- [Microsoft Agent Framework documentation](https://learn.microsoft.com/agent-framework/)

## Chapter navigation

- Previous: [05. Orchestrating AI Agents with Microsoft Foundry Workflows](05-orchestrating-ai-agents-with-microsoft-foundry-workflows.md)
- Next: [06. AI Agents with Agent Framework](06-ai-agents-with-agent-framework.md)

- [Microsoft Foundry](https://ai.azure.com/)
- [Microsoft Learn: Develop AI agents in Azure](https://learn.microsoft.com/training/)
- [Microsoft Learning repository: mslearn-ai-agents](https://github.com/MicrosoftLearning/mslearn-ai-agents)

---

> **Enterprise AI Engineering Handbook**
>
> *Building Production-Grade Enterprise AI Systems — One Chapter at a Time.*
