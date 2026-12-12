# Source refresh guide

Use this file when a recommendation depends on current Salesforce behavior.
Salesforce Docs MCP is the first read-only source and needs no per-call
approval. If a relevant page is not machine-readable through MCP, use the
approved rendered-document fallback and record that fallback. Never claim a
source was reviewed when it was inaccessible.

Refresh before stating current limits, eligibility, packageability, CLI flags,
Security Review policy, program tier, or product enablement.

## Decision sources

- [Verify Access to Your Salesforce Partner Business Org](https://developer.salesforce.com/docs/platform/isvforce/guide/appexchange-partner-access-pbo.html) — confirm org identity before interpreting entitlements.
- [Enable Dev Hub and Second-Generation Managed Packaging](https://developer.salesforce.com/docs/platform/pkg2-dev/guide/sfdx-pkg-enable-devhub.html) — verify the Dev Hub and packaging baseline separately from PBO lifecycle status.
- For trial extensions, activation, and partner benefits, refresh the relevant Salesforce Help or Partner Community article. If access is unavailable, report the current status or eligibility as unverified.
