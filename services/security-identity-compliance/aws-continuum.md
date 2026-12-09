# AWS Continuum

[Security, Identity & Compliance](README.md) · [Amazon Inspector](amazon-inspector.md) · [AWS Security Hub](aws-security-hub.md)

AWS Continuum includes the former AWS Security Agent. This lesson focuses on defensive design and code review, findings validation, and access migration.

References reviewed December 9, 2026.

## Official documentation and service essentials

- [AWS Security Agent User Guide, now part of AWS Continuum](https://docs.aws.amazon.com/securityagent/latest/userguide/)
- [Pricing and billing](https://docs.aws.amazon.com/securityagent/latest/userguide/pricing.html)
- [IAM migration](https://docs.aws.amazon.com/securityagent/latest/userguide/security-iam-migration.html)
- [Configure defensive code review](https://docs.aws.amazon.com/securityagent/latest/userguide/enable-code-review-scan.html)
- [Defensive code review workflow](https://docs.aws.amazon.com/securityagent/latest/userguide/perform-code-review-scan.html)

## Topic-wise references

- **Defensive review scope.** Document the approved repositories or design artifacts and reviewers. Use findings to open a change review with evidence and a proposed fix. Verify application behavior through ordinary regression tests.
- **Data boundaries.** Keep private design assets and credentials out of shared fixtures. Review the documented onboarding and IAM policies before granting access to any repository or artifact.
- **Migration.** Compare current and previous IAM actions and resource mappings. Review the effect on existing roles and audit evidence before changing access. [IAM migration](https://docs.aws.amazon.com/securityagent/latest/userguide/security-iam-migration.html)

### Review a fictional defensive finding

**Verification** Design exercise.

- **Requirements.** A proposed application change broadens a data-read role. A static review flags the wider access.
- **Design.** Compare the required role behavior with the proposed policy. Narrow the resource scope and add a regression test for the allowed workflow.
- **Trade-off.** Automated findings reduce reviewer search time. A human still owns business scope and change approval.
- **Expected result.** The reviewer can explain which permission changed, why the broader scope was unnecessary and what the regression test covers.

| Observation | First check or decision |
| --- | --- |
| Repository read approved, role too broad | Restrict reviewer permissions |
| Confirmed excess application permission | Narrow the change and run approved regression checks |
| Finding disproved by scoped tests | Record the evidence and reviewer decision |

## Development and troubleshooting tools

| Symptom | Evidence to inspect |
| --- | --- |
| A reviewed project has no result | Check source scope, integration permissions and job state in the current user guide. |
| Existing role loses access after a migration | Compare actions, resources and applicable role policies with the documented mapping. |
| Two reviewers disagree about a finding | Record application requirements and test evidence before resolving the review. |

## Videos and training

- [AWS Security Agent Overview - Frontier Agent for Proactive AppSec](https://www.youtube.com/watch?v=oMY0tUDEhtY) · Amazon Web Services. Focus on the design and code review capabilities from the former Security Agent offering.

Current public defensive-review videos are limited. Follow the official [code review workflow](https://docs.aws.amazon.com/securityagent/latest/userguide/perform-code-review-scan.html) and [IAM migration guide](https://docs.aws.amazon.com/securityagent/latest/userguide/security-iam-migration.html) for current setup and ownership.

## DevOps and infrastructure as code

- Version review scope, remediation decisions and security regression cases with code. Compare outcomes for allowed operations and expected denials.
- Review identity permissions and connect findings to the existing human review process.

## Security and enterprise architecture

- Limit reviewer access to approved sources and outputs. Sanitize shared findings and preserve scope and evidence in the private review record.
- Verify service pricing and usage terms for selected review features. Keep changes to production under normal approval.

## Study plan

1. Read the IAM migration guide and mark the settings an existing deployment needs to inspect.
2. Work through [review a fictional defensive finding](#review-a-fictional-defensive-finding). Explain why the proposed role scope requires adjustment.
3. Define the human acceptance criteria for a defensive review finding.

## Start-here bookmarks

- [AWS Security Agent User Guide, now part of AWS Continuum](https://docs.aws.amazon.com/securityagent/latest/userguide/) for the operating model.
- [Defensive code review workflow](https://docs.aws.amazon.com/securityagent/latest/userguide/perform-code-review-scan.html) for service-specific constraints.
- [Review a fictional defensive finding](#review-a-fictional-defensive-finding) for a worked example.
