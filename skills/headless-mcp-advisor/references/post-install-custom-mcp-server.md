# Post-install provisioning for a Custom MCP Server

## Packaging decision

Ship eligible actions, permission metadata, and any onboarding helper in the
partner's managed package. Create the Custom MCP Server in the subscriber org
after installation. Salesforce currently excludes hosted MCP server
configurations from ISV managed packages. Confirm `McpServerDefinition`
coverage for the target release and use `packageability-assessment` and
`package-version-validation` for the specific packages and versions.
If the helper and actions ship in different packages, document the required
package versions, namespace, installation order, and permissions for both.
The packaged helper provisions subscriber-owned configuration; its presence
does not mean that a server definition is included in the package.
[Salesforce custom server guide](https://developer.salesforce.com/docs/platform/hosted-mcp-servers/guide/custom-servers.html)
· [Metadata Coverage Report](https://developer.salesforce.com/docs/success/metadata-coverage-report/references/coverage-report/metadata-coverage-report.html)

For repeatable onboarding with a known set of packaged actions, recommend a
Lightning web component (LWC) and an Apex service. Use manual Salesforce Setup
when the subscriber needs to select a different set of tools. Scope the initial
selection to the intended user's task. A read-only use case needs backing
actions whose behavior and permissions support that scope.
[Salesforce Setup instructions](https://help.salesforce.com/s/articleView?id=platform.api_catalog_create_custom_salesforce_mcp_servers.htm&type=5)

**Evidence boundary:** A reviewed practitioner implementation demonstrates
create-once provisioning and a Setup handoff, preserving existing servers.
Namespace discovery checks and optional upgrade automation below are design
recommendations that require their own subscriber-org and failure-case tests;
do not present those steps as established by that implementation alone.

## LWC front end and Apex backend

**LWC.** Load the server state through a read-only Apex method. Show whether
the server exists, whether it is active, its configured tools and prompts,
their descriptions and applicable behavioral hints, and any missing
prerequisites. Make the generated server URL available for the selected client.
Offer **Create Server** only after confirming the intended
server is absent. Prevent duplicate clicks while the request is in progress.
When a server exists, offer **View in Setup** and a way to refresh its state.

**Apex controller and service.** Expose separate `@AuraEnabled` methods for
reading state and requesting initial creation. Keep authorization, credential
handling, tool selection, and API Catalog Connect REST API callouts on the
server. Return typed state and actionable errors to the LWC. Use a supported
server-side credential configuration and keep tokens out of browser responses.

1. **Validate in the subscriber org.** Check the caller's required setup and
   package permissions and the configured API authentication. Resolve the
   intended server by its stable identity and verify its type and source.
   Return an existing server's ID and state so the LWC can link to Setup. If the identity is
   ambiguous or conflicts with the expected configuration, surface the issue
   for administrator review. For a new server, confirm each expected action is
   installed and discoverable under its actual namespace before making writes.
   A matching unnamespaced action or label is not proof that the packaged
   action was selected. Check the actual API Catalog source and asset identities.
2. **Create and read back the initial configuration.** Create the Custom MCP
   Server inactive. Resolve the approved actions to their API Catalog assets
   and add only those assets. Set tool names, labels, descriptions, and
   behavioral annotations as appropriate. Track the installed action identity
   separately from the published tool name. Read back the server and assets
   to confirm the server is inactive and has the intended tool selection
   and annotations before reporting successful creation. Treat annotations as
   behavioral hints, not authorization or a substitute for client approval.
3. **Hand off to Salesforce Setup.** The subscriber admin reviews the
   initial configuration, edits the tools and permissions as needed, and
   activates the server. After that handoff, the helper displays the current
   state and directs the admin to Setup for further edits.

If creation, asset configuration, or readback fails or times out, refresh the
server state and direct the administrator to inspect it in Setup. A server can
exist even when the tool configuration did not finish. Keep the initial setup
path create-only so a second request preserves subscriber edits.

## Package upgrades and subscriber choices

The partner can ship additional eligible actions and permission metadata in an
upgrade and document the actions, required access, and intended use. Installing
that version can make the actions available for selection. The subscriber admin
chooses which new tools to add to their existing server and whether to expose
them to the agent or client. Preserve the subscriber's current selections,
omissions, and edits by default.

The partner can point subscribers to Salesforce Setup or offer an optional,
admin-initiated API Catalog workflow suited to their app. For example, a helper
could show newly available actions alongside the current server configuration
and let the admin choose what to add. For any approved API asset update,
read the current tools, prompts, and curated details and review the intended
changes with the admin. Before submitting, re-read the configuration; if it
changed, stop and refresh the proposed changes. Use a supported conditional
update if the target API provides one. A re-read alone cannot prevent an edit
between the check and the write; if no conditional update is available,
coordinate an exclusive admin change window and communicate the remaining risk.

The asset update replaces the full allowlist and requires an inactive server.
Include every tool and prompt the admin wants to retain, then read back the
result to verify the selected additions and preserved tool names, descriptions,
and annotations. Recheck the relevant agent or client bindings after the change.
[API Catalog Connect REST API example](https://developer.salesforce.com/docs/platform/api-catalog-connectapi/guide/create-custom-salesforce-mcp-servers.html)

## API Catalog sequence for initial setup

Use the API version and operations supported by the subscriber org. The
Salesforce example describes the following sequence beneath
`/services/data/vXX.X/api-catalog/mcp-servers`:

1. `GET` the server list and identify the intended custom server. When absent,
   `POST` a server with `type: PLATFORM` and its name, label, and description.
   Salesforce generates the URL and creates it inactive; do not supply the
   external-server URL or authorization fields.
2. Discover available source categories, source instances, and assets through
   `/{id}/assets/available/sources`, then the relevant source and instance
   endpoints. For an invocable action, use the returned `APEX_ACTION` source,
   `sourceId`, `assetId`, and `MCP_TOOL` kind; do not guess identifiers from
   the displayed label. Account for pagination if returned by the API.
3. `PUT /{id}/assets` with the intended initial assets. The response's curated
   asset `id` is distinct from the source `assetId`. Use the curated ID for
   `PUT /{id}/assets/{curatedAssetId}` to set supported tool details and annotations,
   then `GET` the server and assets to verify the result.
4. Give the subscriber the Setup link and leave activation to their review.
   Once active, connect and authorize the selected client separately; a server
   existing in Setup alone does not establish client discovery or execution.

If discovery, creation, or readback is ambiguous, stop rather than selecting
by label or automatically repeating a potentially completed write. Document
which step failed and what the administrator should inspect. Validate the
available API behavior in a test org before relying on this sequence.

## Verification and implementation handoff

- Test state refresh, missing prerequisites, verified inactive creation,
  existing-server preservation, and a failed or uncertain asset update. Use
  LWC tests for the visible controls and Apex callout mocks for the service's
  behavior, including duplicate requests and incomplete API responses.
- In the subscriber org, verify installed versions, action visibility under
  the intended identity, and the resulting server and tool configuration.
  Check that each tool annotation matches the backing action's behavior. After
  activation, verify client discovery and an approved invocation separately.
  Use the [SFDX assessment](sfdx-assessment.md) and
  [channel rollout reference](channel-rollout.md) as needed.
- For approved implementation, route the UI to `experience-lwc-generate`,
  the service to `platform-apex-generate`, and the Apex tests to
  `platform-apex-test-generate`. Confirm the installed instructions and API
  requirements through the [advisor handoff](../SKILL.md#execution-handoff).
  Pass the intended tool set, required permissions, Setup handoff, and failure
  behavior as acceptance criteria.
