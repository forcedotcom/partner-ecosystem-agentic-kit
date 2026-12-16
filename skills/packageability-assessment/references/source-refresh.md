# Source refresh guide

Use this file when a recommendation depends on current Salesforce behavior.
Salesforce Docs MCP is the first read-only source and needs no per-call
approval. If a relevant page is not machine-readable through MCP, use the
approved rendered-document fallback and record that fallback. Never claim a
source was reviewed when it was inaccessible.

Refresh before stating current limits, eligibility, packageability, CLI flags,
Security Review policy, program tier, or product enablement.

## Decision sources

- [Packageable Components for managed 2GP](https://developer.salesforce.com/docs/platform/pkg2-dev/guide/packaging-packageable-components.html) — verify managed-package support for the exact component type.
- [Metadata Coverage Report](https://developer.salesforce.com/docs/success/metadata-coverage-report/references/coverage-report/metadata-coverage-report.html) — use the relevant API version and packaging column. Metadata API availability alone does not prove packageability.
- For an optional scanner, CLI, or partner tool, verify the exact official source only if it affects the assessment. A tool or checklist link is not packageability evidence.
