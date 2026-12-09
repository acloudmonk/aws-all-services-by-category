# AWS Backup

[Storage](README.md) · [Amazon EBS](amazon-ebs.md) · [AWS Elastic Disaster Recovery](aws-elastic-disaster-recovery.md) · [AWS Organizations](../management-governance/aws-organizations.md)

AWS Backup centralizes supported backup scheduling, retention, copy and recovery workflows. Learn to distinguish taking a backup from proving that an application can be restored.

References reviewed December 9, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [AWS Backup Developer Guide](https://docs.aws.amazon.com/aws-backup/latest/devguide/whatisbackup.html) · [FAQ](https://aws.amazon.com/backup/faqs/) · [Pricing](https://aws.amazon.com/backup/pricing/) | Connect plans, retention, copies and restore testing to the Backup pricing model. |
| [Product feature availability](https://docs.aws.amazon.com/aws-backup/latest/devguide/backup-feature-availability.html) · [API reference](https://docs.aws.amazon.com/aws-backup/latest/APIReference/) · [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/bk.html) · [Backup-specific limits](https://docs.aws.amazon.com/aws-backup/latest/devguide/aws-backup-limits.html) | Verify each resource type and Region supports the required features before reviewing API or service limits. |

## Topic-wise references

| Topic | What to learn | References |
| --- | --- | --- |
| Plan, selection and vault | A plan defines rules such as schedule, lifecycle and supported copy actions. Resource assignments decide scope. A vault contains recovery points. Check service opt-in, feature and Region support, tags and successful job evidence before reporting coverage. | [Feature availability](https://docs.aws.amazon.com/aws-backup/latest/devguide/backup-feature-availability.html) |
| Protection and copies | Cross-account or cross-Region copies depend on resource and vault support. Review encryption and key access with the destination owner. Vault Lock provides retention controls with distinct governance and compliance modes. Review restrictions before enforcing immutability. | [Vault Lock](https://docs.aws.amazon.com/aws-backup/latest/devguide/vault-lock.html) |
| Restore validation | Choose recovery points, restore prerequisites and verification evidence. A successful restore job shows resource recovery progress. Application consistency, permissions and usability need separate checks. | [Restore testing](https://docs.aws.amazon.com/aws-backup/latest/devguide/restore-testing.html) |

### Evaluate backup restore readiness

**Verification** Simulated.

- **Requirements.** A fictional service needs a recovery point within 15 minutes and usable operation within 30 minutes.
- **Design.** Evaluate recovery point age and tested restore duration. Require application verification even when both numeric targets pass.
- **Trade-off.** Scheduled tests provide evidence but require temporary resources and agreed cleanup. This exercise uses supplied results.
- **Expected result.** Only the healthy case meets all three conditions.

Save the example locally and run it with Python 3. It uses synthetic inputs and the standard library without network access.

```python
cases = {
    "healthy": (10, 25, True),
    "old recovery point": (20, 25, True),
    "slow recovery": (10, 45, True),
    "failed application check": (10, 25, False),
}
results = {
    case: age <= 15 and duration <= 30 and verified
    for case, (age, duration, verified) in cases.items()
}
assert list(results.values()) == [True, False, False, False]
for case, ready in results.items():
    print(f"{case}: {'ready' if ready else 'needs follow-up'}")
```

```text
healthy: ready
old recovery point: needs follow-up
slow recovery: needs follow-up
failed application check: needs follow-up
```

### Turn restore jobs into application recovery evidence

- Select a supported protected resource and recovery point. Review the destination account, encryption access, network prerequisites and restore metadata for that resource. For independent copy or recovery boundaries, confirm availability for the resource type and Region before applying the design. [Cross-account copies](https://docs.aws.amazon.com/aws-backup/latest/devguide/create-cross-account-backup.html) · [Feature availability](https://docs.aws.amazon.com/aws-backup/latest/devguide/backup-feature-availability.html)
- Match the completed test restore to a validation routine. In the AWS reference project, an EventBridge rule starts validation, and the workflow reports validation status to AWS Backup. Use `PutRestoreValidationResult` only after the checks for that specific restore job finish. [Validation workflow](https://docs.aws.amazon.com/aws-backup/latest/devguide/restore-testing-validation.html) · [AWS reference project](https://aws.amazon.com/blogs/storage/implementing-restore-testing-for-recovery-validation-using-aws-backup/) · [PutRestoreValidationResult](https://docs.aws.amazon.com/aws-backup/latest/APIReference/API_PutRestoreValidationResult.html)
- For a fictional database, record the chosen recovery timestamp and test completion time, open the restored database in an isolated environment, and query one known record and an application-level invariant. A missing record fails verification even if the infrastructure job completed. Record validation before the test resource's cleanup window closes. [Restore testing](https://docs.aws.amazon.com/aws-backup/latest/devguide/restore-testing.html)
- If considering a logically air-gapped vault, compare resource support, recovery access, sharing and approvals separately from the test workload. Include approval availability in the recovery drill where used. [Logically air-gapped vault](https://docs.aws.amazon.com/aws-backup/latest/devguide/logicallyairgappedvault.html) · [Multi-party approval](https://docs.aws.amazon.com/aws-backup/latest/devguide/multipartyapproval.html)

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| A resource has no recovery point | Verify assignment, feature support, role and recent job status. | [Feature availability](https://docs.aws.amazon.com/aws-backup/latest/devguide/backup-feature-availability.html) |
| A copy cannot be restored in a backup account | Check copy completion, key and restore role, destination support and resource-specific metadata. | [Feature availability](https://docs.aws.amazon.com/aws-backup/latest/devguide/backup-feature-availability.html) |
| A restore test finishes but the app is unhealthy | Compare restore metadata with dependencies, access and application validation. | [Restore testing](https://docs.aws.amazon.com/aws-backup/latest/devguide/restore-testing.html) |

## Videos and training

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS Backup Tutorial for Beginners (2026) \| EC2 Backup & Restore Step-by-Step](https://www.youtube.com/watch?v=NNpIbip8nGE) | Prashanth Nandam | 2026-03 | Follow an independent EC2 backup and restore walkthrough. |
| [AWS Backup Demo: Cross-Account & Cross-Region Backup](https://www.youtube.com/watch?v=dCy7ixko3tE) | Amazon Web Services | 2020-11 | Trace cross-account and cross-Region copy boundaries. |
| [AWS Backup Restore testing Demo \| Amazon Web Services](https://www.youtube.com/watch?v=IiXFN-ka_Ts) | Amazon Web Services | 2025-02 | See how a restore test produces recovery evidence. |
| [AWS re:Invent 2025 - Building resilience against ransomware using AWS Backup (STG412)](https://www.youtube.com/watch?v=ARkahJFwaZQ) | AWS Events | 2025-12 | Study recovery architecture and isolation using AWS Backup. |

### Restore validation and isolated recovery

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS Backup: Learn how to validate & verify your data recovery readiness \| AWS OnAir Los Angeles 2024](https://www.youtube.com/watch?v=FQg9qqplXZg) | AWS Events | 2024-06 | Define the application checks that establish recovery readiness. |
| [AWS Backup logically air-gapped vault demo \| Amazon Web Services](https://www.youtube.com/watch?v=Oncp7awcwj4) | Amazon Web Services | 2025-02 | Trace backup vault boundaries and a separate recovery path. |
| [AWS Backup Multi-party approval for logically air-gapped vaults demo \| Amazon Web Services](https://www.youtube.com/watch?v=ZhitKIyHPms) | Amazon Web Services | 2025-10 | Identify the approval flow and operator responsibilities during recovery. |
| [Don't forget about this when backing up data in AWS](https://www.youtube.com/watch?v=IWHU6pQXJDg) | Sliced Array | 2024-09 | Follow a Terraform-backed restore-testing walkthrough and review what evidence a successful restore produces in a multi-account organization. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| AWS CloudFormation | Review schedule, selected recovery points and restore testing windows independently of the backup plan. | [CloudFormation RestoreTestingPlan](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-backup-restoretestingplan.html) · [CloudFormation RestoreTestingSelection](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-backup-restoretestingselection.html) · [CloudFormation BackupPlan](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-backup-backupplan.html) |
| Terraform AWS provider | Review recovery point selection and resources to restore. Keep restore testing coverage visible independently of backup selection. | [Terraform backup_restore_testing_plan](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/backup_restore_testing_plan) |
| AWS CLI and SDK | Review restore job status, recovery point and validation status. Check the restored application separately before treating the recovery as usable. | [CLI list-restore-jobs](https://docs.aws.amazon.com/cli/latest/reference/backup/list-restore-jobs.html) · [Boto3 backup](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/backup.html) |
| CI/CD or operational review | Compare synthetic backup coverage, recovery point age and end-to-end restore validation. Record the evidence owner and when to clean up restored resources. | [AWS Backup restore testing](https://docs.aws.amazon.com/aws-backup/latest/devguide/restore-testing.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Backup boundary and recovery authority | Separate backup and workload administration. Protect encryption keys, copy permissions and retention controls, and confirm who can restore into the intended account. |
| Retention cost and usable recovery | Evaluate vault retention, storage, copy, restore testing and any temporary workload costs. [Backup pricing](https://aws.amazon.com/backup/pricing/) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Trace a selected resource through a plan, vault, recovery point and restore. | Trace how a selected resource reaches a vault and how a recovery point gets a retention policy. |
| 2 | Run the [readiness model](#evaluate-backup-restore-readiness). | Explain why a successful technical restore can still miss service objectives. |
| 3 | Compare retention, destination access and restore ownership for an isolated backup account. | Identify which account, role and key permissions are required to prove cross-account recovery. |

## Start-here bookmarks

- [Feature availability](https://docs.aws.amazon.com/aws-backup/latest/devguide/backup-feature-availability.html) for scope.
- [Vault Lock](https://docs.aws.amazon.com/aws-backup/latest/devguide/vault-lock.html) for retention.
- [Restore testing](https://docs.aws.amazon.com/aws-backup/latest/devguide/restore-testing.html) for recovery evidence.
