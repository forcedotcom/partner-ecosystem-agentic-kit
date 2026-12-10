# Next-generation Employee Agent distribution

Use this guidance for an ISV distributing an Employee Agent or comparing
Agent Script agents with packageable agent templates. Refresh the sources and
the exact package type, API version, agent type, and org before claiming support.

## Recommendation for a new Employee Agent

Recommend the next-generation Agentforce Builder and Agent Script for new
Employee Agents. Do not recommend creating a legacy-builder agent or using
legacy agent-template packaging as an alternative for a new Employee Agent.
The subscriber can start with an available Employee Agent template in the new
Builder; that is an Agent Script-based agent creation path, not proof of an ISV
packageable template. Package managed invocable Apex for business capabilities,
define subagents and their local actions in Agent Script, and use the
practitioner carrier-and-install pattern below where direct packaging is not
established. Do not recommend packaging `GenAiPlugin` or `GenAiFunction` for
this Employee Agent route. Salesforce documents those metadata types as
packageable in supported cases; that fact does not make them necessary for
this pattern or justify claiming that they are universally unpackageable.

**Documented fact to refresh:** Salesforce says new agent creation moved to the
new Builder in July 2026. Existing legacy agents continue to work and remain
editable; do not claim all legacy agents are end-of-life. Address migration or
existing legacy assets only when the partner explicitly asks, with current
support and migration checks; do not turn that discussion into a new-build
recommendation.

## Separate the two template decisions

- **Documented fact to refresh:** A subscriber can create a next-generation
  agent from an available template and work with its Agent Script. Creating an
  agent from a template does not prove that the resulting agent can be
  generated and distributed as an ISV's packageable template.
- **Documented limitation to refresh:** Salesforce's documented `agent generate
  template` workflow does not support agents using Agent Script as their
  blueprint. It generates a `BotTemplate` and a template-specific
  `GenAiPlannerBundle` for eligible agents; do not recommend that route as
  available for an Agent Script-based Employee Agent without current evidence
  of a supported change. Metadata availability and deployability do not prove
  managed-package eligibility.
- **Recommendation:** For a new Employee Agent, use the Agent Script route.
  If assessing an existing agent, ask how it was authored before interpreting
  its template and packaging options.

Sources to refresh:

- https://developer.salesforce.com/docs/ai/agentforce/guide/agent-dx-troubleshooting.html
- https://developer.salesforce.com/docs/platform/salesforce-cli-reference/guide/cli_reference_agent_generate_template.html
- https://developer.salesforce.com/docs/platform/pkg2-dev/guide/dev2gp-package-agent-templates.html
- https://developer.salesforce.com/docs/platform/pkg2-dev/guide/dev2gp-packageable-agentforce-md.html
- https://developer.salesforce.com/docs/platform/apex-dev/references/apex-dev/apex-manpkgs-agent.html
- https://developer.salesforce.com/docs/ai/agentforce/guide/ascript-ref-actions.html
- https://github.com/forcedotcom/sf-skills/tree/main/skills/agentforce-generate
  (known issues, namespaced Apex targets)
- https://developer.salesforce.com/blogs/2026/08/migrate-legacy-agents-to-the-new-agentforce-builder
- https://help.salesforce.com/s/articleView?id=ai.agent_employee_agent_setup.htm&language=en_US&type=5

## Partner and subscriber responsibilities

For an Agent Script-based next-generation Employee Agent:

1. **Partner packages:** the application foundation and dependencies, including
   managed Apex invocable classes, data model and permissions, plus flows or
   prompt templates only when needed and packageable. Use a thin `global`
   class with a `global static @InvocableMethod`, and global input/output
   wrappers, invocable variables and custom types as applicable. Follow the
   current managed Apex guidance on `@JsonAccess`, constructors, list contracts,
   sharing, CRUD/FLS and immutable global API design; delegate internal work to
   non-global implementation classes. A base package plus an Agentforce extension
   is optional, not a universal requirement; describe dependencies and versioning.
2. **Partner delivers setup:** following the practitioner pattern in
   `agent-script-packaging-pattern.md`, select an appropriate carrier, such as
   an LWC data module for guided presentation or a static resource for a
   file-oriented script, and provide instructions for the supported creation
   or import path. Define each action locally in the relevant Agent Script
   subagent with an Apex target and describe its inputs, outputs and use. A
   carrier delivers content; it does not create an agent.
3. **Subscriber sets up:** enable the required features and licenses, install
   the package, assign and review permissions, create an Employee Agent using
   a currently supported path, apply the script where supported, resolve
   namespaced managed Apex targets, configure identity and channels, test,
   and activate. Do not promise a specific programmatic import operation
   without verification.
4. **Both plan upgrades:** the partner versions its package and script carrier
   and documents changes; the subscriber reviews updates to its agent and
   customer-owned changes. Offer merge, side-by-side, or manual adoption as
   appropriate; do not imply a package upgrade safely overwrites the agent.

The carrier-and-install approach is practitioner guidance, not a claim of
native `AiAuthoringBundle` packageability or an independently validated import
API. Validate the package build, clean subscriber install, agent creation,
permission boundaries, representative action execution, and an upgrade that
preserves subscriber edits. Label unverified steps as unknown. MCP servers and
headless channels are optional; route their setup to `headless-mcp-advisor`.

**Binding limitation:** Agent Script documentation supports actions defined in
the subagent and an `apex://` target, but this does not establish that every
namespaced managed action binds directly in every org and release. The
sf-skills known-issues tracker reports an unresolved namespaced `apex://`
publish failure with no confirmed workaround. Refresh its status before
recommending a publish path. A successful authoring preview does not establish
that a new publish works on the same org or CLI version. If binding fails,
report the observed failure and investigate currently supported alternatives;
do not assert that an Asset Library wrapper, Flow, or a namespace spelling is
universally required or guaranteed to fix it. Use approved sf-skills for
execution when appropriate and authorized.

## Verify the installed action end to end

1. In a clean subscriber test org, record the installed managed package version,
   test identity, Apex class access, and the exact action target in the local
   subagent definition. For example, check a target shaped like
   `apex://example__GetPortfolioAction` against the installed class and namespace.
   Use the package version's component inventory to verify whether any separate
   action or subagent assets shipped if that distinction matters to the test.
2. Run an authorized authoring preview using live actions and a bounded,
   read-only request. Match the trace's executed function name to the local
   action in the script and its Apex target. Check the execution status and
   expected business result. A tool listing, simulated result, or natural
   language answer alone cannot establish that Apex ran.
3. Record preview, publish, and delivery channel as separate checks. If the
   partner delivers instructions for publishing or enabling a particular
   channel, verify those steps in the target org as well. Share a redacted
   trace extract because raw traces can contain organization and subscriber data.
