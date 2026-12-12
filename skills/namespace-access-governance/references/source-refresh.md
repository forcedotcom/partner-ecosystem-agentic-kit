# Source refresh guide

Use this file when a recommendation depends on current Salesforce behavior.
Salesforce Docs MCP is the first read-only source and needs no per-call
approval. If a relevant page is not machine-readable through MCP, use the
approved rendered-document fallback and record that fallback. Never claim a
source was reviewed when it was inaccessible.

Refresh before stating current limits, eligibility, packageability, CLI flags,
Security Review policy, program tier, or product enablement.

## Decision sources

- [Link a Namespace to a Dev Hub Org](https://developer.salesforce.com/docs/platform/sfdx-dev/guide/sfdx-dev-reg-namespace.html) — verify the namespace and the target Dev Hub.
- [Assign Second-Generation Managed Packaging User Permissions](https://developer.salesforce.com/docs/platform/pkg2-dev/guide/sfdx-pkg-user-permission.html) — check the permission for the exact operation rather than assuming one role covers all operations.
