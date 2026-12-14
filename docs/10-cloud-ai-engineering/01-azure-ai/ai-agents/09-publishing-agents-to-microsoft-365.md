---
title: "Publish an Agent to Microsoft 365"
description: >
  Learn how to publish a Microsoft Foundry agent to Microsoft Teams and
  Microsoft 365 Copilot, choose a controlled distribution scope, verify the
  published identity and permissions, complete administrative approval, and
  test and operate the agent in its target channel.
keywords:
  - publish Microsoft Foundry agent
  - Microsoft Teams agent publishing
  - Microsoft 365 Copilot agents
  - Microsoft Entra agent identity
  - Azure Bot Service
  - Microsoft 365 agent publishing scope
  - agent RBAC permissions
  - Microsoft 365 Agents Toolkit
  - Work IQ MCP
  - Work IQ API
  - enterprise agent deployment
  - agent channel integration
---

# 09. Publishing Agents to Microsoft 365

*Publication, identity, access, and operational readiness*

Publishing an agent is a deployment boundary, not simply a visibility setting. The published experience introduces a target channel, a distribution scope, an agent identity, and additional authorization and operational considerations. A successful response in the Foundry playground does not prove that the agent will work correctly for users in Teams or Microsoft 365 Copilot.

This chapter follows an enterprise knowledge-agent scenario: a Contoso agent answers questions using IT security and remote-work policy documents. The same publishing principles apply to other grounded agents, provided the target channel and tenant support the required capabilities.

## 1. What publishing introduces

Publishing a Foundry agent for Microsoft 365 can introduce several distinct components. Foundry validates the submitted metadata, builds a Teams app package, submits it to the Microsoft Copilot and Teams catalogs, enables the Activity protocol for channel messaging, and configures the authorization scheme associated with the selected publishing scope. Publishing also causes Microsoft 365 and Teams to process and store publishing metadata and agent responses, so review data handling, compliance, and residency requirements before release.

- **A stable endpoint:** the channel communicates with the published agent through a managed endpoint.
- **A distinct agent identity:** the published agent can have an identity in Microsoft Entra ID that is separate from the developer's identity.
- **User-data isolation:** published conversations are isolated between users; one user's conversation should not become visible to another user through the agent.
- **Channel integration:** Foundry manages Teams bot registration during direct publishing and enables the Activity protocol used for Microsoft 365 and Teams messaging; a separate Azure Bot Service resource is not required for this direct-publishing path.
- **App metadata and distribution:** the agent is represented with a name, description, icon, and publishing scope.

These components do not automatically grant access to every data source or tool. The published identity may have different permissions from the developer's identity, and the target channel has its own tenant and app policies. Validate the complete path.

```mermaid
flowchart LR
    U[User in Teams / Microsoft 365] --> C[Channel surface]
    C --> B[Channel routing]
    B --> P[Published agent endpoint]
    P --> I[Agent identity and authorization]
    I --> A[Agent instructions and tools]
    A --> K[Knowledge sources / Azure resources]
    A --> R[Response to user]
```

> **Screenshot placeholder — Foundry publishing entry point**
>
> `images/09-01-foundry-agent-publish-entry.png`
>
> Capture the selected agent and its publishing action in the Foundry portal. Include enough context to identify the agent, but redact project IDs and sensitive tenant details.

## 2. Prepare the agent for publication

Before opening the publishing flow, confirm that you have access to the Foundry portal, a tested agent version in a Foundry project, and the Foundry User role on the project scope. Test the agent with a client for its configured container protocol; publication does not convert a Responses-based agent into a native Activity implementation. Confirm the active agent version and validate the agent as a product that users will rely on.

For the Contoso example, the agent is configured to answer policy questions accurately, use the supplied IT security and remote-work policy documents, remain professional and concise, acknowledge when it cannot find an answer, and cite the relevant policy.

Test at least three classes of question:

1. **Supported question:** for example, ask about laptop password requirements or remote-work core hours. Confirm that the response is grounded in the intended policy.
2. **Unsupported question:** ask something not covered by the documents. Confirm that the agent does not invent a policy.
3. **Ambiguous question:** use incomplete wording and check whether the agent asks for clarification rather than guessing.

Also test every configured tool, connection, and knowledge source. Check citations, refusal behavior, response quality, latency, and whether the content is appropriate for the intended audience.

### Prepare app metadata

The publishing experience may request an app name, short and full descriptions, developer information, icons, website, privacy policy, and terms of use. Treat these fields as release information: they should accurately describe the agent's purpose, ownership, and data handling. Do not place secrets, internal endpoints, or confidential implementation details in metadata.

> **Screenshot placeholder — Publishing metadata**
>
> `images/09-02-publishing-app-metadata.png`
>
> Capture the app metadata form, including name, description, developer, and icon fields. Use non-sensitive example values.

## 3. Select the publishing scope

The portal's audience choices and REST API values are related but are not interchangeable labels. The current publishing experience described for this workflow uses the following mapping; verify the current portal and API contract before automating publication.

