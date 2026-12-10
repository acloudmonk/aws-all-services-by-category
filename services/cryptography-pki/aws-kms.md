# AWS Key Management Service (KMS)

[Cryptography & PKI](README.md) · [AWS Identity and Access Management](../security-identity-compliance/aws-iam.md) · [Amazon S3](../storage/amazon-s3.md) · [AWS Crypto Tools](aws-crypto-tools.md) · [AWS CloudHSM](aws-cloudhsm.md)

AWS KMS provides centrally controlled cryptographic keys for applications and integrated services. Design an encryption and authorization boundary, then plan rotation, recovery and cost. References reviewed December 8, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [User guide](https://docs.aws.amazon.com/kms/latest/developerguide/overview.html) | Review the service model and supported workflows. |
| [Official FAQ](https://aws.amazon.com/kms/faqs/) | Check common questions and product scope. |
| [Pricing](https://aws.amazon.com/kms/pricing/) | Review billable use and related costs. |
| [API reference](https://docs.aws.amazon.com/kms/latest/APIReference/Welcome.html) | Review the operations and configuration options. |
| [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/kms.html) | Check regional endpoints and service limits. |
| [Getting started](https://docs.aws.amazon.com/kms/latest/developerguide/create-keys.html) | Review the prerequisites and first supported workflow. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Key types, material and aliases](https://docs.aws.amazon.com/kms/latest/developerguide/concepts.html) | Choose the ownership, key spec and use before deployment. A symmetric encryption key and an asymmetric signing key have different interfaces. An alias is a changeable name. Record the key identity used to protect existing data before repointing an alias. |
| [Envelope encryption and service integration](https://docs.aws.amazon.com/kms/latest/developerguide/kms-cryptography.html) | Use a data key to encrypt the payload, and store its encrypted copy with the ciphertext. KMS protects that data key under a KMS key. An AWS integration such as S3 SSE-KMS performs part of this work on the application's behalf, so review the integration's documented permissions. |
| [Key policy, IAM and grants](https://docs.aws.amazon.com/kms/latest/developerguide/control-access.html) | Start with the key policy, then trace the caller's IAM permissions, any relevant grant and explicit denies. Cross-account use needs authorization on both sides. Give administrative changes and routine cryptographic usage to separate principals. |
| [Encryption context and service restrictions](https://docs.aws.amazon.com/kms/latest/developerguide/encrypt_context.html) | Treat context as authenticated metadata for supported symmetric operations. Reuse the original context on decrypt, and exclude secrets because the context may appear in logs. Inspect the integration's actual context before using policy conditions such as allowlisted context or kms:ViaService. |
| [Rotation and recovery](https://docs.aws.amazon.com/kms/latest/developerguide/rotate-keys.html) | Check whether the key is eligible for automatic or on-demand rotation. Rotating supported key material preserves the key identity and the ability to read existing data. Moving to another key identity requires a plan for old ciphertext and aliases. |
| [Multi-Region keys and availability](https://docs.aws.amazon.com/kms/latest/developerguide/multi-region-keys-overview.html) | Choose multi-Region keys only when the workload needs related key material across Regions. Set permissions and aliases for each Regional key and review what the integrated service actually replicates, rewraps or decrypts. |
| [Audit and spend](https://docs.aws.amazon.com/kms/latest/developerguide/logging-using-cloudtrail.html) | Use CloudTrail and service telemetry to identify the caller, Region, key and operation. Estimate usage from key allocation, cryptographic call volume and retries. Evaluate S3 Bucket Keys with the corresponding encryption-context and request-volume changes. |

### Separate roles for an encrypted checkout export

**Design exercise** using fictional inputs.

A fictional checkout exporter writes small CSV objects to an S3 checkout prefix using a customer managed KMS key. An approved reporting role reads that prefix. The deployment has no multipart uploads or cross-account access in the sample.

Permit the exporter to write to the prefix and use the key for the write path. Give the reporting role read access and the required decrypt permission. Keep the key administrator's management actions separate and review who could change key policy. Verify the object ARN context for this fixture with S3 Bucket Keys disabled.

A single key is simpler to operate and creates a shared access and disablement boundary. Separate keys suit datasets with different owners or recovery targets. Turning on a Bucket Key changes the context used by S3 and can reduce calls to KMS.

| Fictional request | Required S3 authorization | Required KMS authorization | Expected result |
| --- | --- | --- | --- |
| Export role uploads a small object to the checkout prefix. | `s3:PutObject` on the object. | `kms:GenerateDataKey` through the approved S3 path and key policy. | Allowed. |
| Report role reads that object. | `s3:GetObject` on the object. | `kms:Decrypt` through the approved S3 path and key policy. | Allowed. |
| Report role attempts a write. | No write authorization. | No writer permission for the key. | Denied. |
| Export role writes outside the checkout prefix. | The intended role scope excludes the alternate prefix. | A separate context condition can reinforce the boundary. | Denied. |
| Report role reads the object after the KMS key is disabled. | Read permission still exists for the object. | The key cannot perform the required decrypt operation. | Denied. |

Review this matrix as a design fixture. The AWS documents show that SSE-KMS uploads using multipart commands require both data-key generation and decrypt permissions. S3 Bucket Keys change the default context from the object ARN to the bucket ARN, so preserve prefix permissions at S3 and review any object-level context conditions before enabling a Bucket Key. [SSE-KMS requirements](https://docs.aws.amazon.com/AmazonS3/latest/userguide/UsingKMSEncryption.html) · [S3 Bucket Keys](https://docs.aws.amazon.com/AmazonS3/latest/userguide/bucket-key.html)

The exporter can write and cannot read the sample data. The reporting role can read and cannot write it. The role mismatch, wrong prefix and a disabled key each fail for distinct reasons.

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| S3 upload is denied | Check the S3 write policy and the KMS key policy and caller scope. Confirm the configured key and Region and whether the operation also requires decrypt, for example multipart upload. | [AWS guidance](https://docs.aws.amazon.com/AmazonS3/latest/userguide/UsingKMSEncryption.html) |
| Reader can access the prefix but still sees AccessDenied | Inspect CloudTrail for the KMS request and the service or caller involved. Confirm key state, required decrypt permissions and any condition on the actual encryption context. | [AWS guidance](https://docs.aws.amazon.com/kms/latest/developerguide/conditions-kms.html) |
| Latency and throttles rise together | Compare the account and Region quota, retry counts and usage for other workloads using the same operations. Review integrations, object access patterns and Bucket Keys alongside spend. | [AWS guidance](https://docs.aws.amazon.com/kms/latest/developerguide/requests-per-second.html) |

## Videos and training

Review the current KMS guide when comparing imported key material, rotation eligibility, and S3 Bucket Key behavior. Some videos use earlier console navigation.

### Foundations

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS re:Invent 2025 - KMS over the decade: How architecture evolved to earn customer trust-SEC218](https://www.youtube.com/watch?v=zW88_RNxNvw) | AWS Events | 2025-12 | Understand how the service architecture and trust boundaries evolved. |
| [AWS Key Management Service (KMS) - SCS-C03](https://www.youtube.com/watch?v=tMli9FZBfYg) | Cybr | 2026-02 | Review key types, management choices and common use cases from an independent creator. |

### Topic deep dives

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS Envelope Encryption Explained \| Data Encryption Keys (DEK) & KMS](https://www.youtube.com/watch?v=OPCzAwY3Wj4) | CloudWolf AWS | 2025-08 | Trace envelope encryption and the data encryption key lifecycle. |
| [Flexible automatic key rotation with AWS Key Management Service \| Amazon Web Services](https://www.youtube.com/watch?v=CNhH1q0wNAg) | Amazon Web Services | 2024-05 | Follow the configuration and review of supported automatic rotation. |
| [AWS Key Management Service: Multi-Region Keys \| Amazon Web Services](https://www.youtube.com/watch?v=igikgFCd48g) | Amazon Web Services | 2022-04 | Compare how multi-Region keys relate to recovery design. |
| [How can I allow all accounts in AWS Organizations to use an AWS KMS key in my account?](https://www.youtube.com/watch?v=plRZzjD_CB0) | Amazon Web Services | 2025-12 | Trace an organization-scoped KMS key policy and review the required caller permissions. |
| [Monitoring keys and encryption - SCS-C03](https://www.youtube.com/watch?v=FN3AIFeVtuo) | Cybr | 2026-02 | Identify the evidence that monitoring should capture when key usage changes. |
| [How do I import my keys into AWS Key Management Service?](https://www.youtube.com/watch?v=cDelS86o55I) | Amazon Web Services | 2023-05 | Review the imported-key lifecycle and expiry considerations. |

### Architecture and project walkthroughs

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [S3 Bucket Access with Custom KMS](https://aws.amazon.com/video/watch/2a469bce7b3/) | Amazon Web Services | 2025-08 | Follow an S3 and customer-managed KMS key access example and compare both permission layers. |
| [Encrypting Data at Rest by Using AWS KMS and Auditing Key Usage with AWS CloudTrail](https://www.youtube.com/watch?v=-ETLWaI0wPE) | Deniz Yilmaz | 2023-05 | Connect data-at-rest encryption with audit evidence in CloudTrail. |
| [AWS KMS Crash Course for Developers \| SDKs, Envelope Encryption & Real Projects](https://www.youtube.com/watch?v=gMB-NKNilQU) | TrickSumo | 2025-07 | Compare several application encryption paths and how a caller reaches KMS. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| AWS CloudFormation | Review key use, key policy, rotation and deletion settings before creating or replacing automation. Record allowed callers and keep fixture tests for existing ciphertext and policy changes. Use a separate change review for disablement or deletion. | [CloudFormation KMS Key](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-kms-key.html) |
| Terraform AWS provider | Review policy, key usage, rotation and deletion protection. Confirm dependent resources can decrypt data as expected. | [Terraform kms_key](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/kms_key) |
| AWS CLI and SDK | Inspect the request and response for `describe-key`. Compare service state and identifiers with those expected in the worked example. | [CLI describe-key](https://docs.aws.amazon.com/cli/latest/reference/kms/describe-key.html) · [Boto3 kms](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/kms.html) |
| CI/CD or operational review | Use the worked example to define the expected result and the evidence required before approving a configuration change. Review the rollback or handoff where applicable. | [CloudFormation KMS Key](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-kms-key.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Security and operational ownership | Assign owners for policy changes, recovery, and CloudTrail retention. Review grant lifetime and any ability to change policies or schedule deletion. Recover or rewrap protected data before retiring a key that still protects it. [KMS least-privilege guidance](https://docs.aws.amazon.com/kms/latest/developerguide/least-privilege.html) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Read and map the core concepts | Diagram the application, S3 and KMS authorization checks for one write and one read. |
| 2 | Work through the example | Trace a denied request and identify which layer produced it. |
| 3 | Check operational evidence | Plan rotation, restore into another Region where required, and key retirement for the stored exports. |

## Start-here bookmarks

- [Overview](https://docs.aws.amazon.com/kms/latest/developerguide/overview.html) to identify the service's responsibilities.
- [Key types, material and aliases](https://docs.aws.amazon.com/kms/latest/developerguide/concepts.html) for the first architecture decision.
- [Audit and spend](https://docs.aws.amazon.com/kms/latest/developerguide/logging-using-cloudtrail.html) for an operating or integration concern to review next.
