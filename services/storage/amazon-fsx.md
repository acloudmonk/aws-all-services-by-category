# Amazon FSx

[Storage](README.md) · [Amazon EFS](amazon-efs.md) · [Amazon File Cache](amazon-file-cache.md) · [AWS Backup](aws-backup.md)

Amazon FSx offers several managed file systems with distinct protocols and operating models. Learn to choose an engine from the workload's compatibility, recovery and performance needs.

References reviewed December 9, 2026.

## Official documentation and service essentials

- [FSx selection guide](https://aws.amazon.com/fsx/when-to-choose-fsx/) · [Windows File Server FAQ](https://aws.amazon.com/fsx/windows/faqs/) · [Lustre FAQ](https://aws.amazon.com/fsx/lustre/faqs/) · [ONTAP FAQ](https://aws.amazon.com/fsx/netapp-ontap/faqs/) · [OpenZFS FAQ](https://aws.amazon.com/fsx/openzfs/faqs/) · [Pricing by file system](https://aws.amazon.com/fsx/pricing/)
- [FSx API reference](https://docs.aws.amazon.com/fsx/latest/APIReference/) · [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/fsxn.html)

## Topic-wise references

| File system | Workload considerations |
| --- | --- |
| [FSx for Windows File Server](https://docs.aws.amazon.com/fsx/latest/WindowsGuide/what-is.html) | SMB, Microsoft Active Directory integration and Windows file workloads. Check DNS and directory paths. |
| [FSx for Lustre](https://docs.aws.amazon.com/fsx/latest/LustreGuide/what-is.html) | Parallel high-throughput workloads and supported S3 data repository associations. Review scratch and persistent options. |
| [FSx for NetApp ONTAP](https://docs.aws.amazon.com/fsx/latest/ONTAPGuide/what-is-fsx-ontap.html) | ONTAP features, storage virtual machines and supported NFS, SMB or block workloads. Check protocol and route requirements. |
| [FSx for OpenZFS](https://docs.aws.amazon.com/fsx/latest/OpenZFSGuide/what-is-fsx.html) | Managed OpenZFS for NFS workloads using ZFS capabilities. Check per-engine snapshot and cloning behavior. |

Review the deployment type, failover and client access behavior for the chosen engine. Measure file counts, operation sizes, metadata hot spots and throughput across workload peaks. Verify backup and replication features for the specific file system. [FSx selection guide](https://aws.amazon.com/fsx/when-to-choose-fsx/)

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

| Symptom | Evidence to inspect |
| --- | --- |
| File system responds but mount fails | Check the selected protocol, DNS, directory or export policy, and route. [FSx selection guide](https://aws.amazon.com/fsx/when-to-choose-fsx/) |
| An S3-backed dataset appears incomplete | Check data repository association and import behavior. [Lustre guide](https://docs.aws.amazon.com/fsx/latest/LustreGuide/what-is.html) |
| I/O stalls under parallel load | Compare filesystem and client metrics, metadata activity and provisioned capacity. [Pricing and deployment options](https://aws.amazon.com/fsx/pricing/) |

## Videos and training

### Engine selection

- [Amazon FSX | Amazon FSX for Windows | Amazon FSx Tutorial | Lustre, NetApp ONTAP & OpenZFS](https://www.youtube.com/watch?v=wQJiOnuk0rc) · KnoDAX. Use this independent comparison to place all four engines.

### Engine walkthroughs

- [FSx for Windows Demo: Setting Up and Using Amazon FSx for Windows File Server | AWS For Everyone](https://www.youtube.com/watch?v=MwQpdiF9zbk) · Sahil Mahajan. Follow a Windows and SMB walkthrough.
- [Introduction to Amazon FSx for NetApp ONTAP - Demo](https://www.youtube.com/watch?v=JcKsOUYoJYA) · Amazon Web Services. Trace ONTAP setup and file access.
- [Getting Started with Amazon FSx for OpenZFS - AWS Online Tech Talks](https://www.youtube.com/watch?v=LmnJ5R0VLQc) · AWS Developers. Identify the OpenZFS deployment and file-system capabilities.
- [Configure & use Amazon FSx for Lustre with Amazon EKS Pods](https://www.youtube.com/watch?v=IOT0pZ2c0BE) · Amazon Web Services. Study Lustre mounting and client integration through an EKS example.

## DevOps and infrastructure as code

- Pick engine-specific configuration in [CloudFormation FileSystem](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-fsx-filesystem.html). Review replacements, deletion policies, throughput and directory dependencies.
- Keep mount and restore tests aligned with the client's actual filesystem semantics. Verify file ownership, permissions and data separately.

## Security and enterprise architecture

- Scope protocol access, directory integration and backup permissions per engine. Restrict file shares and administrative paths to approved networks.
- Compare per-engine deployment, storage and throughput charges. Document who owns recovery and restore validation. [Pricing](https://aws.amazon.com/fsx/pricing/)

## Study plan

1. Match the protocol and recovery requirements for each workload in the [selection exercise](#choose-file-systems-for-four-fictional-workloads).
2. Use the [selection guide](https://aws.amazon.com/fsx/when-to-choose-fsx/) to identify a reason to reject an otherwise plausible engine.
3. Define an application-specific acceptance test after restore.

## Start-here bookmarks

- [FSx selection guide](https://aws.amazon.com/fsx/when-to-choose-fsx/) for engine comparison.
- [FSx pricing](https://aws.amazon.com/fsx/pricing/) and [quotas](https://docs.aws.amazon.com/general/latest/gr/fsxn.html) for sizing.
