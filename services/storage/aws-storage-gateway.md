# AWS Storage Gateway

[Storage](README.md) · [Amazon S3](amazon-s3.md) · [Amazon EBS](amazon-ebs.md) · [AWS Backup](aws-backup.md)

AWS Storage Gateway connects on-premises applications to AWS-backed storage interfaces. Learn to choose S3 File Gateway, Volume Gateway or Tape Gateway, and verify what is cached, uploaded or archived.

References reviewed December 9, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [Storage Gateway overview](https://aws.amazon.com/storagegateway/) · [FAQ](https://aws.amazon.com/storagegateway/faqs/) · [Pricing](https://aws.amazon.com/storagegateway/pricing/) | Compare file, block and tape gateway use cases and the charges for underlying AWS services. |
| [API reference](https://docs.aws.amazon.com/storagegateway/latest/APIReference/) · [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/sg.html) · [Gateway quotas](https://docs.aws.amazon.com/storagegateway/latest/tgw/resource-gateway-limits.html) | Find gateway and share operations. Check endpoint and resource limits for the selected gateway family. |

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

### Verify an upload, volume recovery and tape restore

1. **File Gateway.** Obtain a stable list of reports accepted by the source. Wait for applicable upload-completion evidence, then reconcile expected objects and their checksums in S3. `NotifyWhenUploaded` provides an upload checkpoint for files written up to the request. A cache refresh is the separate path for exposing objects changed directly in S3 to the gateway's file listing. [NotifyWhenUploaded](https://docs.aws.amazon.com/storagegateway/latest/APIReference/API_NotifyWhenUploaded.html) · [Refresh cache](https://docs.aws.amazon.com/filegateway/latest/files3/refresh-cache.html)
2. **Volume Gateway.** For the iSCSI host, choose cached or stored volumes based on where primary data must live and how recovery will work. Select a completed recovery point and create a separate volume from the snapshot for verification. Connect an approved recovery host, confirm filesystem consistency, then check a known application record. Preserve the original until the recovery owner signs off. [Volume Gateway data model](https://docs.aws.amazon.com/storagegateway/latest/vgw/StorageGatewayConcepts.html) · [Create a volume](https://docs.aws.amazon.com/storagegateway/latest/vgw/GettingStartedCreateVolumes.html) · [Volume status](https://docs.aws.amazon.com/storagegateway/latest/vgw/StorageVolumeStatuses.html)
3. **Tape Gateway.** Record the needed tape and backup job in the backup application's catalog. Follow the archive retrieval workflow, wait for the tape to be available to the selected gateway and recover a known file through the backup application. Measure the complete restore path, including waiting for the tape. [Retrieve archived tapes](https://docs.aws.amazon.com/storagegateway/latest/tgw/retrieving-archived-tapes-vtl.html)

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| A direct S3 update is absent from a file share | Check the expected cache refresh and the source of truth for writers. | [Refresh cache](https://docs.aws.amazon.com/filegateway/latest/files3/refresh-cache.html) |
| File share works and objects arrive late | Check gateway cache, upload status, WAN capacity and access to the bucket. | [File share troubleshooting](https://docs.aws.amazon.com/filegateway/latest/files3/troubleshooting-file-share-issues.html) |
| A gateway appears offline | Check appliance health, DNS, connectivity, firewall rules and AWS endpoint access. | [Offline troubleshooting](https://repost.aws/knowledge-center/storage-gateway-troubleshoot-offline) |

## Videos and training

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS \| Episode 70 \| AWS Storage Gateway Overview \| Understanding AWS Storage Gateway](https://www.youtube.com/watch?v=Ud7ijj2i8g4) | DGR Uploads | 2025-05 | Compare gateway families in a third-party overview. |
| [Intro to AWS Storage Gateway \| File Gateway](https://www.youtube.com/watch?v=-PgcdDTR9Yc) | StratusGrid | 2024-07 | Focus on File Gateway, client access and the S3 path. |
| [AWS re:Invent 2020: Get on-premises access to cloud storage in minutes with AWS Storage Gateway](https://www.youtube.com/watch?v=UPswVZ2Qm7U) | AWS Events | 2021-02 | Compare hybrid design and connectivity assumptions with the current guides. |
| [AWS Storage Gateway: Escape the pain of physical tape management \| AWS Public Sector](https://www.youtube.com/watch?v=FgxdJmfKSFs) | AWS Public Sector | 2020-07 | Trace virtual tape and restore considerations. |

### Volume and tape workflows

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [What Is Volume Gateway \| AWS Storage](https://www.youtube.com/watch?v=D6TO4EMBYIw) | ClouDolus | 2024-07 | Compare Volume Gateway with the file and tape models through a third-party overview. |
| [Getting Started with Gateway-Cached volumes on AWS Storage Gateway](https://www.youtube.com/watch?v=Bb8nk0oWJbU) | Amazon Web Services | 2012-10 | Follow cached iSCSI volume setup. Consult the current guide for appliance and console requirements. |
| [Switch From Tape to Cloud Backups – AWS Storage Gateway - AWS Tech Tips](https://www.youtube.com/watch?v=8BzSz6BSfc4) | Amazon Web Services | 2018-02 | Trace the tape workflow from backup software to cloud-backed storage. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| AWS CloudFormation | Review the bucket KMS, ownership, lifecycle and permissions separately from activating the gateway and configuring the share through Storage Gateway. | [CloudFormation S3 Bucket for File Gateway](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-s3-bucket.html) |
| Terraform AWS provider | Review client access, role and bucket path. Keep appliance activation and cached disk ownership explicit. | [Terraform storagegateway_nfs_file_share](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/storagegateway_nfs_file_share) |
| AWS CLI and SDK | Review share status, cache settings and bucket location with the file or appliance owner. Compare upload backlog with observed application writes and direct S3 changes. | [CLI describe-nfs-file-shares](https://docs.aws.amazon.com/cli/latest/reference/storagegateway/describe-nfs-file-shares.html) · [Boto3 storagegateway](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/storagegateway.html) · [API reference](https://docs.aws.amazon.com/storagegateway/latest/APIReference/) |
| CI/CD or operational review | Use fictional local writes and independent S3 changes to review upload visibility, cache refresh timing, application retries and restore acceptance. | [S3 File Gateway cache refresh](https://docs.aws.amazon.com/filegateway/latest/files3/refresh-cache.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Gateway, share and bucket permissions | Restrict gateway administration and client access to intended networks, and limit AWS role and storage permissions to approved resources. |
| Cache and upload evidence | Review share authentication, encrypted transport and local appliance access. Model separate AWS storage, request and transfer charges alongside appliance and gateway costs. [Pricing](https://aws.amazon.com/storagegateway/pricing/) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Compare file, block and tape interfaces using the [Storage Gateway overview](https://aws.amazon.com/storagegateway/). | Match the client access protocol and recovery medium to S3 File Gateway, Volume Gateway or Tape Gateway. |
| 2 | Work through the [three-client design](#choose-a-gateway-and-verify-durable-delivery). | Identify which recovery observation proves each workflow works. |
| 3 | Explain what a cache refresh changes when another writer updates S3. | Distinguish a refresh of the file view from upload completion and prove that the intended object is durable. |

## Start-here bookmarks

- [Storage Gateway overview](https://aws.amazon.com/storagegateway/) for supported gateway guides.
- [Refresh cache](https://docs.aws.amazon.com/filegateway/latest/files3/refresh-cache.html) for File Gateway behavior.
- [Pricing](https://aws.amazon.com/storagegateway/pricing/) for total-cost planning.
