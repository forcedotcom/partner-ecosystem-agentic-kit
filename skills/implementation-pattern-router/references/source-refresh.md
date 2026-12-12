# Source refresh guide

Use this file when a recommendation depends on current Salesforce behavior.
Salesforce Docs MCP is the first read-only source and needs no per-call
approval. If a relevant page is not machine-readable through MCP, use the
approved rendered-document fallback and record that fallback. Never claim a
source was reviewed when it was inaccessible.

Refresh before stating current limits, eligibility, packageability, CLI flags,
Security Review policy, program tier, or product enablement.

## Decision sources

- [Package Agentforce Metadata Components](https://developer.salesforce.com/docs/platform/pkg2-dev/guide/dev2gp-packageable-agentforce-md.html) — verify each exact Agentforce metadata type when distribution affects the design.
- For [Data 360](../../data-360-implementation-advisor/references/source-refresh.md), [Slack](../../slack-implementation-advisor/references/source-refresh.md), or [Tableau Next](../../tableau-next-implementation-advisor/references/source-refresh.md), follow the selected specialist's sources. Do not treat one product's entitlement or packaging rules as another's.
