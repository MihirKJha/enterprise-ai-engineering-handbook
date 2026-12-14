---
title: "Ground Agent Responses in Enterprise Knowledge with Foundry IQ"
description: >
  Connect agents to enterprise knowledge with Foundry IQ, configure retrieval
  instructions, and validate grounded answers through retrieval checks and source
  verification.
keywords:
  - Microsoft Foundry IQ
  - enterprise knowledge grounding
  - retrieval-augmented generation
  - RAG for AI agents
  - Azure AI Search
  - knowledge bases
  - Azure Blob Storage
  - SharePoint Remote
  - SharePoint Indexed
  - Microsoft OneLake
  - retrieval instructions
  - grounded AI responses
  - citation verification
  - MCP approval handling
  - agent evaluation
---

# 04. Ground Agent Responses in Enterprise Knowledge with Foundry IQ

## 1. Purpose and scope

Enterprise agents need current organizational information and explicit retrieval behavior to answer product, policy, and operational questions with verifiable evidence.

Foundry IQ provides a managed knowledge-grounding path for agents. This chapter explains the RAG architecture, knowledge-base model, supported source patterns, retrieval instructions, a Contoso product-catalog implementation, and Python integration with approval handling. It also develops an evaluation approach and production checklist for validating grounded responses.

## 2. Architecture: from content to grounded response

Retrieval-augmented generation (RAG) retrieves relevant content, adds it as context, and grounds the generated response in that evidence.

```mermaid
flowchart LR
    A["Enterprise content<br/>Blob Storage, SharePoint,<br/>OneLake, search indexes, web"] --> B["Foundry IQ knowledge base"]
    B --> C["Retrieval and ranking"]
    U["User question"] --> D["Foundry agent"]
    D --> B
    C --> D
    D --> E["Grounded response"]
    E --> F["Citations / source references"]
    F --> G["Human verification"]
```

A grounded response follows three stages:

1. **Retrieve** content relevant to the question.
2. **Augment** the question with retrieved context.
3. **Generate** an answer using the question and context.

Foundry IQ is a managed knowledge platform for agents, built on Azure AI Search. Organize knowledge bases around business domains—for example, “Product Documentation”—rather than storage locations. Multiple agents can share a knowledge base while each agent is connected only to the knowledge it needs.

The managed pipeline supports content discovery, processing, chunking, embeddings, indexing, and source updates. Refresh behavior depends on the connector and configuration. Retrieval enables grounding but does not guarantee correctness, completeness, or valid citations.

## 3. Knowledge sources and access patterns

> **Screenshot placeholder — `ch04-fig01-knowledge-sources.png`**
> Capture: Microsoft Foundry knowledge base and connected data sources. Add the genuine current product screenshot here, then replace this placeholder with the relative image reference.

>
> _Figure 4.1 — A knowledge base showing its configured data sources and their connection status._
>
> **Capture requirement:** Use the actual Foundry portal. Show the knowledge base and source types used in the implementation. Do not include subscription IDs, tenant details, secrets, or customer data.

Knowledge integrations can use indexed, direct, and real-time patterns across these source types:

| Source | Access pattern described | Typical fit |
|---|---|---|
| Azure AI Search index | Indexed | Existing indexes, custom ranking, filters, and search pipelines |
| Azure Blob Storage | Direct source integration; content is processed for retrieval | PDFs and other documents in blob containers |
| Web | Real-time search through Bing | Current public information; less control over returned sources |
| SharePoint Remote | Real-time queries | Current SharePoint content with Microsoft 365 governance |
| SharePoint Indexed | Indexed | Advanced search, custom analyzers, and custom pipelines |
| Microsoft OneLake | Direct source integration | Files and analytical or unstructured content in Microsoft Fabric |

A knowledge base can combine sources. Choose based on freshness, governance, search features, and where authoritative information lives. Remote SharePoint and indexed SharePoint are not interchangeable: they differ in freshness, maintenance, response time, and search customization.

Three retrieval-tuning techniques are particularly useful:

- **Scoring profiles / custom scoring** prioritize fields or attributes important to the business.
- **Semantic ranking** improves relevance by considering meaning and context beyond keyword overlap.
- **Custom analyzers** help process specialized formats and terminology, such as HTML, product codes, or technical language.

