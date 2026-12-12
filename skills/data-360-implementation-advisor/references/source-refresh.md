# Source refresh guide

Use this file when a recommendation depends on current Salesforce behavior.
Salesforce Docs MCP is the first read-only source and needs no per-call
approval. If a relevant page is not machine-readable through MCP, use the
approved rendered-document fallback and record that fallback. Never claim a
source was reviewed when it was inaccessible.

Refresh before stating current limits, eligibility, packageability, CLI flags,
Security Review policy, program tier, or product enablement.

## Decision gate: Data 360 and Salesforce Platform package boundaries

The [Packages and Data Kits](https://developer.salesforce.com/docs/data/data-cloud-dev/guide/packages-data-kits.html)
guide documents separate packages when a product distributes both Data 360
metadata and non-Data 360 Salesforce Platform metadata. For the partner-managed
distribution path, deliver eligible Data 360 metadata through a data kit in its
own package. Do not put the data kit and general platform metadata, such as the
core app's Apex, LWC, or custom objects, in the same package.

Requiring Data 360 for every subscriber may simplify licensing, onboarding,
and the product tiers. It does not remove the metadata boundary, even if both
packages are installed in one org. Keep the boundary across follow-ups that
change the buyer, tiering, or entitlement assumptions. An existing eligible
core package may already serve as the platform side; don't assume two new
packages are necessary. A Data 360-only product is not required by this rule
to create an empty core package.

### Install order follows verified dependencies

The [managed 2GP Data 360 packaging guide](https://developer.salesforce.com/docs/platform/pkg2-dev/guide/dev2gp-package-data-cloud.html)
calls for declaring dependencies between related packages. Determine which
package actually needs the other's metadata to build or install, such as a
direct reference to an object or field delivered by the other package. Buyer,
tier, entitlement, and a shared subscriber org do not establish a technical
dependency. If one package only consumes data the other produces at runtime,
document that deployment or runtime prerequisite separately; it is not by
itself a package dependency.

Check the exact versions being installed or upgraded. Follow the verified
[direct and transitive dependencies](https://developer.salesforce.com/docs/platform/pkg2-dev/guide/sfdx-dev-dev2gp-create-dependencies.html)
and install each compatible prerequisite first, or confirm it's already installed:

- If the data-kit package depends on core, core goes first.
- If core depends on the data-kit package, the kit package goes first.
- If the target versions are verified independent and no other install
  prerequisite imposes an order, the packages can be installed in either order.
- If the evidence is missing or incomplete, the order is unknown. An absent
  declaration alone does not prove independence. In Ask mode, ask for the exact
  target versions, their resolved dependency records, and any cross-package
  component references or install prerequisites. Use supplied evidence only;
  do not inspect a repository or org in Ask.

If the evidence identifies one prerequisite version, use that version in the
checklist. Do not write “or later,” “latest,” or a minimum unless the actual
dependency selector or resolved records support it.

Carry the same condition into subscriber checklists, upgrade notes, and examples.
For independent packages, give one install step: “Install the two packages in
either order.” Don't number the packages as successive steps, suggest a default
order, or list either install again. When the dependency is unknown, show the
conditional choices inside the install step and leave the actual order pending
verification; neither order is a safe default. If an install test fails,
verify its cause before recommending a new package dependency.

Group the package installation steps together. List component deployment and
any required activation separately as work after the kit package is installed.
Do not put deployment or activation between the two package installs unless
the supplied evidence shows it is a prerequisite.

Search Salesforce Docs MCP for “Packages and Data Kits” if the saved URL
moves or doesn't resolve, then use the approved official-documentation
fallback. Verify the exact component and delivery path in the
[Data 360 2GP workflow](https://developer.salesforce.com/docs/data/data-cloud-dev/guide/data-cloud-2gp-workflow.html)
and the [Data 360 metadata component cheat sheet](https://developer.salesforce.com/docs/data/data-cloud-dev/guide/component-cheatsheet.html).
Don't infer component packageability from the split rule. If current
corroboration is unavailable, call the packaged rule last-known, state what
remains unverified, and do not endorse a mixed package.
