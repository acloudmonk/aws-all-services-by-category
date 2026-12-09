# Amazon FSx

[Storage](README.md) · [Amazon EFS](amazon-efs.md) · [Amazon File Cache](amazon-file-cache.md) · [AWS Backup](aws-backup.md)

Amazon FSx offers several managed file systems with distinct protocols and operating models. Learn to choose an engine from the workload's compatibility, recovery and performance needs.

References reviewed December 9, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [FSx selection guide](https://aws.amazon.com/fsx/when-to-choose-fsx/) · [Windows File Server FAQ](https://aws.amazon.com/fsx/windows/faqs/) · [Lustre FAQ](https://aws.amazon.com/fsx/lustre/faqs/) · [ONTAP FAQ](https://aws.amazon.com/fsx/netapp-ontap/faqs/) · [OpenZFS FAQ](https://aws.amazon.com/fsx/openzfs/faqs/) · [Pricing by file system](https://aws.amazon.com/fsx/pricing/) | Compare the four file-system engines and their protocol, deployment and cost differences. |
| [FSx API reference](https://docs.aws.amazon.com/fsx/latest/APIReference/) · [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/fsxn.html) | Locate engine-specific API fields and check the service endpoints or deployment quotas. |

## Topic-wise references

| File system | Workload considerations |
| --- | --- |
| [FSx for Windows File Server](https://docs.aws.amazon.com/fsx/latest/WindowsGuide/what-is.html) | SMB, Microsoft Active Directory integration and Windows file workloads. Check DNS and directory paths. |
| [FSx for Lustre](https://docs.aws.amazon.com/fsx/latest/LustreGuide/what-is.html) | Parallel high-throughput workloads and supported S3 data repository associations. Review scratch and persistent options. |
| [FSx for NetApp ONTAP](https://docs.aws.amazon.com/fsx/latest/ONTAPGuide/what-is-fsx-ontap.html) | ONTAP features, storage virtual machines and supported NFS, SMB or block workloads. Check protocol and route requirements. |
| [FSx for OpenZFS](https://docs.aws.amazon.com/fsx/latest/OpenZFSGuide/what-is-fsx.html) | Managed OpenZFS for NFS workloads using ZFS capabilities. Check per-engine snapshot and cloning behavior. |

Review the deployment type, failover and client access behavior for the chosen engine. Measure file counts, operation sizes, metadata hot spots and throughput across workload peaks. Verify backup and replication features for the specific file system. [FSx selection guide](https://aws.amazon.com/fsx/when-to-choose-fsx/)

### Validate performance, failover and restore by engine

| Engine | Performance evidence | Recovery acceptance test |
| --- | --- | --- |
| Windows File Server | Compare file-server and storage utilization with SMB client latency. Check throughput capacity before increasing storage size. [Windows performance troubleshooting](https://docs.aws.amazon.com/fsx/latest/WindowsGuide/performance-troubleshooting.html) | For Multi-AZ, verify representative clients reconnect after file-server failover and can read and write. For backup recovery, validate shares, ACLs and directory access on the restored filesystem. [Windows availability and failover](https://docs.aws.amazon.com/fsx/latest/WindowsGuide/high-availability-multiAZ.html) |
| Lustre | Separate metadata pressure from bulk throughput. Identify whether the limiting factor is client concurrency, filesystem throughput or dataset access. [Lustre performance](https://docs.aws.amazon.com/fsx/latest/LustreGuide/performance.html) | Use scratch for reproducible temporary data. For persisted outputs, verify that required files are durable in the chosen filesystem or repository and that the correct recoverable copy is identified. [Lustre deployment options](https://docs.aws.amazon.com/fsx/latest/LustreGuide/using-fsx-lustre.html) |
| NetApp ONTAP | Inspect workload latency and pressure on the storage or throughput resources chosen for the workload. Record which SVM, protocol and endpoints clients use. [ONTAP deployment options](https://docs.aws.amazon.com/fsx/latest/ONTAPGuide/high-availability-AZ.html) | Check the actual client and protocol path during failover. For backup recovery, verify the target system and volume plus client identity, mounts and application state. [ONTAP availability and durability](https://docs.aws.amazon.com/fsx/latest/ONTAPGuide/high-availability-AZ.html) |
| OpenZFS | Measure NFS latency and throughput for representative read and write patterns. Record whether a result came from a warm cache. [OpenZFS User Guide](https://docs.aws.amazon.com/fsx/latest/OpenZFSGuide/what-is-fsx.html) | Review deployment availability, then validate the application's recovered dataset from a volume snapshot or backup as supported. Mount the recovery copy and confirm permissions and data separately. [OpenZFS availability](https://docs.aws.amazon.com/fsx/latest/OpenZFSGuide/availability-durability.html) · [Snapshots](https://docs.aws.amazon.com/fsx/latest/OpenZFSGuide/snapshots-openzfs.html) |

Failover and restore answer different questions. Failover checks continuity during an infrastructure fault. Restore checks whether a known earlier dataset can be read and used. Use the supported backup and restore procedure for the engine and resource type. [AWS Backup FSx restore](https://docs.aws.amazon.com/aws-backup/latest/devguide/restoring-fsx.html)

### Choose file systems for four fictional workloads

**Verification** Design exercise.

- **Requirements.** Match four workload paths to a file system before selecting a deployment type.
- **Design.** Use protocol and compatibility as gates. Then test sizing and recovery design for finalists.
- **Trade-off.** A single storage standard simplifies procurement, but engine-specific protocol and recovery requirements may justify different choices.
- **Expected result.** Map each workload to one candidate and name the first preflight check.

| Workload | First candidate | Preflight |
| --- | --- | --- |
| Windows department SMB shares | Windows File Server | Directory and DNS connectivity |
| Linux compute with a parallel dataset and S3 input | Lustre | Client support, parallel throughput and association behavior |
| Existing ONTAP workflows and shared protocols | NetApp ONTAP | SVM, protocol and route choices |
| NFS workflow with OpenZFS snapshots | OpenZFS | Mount support and snapshot/clone behavior |

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| File system responds but mount fails | Check the selected protocol, DNS, directory or export policy, and route. | [FSx selection guide](https://aws.amazon.com/fsx/when-to-choose-fsx/) |
| An S3-backed dataset appears incomplete | Check data repository association and import behavior. | [Lustre guide](https://docs.aws.amazon.com/fsx/latest/LustreGuide/what-is.html) |
| I/O stalls under parallel load | Compare filesystem and client metrics, metadata activity and provisioned capacity. | [Pricing and deployment options](https://aws.amazon.com/fsx/pricing/) |

## Videos and training

### Engine selection

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Amazon FSX \| Amazon FSX for Windows \|  Amazon FSx Tutorial \|  Lustre, NetApp ONTAP & OpenZFS](https://www.youtube.com/watch?v=wQJiOnuk0rc) | KnoDAX | 2025-04 | Use this independent comparison to place all four engines. |

### Engine walkthroughs

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [FSx for Windows Demo: Setting Up and Using Amazon FSx for Windows File Server \| AWS For Everyone](https://www.youtube.com/watch?v=MwQpdiF9zbk) | Sahil Mahajan | 2024-07 | Follow a Windows and SMB walkthrough. |
| [Introduction to Amazon FSx for NetApp ONTAP - Demo \| Amazon Web Services](https://www.youtube.com/watch?v=JcKsOUYoJYA) | Amazon Web Services | 2021-09 | Trace ONTAP setup and file access. |
| [Getting Started with Amazon FSx for OpenZFS - AWS Online Tech Talks](https://www.youtube.com/watch?v=LmnJ5R0VLQc) | AWS Developers | 2022-04 | Identify the OpenZFS deployment and file-system capabilities. |
| [Configure & use Amazon FSx for Lustre with Amazon EKS Pods \| Amazon Web Services](https://www.youtube.com/watch?v=IOT0pZ2c0BE) | Amazon Web Services | 2025-07 | Study Lustre mounting and client integration through an EKS example. |

### Persistence and recovery scenarios

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Amazon FSx for Lustre: Persistent Storage Overview](https://www.youtube.com/watch?v=ttCAqwnN_Qo) | AWS Events | 2020-04 | Compare persistent Lustre with scratch for workload and data-lifetime decisions. |
| [Back up databases on AWS in seconds, restore in minutes with Amazon FSx for NetApp ONTAP](https://www.youtube.com/watch?v=ohU4lDRuB6M) | NetApp Cloud | 2026-01 | Study a vendor demonstration of database backup and recovery with ONTAP. Treat its speeds as scenario-specific. |

Use the engine-specific guides above for current snapshot, failover and restore support.

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| AWS CloudFormation | Review engine-specific deployment and replacement options, networking, throughput and directory dependencies. | [CloudFormation FileSystem](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-fsx-filesystem.html) |
| Terraform AWS provider | For a Lustre deployment, compare deployment type, throughput and repository choices. Use the matching provider resource for a different FSx engine. | [Terraform fsx_lustre_file_system](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/fsx_lustre_file_system) |
| AWS CLI and SDK | Read the engine, deployment type and lifecycle. Verify repository association or engine-specific configuration separately when checking a failed mount or restore. | [CLI describe-file-systems](https://docs.aws.amazon.com/cli/latest/reference/fsx/describe-file-systems.html) · [Boto3 fsx](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/fsx.html) |
| CI/CD or operational review | Review restored file ownership, permissions, representative reads and writes, and client protocol compatibility. Use an application readiness check before shifting traffic. | [Amazon FSx file-system selection](https://aws.amazon.com/fsx/when-to-choose-fsx/) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Filesystem identity and administrators | Scope protocol access, directory integration and backup permissions per engine. Restrict file shares and administrative paths to approved networks. |
| Resilience, performance and backup costs | Compare per-engine deployment, storage and throughput charges. Document who owns recovery and restore validation. [Pricing](https://aws.amazon.com/fsx/pricing/) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Match the protocol and recovery requirements for each workload in the [selection exercise](#choose-file-systems-for-four-fictional-workloads). | Match each application’s protocol and data lifetime needs to a supported FSx engine. |
| 2 | Use the [selection guide](https://aws.amazon.com/fsx/when-to-choose-fsx/). | Identify a reason to reject an otherwise plausible engine. |
| 3 | Define an application-specific acceptance test after restore. | Set a measurable restore acceptance criterion for client compatibility, permissions and application data. |

## Start-here bookmarks

- [FSx selection guide](https://aws.amazon.com/fsx/when-to-choose-fsx/) for engine comparison.
- [FSx pricing](https://aws.amazon.com/fsx/pricing/) and [quotas](https://docs.aws.amazon.com/general/latest/gr/fsxn.html) for sizing.