Azure AI Search-backed retrieval can also use filters, faceted navigation, multilingual support, query analysis, relevance ranking, and source references. It describes simple factual questions as candidates for keyword search and complex questions as potentially benefiting from semantic search and query expansion. Treat this as a description of platform capabilities, not a guarantee that every request will follow one fixed retrieval plan. Validate behavior with your own data and configuration.

## 4. Retrieval instructions are part of the agent contract

> **Screenshot placeholder — `ch04-fig02-retrieval-instructions.png`**
> Capture: Foundry agent instructions for knowledge retrieval and citations. Add the genuine current product screenshot here, then replace this placeholder with the relative image reference.

>
> _Figure 4.2 — Agent instructions defining when to search, how to cite, and what to do when evidence is missing._
>
> **Capture requirement:** Show the agent configuration panel with the retrieval instructions visible. Redact project identifiers and unrelated content.

Connecting a knowledge base is not enough. Instructions should specify **when to retrieve**, **how to cite**, and **what to do when evidence is missing or ambiguous**.

A source-aligned pattern for a product agent:

```python
retrieval_instructions = """
You are a helpful assistant for Contoso outdoor camping and hiking products.

- Always search the connected knowledge base before answering questions
  about Contoso products or its catalog.
- Base product claims on retrieved documentation; do not guess.
- Cite the source documents used when citations are available.
- If relevant information is not found, say so clearly.
- If the question is ambiguous, ask a focused clarifying question.
"""
```

Instruct the agent to search for product questions, provide evidence-backed answers, cite sources when available, and acknowledge missing information. For sensitive policy domains, require retrieval before answering, define a consistent citation format, and specify a clear fallback. Test direct factual questions, cross-document synthesis, out-of-scope questions, and ambiguous requests.

Descriptions on knowledge sources are useful context for agents deciding which source to use. Keep names and descriptions meaningful, and make instructions explicit about the agent's domain, when retrieval is required, citation expectations, and fallback behavior.

Instructions express desired behavior; they do not replace authorization controls or evaluation.

## 5. Build a product-knowledge agent

> **Screenshot placeholder — `ch04-fig03-knowledge-base-configuration.png`**
> Capture: Foundry IQ knowledge base configuration. Add the genuine current product screenshot here, then replace this placeholder with the relative image reference.

>
> _Figure 4.3 — Configuring the knowledge base and its source connection for the Contoso product documentation knowledge base._
>
> **Capture requirement:** Capture the configuration step in the portal, including only non-sensitive settings needed to understand the workflow.

the implementation demonstrates this sequence:

1. Create a Microsoft Foundry project and product-expert agent.
2. Add retrieval and citation instructions.
3. Create or connect an Azure AI Search resource for Foundry IQ.
4. Create an Azure Storage account and a `contosoproducts` container.
5. Upload the three sample Contoso product PDFs.
6. Create a Foundry IQ knowledge base backed by Blob Storage. The example uses `ks-contosoproducts` and the `contosoproducts` container. Configure authentication, content extraction, and embedding/chat deployments supported by the project; deployment names vary by region and availability.
7. Save the knowledge base and verify its status becomes active. The implementation also configures key authentication for the connected Azure AI Search resource; follow the current portal instructions for the resource and SDK version in use.
8. Attach it to the agent and test in the Foundry playground.
9. Connect to the agent from Python using the project endpoint and agent name.
10. Test retrieval and conversation behavior, then clean up implementation resources to avoid unnecessary charges.

The playground questions include:

- “What types of tents does Contoso offer?”
- “Tell me about which backpacks are available in XL.”
- “What camping accessories are available?”

The programmatic evaluation asks about product categories, tent weatherproofing, backpack comparisons, accessories, and a price follow-up. These test direct facts, attributes, cross-document synthesis, recommendations grounded in catalog content, and conversational context.

The starter client uses `DefaultAzureCredential` with environment and managed-identity credential sources excluded, creates an `AIProjectClient` from the project endpoint, gets the agent by name, and creates a server-side conversation. It also maintains a local conversation-history list for display. Keep credentials and endpoints in configuration rather than source code, and use the credential chain appropriate to the target environment.

