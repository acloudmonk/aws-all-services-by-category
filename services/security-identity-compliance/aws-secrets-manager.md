# AWS Secrets Manager

[Security, Identity & Compliance](README.md) · [AWS KMS](../cryptography-pki/aws-kms.md) · [AWS IAM](aws-iam.md) · [Amazon RDS](../databases/amazon-rds.md)

AWS Secrets Manager stores and retrieves secret values and supports rotation workflows. Learn to design access, rotation validation, retry behavior and a safe recovery procedure.

References reviewed December 9, 2026.

## Official documentation and service essentials

- [Secrets Manager User Guide](https://docs.aws.amazon.com/secretsmanager/latest/userguide/intro.html)
- [FAQ](https://aws.amazon.com/secrets-manager/faqs/)
- [Pricing](https://aws.amazon.com/secrets-manager/pricing/)
- [CLI](https://docs.aws.amazon.com/cli/latest/reference/secretsmanager/)
- [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/asm.html)

## Topic-wise references

- **Access and storage.** Give workloads the required secret read and key permissions for the intended scope. Use a client cache with an appropriate refresh policy where supported and keep secret values and provider credentials outside application source.
- **Rotation and versions.** Choose an applicable managed rotation workflow or supported custom integration. Track staging labels and verification, and test the backend using approved synthetic fixtures before advancing the current version. [Rotation](https://docs.aws.amazon.com/secretsmanager/latest/userguide/rotating-secrets.html) [Secret versions](https://docs.aws.amazon.com/secretsmanager/latest/userguide/whats-in-a-secret.html)
- **Failure and recovery.** Distinguish retrieval permission failures from backend authentication and network errors. Plan retry, credential rollover and offboarding with owners and an escalation path.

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

| Symptom | Evidence to inspect |
| --- | --- |
| Read fails with access denied | Check secret policy, identity permissions, key permissions and current resource scope. |
| Rotation shows a pending version | Compare rotation stage, backend readiness, invocation timing and test result without logging values. |
| Applications fail after a successful rotation | Check the effective version and when each cache refreshes. |

## Videos and training

### Foundations

- [AWS Secrets Manager Step-by-Step: Store, Rotate & Delete Secrets](https://www.youtube.com/watch?v=ItzzgWe7elE) · Tiny Technical Tutorials. Follow an independent introduction to lifecycle and rotation.
- [AWS Secrets Manager Deep Dive | Secure Passwords, API Keys & Rotation Explained](https://www.youtube.com/watch?v=aFEbqpuvHOw) · DheerajTechInsight. Review retrieval and least privilege from a third-party perspective.

### Topic walkthroughs and architecture

- [AWS Secrets Manager: Rotation Windows](https://www.youtube.com/watch?v=gI10dFjmLww) · Amazon Web Services. Understand rotation timing and windows.
- [Back to Basics: Secrets Management](https://www.youtube.com/watch?v=NwEg5yKv_QE) · Amazon Web Services. Review how applications consume and protect secrets.
- [AWS re:Invent 2025 - Zero-Touch Secret Rotation, now available for your third-party secrets (SEC230)](https://www.youtube.com/watch?v=dmkQNfq2Rmg) · AWS Events. Compare an integration-specific rotation workflow with the common model.

## DevOps and infrastructure as code

- Declare secret metadata and rotation settings without placing values in the template. Review change ownership and deletion recovery settings. [CloudFormation Secret](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-secretsmanager-secret.html)
- Test cache and promotion behavior with placeholders and plan alarms on rotation failures.

## Security and enterprise architecture

- Keep secret values out of examples, outputs, telemetry and Git history. Limit write, read, rotation and key administration separately.
- Review regional recovery and include API, storage and related integration charges.

## Study plan

1. Identify who owns each version and backend update.
2. Work through [evaluate a fictional rotation decision](#evaluate-a-fictional-rotation-decision). Trace the failure path before promoting a fictional version.
3. Compare application cache and rotation windows and describe a safe alert.

## Start-here bookmarks

- [Secrets Manager User Guide](https://docs.aws.amazon.com/secretsmanager/latest/userguide/intro.html) for the operating model.
- [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/asm.html) for service-specific constraints.
- [Evaluate a fictional rotation decision](#evaluate-a-fictional-rotation-decision) for a worked example.
