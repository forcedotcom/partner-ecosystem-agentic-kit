# Source refresh guide

Use this file when a recommendation depends on current Salesforce behavior.
Salesforce Docs MCP is the first read-only source and needs no per-call
approval. If a relevant page is not machine-readable through MCP, use the
approved rendered-document fallback and record that fallback. Never claim a
source was reviewed when it was inaccessible.

Refresh before stating current limits, eligibility, packageability, CLI flags,
Security Review policy, program tier, or product enablement.

## Decision sources

- [Choose the Right Salesforce Org for the Right Job](https://developer.salesforce.com/blogs/2024/05/choose-the-right-salesforce-org-for-the-right-job) — start from the job and required persistence.
- [Trialforce overview](https://developer.salesforce.com/docs/platform/isvforce/guide/trialforce-conceptual-overview.html) — check template-backed delivery separately from internal test and demo environments.
- Refresh current partner-edition entitlements, access, and expiration in Partner Community or Salesforce Help. Do not infer those terms from the environment chooser.
