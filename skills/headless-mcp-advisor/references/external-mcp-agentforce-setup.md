# Subscriber setup for an external MCP server in Agentforce

Use this path when an Agentforce agent consumes tools from a partner-hosted
MCP server. The partner operates the endpoint and identifies the supported
authentication, principals, and tool schemas. The subscriber configures
the connection, selects tools, and adds MCP tool actions to the agent.
[Salesforce external MCP packaging guide](https://developer.salesforce.com/docs/platform/pkg2-dev/guide/dev2gp-package-mcp-agentforce.html)

## Choose the delivery path

- **Package a reusable registration.** Check the existing
  `ExternalServiceRegistration` with `ModelContextProtocol`, `NamedCredential`,
  `ExternalCredential`, and `PermissionSet` against the package and version
  evidence. The subscriber supplies any required secrets, grants access to the
  principal, and configures the connection and agent. MCP tool actions and
  Agentforce Gateway policies are subscriber setup under the current
  managed-package rules.
  [Salesforce external MCP packaging guide](https://developer.salesforce.com/docs/platform/pkg2-dev/guide/dev2gp-package-mcp-agentforce.html)
- **Register in Salesforce Setup.** Choose Agentforce Registry or API Catalog
  according to the endpoint, authentication, and delivery path. Inspect an
  installed or existing registration before proposing a second one. Manage it
  from the surface that registered it, even when both surfaces display it.
  [Salesforce connection and management routes](https://help.salesforce.com/s/articleView?id=ai.agent_mcp_connect.htm&language=en_US&type=5)
- **Provide a subscriber admin front end.** For repeatable onboarding, use
  an LWC for registration status, discovery review, and explicit admin
  actions and consider an Apex service for API Catalog Connect REST callouts.
  Verify the subscriber org's supported callout authentication, execution
  identity, permissions, and secure credential handling before committing to
  that design. The API example establishes REST operations, not a verified
  packaged Apex callout configuration. Keep secrets out of UI responses,
  package files, and logs.
  [Register and manage an external server with API Catalog](https://developer.salesforce.com/docs/platform/api-catalog-connectapi/guide/manage-external-mcp-servers.html)

## Build the external registration helper

1. **Read and identify.** Find and display the existing registration and
   allowlist. Verify the expected server identity and URL. Reuse the installed
   registration when it fits. Send API Catalog registrations to API Catalog
   and Agentforce Registry registrations to Agentforce Registry for unresolved
   setup or credential issues.
2. **Register and review.** On an explicit admin action, register the
   endpoint as `EXTERNAL` using the supported authorization fields. Review
   returned tool schemas and security warnings with the admin before adding
   tools. When a warning appears, obtain the admin's explicit acceptance of
   the risk for that tool. Discovered tools are candidates for the allowlist.
3. **Save the intended allowlist.** Show the tools to add, keep, or remove.
   Submit the full intended selection because the assets update replaces the
   allowlist. Before submitting, re-read the configuration and stop if it has
   changed. Use a conditional update if supported by the target API. A re-read
   cannot prevent an edit between the check and the write; without a conditional
   update, coordinate an exclusive admin change window and explain the remaining
   risk. Read back the outcome. For later drift review,
   the fetch operation contacts the remote endpoint and returns the latest
   comparison without saving changes to the allowlist. A credential update
   that includes the authorization block replaces that entire block. The
   server name and type cannot be changed after registration.
4. **Hand off and validate.** Confirm the connection and principal access in
   the subscriber org. Check actual connection and server activation status
   separately from allowlisting and agent activation. Add the selected MCP tool actions in Agentforce
   Builder, configure when the agent should call them, and test a
   representative request under the intended identity. Record registration,
   discovery, allowlisting, and invocation evidence separately. After a
   failed or uncertain write, read the actual state before retrying.

For approved builds, use the [execution handoff](../SKILL.md#execution-handoff)
for installed LWC, Apex, and test skills. Pass the intended server identity,
authentication and principal ownership, allowed tools, expected API behavior,
and verification criteria. Keep the Salesforce-hosted custom server
provisioning path in its [own guide](post-install-custom-mcp-server.md).
