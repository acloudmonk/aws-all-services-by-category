# AWS CloudHSM

[Cryptography & PKI](README.md) · [AWS Key Management Service (KMS)](aws-kms.md) · [AWS Private Certificate Authority](aws-private-certificate-authority.md) · [Amazon VPC](../networking-content-delivery/amazon-vpc.md)

AWS CloudHSM runs dedicated hardware security modules in an AWS cluster. Choose when direct HSM controls fit, then plan users, capacity and recoverability. References reviewed December 8, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [User guide](https://docs.aws.amazon.com/cloudhsm/latest/userguide/introduction.html) | Review the service model and supported workflows. |
| [Official FAQ](https://aws.amazon.com/cloudhsm/faqs/) | Check common questions and product scope. |
| [Pricing](https://aws.amazon.com/cloudhsm/pricing/) | Review billable use and related costs. |
| [API reference](https://docs.aws.amazon.com/cloudhsm/latest/APIReference/Welcome.html) | Review the operations and configuration options. |
| [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/cloudhsm.html) | Check regional endpoints and service limits. |
| [Getting started](https://docs.aws.amazon.com/cloudhsm/latest/userguide/getting-started.html) | Review the prerequisites and first supported workflow. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Cluster architecture and availability zones](https://docs.aws.amazon.com/cloudhsm/latest/userguide/clusters.html) | Distinguish a cluster from an individual HSM and the client that connects to it. Place capacity according to availability requirements and rehearse client behavior if one module or Availability Zone becomes unavailable. |
| [HSM user roles and the AWS control plane](https://docs.aws.amazon.com/cloudhsm/latest/userguide/manage-hsm-users.html) | Separate the AWS identity that manages cluster resources from HSM users that manage users or use cryptographic keys. Define a controlled rotation and recovery approach for HSM credentials. |
| [SDK compatibility and application integration](https://docs.aws.amazon.com/cloudhsm/latest/userguide/use-hsm.html) | Choose the supported interface for the application, such as PKCS #11 or JCE. Check Client SDK and platform support, mechanism compatibility and network routing before migration. |
| [Key synchronization and durability](https://docs.aws.amazon.com/cloudhsm/latest/userguide/understand-key-sync.html) | Understand how keys synchronize across the cluster and choose durability settings with the relevant SDK. A short loss of connectivity can reduce the number of modules available for a write even if the existing keys remain usable. |
| [Backup, restore and recovery design](https://docs.aws.amazon.com/cloudhsm/latest/userguide/manage-backups.html) | Select a backup by time and verified contents. Test an isolated replacement cluster and compare key inventory, user access and application operations before redirecting production traffic. |
| [Direct CloudHSM and a KMS custom key store](https://docs.aws.amazon.com/kms/latest/developerguide/keystore-cloudhsm.html) | Use direct CloudHSM when the application needs HSM-level interfaces and administration. Compare with a KMS custom key store when callers should use supported KMS APIs while the backing CloudHSM cluster remains part of the operating model. |

### Review recovery of a fictional signing key

**Design exercise** using fictional inputs.

A document-signing system uses direct HSM operations. It has two HSMs in different Availability Zones and a backup at 09:00. A new signing key is created at 09:20. At 09:30 the team models one HSM becoming unavailable, then considers a full loss.

Measure whether the surviving module can support the normal signing load. For full loss, restore to an isolated cluster from a reviewed backup. Compare the represented key inventory with the application release and verify old document signatures outside the HSM using the approved public key.

Extra modules add cost and reduce the impact of a single module failure. A newer backup improves the recovery point. Moving a client to an unverified restore can make recently issued signatures or newly encrypted data harder to reconcile.

| Scenario | Key evidence | Expected operator decision |
| --- | --- | --- |
| One HSM drops out at 09:30. | The remaining module can reach keys already synchronized before the failure. | Check headroom and client key durability before permitting new key writes. |
| The team checks the 09:00 backup. | Inventory lists the original key version only. | Record the recovery gap for the key created at 09:20. |
| An earlier signed document is verified. | The relying party still has the approved original public key. | Verify earlier records and keep the new signing path paused pending recovery. |

A restore rehearsal should also record what must be reconfigured around the recovered cluster, including client endpoints, approved network paths and HSM-user access. Confirm whether the activation or configuration sequence applies to the selected restore path before cutting over.

The 09:00 restore contains the older signing key in the fixture and cannot supply the 09:20 key. The team keeps the newer signing path out of service until recovery evidence covers its key.

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| Client reports no reachable HSMs | Check the client's configured cluster, network path and security groups before testing HSM authentication. Compare with the current cluster state and supported SDK version. | [AWS guidance](https://docs.aws.amazon.com/cloudhsm/latest/userguide/bp-cluster-management.html) |
| New key operation fails during reduced capacity | Check HSM availability, client durability settings and key synchronization. Compare the configured requirement with the number of connected HSMs before attempting a retry. | [AWS guidance](https://docs.aws.amazon.com/cloudhsm/latest/userguide/working-client-sync.html) |
| Restored cluster is missing a recent key | Check backup creation time and the application's recorded key identity. Validate users and test cryptographic operations in a recovery environment before moving any client. | [AWS guidance](https://docs.aws.amazon.com/cloudhsm/latest/userguide/manage-backups.html) |

## Videos and training

Several recordings use older interfaces or show historical prices. Check the current CloudHSM SDK, backup, Region, and pricing pages before choosing a cluster design.

### Foundations

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS Summit Series 2017 - New York: Introducing the New AWS CloudHSM](https://www.youtube.com/watch?v=qW9y5lBig_8) | Amazon Web Services | 2017-08 | Use the historical launch walkthrough to understand the cluster and client model. Verify current options in the user guide. |

### Topic deep dives

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS CloudHSM 実践編](https://www.youtube.com/watch?v=u1eTxkDUMhA) | Amazon Web Services Japan 公式 | 2026-06 | Follow an AWS Japanese-language technical session on CloudHSM operations. |
| [AWS re:Invent 2020: Do you need an AWS KMS custom key store?](https://www.youtube.com/watch?v=0_s2pn-84O4) | AWS Events | 2021-02 | Compare custom key-store responsibilities with standard AWS KMS. |

### Architecture and project walkthroughs

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS CloudHSM Hands on lab - How to create, initialize and activate an AWS CloudHSM cluster?](https://www.youtube.com/watch?v=Y6agOjSWAKU) | NamrataHShah | 2021-04 | Review the HSM cluster initialization and activation workflow with the current SDK guide nearby. |
| [BYOK to KMS for less than 15$ a year - using AWS CloudHSM \| Amazon Web Services](https://www.youtube.com/watch?v=HYfwf9izvpE) | Amazon Web Services | 2024-11 | Review CloudHSM's role in one bring-your-own-key architecture. Check current pricing and prerequisites separately. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| Service API or SDK | Version subnet, HSM type, and approved client configuration with capacity and availability requirements. Track the backup ID and recovery procedure separately from the deployment template. Avoid putting user credentials or key material in automation state. | [CloudHSM CreateCluster API](https://docs.aws.amazon.com/cloudhsm/latest/APIReference/API_CreateCluster.html) |
| Terraform AWS provider | Review the resource arguments, state and documented update behavior alongside the guide’s design requirements. | [Terraform cloudhsm_v2_cluster](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/cloudhsm_v2_cluster) |
| AWS CLI and SDK | Inspect the request and response for `describe-clusters`. Compare service state and identifiers with those expected in the worked example. | [CLI describe-clusters](https://docs.aws.amazon.com/cli/latest/reference/cloudhsmv2/describe-clusters.html) · [Boto3 cloudhsmv2](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/cloudhsmv2.html) |
| CI/CD or operational review | Use the worked example to define the expected result and the evidence required before approving a configuration change. Review the rollback or handoff where applicable. | [CloudHSM CreateCluster API](https://docs.aws.amazon.com/cloudhsm/latest/APIReference/API_CreateCluster.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Security and operational ownership | Review HSM user ownership, login failure paths, key-use permissions and backup lifecycle. Give application and operations owners a tested way to distinguish a network failure, credential failure, and unavailable key. [CloudHSM cluster management best practices](https://docs.aws.amazon.com/cloudhsm/latest/userguide/bp-cluster-management.html) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Read and map the core concepts | Draw the path from the signing process to the available HSMs. |
| 2 | Work through the example | Determine which keys exist in the isolated 09:00 restore and which operations should remain disabled. |
| 3 | Check operational evidence | Compare the cost and governance of direct CloudHSM, a KMS custom key store, and managed KMS for the fictional case. |

## Start-here bookmarks

- [Overview](https://docs.aws.amazon.com/cloudhsm/latest/userguide/introduction.html) to identify the service's responsibilities.
- [Cluster architecture and availability zones](https://docs.aws.amazon.com/cloudhsm/latest/userguide/clusters.html) for the first architecture decision.
- [Direct CloudHSM and a KMS custom key store](https://docs.aws.amazon.com/kms/latest/developerguide/keystore-cloudhsm.html) for an operating or integration concern to review next.
