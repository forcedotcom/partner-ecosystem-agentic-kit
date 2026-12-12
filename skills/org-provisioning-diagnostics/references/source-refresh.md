# Source refresh guide

Use this file when a recommendation depends on current Salesforce behavior.
Salesforce Docs MCP is the first read-only source and needs no per-call
approval. If a relevant page is not machine-readable through MCP, use the
approved rendered-document fallback and record that fallback. Never claim a
source was reviewed when it was inaccessible.

Refresh before stating current limits, eligibility, packageability, CLI flags,
Security Review policy, program tier, or product enablement.

## Decision sources

- [SignupRequest object reference](https://developer.salesforce.com/docs/platform/object-reference/references/standard-objects/object-signuprequest.html) — check status and error fields for template-based requests.
- [Supported Scratch Org Editions and Allocations](https://developer.salesforce.com/docs/platform/sfdx-dev/guide/sfdx-dev-scratch-orgs-editions-and-allocations.html) — verify the edition and current allocation before attributing a failure to capacity.
- [Considerations for Trialforce Templates](https://developer.salesforce.com/docs/platform/isvforce/guide/trialforce-template-considerations.html) — check the template's constraints before proposing another provisioning attempt.
