# ECA packaging live-run example

On December 4, 2026, PEAK's ECA packaging workflow and sf-skills 1.73.1 were
used to build the first managed 2GP beta of an existing ISV package and install
it in a fresh scratch org. The package had a namespace. The scratch org had no
namespace of its own.

- **Production deployment.** A check-only deployment of the ECA header with
  `RunLocalTests` reported zero component errors and five existing Apex
  failures. The same scoped header passed a dry run and deployed with the
  platform's default test behavior. Both operations ran zero Apex tests.
  [Salesforce deployment test rules](https://developer.salesforce.com/docs/platform/api-metadata/guide/meta-deploy-running-tests.html)
- **OAuth metadata.** The PBO held the global OAuth settings and the org-specific
  policy. The DX package contained the ECA header and its OAuth settings with the
  source OAuth link. In this Client Credentials example, the proposed execution
  user had broad write access. A limited-access user was selected for the test.
  The requested single-record Account read test remained open because the org's
  sharing settings would give that user wider access once Account Read was granted.
- **Beta and subscriber install.** The build CLI timed out after returning an
  `08c` request ID. The report for that request later showed `Success` and returned
  the `04t` for beta `0.1.0.1`. That version installed successfully in the scratch
  org, where the ECA appeared under the package namespace. The run verified the
  install and component presence. OAuth token exchange and an Account read in
  the subscriber org remained untested.
