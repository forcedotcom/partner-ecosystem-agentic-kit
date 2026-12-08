# Package a new External Client App for an ISV

Use this workflow for a new OAuth-enabled External Client App (ECA) that a
partner will distribute in a managed second-generation package (2GP). Follow the
parent skill's Ask, Assess, and Act modes. Run `advisor-capability-preflight`
before current Salesforce claims. Use approved read-only evidence for Assess
and obtain explicit approval for each material change covered by the Act plan.

## Verify the PBO and package target

1. Confirm the Partner Business Org (PBO) and its Dev Hub and managed 2GP
   enablement. If the PBO is unknown or unverified, route through
   `development-environment` to `pbo-dev-hub-foundation`. Define the ECA in the
   verified PBO Dev Hub. The DX package directory supplies the 2GP build source.
   [Salesforce 2GP component guidance](https://developer.salesforce.com/docs/platform/pkg2-dev/guide/packaging-packageable-components.html)
2. Inspect the referenced `sfdx-project.json` for the namespace, package
   directories, and package and version aliases. Use approved Dev Hub evidence
   to verify the package identity and version history. A missing local alias
   leaves that history unknown until verified.
3. **Fresh project.** When the project has no namespace and the assessment
   finds no relevant package or prior version, confirm the partner wants the
   ECA in a new managed 2GP package. Verify the intended PBO, namespace, package
   identity, and source directory through `managed-2gp-foundation`. If the
   intended namespace is missing or unlinked, route through
   `development-environment` to `namespace-access-governance`.
   Guide registration and linking with the applicable approvals. Verify the
   link and project namespace, then resume this ECA workflow.
4. **Existing or uncertain target.** Reuse the verified package and directory.
   A verified package with zero versions gets its first beta in that package.
   For existing versions, use `package-ancestry-dependencies` as applicable.
   If several packages fit or local and Dev Hub evidence differ, pause before
   any change. Confirm the intended package or directory with the partner and
   verify it before resuming.

## Build in the PBO and retrieve package source

1. Delegate OAuth design and ECA metadata authoring to the approved sf-skills
   `integration-connectivity-connected-app-configure` skill. Pass the verified
   PBO target, package directory, and managed 2GP distribution intent. Keep
   PBO-only deployment inputs separate from package source. Set the header's
   `distributionState` to `Packaged`. Correct it before deploy if the loaded
   template suggests `Packageable`.
   [ExternalClientApplication metadata](https://developer.salesforce.com/docs/platform/api-metadata/references/meta-types/metadata-externalclientapplication.html)
2. Inspect the deployment payload and confirm the target PBO. For a production
   change containing only ECA metadata, if Salesforce's default test behavior
   and the partner's deployment policy allow it, validate the scoped payload
   with `sf project deploy start --dry-run` without a `--test-level` override.
   After successful validation, deploy the same payload to the same target under
   the partner's scoped approval, using the same test behavior. PEAK uses the
   Salesforce CLI directly for this ECA-only path. For other production payloads
   or deployments that require Apex tests, delegate the approved validation and
   quick deploy to `platform-metadata-deploy`.
   Verify the ECA and its `Packaged` state in the PBO after deployment.
   [Salesforce deployment test rules](https://developer.salesforce.com/docs/platform/api-metadata/guide/meta-deploy-running-tests.html)
3. Delegate retrieval from the same PBO to `platform-metadata-retrieve`. Use
   only the two exact metadata members for the new ECA. Confirm the OAuth
   settings member's actual name and its parent ECA reference. If the retrieve
   would write to a different package directory, use a temporary location in
   the project and put only the two verified files in the selected directory.

   | Metadata type | DX source suffix |
   | --- | --- |
   | `ExternalClientApplication` | `.eca-meta.xml` |
   | `ExtlClntAppOauthSettings` | `.ecaOauth-meta.xml` |

   Verify these are the only ECA components added to package source. Preserve
   the source OAuth relationship in the retrieved settings. Keep
   `ExtlClntAppGlobalOauthSettings` and consumer credentials in the PBO and
   outside source control. Keep `ExtlClntAppOauthConfigurablePolicies` outside
   package source. Salesforce generates subscriber policies with defaults. The
   subscriber admin configures the policies and any org-specific OAuth identity
   required by the chosen flow. `ExternalClientAppSettings` is org-level metadata.
   [Packageable and subscriber metadata](https://developer.salesforce.com/docs/platform/pkg2-dev/guide/packaging-packageable-components.html) ·
   [Source OAuth relationship](https://help.salesforce.com/s/articleView?id=xcloud.meta_configure_packageable_external_client_apps.htm&language=en_US&type=5)

## Return the verified managed 2GP beta

- Use `managed-2gp-foundation` for approved package creation when needed, then
  use `package-version-validation` for the approved build in the verified Dev
  Hub. If the client times out with a version-create request ID (`08c`), use
  `sf package version create report` on that request. If the outcome is unknown
  and the ID is unavailable, check the Dev Hub for the request before retrying.
  Track the request to a terminal result. On success, verify and report the
  resulting beta `04t` and target package. On failure, report the blocker and
  leave the beta milestone open.
  [Package version create report](https://developer.salesforce.com/docs/platform/salesforce-cli-reference/guide/cli_reference_package_version_create_report.html)
- If the partner requests an install test, use a clean scratch org without a
  namespace and verify the resulting `04t` is installed. Report the install
  result and the outcome of any OAuth or access test the partner requests.
  Use `package-release-promotion` for a
  separately approved release decision. After promotion, a compatible
  no-namespace Developer Edition org is another optional test target.
  [Scratch org testing](https://developer.salesforce.com/docs/platform/pkg2-dev/guide/dev2gp-so-how-fit-pkg-dev.html) ·
  [Release and install eligibility](https://developer.salesforce.com/docs/platform/pkg2-dev/guide/sfdx-dev-dev2gp-get-ready-promote.html)
- For AppExchange distribution, use `security-readiness` for the exact
  candidate, OAuth evidence, and reviewer test. Keep consumer secrets outside
  the review submission.
  [ECA review submission guidance](https://help.salesforce.com/s/articleView?id=005232552&language=en_US&type=1) ·
  [Partner OAuth security requirements](https://developer.salesforce.com/docs/platform/isvforce/guide/secure-code-ac-eca.html)
