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

Recommend declaring a dependency on core only when the data kit needs a
core-owned component to build or install, such as a direct reference to a
custom object or field delivered by core. Selling one offer, targeting
enterprises, requiring Data 360 for every buyer, or installing both packages
in the same org is not evidence of that need. If the kit only needs data the
core app produces at runtime, explain that as a deployment or runtime
prerequisite, not a reason by itself to declare a package dependency. If the
technical need is unknown, don't recommend declaring one; ask which
core-owned component the kit references.

Separate packaging does not by itself determine installation order. If the
Data 360 package declares the core package as a dependency, install a compatible
core version first or verify it is already installed. If there is no dependency
between them, subscribers can install the two packages in either order. If the
dependency is unknown in Ask mode, give both branches and ask which package
declares it or what package dependency evidence is available; don't inspect a
project or org in Ask.

Carry the same condition into subscriber checklists, upgrade notes, and examples.
For independent packages, give one install step: “Install the two packages in
either order.” Don't number the packages as successive steps, suggest a default
order, or list either install again. When the dependency is unknown, show both
branches in the install step rather than assuming an order. Separately, after
installing the data-kit package, deploy its components and perform any required
activation. That sequence does not require the core package to be installed
first unless an actual prerequisite calls for it.

Search Salesforce Docs MCP for “Packages and Data Kits” if the saved URL
moves or doesn't resolve, then use the approved official-documentation
fallback. Verify the exact component and delivery path in the
[Data 360 2GP workflow](https://developer.salesforce.com/docs/data/data-cloud-dev/guide/data-cloud-2gp-workflow.html)
and the [Data 360 metadata component cheat sheet](https://developer.salesforce.com/docs/data/data-cloud-dev/guide/component-cheatsheet.html).
Don't infer component packageability from the split rule. If current
corroboration is unavailable, call the packaged rule last-known, state what
remains unverified, and do not endorse a mixed package.
