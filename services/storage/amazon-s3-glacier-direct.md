# Amazon S3 Glacier Direct

[Storage](README.md) · [Amazon S3](amazon-s3.md) · [AWS Backup](aws-backup.md)

Amazon S3 Glacier Direct is the original vault-based archival service described in AWS documentation as Amazon Glacier. AWS limits the original service to existing customers. Learn to identify vault and archive records, verify asynchronous retrieval, and plan migration to S3 storage classes.

References reviewed December 9, 2026.

## Official documentation and service essentials

- [Original Amazon Glacier guide and availability](https://docs.aws.amazon.com/amazonglacier/latest/dev/introduction.html) · [Glacier vault API pricing](https://aws.amazon.com/s3/glacier/pricing/) · [Glacier endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/s3glacier.html)
- [Initiate Job API](https://docs.aws.amazon.com/amazonglacier/latest/dev/api-initiate-job-post.html) · [AWS CLI Glacier](https://docs.aws.amazon.com/cli/latest/reference/glacier/) · [S3 Glacier storage class FAQs](https://aws.amazon.com/s3/faqs/) for S3-based archival choices.

## Topic-wise references

- **Vaults and archives.** Keep a durable catalog mapping business records to vault and archive IDs. Compare it with vault inventory during migration. Inventory generation and archive retrieval are asynchronous operations. [Original Glacier guide](https://docs.aws.amazon.com/amazonglacier/latest/dev/introduction.html) · [Initiate Job](https://docs.aws.amazon.com/amazonglacier/latest/dev/api-initiate-job-post.html)
- **Retrieval and verification.** Select the applicable retrieval option and track job completion. Download the output and verify data integrity before treating it as a usable copy. Estimate retrieval timing, data transfer and temporary storage needed to migrate. [Downloading an archive](https://docs.aws.amazon.com/amazonglacier/latest/dev/downloading-an-archive.html) · [Pricing](https://aws.amazon.com/s3/glacier/pricing/)
- **Map the retention model.** A vault-based archive uses the original API and Vault Lock controls. S3 Glacier classes use S3 bucket and object APIs, with lifecycle and S3 Object Lock available where applicable. Compare retention semantics and restore requirements before migrating. [Vault Lock](https://docs.aws.amazon.com/amazonglacier/latest/dev/vault-lock.html) · [S3 Glacier classes](https://docs.aws.amazon.com/AmazonS3/latest/userguide/glacier-storage-classes.html)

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

| Symptom | Evidence to inspect |
| --- | --- |
| A retrieval has no output yet | Verify job ID, job type, completion state and retrieval option. [Initiate Job](https://docs.aws.amazon.com/amazonglacier/latest/dev/api-initiate-job-post.html) |
| Business catalog and inventory disagree | Compare inventory generation time and archived IDs, then review missing records manually. [Original Glacier guide](https://docs.aws.amazon.com/amazonglacier/latest/dev/introduction.html) |
| A locked archive cannot be deleted | Review the applicable retention policy and escalate to the authorized retention owner. [Vault Lock](https://docs.aws.amazon.com/amazonglacier/latest/dev/vault-lock.html) |

## Videos and training

- [AWS Tutorial - S3 Glacier Series- Part 4 of 8 -Initiate job to retrieve archive inventory of a vault](https://www.youtube.com/watch?v=rqafCLJFQgg) · NamrataHShah. Follow an older vault inventory job. Use the current legacy guide for status and workflow.
- [S3 Tutorial: Object and Glacier Vault Lock](https://www.youtube.com/watch?v=olgphvESzJQ) · CloudWolf AWS. Distinguish Vault Lock from S3 Object Lock in this third-party explanation.
- [How do I restore a large volume of Amazon S3 objects in Glacier Flexible Retrieval or Deep Archive?](https://www.youtube.com/watch?v=eXcQWqCT1h8) · Amazon Web Services. Use this S3 object restoration case as a migration comparison.

Dedicated legacy-vault videos are limited. Use the [original Glacier retrieval guide](https://docs.aws.amazon.com/amazonglacier/latest/dev/downloading-an-archive.html) to validate exact retrieval steps.

## DevOps and infrastructure as code

- Build a migration ledger that records inventory version, archive ID, retrieval job, destination and integrity evidence. Keep the manifest and retry plan reproducible.
- Version the destination bucket retention and lifecycle design. Review the new restore path as a separate milestone. [S3 Glacier classes](https://docs.aws.amazon.com/AmazonS3/latest/userguide/glacier-storage-classes.html)

## Security and enterprise architecture

- Scope retrieval and destination-write access. Ensure retention reviews preserve legally required source data and protect temporary retrieval copies.
- Review legacy API pricing and target S3 storage, request and retrieval costs with applicable hold and exit constraints. [Legacy pricing](https://aws.amazon.com/s3/glacier/pricing/)

## Study plan

1. Compare a vault archive ID and the key of an S3 object.
2. Walk the [migration example](#plan-a-fictional-vault-migration) and list the evidence required before approval.
3. Compare the target class's restore workflow with the legacy retrieval job.

## Start-here bookmarks

- [Original Glacier guidance](https://docs.aws.amazon.com/amazonglacier/latest/dev/introduction.html) for availability and concepts.
- [S3 Glacier storage classes](https://docs.aws.amazon.com/AmazonS3/latest/userguide/glacier-storage-classes.html) for destination choices.
