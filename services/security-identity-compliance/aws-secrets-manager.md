# AWS Secrets Manager

[Security, Identity & Compliance](README.md) · [AWS KMS](../cryptography-pki/aws-kms.md) · [AWS IAM](aws-iam.md) · [Amazon RDS](../databases/amazon-rds.md)

AWS Secrets Manager stores and retrieves secret values and supports rotation workflows. Learn to design access, rotation validation, retry behavior and a safe recovery procedure.

References reviewed December 9, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [Secrets Manager User Guide](https://docs.aws.amazon.com/secretsmanager/latest/userguide/intro.html) | Trace secret storage, retrieval, rotation and recovery. |
| [FAQ](https://aws.amazon.com/secrets-manager/faqs/) | Check supported secret integrations and rotation options. |
| [Pricing](https://aws.amazon.com/secrets-manager/pricing/) | Estimate stored secret, API and related integration charges. |
| [CLI](https://docs.aws.amazon.com/cli/latest/reference/secretsmanager/) | Find metadata and version-stage operations before reviewing a rotation. |
| [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/asm.html) | Check Regional endpoints and API quotas. |

## Topic-wise references

| Topic | What to learn | References |
| --- | --- | --- |
| Access and storage | Give workloads the required secret read and key permissions for the intended scope. Use a client cache with an appropriate refresh policy where supported and keep secret values and provider credentials outside application source. | [Secrets Manager access control](https://docs.aws.amazon.com/secretsmanager/latest/userguide/auth-and-access.html) |
| Rotation and versions | Choose an applicable managed rotation workflow or supported custom integration. Track staging labels and verification, and test the backend using approved synthetic fixtures before advancing the current version. | [Rotation](https://docs.aws.amazon.com/secretsmanager/latest/userguide/rotating-secrets.html) · [Secret versions](https://docs.aws.amazon.com/secretsmanager/latest/userguide/whats-in-a-secret.html) |
| Failure and recovery | Distinguish retrieval permission failures from backend authentication and network errors. Plan retry, credential rollover and offboarding with owners and an escalation path. | [Troubleshoot secret rotation](https://docs.aws.amazon.com/secretsmanager/latest/userguide/troubleshoot_rotation.html) |

### Evaluate a fictional rotation decision

**Verification** Design exercise.

- **Requirements.** A candidate credential is provisioned and a test records either success or failure. One client caches the previous label.
- **Design.** Promote only after approved test evidence and make the client refresh behavior explicit. Hold promotion if testing fails.
- **Trade-off.** Caching lowers request volume and requires a bounded refresh strategy during rotation.
- **Expected result.** A failing test keeps the previous active version and a verified case can proceed through the documented rotation workflow.

| Observation | First check or decision |
| --- | --- |
| Candidate test fails | Keep the existing active label and record the failed stage |
| Candidate test passes, client has old cached value | Refresh on the agreed window and verify application health |
| Permission denied while retrieving metadata | Check IAM and KMS as applicable before diagnosing backend authentication |

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| Read fails with access denied | Check secret policy, identity permissions, key permissions and current resource scope. | [CLI describe-secret](https://docs.aws.amazon.com/cli/latest/reference/secretsmanager/describe-secret.html) |
| Rotation shows a pending version | Compare rotation stage, backend readiness, invocation timing and test result without logging values. | [CLI list-secret-version-ids](https://docs.aws.amazon.com/cli/latest/reference/secretsmanager/list-secret-version-ids.html) |
| Applications fail after a successful rotation | Check the effective version and when each cache refreshes. | [Troubleshoot secret rotation](https://docs.aws.amazon.com/secretsmanager/latest/userguide/troubleshoot_rotation.html) |

## Videos and training

### Foundations

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS Secrets Manager Step-by-Step: Store, Rotate & Delete Secrets](https://www.youtube.com/watch?v=ItzzgWe7elE) | Tiny Technical Tutorials | 2025-04 | Follow an independent introduction to lifecycle and rotation. |
| [AWS Secrets Manager Deep Dive \| Secure Passwords, API Keys & Rotation Explained](https://www.youtube.com/watch?v=aFEbqpuvHOw) | DheerajTechInsight | 2025-11 | Review retrieval and least privilege from a third-party perspective. |

### Topic walkthroughs and architecture

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS Secrets Manager: Rotation Windows \| Amazon Web Services](https://www.youtube.com/watch?v=gI10dFjmLww) | Amazon Web Services | 2022-04 | Understand rotation timing and windows. |
| [Back to Basics: Secrets Management](https://www.youtube.com/watch?v=NwEg5yKv_QE) | Amazon Web Services | 2024-10 | Review how applications consume and protect secrets. |
| [AWS re:Invent 2025 - Zero-Touch Secret Rotation, now available for your third-party secrets (SEC230)](https://www.youtube.com/watch?v=dmkQNfq2Rmg) | AWS Events | 2025-12 | Compare an integration-specific rotation workflow with the common model. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| AWS CloudFormation | Inspect schedule and rotation function configuration using placeholders. Review recovery and staged-version expectations. Declare secret metadata and rotation settings without placing values in the template. Review change ownership and deletion recovery settings. | [CloudFormation rotationschedule](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-secretsmanager-rotationschedule.html) · [CloudFormation Secret](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-secretsmanager-secret.html) |
| Terraform | Manage secret metadata and recovery settings. Review Terraform state before using any separate secret-version resource. | [AWS provider secretsmanager_secret](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/secretsmanager_secret) |
| AWS CLI and SDK | Review the request inputs and response fields for describe secret. Use synthetic values for any local readback checks. | [CLI describe-secret](https://docs.aws.amazon.com/cli/latest/reference/secretsmanager/describe-secret.html) · [Boto3 secretsmanager](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/secretsmanager.html) |
| CI/CD or operational review | Use placeholder version-stage fixtures to verify cache refresh, failed rotation and recovery. Keep secret values out of logs and pipeline artifacts. Test cache and promotion behavior with placeholders and plan alarms on rotation failures. | [Troubleshoot Secrets Manager rotation](https://docs.aws.amazon.com/secretsmanager/latest/userguide/troubleshoot_rotation.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Ownership and access | Keep secret values out of examples, outputs, telemetry and Git history. Limit write, read, rotation and key administration separately. |
| Design and operational trade-offs | Review regional recovery and include API, storage and related integration charges. |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Identify who owns each version and backend update. | Map the staged labels to the steps controlled by the backing system and the application. |
| 2 | Work through [evaluate a fictional rotation decision](#evaluate-a-fictional-rotation-decision). | Trace the failure path before promoting a fictional version. |
| 3 | Compare application cache and rotation windows and describe a safe alert. | Define when a stale cached value should refresh and which safe symptom should raise an alert. |

## Start-here bookmarks

- [Secrets Manager User Guide](https://docs.aws.amazon.com/secretsmanager/latest/userguide/intro.html) for the operating model.
- [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/asm.html) for service-specific constraints.
- [Evaluate a fictional rotation decision](#evaluate-a-fictional-rotation-decision) for a worked example.
