# AWS Continuum

[Security, Identity & Compliance](README.md) · [Amazon Inspector](amazon-inspector.md) · [AWS Security Hub](aws-security-hub.md)

AWS Continuum includes the former AWS Security Agent. This lesson focuses on defensive design and code review, findings validation, and access migration.

References reviewed December 9, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [AWS Security Agent User Guide, now part of AWS Continuum](https://docs.aws.amazon.com/securityagent/latest/userguide/) | Review the Security Agent workflows within AWS Continuum. |
| [Pricing and billing](https://docs.aws.amazon.com/securityagent/latest/userguide/pricing.html) | Confirm usage and pricing for the selected review feature. |
| [IAM migration](https://docs.aws.amazon.com/securityagent/latest/userguide/security-iam-migration.html) | Map the current actions and resources used by older integrations. |
| [Configure defensive code review](https://docs.aws.amazon.com/securityagent/latest/userguide/enable-code-review-scan.html) | Review approved source access and code-review setup. |
| [Defensive code review workflow](https://docs.aws.amazon.com/securityagent/latest/userguide/perform-code-review-scan.html) | Trace a review from the source change to findings and reviewer disposition. |

## Topic-wise references

| Topic | What to learn | References |
| --- | --- | --- |
| Defensive review scope | Document the approved repositories or design artifacts and reviewers. Use findings to open a change review with evidence and a proposed fix. Verify application behavior through ordinary regression tests. | [Defensive code review workflow](https://docs.aws.amazon.com/securityagent/latest/userguide/perform-code-review-scan.html) |
| Data boundaries | Keep private design assets and credentials out of shared fixtures. Review the documented onboarding and IAM policies before granting access to any repository or artifact. | [Security Agent setup](https://docs.aws.amazon.com/securityagent/latest/userguide/setup-security-agent.html) |
| Migration | Compare current and previous IAM actions and resource mappings. Review the effect on existing roles and audit evidence before changing access. | [IAM migration](https://docs.aws.amazon.com/securityagent/latest/userguide/security-iam-migration.html) |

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

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| A reviewed project has no result | Check source scope, integration permissions and job state in the current user guide. | [Defensive code review workflow](https://docs.aws.amazon.com/securityagent/latest/userguide/perform-code-review-scan.html) |
| Existing role loses access after a migration | Compare actions, resources and applicable role policies with the documented mapping. | [IAM migration mapping](https://docs.aws.amazon.com/securityagent/latest/userguide/security-iam-migration.html) |
| Two reviewers disagree about a finding | Record application requirements and test evidence before resolving the review. | [Set up code review integration](https://docs.aws.amazon.com/securityagent/latest/userguide/enable-code-review-scan.html) |

## Videos and training

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS Security Agent Overview - Frontier Agent for Proactive AppSec \| Amazon Web Services](https://www.youtube.com/watch?v=oMY0tUDEhtY) | Amazon Web Services | 2025-12 | Focus on the design and code review capabilities from the former Security Agent offering. |
| [AWS Security Agent Explained Full Demo](https://www.youtube.com/watch?v=mV53sFdIuhk) | System Admin World | Unknown | Use the walkthrough for the Security Agent design and code-review interface. Follow current Continuum documentation for names, IAM and configuration. |

Current public defensive-review videos are limited. Follow the official [code review workflow](https://docs.aws.amazon.com/securityagent/latest/userguide/perform-code-review-scan.html) and [IAM migration guide](https://docs.aws.amazon.com/securityagent/latest/userguide/security-iam-migration.html) for current setup and ownership.

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| AWS CloudFormation | For the Security Agent portion of AWS Continuum, review the application resource and its identity and access dependencies before changing the configuration. Version review scope, remediation decisions and security regression cases with code. Compare outcomes for allowed operations and expected denials. | [CloudFormation application](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-securityagent-application.html) |
| Review approval | Use an approved source connection and let a human confirm code changes and review intent before releasing them. | [AWS documentation](https://docs.aws.amazon.com/securityagent/latest/userguide/enable-code-review-scan.html) |
| AWS CLI and SDK | Review the request inputs and response fields for list environments. Use synthetic values for any local readback checks. | [CLI list-environments](https://docs.aws.amazon.com/cli/latest/reference/continuum/list-environments.html) · [Boto3 continuum](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/continuum.html) |
| CI/CD or operational review | In a fictional pull request, require a reviewer to record the affected change, supporting evidence, disposition and regression check for each finding. Review identity permissions and connect findings to the existing human review process. | [Defensive code review workflow](https://docs.aws.amazon.com/securityagent/latest/userguide/perform-code-review-scan.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Ownership and access | Limit reviewer access to approved sources and outputs. Sanitize shared findings and preserve scope and evidence in the private review record. |
| Design and operational trade-offs | Verify service pricing and usage terms for selected review features. Keep changes to production under normal approval. |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Read the IAM migration guide and mark the settings an existing deployment needs to inspect. | List the identity actions and resources the team must review before accepting a migration. |
| 2 | Work through [review a fictional defensive finding](#review-a-fictional-defensive-finding). | Explain why the proposed role scope requires adjustment. |
| 3 | Define the human acceptance criteria for a defensive review finding. | A review record has a human decision owner, written rationale and an ordinary regression check. |

## Start-here bookmarks

- [AWS Security Agent User Guide, now part of AWS Continuum](https://docs.aws.amazon.com/securityagent/latest/userguide/) for the operating model.
- [Defensive code review workflow](https://docs.aws.amazon.com/securityagent/latest/userguide/perform-code-review-scan.html) for service-specific constraints.
- [Review a fictional defensive finding](#review-a-fictional-defensive-finding) for a worked example.
