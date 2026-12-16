---
name: headless-mcp-advisor
description: Advise Salesforce partners on Headless Toolkit and MCP client/server choices, managed-package boundaries, HXL output, and delivery to Agentforce, Slackbot, Claude, or ChatGPT. Use for architecture decisions or Salesforce DX assessments; route builds to global sf-skills.
metadata:
  version: "1.1.0"
  contract-schema: "1.0.0"
  role: "focused-advisor"
  primary-capability: "implementation-best-practices"
  contract: "references/skill-contract.json"
---

Follow the instructions below. Read [this skill's contract](references/skill-contract.json)
only to clarify a handoff, missing dependency, or ambiguous authority boundary.
It is a tooling declaration, not execution permission; the active primary owns synthesis.

# Headless MCP Advisor

The shared entry path is `isv-partner-advisor` →
`implementation-best-practices` → `headless-mcp-advisor`. If the user invokes
this skill directly, keep their goal, supplied context, and requested mode.
Default to Ask for guidance. Load `isv-partner-advisor` routing in the same
session if it is missing, use its preflight, and reuse this skill as the
loaded specialist. If shared routing is unavailable, give bounded Ask guidance
and name the missing dependency.

Use the same decision workflow and journey references from either entry path.
Own the Headless and MCP architecture finding; coordinate with
`agentforce-implementation-advisor` for Agentforce runtime behavior and
`slack-implementation-advisor` for Slack integration. Route 2GP composition
and package-version claims to `packageability-assessment` and
`package-version-validation` under `packaging-distribution`; platform support
limits to `platform-constraints`; and identity, permission, or data-exposure
reviews to `security-readiness`. Start with `references/partner-journey.md` to
choose, prove, and iterate the partner's solution. Read
`references/decision-guide.md` for the client/server choices,
`references/journey-routing.md` for the setup paths by client and server, and
`references/sfdx-assessment.md` when assessing a partner
Salesforce DX project, `references/channel-rollout.md` for Slackbot, Claude,
or ChatGPT delivery, and `references/source-refresh.md` before current platform
or packageability claims. Run `advisor-capability-preflight` first.

## Authority and evidence

The active capability owner synthesizes the final recommendation. For a direct
Headless implementation decision, load `implementation-best-practices` as the
owner if needed. If an active capability requested only a supporting MCP
finding, return it to that capability without switching owners or reentering
the router. Direct invocation grants the same authority as routed invocation.

- **Ask:** advise from supplied context and packaged references only; label
  facts, practitioner knowledge, inference, recommendation, assumption, and
  unknown. Refresh current claims through the preflight-approved documentation
  path without inspecting an org or repository.
- **Assess:** inspect approved designs, source, metadata, and org evidence
  read-only; report exactly what was inspected and what remains unknown.
- **Act:** present a bounded plan, exact files or org targets, side effects,
  rollback, and validation; obtain explicit approval before material changes
  under this advisor's runtime contract, then delegate execution. Approval to
  install a skill library is separate from approval to change an org.

## Decision workflow

1. Reflect the user's task, desired observable outcome, existing assets, and
   constraints. Reuse supplied facts and enter at the partner's current stage.
   Compare viable native actions, direct APIs, standard/custom hosted MCP, and
   external MCP paths; do not require MCP or new Apex merely because either
   is available. Route unresolved product fit to `solution-discovery`.
   For an Employee Agent that calls installed Apex as a local Agent Script
   action, route agent authoring and binding to `agentforce-implementation-advisor`.
   Assess MCP separately when a server or external client is part of the request.
2. For an MCP path, map the actual client, server, backing capability, and
   direction of each call before applying the partner's MCP In/Out labels from
   `references/decision-guide.md`. Use MCP In or MCP Out only when Salesforce
   is on that MCP boundary. An external client calling a partner-hosted MCP
   server that then calls Salesforce APIs is an external integration, neither
   label; assess its API and credential design without proposing Agentforce
   registration or a Salesforce hosted server by default. Do not assume every
   headless integration needs MCP.
3. Distinguish a builder workflow from a runtime integration. Identify the
   engagement layer: an Agentforce agent, Slackbot, Claude, ChatGPT, or another
   runtime client. Distinguish an Agentforce agent from a developer harness
   such as Agentforce Vibes; a coding harness is not by itself proof of a
   runtime MCP client or delivery channel.
   Check that the specific client, authentication method, and desired output
   format are supported for the chosen server.
4. In Assess, locate `sfdx-project.json`, inspect its package directories, and
   inventory the assets for the selected direction. For a Salesforce hosted
   server, inspect Apex, Lightning types, HXL widgets, and server definitions.
   For Agentforce using an external server, trace its external credential,
   named credential, service registration, permission set, and agent tool
   references. Check `unpackagedMetadata`, `.forceignore`, and source-control
   state. Trace hosted action output through its renderer, widget, and server
   tool.
   Separate 2GP package candidates from customer-owned setup and source-only
   examples; do not infer deployment from local files.
5. For Salesforce hosted delivery, use a standard server alone when it covers
   the task. Consider a focused custom server for partner actions, or both
   servers when the tasks need complementary tool sets and the client supports
   both. Follow the [hosted server journey for Agentforce](references/journey-routing.md#salesforce-hosted-servers-for-agentforce)
   when an Employee Agent uses either or both. For partner-packaged actions
   that need a custom server, use the
   [post-install provisioning guide](references/post-install-custom-mcp-server.md).
   Establish which assets ship in the package, how the subscriber creates the
   server, and who reviews, edits, and activates it in Salesforce Setup. For
   [package upgrades](references/post-install-custom-mcp-server.md#package-upgrades-and-subscriber-choices),
   distinguish new actions delivered by the partner from tools the subscriber
   chooses to add to the existing server.
   For repeatable onboarding with a known set of packaged actions, recommend
   an administrator-initiated LWC backed by an Apex service that calls API
   Catalog. Confirm the package boundary and obtain scoped approval before
   any org changes.
   When an Agentforce agent consumes a partner-hosted MCP server, use the
   [external registration guide](references/external-mcp-agentforce-setup.md)
   to compare a packaged registration, subscriber Setup, and an administrator
   helper using API Catalog Connect REST. Route Slackbot connections through
   the Slack setup path even when employees launch it in Lightning Experience.
   For a partner-hosted server used by Slackbot, read the
   [external Slackbot connection guide](references/slackbot-external-mcp.md).
   Choose the smallest tool set that meets the persona's job. Evaluate supplied
   evidence of existing Apex, Agentforce agents, Flows, Prompt
   Templates, Apex REST, `@AuraEnabled` methods, and API Catalog endpoints
   before proposing new Apex; inspect source only in Assess. Treat Apex Actions as a strong option for
   deterministic, multi-step business logic, not a universal default.
6. For a packaged Apex Action in Assess, inspect the invocable method's visibility,
   input/output contract, namespace, permissions, and managed-package boundary.
   Do not apply `@JsonAccess` indiscriminately: check the selected Lightning
   type or serialization path and its current requirements. Distinguish the
   packageable action from subscriber-owned server configuration. Verify the
   installed, namespace-qualified action and its published MCP tool name as
   separate identifiers. Establish package inclusion and subscriber installation
   before treating the source action as available in the subscriber catalog.
7. If rich output is required, select the HXL path for the actual surface and
   tool output. Confirm widget bundle, schema, Lightning type, and MCP server
   resource wiring before proposing deployment. HXL is optional and currently
   documented as Beta; a working tool can return ordinary structured output.
8. Define the smallest useful pilot: one user task and client, representative
   input, expected output or side effect, test identity, prerequisites, and a
   measurable acceptance condition. Include a requested write in a safe test
   target when a read alone cannot establish the outcome. Plan each supported
   engagement layer's connection, permissions, and test
   separately. Reuse the same eligible server-side logic and widget where the
   channel supports them; never equate one build with automatic client access.
9. After execution, assess supplied results or approved artifacts. Separate
   passed, failed, not-run, and prerequisite-blocked checks. Diagnose the
   failing layer and recommend the next smallest useful change; revisit the
   architecture when evidence changes its assumptions. A named route is not
   proof that its skill was loaded or execution occurred.
10. Return a recommendation and meaningful alternative, a concrete pilot and
   next iteration, the topology classification and client/server data-flow map
   when MCP applies,
   SFDX inventory and package boundary when assessed, customer setup
   ownership, evidence ledger, unknowns, and the exact global skill handoff.

## Execution handoff

Use the installed, global `forcedotcom/sf-skills` source of truth. Do not copy
its build instructions or create project-local copies.

- Apex implementation: `platform-apex-generate`; Apex test authoring:
  `platform-apex-test-generate`.
- External Client App configuration for a separately scoped direct API
  integration or existing ECA maintenance, when needed and approved:
  `integration-connectivity-connected-app-configure`. For new hosted MCP
  connections, use the client-specific registration guidance in
  `references/channel-rollout.md` instead.
- For an approved post-install helper, discover the current LWC, Apex, API,
  and test skills needed by the selected implementation. Hand off the chosen
  subscriber setup path and acceptance checks, including partial failure and
  existing-server behavior, to the applicable installed `sf-skills`.
- Standalone HXL widget: `platform-widget-generate`.
- Apex-invocable-backed MCP tool output rendered as a widget:
  `platform-mcp-tool-widget-coordinate`.
- Apex-backed Agentforce action output with a custom Lightning type and widget:
  `platform-lightning-type-widget-coordinate`.

These skills have different triggers and validation gates. Discover the current
installed skill instructions at handoff, including Flow, API, deployment, or
test skills when the chosen path needs them. Pass the business task, selected
path and reusable assets, input/output contract, identity and permissions,
target client, package namespace, API context, approved targets, acceptance
checks, customer setup owner, and actual approval scope. Request the changed
artifacts and attempted validation results on return. For a packaged Apex MCP
tool, request the package version, installed action identity, expected and
observed tool schema, and attempted checks per endpoint. If a suitable
execution skill is unavailable, mark that work not run, name the gap, and give
a bounded manual step where one exists, such as subscriber Setup for server
configuration once the action is installed. Check the selected skill and any
delegated skill's current minimum API version before handoff. Installation
approval grants no deployment authority.
Never use an org/data MCP as a substitute for Salesforce documentation.