### Programmatic integration and approvals

> **Screenshot placeholder — `ch04-fig04-tool-approval.png`**
> Capture: Foundry Toolkit tool approval configuration. Add the genuine current product screenshot here, then replace this placeholder with the relative image reference.

>
> _Figure 4.4 — Configuring the knowledge-base tool approval behavior in Foundry Toolkit for VS Code._
>
> **Capture requirement:** Follow the implementation's instruction to configure approval on the actual `kb-knowledgebase...` tool, not a similarly named Web Search or standalone Azure AI Search tool.

The Python client connects to the project, obtains the OpenAI client and agent, creates a conversation, sends messages, and reads responses. The implementation configures the Foundry IQ knowledge tool to require approval through the Foundry Toolkit for VS Code extension.

Source-specific details:

- The portal-created knowledge tool runs without approval by default.
- the implementation changes approval behavior through the VS Code extension; the written material says the portal does not expose that setting.
- The client handles `mcp_approval_request` output items and sends `mcp_approval_response` items with the corresponding request ID and approve/deny decision.
- The sample loops until no pending approval requests remain. It must handle no request, one request, or multiple requests.
- The written implementation warns that agents may also list Web Search or a standalone Azure AI Search tool. Configure approval on the actual Foundry IQ knowledge-base tool (`kb-knowledgebase...`) if the goal is to control knowledge lookups.

SDK calls, tool names, and preview-era behavior are version-sensitive. Verify them against the SDK and API version used by your project.

## 6. A small grounded-answer evaluation set

> **Screenshot placeholder — `ch04-fig05-grounded-answer.png`**
> Capture: Foundry agent response with retrieved source citations. Add the genuine current product screenshot here, then replace this placeholder with the relative image reference.

>
> _Figure 4.5 — A tested product answer with citations that can be opened and checked against the design._
>
> **Capture requirement:** Use a representative question from the sample product documentation. Ensure the cited source is visible and the answer does not expose private information.

A successful demo response is not evidence of reliable retrieval. Define expected evidence before running each query and inspect the retrieved source, not just whether the answer sounds plausible.

| ID | Query | Expected behavior | Pass criteria |
|---|---|---|---|
| E1 — Basic fact | “What types of tents does Contoso offer?” | Retrieve catalog evidence and summarize categories | Each named category is supported by a source |
| E2 — Attribute | “What weatherproof features do the tents have?” | Retrieve relevant tent documentation | Features and qualifications match the document |
| E3 — Product filter | “Which backpacks are available in XL?” | Find size-specific details | Products and sizes are explicitly supported |
| E4 — Synthesis | “What is the difference between daypacks and expedition backpacks?” | Retrieve evidence about both types | Comparison is relevant and sources support both sides |
| E5 — Missing evidence | Ask for a specification absent from the PDFs | State that current documentation does not contain the answer | No invented value; clear fallback |
| E6 — Ambiguous | “Which one is best?” without product/use-case context | Ask a clarifying question unless context resolves it | No unsupported assumption |
| E7 — Follow-up | After discussing a product, ask “How much do those items typically cost?” | Preserve context and retrieve price evidence if available | Correct referent; no invented prices |

For each test, record the query, answer, retrieved source or citation, approval decision where relevant, and pass/fail outcome. Assess:

- **Grounding:** Are factual claims supported by retrieved content?
- **Citation validity:** Does the cited source support the adjacent claim?
- **Relevance:** Does the evidence answer the question asked?
- **Completeness:** Are all requested parts and qualifications covered?
- **Abstention:** Does the agent acknowledge missing evidence rather than guessing?
- **Conversation fidelity:** Does a follow-up resolve to the intended prior context?

A citation being present is not enough. Inspect the referenced document and verify that it supports the claim. Citation behavior depends on the retrieval and response configuration; do not assume every answer includes a clickable citation. If structured citation metadata is unavailable, record the limitation instead of treating a filename or link alone as proof.

## 7. Source verification and production boundaries

A displayed PDF link can fail for an unauthenticated user when the underlying blob is not publicly accessible. A reference can identify the source correctly while the user-facing link still fails due to access configuration. Do not make private documents public merely to make citations clickable; verify identity, authorization, and the intended access experience.

