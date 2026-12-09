# Amazon S3 Glacier Direct

[Storage](README.md) · [Amazon S3](amazon-s3.md) · [AWS Backup](aws-backup.md)

Amazon S3 Glacier Direct is the original vault-based archival service described in AWS documentation as Amazon Glacier. AWS limits the original service to existing customers. Learn to identify vault and archive records, verify asynchronous retrieval, and plan migration to S3 storage classes.

References reviewed December 9, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [Original Amazon Glacier guide and availability](https://docs.aws.amazon.com/amazonglacier/latest/dev/introduction.html) · [Glacier vault API pricing](https://aws.amazon.com/s3/glacier/pricing/) · [Glacier endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/s3glacier.html) | Confirm eligibility to operate original vaults and check direct vault charges and endpoints. |
| [Initiate Job API](https://docs.aws.amazon.com/amazonglacier/latest/dev/api-initiate-job-post.html) · [AWS CLI Glacier](https://docs.aws.amazon.com/cli/latest/reference/glacier/) · [S3 Glacier storage class FAQs](https://aws.amazon.com/s3/faqs/) | Review the asynchronous inventory or retrieval API and compare the current S3 archive classes for migration. |

## Topic-wise references

| Topic | What to learn | References |
| --- | --- | --- |
| Vaults and archives | Keep a durable catalog mapping business records to vault and archive IDs. Compare it with vault inventory during migration. Inventory generation and archive retrieval are asynchronous operations. | [Original Glacier guide](https://docs.aws.amazon.com/amazonglacier/latest/dev/introduction.html) · [Initiate Job](https://docs.aws.amazon.com/amazonglacier/latest/dev/api-initiate-job-post.html) |
| Retrieval and verification | Select the applicable retrieval option and track job completion. Download the output and verify data integrity before treating it as a usable copy. Estimate retrieval timing, data transfer and temporary storage needed to migrate. | [Downloading an archive](https://docs.aws.amazon.com/amazonglacier/latest/dev/downloading-an-archive.html) · [Pricing](https://aws.amazon.com/s3/glacier/pricing/) |
| Map the retention model | A vault-based archive uses the original API and Vault Lock controls. S3 Glacier classes use S3 bucket and object APIs, with lifecycle and S3 Object Lock available where applicable. Compare retention semantics and restore requirements before migrating. | [Vault Lock](https://docs.aws.amazon.com/amazonglacier/latest/dev/vault-lock.html) · [S3 Glacier classes](https://docs.aws.amazon.com/AmazonS3/latest/userguide/glacier-storage-classes.html) |

### Plan a fictional vault migration

**Verification** Design exercise.

- **Requirements.** Three fictional archives have expected byte counts and checksums. A retention owner must approve any disposal.
- **Design.** Freeze the inventory scope, track each retrieval, copy to an approved S3 destination, compare checksums and run a sample S3 restore when required by its class.
- **Trade-off.** A phased migration controls the amount of staging data and retrieval activity. It also requires a reconciliation interval and a plan for records that fail validation.
- **Expected result.** Two archives are ready for retention review. A checksum mismatch holds the third archive and its source remains protected.

| Archive | Migration evidence | Decision |
| --- | --- | --- |
| demo-01 | Length and checksum match | Eligible for retention review |
| demo-02 | Length and checksum match | Eligible for retention review |
| demo-03 | Checksum differs | Investigate and retry the verified copy |

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| A retrieval has no output yet | Verify job ID, job type, completion state and retrieval option. | [Initiate Job](https://docs.aws.amazon.com/amazonglacier/latest/dev/api-initiate-job-post.html) |
| Business catalog and inventory disagree | Compare inventory generation time and archived IDs, then review missing records manually. | [Original Glacier guide](https://docs.aws.amazon.com/amazonglacier/latest/dev/introduction.html) |
| A locked archive cannot be deleted | Review the applicable retention policy and escalate to the authorized retention owner. | [Vault Lock](https://docs.aws.amazon.com/amazonglacier/latest/dev/vault-lock.html) |

## Videos and training

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS Tutorial - S3 Glacier Series- Part 4 of 8 -Initiate job to retrieve archive inventory of a vault](https://www.youtube.com/watch?v=rqafCLJFQgg) | NamrataHShah | 2019-01 | Follow an older vault inventory job. Use the current legacy guide for status and workflow. |
| [S3 Tutorial: Object and Glacier Vault Lock](https://www.youtube.com/watch?v=olgphvESzJQ) | CloudWolf AWS | 2024-07 | Distinguish Vault Lock from S3 Object Lock in this third-party explanation. |
| [How do I restore a large volume of Amazon S3 objects in Glacier Flexible Retrieval or Deep Archive?](https://www.youtube.com/watch?v=eXcQWqCT1h8) | Amazon Web Services | 2025-08 | Use this S3 object restoration case as a migration comparison. |

Dedicated legacy-vault videos are limited. Use the [original Glacier retrieval guide](https://docs.aws.amazon.com/amazonglacier/latest/dev/downloading-an-archive.html) to validate exact retrieval steps.

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| AWS CloudFormation | Review destination versioning, retention and lifecycle separately from original vault operations. | [CloudFormation S3 Bucket for the migration destination](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-s3-bucket.html) |
| Terraform AWS provider | Review transitions, expiration and retention for the destination S3 bucket. Use the legacy API and retrieval workflow for existing vault archives. | [Terraform s3_bucket_lifecycle_configuration](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/s3_bucket_lifecycle_configuration) |
| AWS CLI and SDK | Poll job status, then plan for GetJobOutput and the appropriate integrity check. Keep vault inventory and archive job IDs in an access-controlled migration ledger. | [CLI describe-job](https://docs.aws.amazon.com/cli/latest/reference/glacier/describe-job.html) · [Boto3 glacier](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/glacier.html) · [CLI get-job-output](https://docs.aws.amazon.com/cli/latest/reference/glacier/get-job-output.html) |
| CI/CD or operational review | Review a fictional vault inventory, retrieval status, archive integrity and target restore result before approving cutover. | [Retrieving original Glacier archives](https://docs.aws.amazon.com/amazonglacier/latest/dev/downloading-an-archive-two-steps.html) · [S3 Glacier classes](https://docs.aws.amazon.com/AmazonS3/latest/userguide/glacier-storage-classes.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Archive integrity and immutability | Scope retrieval and destination-write access. Ensure retention reviews preserve legally required source data and protect temporary retrieval copies. |
| Retrieval time and migration cost | Review legacy API pricing and target S3 storage, request and retrieval costs with applicable hold and exit constraints. [Legacy pricing](https://aws.amazon.com/s3/glacier/pricing/) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Compare a vault archive ID and the key of an S3 object. | Distinguish a vault, archive and inventory job from an S3 bucket, object and restore request. |
| 2 | Walk the [migration example](#plan-a-fictional-vault-migration). | List the evidence required before approval. |
| 3 | Compare the target class's restore workflow with the legacy retrieval job. | Map retrieval status and integrity evidence for both the original archive and its new S3 copy. |

## Start-here bookmarks

- [Original Glacier guidance](https://docs.aws.amazon.com/amazonglacier/latest/dev/introduction.html) for availability and concepts.
- [S3 Glacier storage classes](https://docs.aws.amazon.com/AmazonS3/latest/userguide/glacier-storage-classes.html) for destination choices.
