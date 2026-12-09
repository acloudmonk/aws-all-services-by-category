# Amazon Simple Storage Service (S3)

[Storage](README.md) · [Serverless](../serverless/README.md) · [AWS IAM](../security-identity-compliance/aws-iam.md) · [AWS Budgets](../cloud-financial-management/aws-budgets.md) · [Amazon VPC](../networking-content-delivery/amazon-vpc.md)

Amazon S3 stores data as objects in buckets. Use it for reports, backups, static assets, or data lake files that applications access by key. This guide follows a fictional reporting application from storing a CSV to controlling its access and archiving it. No deployment is needed. References reviewed December 9, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [Amazon S3 overview](https://aws.amazon.com/s3/) · [S3 User Guide](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html) · [S3 FAQ](https://aws.amazon.com/s3/faqs/) | Learn the object model, bucket types, consistency, and common use cases. |
| [Getting started with S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/GetStartedWithS3.html) | Read a worked example of buckets and object operations. |
| [S3 pricing](https://aws.amazon.com/s3/pricing/) · [S3 cost optimization](https://aws.amazon.com/s3/cost-optimization/) | Compare storage, requests, retrieval, transitions, and applicable data transfer charges. Account for minimum object sizes, minimum storage durations, and any cost of retaining older versions. |
| [S3 endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/s3.html) | Check regional endpoints, supported capabilities, and current quotas. |
| [S3 API reference](https://docs.aws.amazon.com/AmazonS3/latest/API/Welcome.html) · [AWS CLI s3](https://docs.aws.amazon.com/cli/latest/reference/s3/) · [AWS CLI s3api](https://docs.aws.amazon.com/cli/latest/reference/s3api/) | Compare high-level copy and sync workflows with individual API operations. |

## Topic-wise references

### Foundations

| Topic | What to know |
| --- | --- |
| [Buckets, objects, and keys](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html#CoreConcepts) | A bucket contains objects. An object includes its data and metadata. The key identifies it within the bucket. In a general purpose bucket, a prefix such as `reports/2026/` groups keys by naming convention. |
| [Bucket types](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html#BasicsBucket) | General purpose buckets fit ordinary application objects. Directory buckets can serve latency-sensitive workloads using S3 Express One Zone. Table buckets serve Apache Iceberg tables, and vector buckets store and query vectors. This example uses a general purpose bucket. |
| [Data consistency](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html#ConsistencyModel) | After a successful write or delete, subsequent reads and listings reflect the change. This applies to objects in the source bucket. Replication to another bucket is asynchronous. |
| [S3 Versioning](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Versioning.html) · [Deleting object versions](https://docs.aws.amazon.com/AmazonS3/latest/userguide/DeletingObjectVersions.html) | Overwriting a key can retain the previous version. In a versioning-enabled bucket, an ordinary delete creates a delete marker. Removing a specific version permanently requires a version-specific delete or a noncurrent-version lifecycle rule. |

### Storage classes and retention

| Topic | What to know |
| --- | --- |
| [S3 storage classes](https://docs.aws.amazon.com/AmazonS3/latest/userguide/storage-class-intro.html) | S3 Standard suits frequently accessed data. Consider Standard-IA for predictable, infrequent access and Intelligent-Tiering for changing access patterns. Compare retrieval charges, minimum duration, and AZ requirements when choosing. |
| [Archive access](https://docs.aws.amazon.com/AmazonS3/latest/userguide/restoring-objects.html) | Check the application's retrieval time requirement. Glacier Instant Retrieval provides immediate access. Glacier Flexible Retrieval and Deep Archive generally require a restore before reading the archived object. |
| [Lifecycle transitions](https://docs.aws.amazon.com/AmazonS3/latest/userguide/lifecycle-transition-general-considerations.html) · [Expiration](https://docs.aws.amazon.com/AmazonS3/latest/userguide/lifecycle-expire-general-considerations.html) | A transition changes the storage class. An expiration applies deletion behavior based on versioning state. Review current and noncurrent versions separately. Rules can affect objects already in the bucket, and the default transition behavior excludes objects under 128 KB unless configured otherwise. |

### Application access and data patterns

| Topic | What to learn | References |
| --- | --- | --- |
| Presigned access | Use a short-lived URL for a single operation that the signing principal is allowed to perform. Treat it as bearer access, and check CORS separately for a browser upload. | [Presigned URL behavior](https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-presigned-url.html) · [S3 CORS](https://docs.aws.amazon.com/AmazonS3/latest/userguide/cors.html) |
| Multipart upload | Trace initiation, upload of parts and completion or abort. Pick a checksum strategy and review a lifecycle rule for abandoned uploads. | [Multipart upload overview](https://docs.aws.amazon.com/AmazonS3/latest/userguide/mpuoverview.html) |
| S3 Tables | Use a table bucket when the workload needs managed Apache Iceberg tables. Review catalog and query-engine integration when comparing it with a general-purpose data bucket. | [S3 Tables guide](https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-tables.html) |

### A fictional reporting application

**Verification** Design exercise.

- **Requirements.** Serve frequent reads for 90 days, keep the report private and retain approved versions.
- **Design.** Use a general purpose bucket with versioning, a same-Region gateway endpoint and a prefix-scoped lifecycle rule.
- **Trade-off.** Archival storage lowers long-term storage cost. Readiness depends on acceptable retrieval delay, charges and the team's recovery test.
- **Expected result.** The report is immediately readable while hot, and the older archived report remains recoverable under documented retention and restore policies.

The app writes a 2 MiB CSV at `reports/2026/12/weekly.csv` in a private, versioning-enabled bucket. Reports are read frequently for 90 days. Older reports may take hours to retrieve and remain subject to the team's retention policy.

| Decision | Design |
| --- | --- |
| Store and read the report | An application role grants the required object operations on `reports/*`. Grant bucket-level listing separately if the application needs to discover keys. Review the bucket policy and any endpoint policy alongside the role. |
| Keep the network path private | The workload runs in the private subnets from the VPC lesson and reads a bucket in the same Region. The S3 gateway endpoint route handles eligible S3 traffic. The endpoint provides the route while IAM and S3 policies authorize the request. |
| Encrypt uploads | All new S3 uploads receive server-side encryption. This example can use the default SSE-S3 baseline. Choose SSE-KMS when the team needs KMS key controls, and review key permissions and request costs. |
| Archive and retain | Keep current reports in S3 Standard, then consider transitioning the matching prefix to S3 Glacier Flexible Retrieval after 90 days. Review transition fees, minimum storage duration, and restore costs. Set a separate noncurrent-version retention rule only after the team approves how long old versions must remain recoverable. |

[Using IAM with S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/security_iam_service-with-iam.html) · [S3 gateway endpoint](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-s3.html) · [Default encryption](https://docs.aws.amazon.com/AmazonS3/latest/userguide/UsingServerSideEncryption.html) · [SSE-KMS](https://docs.aws.amazon.com/AmazonS3/latest/userguide/UsingKMSEncryption.html)

### Verify integrity and recovery

- Choose a supported checksum for upload and destination verification. For multipart objects, compare the appropriate checksum type and algorithm. [Upload integrity](https://docs.aws.amazon.com/AmazonS3/latest/userguide/checking-object-integrity-upload.html)
- If replicating, verify source and destination prerequisites, permissions, encryption and observed replication status. Test recovery from the destination before treating it as ready. [Replication requirements](https://docs.aws.amazon.com/AmazonS3/latest/userguide/replication-requirements.html)
- Use [Glacier Direct](amazon-s3-glacier-direct.md) to understand legacy vault migration, [AWS Backup](aws-backup.md) for managed recovery workflows, and [Storage Gateway](aws-storage-gateway.md) for S3-backed file access.

## Development and troubleshooting tools

| Question | First checks and evidence | References |
| --- | --- | --- |
| Why did the app get a 403? | Check the requester, operation, bucket or object ARN, and identity, bucket, and endpoint policies. For SSE-KMS objects, check key usage permissions. Review applicable public-access restrictions and explicit denies. | [Troubleshoot S3 access denied](https://docs.aws.amazon.com/AmazonS3/latest/userguide/troubleshoot-403-errors.html) |
| Why did an object fail to transition? | Check the rule's prefix, object size, age, version state, and transition constraints. Use the documented timing and eligibility rules to distinguish a delay from a mismatch. | [Troubleshoot S3 Lifecycle](https://docs.aws.amazon.com/AmazonS3/latest/userguide/troubleshoot-lifecycle.html) |
| Why is storage usage still growing? | Look for noncurrent versions and incomplete multipart uploads. Use S3 Storage Lens to identify storage trends and review eligible lifecycle actions separately. | [S3 Storage Lens](https://docs.aws.amazon.com/AmazonS3/latest/userguide/storage_lens.html) · [Lifecycle actions](https://docs.aws.amazon.com/AmazonS3/latest/userguide/intro-lifecycle-rules.html) |
| Which object requests were made? | Review which S3 data events were enabled in CloudTrail for the bucket and operation. Use the S3 logging options to choose the evidence needed for an investigation. | [Logging S3 API calls with CloudTrail](https://docs.aws.amazon.com/AmazonS3/latest/userguide/cloudtrail-logging.html) |

## Videos and training

Use console walkthroughs as viewing material. Review current AWS documentation for pricing, defaults, and interface changes.

### Foundations and architecture

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS S3 Tutorial For Beginners](https://www.youtube.com/watch?v=tfU0JEZjcsg) | Be A Better Dev | 2021-10 | Independent introduction to buckets and objects with a console walkthrough. Use current AWS docs for defaults shown in older demos. |
| [Amazon S3 Bucket Creation Tutorial](https://aws.amazon.com/video/watch/5c76e13b7fe/) | Amazon Web Services | 2024-11 | Bucket settings, versioning, and server-side encryption. |
| [AWS re:Invent 2025 - Deep dive on Amazon S3 (STG407)](https://www.youtube.com/watch?v=S4swTRi1i0w) | AWS Events | 2025-12 | Explore current S3 architecture and design. |
| [Optimizing Amazon S3 Storage and Performance](https://aws.amazon.com/video/watch/70d82a08dd0/) | Amazon Web Services | 2024-11 | Storage and performance design considerations. |

### Access, lifecycle and recovery

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Configuring Amazon S3 Access Policies](https://aws.amazon.com/video/watch/140878c424c/) | Amazon Web Services | 2024-11 | Public access controls and policies. |
| [Understanding Amazon S3 Lifecycle Management Policies \| Amazon Web Services](https://www.youtube.com/watch?v=c5PKWc_n2Kc) | Amazon Web Services | 2024-03 | How lifecycle rules govern transitions and retention. |
| [Additional checksum algorithms for Amazon S3 \| Amazon Web Services](https://www.youtube.com/watch?v=Xt6Lv4LrBQE) | Amazon Web Services | 2022-03 | Match upload and validation behavior to the chosen checksum. |
| [How can I set up cross-account replication across my Amazon S3 buckets with Object Lock?](https://www.youtube.com/watch?v=o0rASDZgwXk) | Amazon Web Services | 2026-10 | Review versioning, retention and cross-account considerations. |

### Application, data and infrastructure walkthroughs

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [The Last Amazon S3 Video You'll Need To Watch (Presigned URLs, Multipart Upload)](https://www.youtube.com/watch?v=yAoKmP76oL4) | Milan Jovanović | 2024-09 | Follow an independent multipart upload and presigned URL walkthrough. Identify who creates the URL, which operation it allows, and how the client completes the upload. |
| [AWS S3 Bucket Policies & Versioning: How to Manage Permissions & Protect Data](https://www.youtube.com/watch?v=ux67VD3DFfY) | Analytics Vidhya | 2026-02 | Use a third-party bucket policy and versioning demo to trace who can read the bucket and how an overwrite or delete affects object versions. |
| [Understanding Amazon S3 Tables: Architecture, performance, and integration](https://www.youtube.com/watch?v=e1ypMWSHgsM) | AWS Events | 2025-03 | Trace the storage and catalog integration for Iceberg tables. Compare the table bucket use case with the general purpose bucket in this guide. |
| [Deploy AWS CloudFront with S3 Using Terraform \| Production-Ready CDN Setup 🚀](https://www.youtube.com/watch?v=0c-ndN6e-s4) | Cloud Guru | 2026-01 | Review a Terraform project that pairs S3 and CloudFront. Check the bucket policy and distribution access against the current AWS private-origin guidance. |

[Official S3 video library](https://aws.amazon.com/s3/videos/) · [S3 developer resources](https://aws.amazon.com/s3/resources/)

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| AWS CloudFormation | Trace how infrastructure declares settings such as encryption, versioning, lifecycle, and resource policies. | [CloudFormation S3 bucket resource](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-s3-bucket.html) · [CloudFormation bucket policy](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-s3-bucketpolicy.html) |
| Terraform AWS provider | Review how Terraform models the bucket and its lifecycle rules. | [Terraform AWS S3 bucket resource](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/s3_bucket) · [Terraform lifecycle configuration](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/s3_bucket_lifecycle_configuration) |
| AWS CLI and SDK | Use `get-bucket-lifecycle-configuration` and version-aware reads as separate review inputs. Compare rule scope and expired or retained versions against the intended recovery policy. | [CLI get-bucket-lifecycle-configuration](https://docs.aws.amazon.com/cli/latest/reference/s3api/get-bucket-lifecycle-configuration.html) · [Boto3 S3 reference](https://docs.aws.amazon.com/boto3/latest/reference/services/s3.html) · [S3 API operations](https://docs.aws.amazon.com/AmazonS3/latest/API/API_Operations.html) |
| CI/CD or operational review | Review a synthetic manifest of current versions, noncurrent versions, delete markers and incomplete uploads. Compare the proposed lifecycle rules against retention and restore requirements before approval. | [Lifecycle configuration examples](https://docs.aws.amazon.com/AmazonS3/latest/userguide/lifecycle-configuration-examples.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Bucket access and encryption | Keep the report bucket private with Block Public Access. For new general purpose buckets, Bucket owner enforced Object Ownership disables ACLs by default. Use scoped policies to grant access. Test the design against intended role and endpoint combinations on paper before enforcing a service perimeter. [Block Public Access](https://docs.aws.amazon.com/AmazonS3/latest/userguide/access-control-block-public-access.html) · [Object Ownership](https://docs.aws.amazon.com/AmazonS3/latest/userguide/about-object-ownership.html) |
| Retention, replication and recovery | Use versioning to recover from unintended overwrites. Evaluate Object Lock for write-once retention requirements and replication for requirements involving another bucket or Region. Document who can change retention policies and how a recovery would work. [S3 Object Lock](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lock.html) · [S3 Replication](https://docs.aws.amazon.com/AmazonS3/latest/userguide/replication.html) |
| Lifecycle economics and restore readiness | Review lifecycle costs and recovery expectations together. A lower storage rate can trade against retrieval charges and restore time. Use the workload's access pattern and retention requirements to choose the class. [S3 storage classes](https://docs.aws.amazon.com/AmazonS3/latest/userguide/storage-class-intro.html) · [S3 pricing](https://aws.amazon.com/s3/pricing/) |

## Study plan

| Session | Focus | Suggested activity |
| --- | --- | --- |
| 1 | Buckets, keys, consistency, and versioning | Trace what changes when the report key is overwritten and then deleted. |
| 2 | Authorization, private connectivity, and encryption | Draw the app-to-S3 path and identify the controls that govern network reachability and object access. |
| 3 | Storage classes, lifecycle, and cost | Decide how 90-day reports and older versions should be retained. Explain the trade-off if archived reports must become readable within minutes. |

## Start-here bookmarks

- [S3 User Guide](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html) · [S3 FAQ](https://aws.amazon.com/s3/faqs/)
- [S3 security best practices](https://docs.aws.amazon.com/AmazonS3/latest/userguide/security-best-practices.html) · [S3 gateway endpoint](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-s3.html)
- [Storage classes](https://docs.aws.amazon.com/AmazonS3/latest/userguide/storage-class-intro.html) · [S3 pricing](https://aws.amazon.com/s3/pricing/) · [S3 endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/s3.html)
