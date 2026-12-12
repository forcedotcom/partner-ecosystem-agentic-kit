# Source refresh guide

Use this file when a recommendation depends on current Salesforce behavior.
Salesforce Docs MCP is the first read-only source and needs no per-call
approval. If a relevant page is not machine-readable through MCP, use the
approved rendered-document fallback and record that fallback. Never claim a
source was reviewed when it was inaccessible.

Refresh before stating current limits, eligibility, packageability, CLI flags,
Security Review policy, program tier, or product enablement.

## Decision sources

- [Move to 2GP](https://developer.salesforce.com/docs/platform/pkg1-dev/guide/move-to-second-gen-pkg.html) — verify the 1GP conversion and subscriber migration path.
- [Transfer a Second-Generation Managed Package to a Different Dev Hub](https://developer.salesforce.com/docs/platform/pkg2-dev/guide/sfdx-dev2gp-package-transfer.html) — use for Dev Hub ownership recovery, not as a substitute for 1GP migration.
