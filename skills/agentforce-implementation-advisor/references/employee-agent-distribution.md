# Next-generation Employee Agent distribution

Use this guidance for an ISV distributing an Employee Agent. Refresh the sources and
the exact package type, API version, agent type, and org before claiming support.

## Recommendation for a new Employee Agent

Recommend the next-generation Agentforce Builder and Agent Script for new
Employee Agents. Do not recommend creating a legacy-builder agent.
The subscriber can start with an available Employee Agent template in the new
Builder. Package managed invocable Apex for business capabilities,
define subagents and their local actions in Agent Script, and use the
practitioner carrier-and-install pattern below where direct packaging is not
established. For this route, define subagents and actions in Agent Script
instead of shipping separate `GenAiPlugin` or `GenAiFunction` components
for them. This is a new-build recommendation, not a blanket claim about
those types in other workflows.

**Documented boundary:** The [API v68+ Agentforce metadata reference](https://developer.salesforce.com/docs/ai/agentforce/references/agents-metadata-tooling)
describes authoring and runtime types. The [corrected Winter ’27 release note](https://help.salesforce.com/s/articleView?id=release-notes.rn_agentforce_metadata.htm&language=en_US&type=5)
excludes `AiAgentDefinition` and `AiAgentDefinitionVersion` from managed
packaging. Metadata API support for moving an agent does not establish managed
2GP support, including for `AiAuthoringBundle`. Use the current Builder and
Agent Script documentation for this route, not the older agent-template
packaging inventory.

**Documented fact to refresh:** Salesforce says new agent creation moved to the
new Builder in July 2026. Existing legacy agents continue to work and remain
editable; do not claim all legacy agents are end-of-life. Address migration or
existing legacy assets only when the partner explicitly asks, with current
support and migration checks; do not turn that discussion into a new-build
recommendation.

Sources to refresh:

- https://developer.salesforce.com/docs/ai/agentforce/guide/agent-dx-troubleshooting.html
- https://developer.salesforce.com/docs/platform/apex-dev/references/apex-dev/apex-manpkgs-agent.html
- https://developer.salesforce.com/docs/ai/agentforce/guide/ascript-ref-actions.html
- https://developer.salesforce.com/docs/ai/agentforce/guide/agent-dx-nga-publish.html
- https://developer.salesforce.com/blogs/2026/08/migrate-legacy-agents-to-the-new-agentforce-builder
- https://help.salesforce.com/s/articleView?id=ai.agent_employee_agent_setup.htm&language=en_US&type=5

## Partner and subscriber responsibilities

For an Agent Script-based next-generation Employee Agent:

1. **Partner packages:** the application foundation and dependencies, including
   managed Apex invocable classes, data model and permissions, plus flows or
   prompt templates only when needed and packageable. Use a thin `global`
   class with a `global static @InvocableMethod`, and global input/output
   wrappers, invocable variables and custom types as applicable. Follow the
   current managed Apex guidance on constructors, list contracts,
   sharing, CRUD/FLS and immutable global API design; delegate internal work to
   non-global implementation classes. For the documented managed Agentforce
   path, check both complex input and output wrappers for
   `@JsonAccess(serializable='always' deserializable='always')`. If an HXL widget
   renders the action output, separately check the classes and fields used by
   the [Apex-based custom Lightning type](https://developer.salesforce.com/docs/platform/lightning-types/guide/lightning-types-apex.html)
   and verify rendering in the target channel. A successful action preview
   alone does not prove serialization or rendering on that channel. A base
   package plus an Agentforce extension is optional; describe dependencies
   and versioning if you use one.
2. **Partner delivers setup:** following the practitioner pattern in
   `agent-script-packaging-pattern.md`, select an appropriate carrier, such as
   an LWC data module for guided presentation or a static resource for a
   file-oriented script, and provide instructions for the supported creation
   or import path. For partner-provided Apex capabilities using this pattern,
   define a local action in the relevant Agent Script subagent with an Apex
   target and describe its inputs, outputs and use. Route Salesforce Standard
   and MCP tools through their supported asset and registration paths. A
   carrier delivers content; it does not create an agent.
3. **Subscriber sets up:** enable the required features and licenses, install
   the package, assign and review permissions, create an Employee Agent using
   a currently supported path, apply the script where supported, resolve
   namespaced managed Apex targets, configure identity and channels, test,
   publish, and activate. Do not promise a specific programmatic import operation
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

**Validation and authority:** Inspecting existing configuration and traces
can be read-only Assess work. Installing a package, creating or publishing
an agent, or activating it requires an explicitly approved Act plan for the
target org. Do not describe the end-to-end sequence as read-only.

## Verify the installed action end to end

1. In a clean subscriber test org, record the installed managed package version,
   test identity, Apex class access, and the exact action target in the local
   subagent definition. Verify that it resolves to the installed class
   and namespace rather than only matching the label shown in Builder.
   Use the package version's component inventory to verify whether any separate
   action or subagent assets shipped if that distinction matters to the test.
2. Run an authorized authoring preview using live actions and a bounded,
   read-only request. Match the trace's executed function name to the local
   action in the script and its Apex target. Check the execution status and
   expected business result. A tool listing, simulated result, or natural
   language answer alone cannot establish that Apex ran.
3. Record preview, publish, and delivery channel as separate checks. A
   successful authoring preview does not establish that a fresh subscriber
   can publish the agent. For a delivery claim, verify publishing in the clean
   subscriber org and invoke a representative action through the intended
   employee channel after activation and with scoped approval. If a step
   fails, capture the actual failure and verify the installed action,
   permissions, and supported operation before recommending a workaround.
   Share a redacted trace extract because raw traces can contain organization
   and subscriber data.
