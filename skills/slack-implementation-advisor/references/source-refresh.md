# Source refresh guide

Use this file when a recommendation depends on current Salesforce behavior.
Salesforce Docs MCP is the first read-only source and needs no per-call
approval. If a relevant page is not machine-readable through MCP, use the
approved rendered-document fallback and record that fallback. Never claim a
source was reviewed when it was inaccessible.

Refresh before stating current limits, eligibility, packageability, CLI flags,
Security Review policy, program tier, or product enablement.

## Decision sources

- [Slack Partner Sandboxes](https://docs.slack.dev/tools/partner-sandboxes/) — verify partner eligibility and the Slack-specific provisioning path separately from Salesforce environments.
- [Slack developer documentation](https://docs.slack.dev/) — open the exact distribution, OAuth, or app configuration topic before making a current claim. If the issue is Salesforce packageability, use the relevant Salesforce specialist's reference.
