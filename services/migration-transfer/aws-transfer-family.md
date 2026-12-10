# AWS Transfer Family

[Migration & Transfer](README.md) · [AWS DataSync](aws-datasync.md) · [Amazon S3](../storage/amazon-s3.md) · [AWS Identity and Access Management](../security-identity-compliance/aws-iam.md) · [AWS KMS](../cryptography-pki/aws-kms.md)

AWS Transfer Family provides managed file-exchange endpoints and workflows. Choose a protocol, connect the right external identity to scoped storage, and operate the post-upload path. References reviewed December 9, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [User guide](https://docs.aws.amazon.com/transfer/latest/userguide/what-is-aws-transfer-family.html) | Read the core service model and supported workflows. |
| [Official FAQ](https://aws.amazon.com/aws-transfer-family/faqs/) | Check common questions, scope and availability. |
| [Pricing](https://aws.amazon.com/aws-transfer-family/pricing/) | Review billable usage and costs of related services. |
| [API reference](https://docs.aws.amazon.com/transfer/latest/APIReference/Welcome.html) | Review operations and supported configuration. |
| [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/transfer-service.html) | Check regional endpoints and applicable limits. |
| [Getting started](https://docs.aws.amazon.com/transfer/latest/userguide/sftp-for-transfer-family.html) | Walk through the prerequisites and initial workflow. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Servers, managed web applications and connectors](https://docs.aws.amazon.com/transfer/latest/userguide/what-is-aws-transfer-family.html) | Start with who connects and who initiates transfer. Compare partner-initiated file sessions, approved browser exchange, and an outbound SFTP connector. Review endpoint support and network placement for each path. |
| [Protocols and partners](https://docs.aws.amazon.com/transfer/latest/userguide/as2-for-transfer-family.html) | Use the protocol and security requirements in the partner contract. Compare ordinary SFTP exchanges with an AS2 message flow that has separate certificates, partner profiles, and acknowledgments. |
| [Identity and storage permissions](https://docs.aws.amazon.com/transfer/latest/userguide/service-managed-users.html) | Choose a supported identity provider and storage backend. Separate account authentication, directory mapping, and access to S3 or EFS. Check role or UID and GID permissions as appropriate. |
| [Logical directories and isolation](https://docs.aws.amazon.com/transfer/latest/userguide/implement-log-dirs.html) | Map the user-visible location to an approved backend path and scope the underlying storage policy independently. Test both permitted and denied paths with representative partner identities. |
| [Post-upload workflows](https://docs.aws.amazon.com/transfer/latest/userguide/transfer-workflows.html) | Choose what should happen after complete and partial uploads. Treat file processing as retryable and record the partner, object version or delivery ID, workflow outcome, and quarantine decisions. |
| [Observability and operations](https://docs.aws.amazon.com/transfer/latest/userguide/structured-logging.html) | Correlate protocol and storage events with workflow attempts. Review endpoint and request costs, retries, and which team owns key rotation, partner onboarding, and incident response. |
| [Connector and web app operations](https://docs.aws.amazon.com/transfer/latest/userguide/creating-connectors.html) | For outbound SFTP, track the remote lifecycle and failure evidence of the connector. For browser access, review [Transfer Family web apps](https://docs.aws.amazon.com/transfer/latest/userguide/web-app.html) separately from server-side SFTP identity and workflows. |

### Accept partner checkout files in a fictional intake process

**Design exercise** using fictional inputs.

Partner A and Partner B need isolated SFTP intake areas. Partner A retries one upload with the same approved delivery ID. Both deliveries are reviewed before downstream use.

Use service-managed SFTP users in the design and map each user to a separate incoming prefix. Restrict the underlying role, record a complete upload by delivery ID, and route invalid or partial files for review.

A managed endpoint removes host operation, while identity lifecycle, storage permissions, and workflow failures still need owners. Reusing partner identities or prefixes makes access review and replay harder.

| Incoming case | Intake path | Expected processing result |
| --- | --- | --- |
| Partner A submits `delivery-a-41`. | Partner A's scoped incoming path. | One validation record. |
| Partner A retries with the same delivery ID and same content. | Same incoming path and logical identity. | Reconcile the prior delivery. |
| Partner A tries Partner B's directory. | Outside its logical and underlying storage scope. | Deny access and retain a diagnostic event. |
| Partner B disconnects mid-upload. | Detect a partial upload where configured. | Hold that file for retry or review. |

Treat a retry with the same ID but different content as a conflict until the partner owner confirms which payload is valid.

Partner A can submit to its own prefix and its retry creates one logical processing record. An attempt to enter Partner B's path fails. A partial file stays out of the approved downstream feed.

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| Partner cannot authenticate | Check protocol, endpoint reachability, user status, public-key match or identity-provider response, and whether the partner verified the expected server host key. | [AWS guidance](https://docs.aws.amazon.com/transfer/latest/userguide/service-managed-users.html) |
| Authentication succeeds and listing or upload fails | Inspect logical directory mapping and effective storage access. Verify the S3 role or EFS permissions and the encryption key policy where applicable. | [AWS guidance](https://docs.aws.amazon.com/transfer/latest/userguide/implement-log-dirs.html) |
| Upload arrives but downstream data is missing | Check complete versus partial upload status, workflow logs, validation and retry outcomes. Compare delivery ID with the latest approved processing record before replay. | [AWS guidance](https://docs.aws.amazon.com/transfer/latest/userguide/transfer-workflows.html) |

## Videos and training

Use public recordings as viewing material. Review the official documentation for current options and availability.

The recordings cover distinct server, connector and web app flows. Check the current protocol, endpoint and prerequisite details for each one.

### Foundations

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS Transfer Family Explained \| Secure File Transfers to AWS (SFTP, AS2, FTPS, FTP)](https://www.youtube.com/watch?v=DT0JkCHNqkU) | Everything at Cloud ☁️ | 2025-12 | Compare partner workflows by protocol and identify the differences between file transfer and AS2 messaging. |

### Topic deep dives

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS Transfer Family Managed Workflows Demo \| Amazon Web Services](https://www.youtube.com/watch?v=t-iNqCRospw) | Amazon Web Services | 2021-09 | Follow a managed post-upload workflow and check where to handle failures or retries. |
| [AWS Transfer Family: SFTP connectors \| Amazon Web Services](https://www.youtube.com/watch?v=Gm-FMGrVpAg) | Amazon Web Services | 2023-07 | Review a connector that initiates requests to a remote SFTP server. |
| [How to create AWS Transfer Family web app inside Amazon VPC \| Amazon Web Services](https://www.youtube.com/watch?v=Zoa3j4Oo0_Y) | Amazon Web Services | 2026-05 | Review network and access configuration for a Transfer Family web app in a VPC. |

### Architecture and project walkthroughs

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS Transfer Family Tutorial \| Build an SFTP Server Backed by Amazon S3](https://www.youtube.com/watch?v=L32mHW9a9GE) | vCloudBitsBytes | 2026-07 | Follow a scoped SFTP endpoint backed by S3. Compare identity setup with the folder's partner-role fixture. |
| [AWS re:Invent 2025 - Modern SFTP: Deploy AWS Transfer Family, Identity, and Automation (STG419)](https://www.youtube.com/watch?v=qwOob9s3kaI) | AWS Events | 2025-12 | Trace a production-style SFTP deployment with identity and automation boundaries. |
| [Getting started with AWS Transfer Family Web App \| Amazon Web Services](https://www.youtube.com/watch?v=Ie9M0qBGrCE) | Amazon Web Services | 2025-04 | Follow the browser-based web app workflow and compare it with a protocol client. |
| [Modernize Managed File Transfer with AWS](https://aws.amazon.com/video/watch/8cbda5ac379/) | Amazon Web Services | 2024-11 | Review a larger managed file-transfer architecture and ownership of operational controls. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| AWS CloudFormation | Version endpoint mode, identity configuration, storage path mapping and workflow rules together. Test allowed and denied paths before enabling a partner and handle host-key changes as a managed rollout. | [CloudFormation Transfer Server](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-transfer-server.html) |
| Terraform AWS provider | Review protocol, endpoint type, user identity and which storage paths each role can access. | [Terraform transfer_server](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/transfer_server) |
| AWS CLI and SDK | Inspect the request and response for `describe-server`. Compare service state and identifiers with those expected in the worked example. | [CLI describe-server](https://docs.aws.amazon.com/cli/latest/reference/transfer/describe-server.html) · [Boto3 transfer](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/transfer.html) |
| CI/CD or operational review | Use the worked example to define the expected result and the evidence required before approving a configuration change. Review the rollback or handoff where applicable. | [CloudFormation Transfer Server](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-transfer-server.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Security and operational ownership | Separate partner credentials, storage roles and downstream processing identities. Document encryption, host-key and certificate handling, log retention and ongoing access review. Assign clear ownership to retries and quarantine. [AWS Transfer Family security](https://docs.aws.amazon.com/transfer/latest/userguide/security.html) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Read and map the core concepts | Select the partner protocol, identity, endpoint and storage path. |
| 2 | Work through the example | Walk two partner identities and one duplicate delivery through the fixture. |
| 3 | Check operational evidence | Trace a setup issue to authentication, storage authorization or post-upload processing. |

## Start-here bookmarks

- [Overview](https://docs.aws.amazon.com/transfer/latest/userguide/what-is-aws-transfer-family.html) for the service boundary.
- [Servers, managed web applications and connectors](https://docs.aws.amazon.com/transfer/latest/userguide/what-is-aws-transfer-family.html) for the first design decision.
- [Connector and web app operations](https://docs.aws.amazon.com/transfer/latest/userguide/creating-connectors.html) for the related operational or lifecycle decision.
