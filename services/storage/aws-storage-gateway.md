# AWS Storage Gateway

[Storage](README.md) · [Amazon S3](amazon-s3.md) · [Amazon EBS](amazon-ebs.md) · [AWS Backup](aws-backup.md)

AWS Storage Gateway connects on-premises applications to AWS-backed storage interfaces. Learn to choose S3 File Gateway, Volume Gateway or Tape Gateway, and verify what is cached, uploaded or archived.

References reviewed December 9, 2026.

## Official documentation and service essentials

- [Storage Gateway overview](https://aws.amazon.com/storagegateway/) · [FAQ](https://aws.amazon.com/storagegateway/faqs/) · [Pricing](https://aws.amazon.com/storagegateway/pricing/)
- [API reference](https://docs.aws.amazon.com/storagegateway/latest/APIReference/) · [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/sg.html) · [Gateway quotas](https://docs.aws.amazon.com/storagegateway/latest/tgw/resource-gateway-limits.html)

## Topic-wise references

| Gateway | Protocol and data model |
| --- | --- |
| S3 File Gateway | NFS or SMB shares backed by S3 objects and a local cache. Review write completion and how outside S3 changes reach the gateway view. [File gateway guide](https://docs.aws.amazon.com/filegateway/latest/files3/what-is-file-s3.html) |
| Volume Gateway | iSCSI block volumes with cached and stored models. Verify where primary data lives and how snapshot recovery operates. [Volume Gateway concepts](https://docs.aws.amazon.com/storagegateway/latest/vgw/StorageGatewayConcepts.html) |
| Tape Gateway | Virtual tapes for supported backup software with an archival lifecycle. Plan retrieval and test the backup application's catalog. [Tape Gateway concepts](https://docs.aws.amazon.com/storagegateway/latest/tgw/StorageGatewayConcepts.html) |

A client write, a visible destination object, and a verified restore are different milestones. Review cache capacity, WAN throughput and supported interfaces before migrating. [Pricing](https://aws.amazon.com/storagegateway/pricing/)

### Choose a gateway and verify durable delivery

**Verification** Design exercise.

- **Requirements.** A department writes reports to SMB, a legacy host requires iSCSI, and a backup platform expects a tape library.
- **Design.** Choose one gateway family for each interface and identify an end-to-end acceptance signal beyond local connectivity.
- **Trade-off.** An existing protocol can avoid client rewrites. Cache, appliance, networking and recovery ownership become part of the operating model.
- **Expected result.** File Gateway suits the report share, Volume Gateway suits block access and Tape Gateway suits the backup system.

| Workflow | Gateway | Evidence |
| --- | --- | --- |
| Report share | S3 File Gateway | Verify approved object data after the gateway upload completes |
| iSCSI legacy host | Volume Gateway | Verify volume readiness and recover a test filesystem from a snapshot |
| Backup tape | Tape Gateway | Validate catalog and demonstrate a sample restore path |

## Development and troubleshooting tools

| Symptom | Evidence to inspect |
| --- | --- |
| A direct S3 update is absent from a file share | Check the expected cache refresh and the source of truth for writers. [Refresh cache](https://docs.aws.amazon.com/filegateway/latest/files3/refresh-cache.html) |
| File share works and objects arrive late | Check gateway cache, upload status, WAN capacity and access to the bucket. [File share troubleshooting](https://docs.aws.amazon.com/filegateway/latest/files3/troubleshooting-file-share-issues.html) |
| A gateway appears offline | Check appliance health, DNS, connectivity, firewall rules and AWS endpoint access. [Offline troubleshooting](https://repost.aws/knowledge-center/storage-gateway-troubleshoot-offline) |

## Videos and training

- [AWS | Episode 70 | AWS Storage Gateway Overview | Understanding AWS Storage Gateway](https://www.youtube.com/watch?v=Ud7ijj2i8g4) · DGR Uploads. Compare gateway families in a third-party overview.
- [Intro to AWS Storage Gateway | File Gateway](https://www.youtube.com/watch?v=-PgcdDTR9Yc) · StratusGrid. Focus on File Gateway, client access and the S3 path.
- [AWS re:Invent 2020: Get on-premises access to cloud storage in minutes with AWS Storage Gateway](https://www.youtube.com/watch?v=UPswVZ2Qm7U) · AWS Events. Compare hybrid design and connectivity assumptions with the current guides.
- [AWS Storage Gateway: Escape the pain of physical tape management | AWS Public Sector](https://www.youtube.com/watch?v=FgxdJmfKSFs) · AWS Public Sector. Trace virtual tape and restore considerations.

## DevOps and infrastructure as code

- Version gateway type, share or volume definitions, bucket scope and recovery acceptance checks. Review appliance deployment and local disk roles on the actual platform. [API reference](https://docs.aws.amazon.com/storagegateway/latest/APIReference/)
- Observe cache, upload and network signals independently. Preserve an application-level retry, restore and cutover plan.

## Security and enterprise architecture

- Restrict gateway administration and client access to intended networks, and limit AWS role and storage permissions to approved resources.
- Review share authentication, encrypted transport and local appliance access. Model separate AWS storage, request and transfer charges alongside appliance and gateway costs. [Pricing](https://aws.amazon.com/storagegateway/pricing/)

## Study plan

1. Compare file, block and tape interfaces using the [Storage Gateway overview](https://aws.amazon.com/storagegateway/).
2. Work through the [three-client design](#choose-a-gateway-and-verify-durable-delivery) and identify which recovery observation proves each workflow works.
3. Explain what a cache refresh changes when another writer updates S3.

## Start-here bookmarks

- [Storage Gateway overview](https://aws.amazon.com/storagegateway/) for supported gateway guides.
- [Refresh cache](https://docs.aws.amazon.com/filegateway/latest/files3/refresh-cache.html) for File Gateway behavior.
- [Pricing](https://aws.amazon.com/storagegateway/pricing/) for total-cost planning.
