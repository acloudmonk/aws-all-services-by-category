# AWS Crypto Tools

[Cryptography & PKI](README.md) · [AWS Key Management Service (KMS)](aws-kms.md) · [Amazon S3](../storage/amazon-s3.md) · [Amazon DynamoDB](../databases/amazon-dynamodb.md)

AWS Crypto Tools groups client-side cryptography libraries and tools for applications. Select a library for files, S3 objects, or database items and review its ciphertext and key compatibility contract. References reviewed December 8, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [AWS Crypto Tools documentation](https://docs.aws.amazon.com/aws-crypto-tools/) | Choose an AWS client-side encryption library or tool. |
| [AWS Encryption SDK FAQ](https://docs.aws.amazon.com/encryption-sdk/latest/developer-guide/faq.html) | Review library support, services, and interoperability questions. |
| [KMS pricing for backed keyrings](https://aws.amazon.com/kms/pricing/) | Review key and usage charges when this design uses KMS as the wrapping service. |
| [Encryption CLI parameter reference](https://docs.aws.amazon.com/encryption-sdk/latest/developer-guide/crypto-cli-reference.html) | Review inputs for command-line encryption and decryption. |
| [KMS endpoints and quotas for backed keyrings](https://docs.aws.amazon.com/general/latest/gr/kms.html) | Check Region and request limits when calling KMS through a keyring. |
| [AWS Encryption SDK guide](https://docs.aws.amazon.com/encryption-sdk/latest/developer-guide/) | Choose a supported language and workflow. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [AWS Encryption SDK for bytes and files](https://docs.aws.amazon.com/encryption-sdk/latest/developer-guide/concepts.html) | Understand the encrypted message format, wrapping keys, data keys and algorithm suites. Let the SDK implement envelope encryption and choose supported keyrings or providers. Use a compatible reader when existing ciphertext must remain readable. |
| [AWS Encryption CLI](https://docs.aws.amazon.com/encryption-sdk/latest/developer-guide/crypto-cli-how-to.html) | Review the command-line interface for batch or operator-led workflows. Pin the CLI version and confirm which suites, wrapping key configurations and output paths the matching decrypt workflow supports. |
| [Encryption context and key commitment](https://docs.aws.amazon.com/encryption-sdk/latest/developer-guide/migrate-commitment-policy.html) | A commitment policy controls whether the SDK writes or accepts suites with key commitment. An encryption context carries authenticated metadata. Select a compatible policy during migration, verify expected context after decryption, and restrict which wrapping keys the application accepts. |
| [AWS Database Encryption SDK](https://docs.aws.amazon.com/database-encryption-sdk/latest/devguide/) | Choose which supported database attributes to encrypt and which to authenticate as required by the design. Protect the table's data model and review what fields must remain accessible for key and query behavior. |
| [Amazon S3 Encryption Client](https://docs.aws.amazon.com/amazon-s3-encryption-client/latest/developerguide/what-is-s3-encryption-client.html) | Encrypt before upload for an object-level client workflow. Review language and version compatibility, metadata, wrapping keys and how clients read previous object formats. S3 server-side encryption is configured separately. |
| [Migration of message formats](https://docs.aws.amazon.com/encryption-sdk/latest/developer-guide/about-versions.html) | Inventory current writers and readers. Check whether older ciphertext and key commitment requirements are supported, and stage decrypt compatibility before switching encryption writers. |
| [Searchable database fields](https://docs.aws.amazon.com/database-encryption-sdk/latest/devguide/searchable-encryption.html) | Check supported search designs before choosing which attributes to protect. Evaluate what equality or frequency information an index may reveal and keep query support and confidentiality requirements in the same review. |

### Protect a fictional checkout export before upload

**Design exercise** using fictional inputs.

A partner asks to store encrypted export bytes in S3. A second workflow writes a synthetic checkout item to DynamoDB and has a separate requirement for attribute-level protection. The application owns confidentiality before the service receives the data.

Choose an Encryption SDK workflow for the export file when the consumer reads encrypted messages. Compare the S3 Encryption Client for an object-native application and the Database Encryption SDK for the database item. Keep accepted wrapping keys and expected context in the release fixture.

Client-side encryption extends protection beyond cloud storage settings and adds version, metadata, key rotation, recovery and consumer compatibility responsibilities. Inspect who can decrypt and how a loss of key access affects old data.

| Consumer boundary | Contract to review | Expected failure to catch |
| --- | --- | --- |
| An application consumes a raw encrypted export as a byte message. | Encryption SDK readers agree on the message format, wrapping key and required context. | The reader rejects the export when the expected purpose is `daily-checkout` and authenticated context says `other-report`. |
| An S3-based application reads encrypted uploads. | Reader version and metadata are compatible with how the creating client wrote the object. | A reader cannot transparently decrypt an incompatible object format or use a wrapping key it cannot access. |
| A DynamoDB application processes a structured item. | The application reads and writes eligible item attributes through the reviewed database SDK configuration. | The application flags a disallowed or tampered attribute based on its cryptographic action policy. |

An encryption context mismatch and a failure to decrypt are different events. In a dry run represent the expected context with `purpose=daily-checkout` and `environment=learning`. Reject a record whose message decrypts but whose authenticated context differs from the expected values. Use public input metadata and review any searchable-encryption feature against what it exposes about the data.

Only a reader that accepts the approved ciphertext version and verifies the expected context can use the export. An old object or item follows a reviewed compatibility path rather than being silently treated as equivalent to a new format.

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| Decryption works but the application receives an unexpected document | Check that the application verifies the required context and source identity before accepting plaintext. Compare the expected purpose and environment against the authenticated metadata. | [AWS guidance](https://docs.aws.amazon.com/encryption-sdk/latest/developer-guide/best-practices.html) |
| Upgrade breaks decryption of archived exports | Compare ciphertext format, commitment policy, wrapping key access, and reader version. Reconcile the fixture against the approved migration plan before moving more traffic. | [AWS guidance](https://docs.aws.amazon.com/encryption-sdk/latest/developer-guide/migrate-commitment-policy.html) |
| Object payload is available but the client rejects it | Check whether the payload was written by the S3 Encryption Client version the reader accepts. Compare SDK support, keyring configuration and metadata rather than relying on object availability alone. | [AWS guidance](https://docs.aws.amazon.com/amazon-s3-encryption-client/latest/developerguide/what-is-s3-encryption-client.html) |

## Videos and training

The videos cover envelope encryption, the general SDK and the S3 client. For the Database Encryption SDK, use the official [encryption actions guide](https://docs.aws.amazon.com/database-encryption-sdk/latest/devguide/concepts.html) and [searchable encryption guide](https://docs.aws.amazon.com/database-encryption-sdk/latest/devguide/searchable-encryption.html).

### Foundations

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS re:Invent 2022 - Protecting secrets, keys, and data: Cryptography for the long term (SEC403)](https://www.youtube.com/watch?v=9vr3oMODIUE) | AWS Events | 2022-12 | Review AWS cryptography design choices and data durability as architecture background. |

### Topic deep dives

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS Envelope Encryption Explained \| Data Encryption Keys (DEK) & KMS](https://www.youtube.com/watch?v=OPCzAwY3Wj4) | CloudWolf AWS | 2025-08 | Use this related envelope-encryption explanation to distinguish a data key from the wrapping key. |

### Architecture and project walkthroughs

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS Encryption SDK - Demo](https://www.youtube.com/watch?v=fnntkqo7qi0) | Enlear Academy | 2020-01 | Follow an Encryption SDK encrypt and decrypt demo and identify the wrapping-key dependency. |
| [Amazon S3 Encryption Client for .NET](https://www.youtube.com/watch?v=oUB3ObTKG4A) | Amazon Web Services | 2019-10 | Review the .NET S3 Encryption Client workflow. Check current version interoperability before choosing a reader. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| Configuration and change review | Pin supported library versions and define allowed wrapping keys, commitment policy, expected context and format migration checks under version control. Use synthetic ciphertext fixtures for testing and keep production keys outside source control. | [AWS Encryption SDK configuration](https://docs.aws.amazon.com/encryption-sdk/latest/developer-guide/configure.html) |
| CI/CD or operational review | Use the worked example to define the expected result and the evidence required before approving a configuration change. Review the rollback or handoff where applicable. | [AWS Encryption SDK configuration](https://docs.aws.amazon.com/encryption-sdk/latest/developer-guide/configure.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Security and operational ownership | Separate encryption and decrypt roles, document context and retention, and avoid secrets in metadata. Review the trust boundary of any application that decrypts data and who can change its wrapping-key configuration. [AWS Encryption SDK best practices](https://docs.aws.amazon.com/encryption-sdk/latest/developer-guide/best-practices.html) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Read and map the core concepts | Choose the library for a file, an object-oriented client, and a database item. |
| 2 | Work through the example | Tell a context mismatch apart from an incompatible ciphertext format. |
| 3 | Check operational evidence | Write a rollout order that preserves access to previous exports and can be reversed. |

## Start-here bookmarks

- [Overview](https://docs.aws.amazon.com/aws-crypto-tools/) to identify the service's responsibilities.
- [AWS Encryption SDK for bytes and files](https://docs.aws.amazon.com/encryption-sdk/latest/developer-guide/concepts.html) for the first architecture decision.
- [Searchable database fields](https://docs.aws.amazon.com/database-encryption-sdk/latest/devguide/searchable-encryption.html) for an operating or integration concern to review next.