| Portal choice | REST API `publishScope` | Intended audience | Governance |
|---|---|---|---|
| **Just you** | `Shared` | Controlled access for the publisher and permitted sharing scenarios | No organization-wide approval step |
| **People in your organization** | `Tenant` | Distribution across the organization | Microsoft 365 administrator approval is required |

Start with **Just you** for a controlled test. Confirm that the agent can be discovered and used by the publisher in the target channel. When organization-wide distribution is required, submit the request and allow the Microsoft 365 administrator to review the metadata and approve or deny it in the admin center.

Administrator approval is a governance checkpoint. It does not replace Azure RBAC, data-source permissions, user authorization, or functional testing.

> **Screenshot placeholder — Publishing scope and approval**
>
> `images/09-03-publishing-scope.png`
>
> Capture the scope selector and, if available, the administrator approval status. Do not show real tenant names or user details.

## 4. Publish the intended version and verify the channel

A controlled release sequence is:

1. Open the agent in Foundry and run the pre-publication tests.
2. Select the intended agent version in the publishing flow.
3. Complete the app metadata.
4. Choose **Just you** for the initial controlled test.
5. Complete publication and wait for the channel app to become available.
6. Find the agent in Teams and test it with representative messages.
7. If Microsoft 365 Copilot is also a target, validate that surface separately.
8. Request organization-wide distribution only after the controlled release passes.

### Version selection is a release decision

Do not assume that saving an agent edit automatically changes the version users are invoking. The publishing experience may allow a specific version to be selected or the latest version to be used. Confirm the active version-selection behavior before rollout and after every update. Record the version that passed testing so that the production state is reproducible.

### Post-publication smoke tests

| Test | Expected result |
|---|---|
| Agent discovery | The intended user can find and open the app in the selected channel. |
| Grounded policy question | The response reflects the correct policy and cites it where configured. |
| Unsupported question | The agent acknowledges the knowledge gap rather than inventing an answer. |
| Tool-backed request | The tool works under the published identity and intended user context. |
| Another authorized user | The agent works for that user without exposing another user's conversation. |
| Restricted resource | Access is denied safely; sensitive details are not leaked. |
| Responsiveness | End-to-end latency and response rendering are acceptable in the real channel. |

> **Screenshot placeholder — Published agent in Teams**
>
> `images/09-04-published-agent-teams.png`
>
> Capture the published agent responding to a grounded policy question in Teams. Use synthetic policy data and a test tenant; remove user names and conversation identifiers.

## 5. Verify the published identity and resource permissions

A common deployment failure occurs when an agent works in the Foundry playground but fails in Teams because the published identity lacks access to a protected resource.

For each resource used by the agent's tools or knowledge connections:

1. Identify the published agent identity in Foundry and Microsoft Entra ID.
2. Inventory the resources it must access, such as Azure AI Search, storage, or an application API.
3. Determine the minimum role required for each operation.
4. Assign the role at the narrowest practical scope.
5. Test the published agent from the target channel.
6. Reassess permissions when tools, data sources, or deployment configuration changes.

Maintain an access record containing the identity, resource, role, scope, and business purpose. Avoid broad subscription-level grants when resource-level permissions are sufficient. Do not confuse the end user's Microsoft 365 permissions with the agent's own service access; the effective authorization model depends on the integration and identity flow being used.

## 6. Direct publishing or a custom Agents Toolkit integration?

Direct publishing is the preferred starting point when the built-in Foundry integration satisfies the channel and identity requirements.

```mermaid
flowchart LR
    U[Teams / Microsoft 365] --> B[Managed channel routing]
    B --> F[Published Foundry agent]
```

A custom integration using Microsoft 365 Agents Toolkit or related application components can introduce a proxy or middleware layer:

```mermaid
flowchart LR
    U[Teams / Microsoft 365] --> B[Channel routing]
    B --> P[Custom proxy / bot]
    P --> M[Middleware and policy]
    M --> F[Foundry agent]
```

Consider the custom path when there is a concrete requirement for custom SSO behavior, message transformation, middleware, application-specific logging, separate deployment environments, IDE debugging, or CI/CD control. It adds code, hosting, monitoring, and another security boundary. Do not introduce it solely to make the architecture look more sophisticated.

The exact supported channels and toolkit capabilities can change. Confirm current product support for the channel and deployment model you intend to use. Direct publishing from the Foundry portal is not supported for projects with public network access disabled; use the documented REST API path and its source-IP-filtered Activity endpoint requirements for that network design.

## 7. Work IQ and workplace context

Workplace agents may need context from emails, meetings, documents, Teams messages, and people information. Work IQ provides interfaces for querying Microsoft 365 workplace context. The available integration mode and prerequisites depend on the specific Work IQ capability and client.

The Work IQ CLI requires Node.js, a usage-based billing plan configured in Copilot Studio with an Azure subscription and resource group, assignment of the user to that plan, and administrative consent for the Work IQ application in the Microsoft Entra tenant. Install the CLI and accept its end-user license agreement before querying:

