# Headless Toolkit setup journeys

Start with the user's task and runtime client. Identify who hosts the
server, which tool provides the capability, and who owns installation,
credentials, and activation. Give the partner a concrete connection path,
what the package delivers, what the subscriber configures, and a test as
the intended user. Use the [decision guide](decision-guide.md) for topology
classification and [channel rollout](channel-rollout.md) for client setup.

| Runtime client or surface | Server choice | Partner and subscriber responsibilities |
| --- | --- | --- |
| External Slackbot, Claude, or ChatGPT | Salesforce-hosted standard or product server | Choose the eligible server and tools that meet the task. The subscriber enables the server and configures client access and Salesforce permissions. Salesforce supplies the standard tools. |
| External Slackbot, Claude, or ChatGPT | Salesforce-hosted custom server | Reuse or package eligible partner actions and access metadata. The subscriber creates and curates the custom server in Setup or uses the [post-install helper pattern](post-install-custom-mcp-server.md), then connects the client. |
| External MCP client using an Agentforce capability | Salesforce-hosted custom server | Package eligible agent or prompt assets and their dependencies. The subscriber configures and activates a custom server, exposes the installed capability as a tool, connects the client, and verifies execution under the intended identity. Confirm agent eligibility and packaging separately. |
| Agentforce Employee Agent in Lightning Experience | Salesforce-hosted standard or product server | The partner identifies the standard tools the agent needs. The subscriber enables and connects the server using the [hosted server steps](#salesforce-hosted-servers-for-agentforce). |
| Agentforce Employee Agent in Lightning Experience | Salesforce-hosted custom server | The partner packages eligible backing actions and access metadata. The subscriber [provisions and curates the server](post-install-custom-mcp-server.md) after installation, then connects it using the [hosted server steps](#salesforce-hosted-servers-for-agentforce). |
| Agentforce Employee Agent in Lightning Experience | Partner-hosted external server | The partner operates the endpoint. The subscriber installs a packaged registration or registers the server locally, configures authentication and permissions, reviews discovered tools, selects the allowlist, and wires the agent. An [external registration helper](external-mcp-agentforce-setup.md) can assist with the supported API Catalog steps. |
| Slackbot in Lightning Experience | Salesforce-hosted standard or product server | Enable an eligible server. Connect Salesforce and the Slack workspace, map accounts, grant the Lightning Slackbot access required for employees, and configure the server and tool access in Slack. |
| Slackbot in Lightning Experience | Salesforce-hosted custom server | Package eligible backing actions and provision the Salesforce-hosted custom server after installation. Configure the Slack connection and Lightning access, then authorize the server and tools in Slack. |
| Slackbot in Lightning Experience | Partner-hosted external server | The partner provides the external endpoint and an MCP-enabled Slack app. The subscriber handles Slack approval, installation, applicable account connection and access, and Lightning enablement. The runtime client remains Slackbot. See [external Slackbot connection](slackbot-external-mcp.md). |
| Partner-built application | Salesforce-hosted standard or custom server | The partner runs the MCP client and specifies the callback, tool needs, and test request. The subscriber enables the standard server or creates the custom server, links the applicable External Client App, and controls OAuth policies and user access. |

For standalone Slackbot, follow the Slack org mapping, server connection, and
workspace controls in [channel rollout](channel-rollout.md). For Claude and
ChatGPT, verify the current Salesforce-hosted endpoint, External Client App
(ECA), OAuth flow, and client-specific requirements. Both the supported
server choice and the test result depend on the intended identity and
environment. Refresh channel-specific steps through the approved
documentation path. [Salesforce client connection guide](https://developer.salesforce.com/docs/platform/hosted-mcp-servers/guide/client-connection-overview.html)

Verify the selected route against current channel documentation and target-org
capabilities. A design or setup UI describes the intended path; use org and
client evidence to confirm availability and execution.

For an external client invoking an Agentforce agent through a custom server,
verify the current supported agent builder and the installed agent's eligibility.
The subscriber selects the agent in Setup and supplies a task-specific tool name
and description; the external client invokes it as the authenticated user.
Do not confuse this direction with an Agentforce agent consuming an external
MCP server. [Salesforce Agentforce tool guidance](https://developer.salesforce.com/docs/platform/hosted-mcp-servers/guide/agentforce.html)

For a partner-built MCP client, decide who owns the ECA. A subscriber-owned
OAuth client can use a local ECA. For partner distribution in managed 2GP,
Salesforce recommends defining the packageable ECA in the Partner Business
Org Dev Hub. Check `ExternalClientApplication` and the packageable
`ExtlClntAppOauthSettings`. Handle secrets and global OAuth settings outside
package metadata and have the subscriber configure its OAuth policies.
Verify the callback, scopes, and credential ownership for the chosen client
and test environment. [Salesforce 2GP component reference](https://help.salesforce.com/s/articleView?id=adding_package_components.htm&language=en_US&type=5)
· [Salesforce ECA setup for MCP](https://developer.salesforce.com/docs/platform/hosted-mcp-servers/guide/create-external-client-app.html)

For development and testing, route scratch org and demo org selection through
the Development Environment capability. Verify feature and client access in
the selected org. Follow Salesforce's documented Dev Hub and package path
when a scratch org needs an ECA. A UI bundle showing setup steps is evidence
of the proposed journey. Use actual org and client results to verify
availability, permissions, discovery, and invocation.

## Salesforce-hosted servers for Agentforce

For a Standard server, a Custom server, or both, the subscriber admin follows
these steps in the target org:

1. In API Catalog, enable the eligible Standard server and create and activate
   the Custom server when needed. Salesforce defines the Standard server's tool
   set. The subscriber curates the Custom server's tools.
2. Register each selected server in Agentforce Registry and allowlist the tools
   the agent should use. In Agentforce Builder, add the resulting actions to the
   relevant subagent from the asset library.
3. When using both servers, map each intended action to its server and tool
   identity. Verify each registration and action binding separately. Test a
   representative permitted call to each server as the intended employee.
   Report draft script references, org configuration, the deployed agent
   version, and observed execution separately. A routing preview alone does
   not prove a tool ran.

[Salesforce hosted server registration steps](https://help.salesforce.com/s/articleView?id=ai.agent_mcp_connect_register_hosted.htm&language=en_US&type=5)