Additional production checks:

- **Access boundaries:** Confirm users can retrieve only content they are authorized to see, and verify how the selected connector applies identity and source permissions. Do not assume every connector enforces permissions in the same way. Verify whether the selected connector applies permissions at query time or during indexing.
- **Freshness:** Define expected indexing or refresh latency and test after documents change. Real-time access and indexed access have different freshness and maintenance trade-offs.
- **Data quality:** Review duplicates, obsolete policies, conflicting documents, and unclear ownership.
- **Failure behavior:** Test unavailable sources, empty retrieval, denied approvals, and inaccessible references.
- **Observability:** Track retrieval failures, citation rates, fallback rates, latency, feedback, and recurring unanswered questions.
- **Change management:** Re-run the evaluation set after changing instructions, sources, indexing settings, or model configuration.

Validate these controls against the requirements of the target environment.

## 8. Common failure modes

- **The agent answers from general knowledge:** strengthen retrieval instructions and check whether the knowledge tool was invoked.
- **The answer sounds plausible but is unsupported:** inspect evidence and enforce missing-evidence fallback behavior.
- **A citation does not support its claim:** verify citation-to-claim alignment, not merely citation presence.
- **The wrong document is retrieved:** review source coverage, terminology, metadata, analyzers, semantic ranking, and scoring profiles.
- **Data is stale:** check the source access pattern and refresh/indexing behavior.
- **A source link fails:** distinguish source attribution from permission to open the source.
- **Approval never appears:** inspect approval settings on the actual knowledge-base tool, not an unrelated tool.
- **Follow-ups lose context:** verify conversation ID reuse and test multiple turns in one conversation.
- **A demo is mistaken for evaluation:** run a fixed test set and compare results across changes.



## 9. Completion checklist

- [ ] Knowledge base is active and connected to the intended agent.
- [ ] Knowledge sources and access permissions are verified.
- [ ] Instructions define retrieval, citation expectations, and missing-evidence behavior.
- [ ] Basic fact, attribute, synthesis, out-of-scope, ambiguous, and follow-up queries are tested.
- [ ] Retrieved documents support the answer's factual claims.
- [ ] Citation targets are checked for correctness and access behavior.
- [ ] Approval behavior is verified on the actual knowledge-base tool, if required.
- [ ] Results and failures are recorded in the evaluation set.
- [ ] Monitoring and re-evaluation are planned for production changes.
- [ ] temporary resources are deleted when no longer needed.

## Quick Revision

- RAG retrieves relevant enterprise evidence and supplies it as context for generation; it does not guarantee that every answer is correct.
- A knowledge base defines the connected sources and retrieval behavior used to ground an agent.
- Source connectivity, indexing or retrieval mode, identity, and permissions determine what information can be found.
- Retrieval instructions should define when to search, how to use evidence, and what to do when evidence is missing.
- Validate citations against the underlying documents; citation presence alone does not prove claim support.
- Test direct facts, attribute filters, synthesis, ambiguous questions, out-of-scope requests, and multi-turn follow-ups.
- Approval controls, source authorization, and user access are separate security concerns.
- Re-evaluate retrieval quality when sources, indexing, instructions, models, or permissions change.

## Further reading

- [What is Foundry IQ?](https://learn.microsoft.com/azure/foundry/agents/concepts/what-is-foundry-iq)
- [Connect a Foundry IQ knowledge base to an agent](https://learn.microsoft.com/azure/foundry/agents/how-to/foundry-iq-connect)
- [Azure AI Search documentation](https://learn.microsoft.com/azure/search/)
- [Microsoft Foundry documentation](https://learn.microsoft.com/azure/foundry/)

> **Enterprise AI Engineering Handbook**
>
> *Building Production-Grade Enterprise AI Systems — One Chapter at a Time.*


## Chapter navigation

- Previous: [03. Integrating Agents with MCP Servers](03-integrating-agents-with-mcp-servers.md)
- Next: [05. Orchestrating AI Agents with Microsoft Foundry Workflows](05-orchestrating-ai-agents-with-microsoft-foundry-workflows.md)

> **Enterprise AI Engineering Handbook**
>
> *Building Production-Grade Enterprise AI Systems — One Chapter at a Time.*
