# Amazon Elastic VMware Service

[Migration & Transfer](README.md) · [AWS Transform MGN (formerly AWS Application Migration Service)](aws-transform-mgn.md) · [AWS Transform](aws-transform.md) · [Amazon VPC](../networking-content-delivery/amazon-vpc.md) · [Amazon EC2](../compute/amazon-ec2.md)

Amazon EVS runs VMware Cloud Foundation workloads in an AWS VPC. Review host capacity, network prerequisites, licensing, and operating responsibilities before choosing an environment. References reviewed December 9, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [User guide](https://docs.aws.amazon.com/evs/latest/userguide/what-is-evs.html) | Read the core service model and supported workflows. |
| [Official FAQ](https://aws.amazon.com/evs/faqs/) | Check common questions, scope and availability. |
| [Pricing](https://aws.amazon.com/evs/pricing/) | Review billable usage and costs of related services. |
| [API reference](https://docs.aws.amazon.com/evs/latest/APIReference/Welcome.html) | Review operations and supported configuration. |
| [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/evs.html) | Check regional endpoints and applicable limits. |
| [Getting started](https://docs.aws.amazon.com/evs/latest/userguide/getting-started.html) | Walk through the prerequisites and initial workflow. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [VMware Cloud Foundation and service ownership](https://docs.aws.amazon.com/evs/latest/userguide/concepts.html) | Identify the environment, virtualization management components and EC2 host responsibilities. Decide who owns guest systems, cluster life cycle, connectivity and vendor support. |
| [Deployment mode and prerequisites](https://docs.aws.amazon.com/evs/latest/userguide/evs-deployment-prereq-checklist.html) | Review environment mode and supported VCF versions. Check account and Region prerequisites, IP and DNS requirements, service roles, and the documented limits well before booking a migration window. |
| [VPC and VLAN networks](https://docs.aws.amazon.com/evs/latest/userguide/plan-network-sizing.html) | Reserve address space for management and workload networks. Test route reachability to existing dependencies and verify DHCP, DNS, and route ownership where applicable. |
| [Host, storage and failure capacity](https://docs.aws.amazon.com/evs/latest/userguide/plan-network.html) | Review host and storage health requirements and test what the workload can sustain when capacity is reduced. Test migration and workload network paths separately from host capacity. |
| [VCF licensing and cost](https://docs.aws.amazon.com/evs/latest/userguide/vcf-license-mgmt.html) | Confirm licensing and VMware support entitlements for the selected path. Estimate host, storage, transfer and overlapping source costs, and involve the subscription owner before launch. |
| [Storage and recovery design](https://docs.aws.amazon.com/evs/latest/userguide/plan-storage.html) | Choose storage against workload requirements and supported configurations. Test backup and restore along with storage and host loss, and make capacity and recovery responsibilities explicit. |

### Evaluate whether to retain the VMware operating model

**Design exercise** using fictional inputs.

A fictional checkout environment has six VMs and uses VMware management tooling, private DNS, and a legacy reporting subnet. The team can migrate a two-VM pilot before choosing the remaining wave.

Reserve a non-overlapping IP plan and map workload-to-database dependencies. Check documented licensing, host and storage capacity before selecting EVS. Test one VM boot and connectivity in the new environment before deciding on general migration.

Retaining VMware tooling can preserve existing operational practices. Launching and operating the environment still adds host capacity, connectivity, and vendor coordination requirements. Rehosting selected servers individually may lower or change those dependencies.

| Pilot requirement | Evidence before moving the next wave |
| --- | --- |
| Management and guest networks | Non-overlapping address ranges, documented VLAN mapping, and routes to the allowed dependencies. |
| Stable application identity | Valid private name resolution for the intended database and a successful read-only connection test. |
| Capacity and operating readiness | Approved host and storage sizing, recovery test, and named VCF, guest, network, and license owners. |

If the test VM starts but a report request cannot resolve its database name, keep the pilot open. Review name resolution from the guest and check the application's actual target before increasing capacity.

The team holds the pilot until the DNS and address plan pass review. A successful dry run requires both VMs to report reachable approved dependencies and a named owner for each operational layer.

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| Environment creation stops before host readiness | Review deployment prerequisite evidence, the deployment identity, network sizes, and any required licensing checks. Confirm the selected deployment mode supports the intended configuration. | [AWS guidance](https://docs.aws.amazon.com/evs/latest/userguide/evs-deployment-prereq-checklist.html) |
| Workload starts but cannot reach a dependency | Check guest routes, VLAN subnet mapping, name resolution and approved ACL or route behavior. Identify whether the failure is inside the VMware environment or on the external path. | [AWS guidance](https://docs.aws.amazon.com/evs/latest/userguide/evs-env-nacl-cong.html) |

## Videos and training

Use public recordings as viewing material. Review the official documentation for current options and availability.

Review current AWS and VMware support for the chosen deployment. The storage session provides related architecture context and uses example costs.

### Foundations

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Amazon EVS explained: Run your VMware workloads on AWS \| Amazon Web Services](https://www.youtube.com/watch?v=YIz5-rid9-I) | Amazon Web Services | 2025-08 | Identify the computing and VMware components that make up an EVS environment. |

### Topic deep dives

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Running VCF on Amazon Elastic VMware Service: Technical Deep Dive](https://www.youtube.com/watch?v=opXlo5Cxgbo) | VMUG | 2026-04 | Review VCF configuration, host and networking requirements in a technical walkthrough. |
| [Save up to 50% in your VMware workload costs with Amazon FSx for NetApp ONTAP](https://www.youtube.com/watch?v=R0DPcgPxKI4) | NetApp Cloud | 2025-09 | Study external storage for an applicable VMware design. Verify the specific EVS compatibility and current costs in AWS documentation. |

### Architecture and project walkthroughs

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS re:Invent 2025 - A complete guide to Amazon EVS: Unlock AWS scale for VMware workloads (MAM201)](https://www.youtube.com/watch?v=d0TLechcV74) | AWS Events | 2025-12 | Compare EVS deployment and migration decisions for a larger VMware environment. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| Service API or SDK | Version approved network inputs and capacity decisions. Attach an environment readiness checklist with the hostname, management access, application dependency and restoration evidence. | [EVS environment API](https://docs.aws.amazon.com/evs/latest/APIReference/Welcome.html) |
| AWS CLI and SDK | Inspect the request and response for `get-environment`. Compare service state and identifiers with those expected in the worked example. | [CLI get-environment](https://docs.aws.amazon.com/cli/latest/reference/evs/get-environment.html) · [Boto3 evs](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/evs.html) |
| CI/CD or operational review | Use the worked example to define the expected result and the evidence required before approving a configuration change. Review the rollback or handoff where applicable. | [EVS environment API](https://docs.aws.amazon.com/evs/latest/APIReference/Welcome.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Security and operational ownership | Limit management plane access and separate it from workload traffic. Agree how patching, licenses, monitoring and backup restore are divided between the platform and workload teams. [EVS infrastructure security](https://docs.aws.amazon.com/evs/latest/userguide/infrastructure-security.html) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Read and map the core concepts | Describe the environment components and operating roles. |
| 2 | Work through the example | Review the pilot's network and dependency fixture. |
| 3 | Check operational evidence | Compare a VMware environment decision with rehosting two individual servers. |

## Start-here bookmarks

- [Overview](https://docs.aws.amazon.com/evs/latest/userguide/what-is-evs.html) for the service boundary.
- [VMware Cloud Foundation and service ownership](https://docs.aws.amazon.com/evs/latest/userguide/concepts.html) for the first design decision.
- [Storage and recovery design](https://docs.aws.amazon.com/evs/latest/userguide/plan-storage.html) for the related operational or lifecycle decision.
