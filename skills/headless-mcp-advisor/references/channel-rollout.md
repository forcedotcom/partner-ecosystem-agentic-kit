# Deliver the Salesforce hosted MCP to each engagement layer

The partner can reuse eligible Apex logic and one HXL widget composition across
supported channels. Each channel still needs its own connection, user identity,
permissions, supported server choice, and rendering check. Refresh product
availability and Setup steps before giving a customer instructions.

Use [the partner journey](partner-journey.md) to define the first client's
pilot and acceptance condition. Record connection, discovery, direct tool
invocation, model selection, business result, and optional rendering separately
for each client. Diagnose the failing layer before changing working backing
logic. Return actual results or missing evidence to the advisor for the next
iteration; a successful connection alone does not complete the pilot.

The Slack sources below are on domains outside the Salesforce documentation
preflight allowlist. Use them for current Slack eligibility and Setup claims
only when those exact official Slack sources are approved for this project;
otherwise route to `slack-implementation-advisor` and mark unverified details
unknown. Approval for Salesforce documentation does not approve Slack domains.

## Slackbot

1. For a development environment, check eligibility for the [Slack Developer Program](https://api.slack.com/developer-program)
   and a [developer sandbox](https://docs.slack.dev/tools/developer-sandboxes/). Slack currently says developer sandboxes include
   Slackbot AI at the enterprise tier. Salesforce partners can also assess a
   [partner sandbox](https://docs.slack.dev/tools/partner-sandboxes/), a
   special developer sandbox with a separate request path. Coordinate current
   eligibility with `slack-implementation-advisor`. Verify the sandbox,
   Salesforce org, and Slackbot access actually available to this partner.
2. Follow Slack's [Connect Salesforce and Slack](https://slack.com/help/articles/30754346665747-Connect-Salesforce-and-Slack)
   process: request the org connection in Slack, obtain Salesforce admin
   approval, activate it, and map the relevant user accounts.
3. Follow [Connect Slackbot to Salesforce with MCP](https://slack.com/help/articles/52462858006675-Connect-Slackbot-to-Salesforce-with-MCP):
   select the available Salesforce standard or customer-configured custom
   server, inspect its tools, connect it, and scope workspace/member/tool
   access. This is Slack's documented connection path; do not replace it with
   another client's authentication steps.
4. Test a read and, if intended, an approved action in Slackbot as a mapped
   user. Check the returned data and HXL rendering if used. Verify the
   standard servers actually selectable in that Slack environment; the
   Salesforce-wide catalog does not establish Slackbot availability.

## External clients connecting to Salesforce-hosted servers

1. Enable the selected [standard server](https://developer.salesforce.com/docs/platform/hosted-mcp-servers/guide/servers-reference.html)
   or configure the customer-owned [custom server](https://developer.salesforce.com/docs/platform/hosted-mcp-servers/guide/custom-servers.html)
   in the target Salesforce org. Use Headless 360 (Beta) only when its broad
   Discover/Describe/Dispatch capability fits the job; check a narrower server
   first. A custom server can curate packaged Apex tools and standard tools.
2. Choose the documented connection path for the exact client:
   - **New connections for supported clients such as Claude or a partner-built
     client:** prepare the target org and register the external agent in the
     subscriber's Headless Toolkit App. Registration provisions the External
     Client App (ECA). Do not create a manual ECA for a new hosted MCP
     connection or substitute a Connected App. Use the server URL and the
     registered agent's OAuth details according to the
     [connection guide](https://developer.salesforce.com/docs/platform/hosted-mcp-servers/guide/client-connection-overview.html)
     and [Claude setup guide](https://developer.salesforce.com/docs/platform/hosted-mcp-servers/guide/claude.html)
     as applicable. Check whether the selected client and server are supported
     and confirm the subscriber's access and OAuth policies. If a test org
     cannot use the registration path, verify a supported test environment;
     do not substitute the packaged-ECA route for direct Salesforce APIs.
   - **ChatGPT:** follow the distinct [Salesforce-in-ChatGPT setup](https://developer.salesforce.com/docs/platform/hosted-mcp-servers/guide/chatgpt.html).
     Salesforce currently says ChatGPT does not connect through the Headless
     Toolkit App. Verify the requested server, tool, and rendering support for
     that route rather than assuming it matches Claude.
   - **Existing manually configured MCP ECA:** check the
     [legacy ECA migration guidance](https://developer.salesforce.com/docs/platform/hosted-mcp-servers/guide/create-external-client-app.html).
     Treat the manual `mcp_api` path as deprecated, not a fresh-install option.
     Confirm the current cutoff and server-specific exceptions before advising
     a subscriber on timing.
3. Confirm the intended identity, server URL, client type, and authentication
   configuration. Never collect secrets in the advisor's evidence ledger.
4. Test connection, tool discovery, a permitted read, and the intended action
   separately. Where the client path supports it, test raw MCP behavior in
   Postman to distinguish connection or authentication problems from model
   tool selection. Verify HXL separately on each supported surface when used.

## Customer handoff

Give the customer the package version and installed action names, the chosen
standard/custom server and tool list, setup owner, required org/client
permissions, per-channel connection instructions, and a small validation
scenario. For HXL on MCP channels, include the customer-owned
`McpServerDefinition` resource-wiring step from `sfdx-assessment.md`. Describe
which assets are reused across channels and which connections remain to be
configured. Do not state that installation automatically activates a server or
connects Slackbot, Claude, or ChatGPT.
