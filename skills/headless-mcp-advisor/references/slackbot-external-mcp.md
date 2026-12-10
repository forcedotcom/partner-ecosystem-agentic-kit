# Slackbot with a partner-hosted external MCP server

Use this path when Slackbot calls tools on an external server through a Slack
app. The partner hosts the server and configures its MCP connection in the
Slack app. The subscriber administers app installation and workspace access.
When employees use Slackbot in Salesforce Lightning Experience, Slackbot is
still the MCP client. Verify the Slack workspace, user mapping, Salesforce
integration, and Lightning access separately for that surface.

The sources below were reviewed on 2026-12-06 with the user's authorization
for this check. For future time-sensitive claims, use the project-approved
Slack documentation sources and verify the customer's plan and workspace.
[Slack developer guide](https://docs.slack.dev/ai/slackbot-mcp-client/)
· [Slack admin guide](https://slack.com/help/articles/52414744085139-Connect-Slackbot-to-other-apps-with-MCP)

## Partner delivery

1. Provide the HTTPS MCP endpoint and configure it in a Slack app through App
   Settings or the app manifest. The app needs the `mcp:connect` bot scope.
   Describe the available tools, permissions, and supported authentication.
2. Choose the authentication method the server actually supports. Slack
   documents no auth, Slack identity auth, Dynamic Client Registration, and
   manual OAuth. Determine whether per-user identity and a separate OAuth flow
   are needed. For Slack identity, verify the Slack request signature before
   trusting user or workspace data. For manual OAuth, configure the provider
   endpoints and client settings appropriate to the server. Protect secrets.
3. Provide installation instructions and a representative test request.
   Use the supported Slack app distribution path and follow the subscriber's
   app approval process. Check current Slack documentation for scope, plan,
   and server limits before making a commitment.

## Subscriber setup and verification

1. An authorized Slack admin or installer reviews and installs the app in
   the applicable workspace or organization. If an existing app gains MCP
   support, install its new version and check whether users must reconnect.
2. Configure app and user access with the controls available on the
   subscriber's plan. Slack documents per-server and per-tool controls for
   Enterprise Grid and Enterprise+ and says those controls are unavailable on
   Pro, Business+, and Enterprise Select. Check the actual plan and current
   documentation rather than assuming those controls exist. Users connect
   their accounts when the selected authentication method requires it.
3. As an authorized user, check tool discovery and make a representative
   request. Slack documents user authorization for third-party tool calls;
   account for that interaction when testing. Separate connection, discovery,
   tool selection, and business results. Verify access with another user when
   the intended permission boundary requires it.
4. For use in Lightning Experience, separately verify the customer's Slack
   and Salesforce connection, mapped identity, Lightning access, and the
   external app's availability in that surface. Confirm this in the target
   environment before promising an end-to-end result.

Package eligibility for Salesforce components and Slack app distribution are
separate decisions. Bring `slack-implementation-advisor` into the handoff for
Slack application, authentication, and workspace setup. Delegate any approved
build or deployment to the applicable installed execution skills.