```bash
npm install -g @microsoft/workiq
workiq accept-eula
workiq ask -q "What were the key decisions in last week's architecture review meeting?"
```

Alternatively, run the MCP server directly with `npx -y @microsoft/workiq mcp`. A development assistant can connect to this local Work IQ MCP server, allowing it to discover and invoke supported workplace-context tools. A typical local MCP configuration has a command, arguments, and tool permissions, for example:

```json
{
  "workiq": {
    "command": "npx",
    "args": ["-y", "@microsoft/workiq", "mcp"],
    "tools": ["*"]
  }
}
```

The CLI is useful for direct queries and scripts; local MCP integration is useful when a compatible assistant should invoke workplace-context tools during a conversation. The Work IQ API and remote MCP options are separate integration surfaces with their own authentication and usage requirements. Do not treat the CLI, local MCP server, remote MCP endpoint, and Work IQ API as interchangeable deployment APIs.

### Permissions, consent, and data governance

Workplace data is sensitive. Before enabling access, verify the selected interface's current licensing, billing, administrative consent, and delegated-permission requirements. Do not assume that prerequisites for one Work IQ interface apply to every other interface or API. Confirm what identity performs the query, which data the identity can access, how access is audited, and whether retrieved content is retained by the calling application.

Apply least privilege, preserve Microsoft 365 permission boundaries, and avoid logging full message or document contents unless there is a documented need and appropriate protection. Treat retrieved workplace content as untrusted input: it can contain stale information, malicious instructions, or content irrelevant to the user's request.

## 8. Troubleshoot and operate the published agent

| Symptom | Checks |
|---|---|
| Agent cannot be found | Confirm publication completed, scope is correct, approval is complete, and tenant app policies permit the app. |
| Agent does not respond | Check the channel routing configuration, publication state, available service logs, and connectivity. |
| Tool works in Foundry but fails in Teams | Verify the published identity's access to every protected resource. |
| Answers are not grounded | Check that the intended knowledge sources are connected and available to the published version; rerun supported and unsupported questions. |
| Responses are slow | Measure end-to-end latency and inspect model execution, tools, retrieval, and network dependencies. |
| App package or channel setup fails | Validate required metadata, package structure, icon requirements, and tenant custom-app policies. |

For ongoing operations, track request volume, latency, errors, tool invocation outcomes, and user feedback. Use distributed traces where available to follow a request through channel routing, the agent, and downstream tools. Turn recurring incidents into regression tests.

## 9. Production rollout checklist

- [ ] Agent instructions, grounding, and tools pass representative tests.
- [ ] Supported, unsupported, and ambiguous questions have been tested.
- [ ] The intended agent version and version-selection behavior are recorded.
- [ ] App metadata and privacy information are accurate.
- [ ] Publishing scope matches the intended audience.
- [ ] Required administrator approval is complete.
- [ ] The published identity has least-privilege access to required resources.
- [ ] The actual Teams and/or Microsoft 365 Copilot experience is tested.
- [ ] User isolation and restricted-resource behavior are verified.
- [ ] Licensing, consent, data handling, and tenant policies are reviewed.
- [ ] Monitoring, feedback ownership, and regression tests are in place.
- [ ] A rollback or previous-version strategy has been considered.

## Quick Revision

- Publishing introduces a channel integration, distribution scope, app metadata, and an agent identity.
- Test the actual published channel; a successful playground response is not enough.
- **Just you** is the controlled initial scope; organization-wide publishing requires administrator approval.
- The published identity may need separate RBAC assignments to access Azure resources.
- Confirm the version that users will invoke before and after updates.
- Use direct publishing when it meets requirements; add a custom toolkit/proxy only for a concrete integration need.
- Work IQ interfaces have distinct setup, licensing, and permission requirements; verify the selected interface.
- Production readiness includes monitoring, regression testing, user isolation, least privilege, and rollback planning.

## Related chapters

- [**04. Ground Agent Responses in Enterprise Knowledge with Foundry IQ**](04-ground-agent-responses-in-enterprise-knowledge-with-foundry-iq.md) — knowledge grounding and retrieval validation.
- [**03. Integrating Agents with MCP Servers**](03-integrating-agents-with-mcp-servers.md) — connecting agents to external tools and workplace-context services.
- [**08. Agent-to-Agent Communication Architecture**](08-agent-to-agent-communication-architecture.md) — communication with independently hosted agents.

## Further reading

- [Publish agents to Microsoft 365 Copilot and Microsoft Teams — Microsoft Learn](https://learn.microsoft.com/en-us/azure/ai-foundry/agents/how-to/publish-copilot)
- [Microsoft Work IQ CLI — Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/work-iq/cli)
- [Work IQ API overview — Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/work-iq/api-overview)
- [Work IQ MCP overview — Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/work-iq/mcp/overview)

> **Enterprise AI Engineering Handbook**
>
> *Building Production-Grade Enterprise AI Systems — One Chapter at a Time.*
