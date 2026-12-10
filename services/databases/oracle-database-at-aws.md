# Oracle Database@AWS

[Databases](README.md) · [Amazon Relational Database Service (RDS)](amazon-rds.md) · [Amazon VPC](../networking-content-delivery/amazon-vpc.md)

Oracle Database@AWS makes supported OCI-managed Oracle database offerings available in AWS data centers. Identify when an OCI-managed Oracle workload in an AWS data center fits and map network, operational and licensing ownership. References reviewed December 10, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [AWS user guide](https://docs.aws.amazon.com/odb/latest/UserGuide/what-is-odb.html) | Read the service model and supported configurations. |
| [FAQ](https://www.oracle.com/cloud/aws/faq/) | Check common questions and product scope. |
| [AWS Marketplace offer](https://aws.amazon.com/marketplace/pp/prodview-qks5dl3hr7nfw) | Review commercial terms and confirm the license and offer that apply to the selected Oracle service. |
| [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/odb-service.html) | Check Region, account, and service limits for the design. |
| [API reference](https://docs.aws.amazon.com/odb/latest/APIReference/Welcome.html) | Review the available resource and management operations. |
| [AWS and Oracle onboarding workflow](https://aws.amazon.com/blogs/database/getting-started-with-oracle-databaseaws-a-complete-onboarding-guide/) | Confirm availability and understand how the service fits the workload. |
| [Getting started](https://docs.aws.amazon.com/odb/latest/UserGuide/getting-started.html) | Read the setup and connection steps using the design assumptions. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Product and service boundary](https://docs.aws.amazon.com/odb/latest/UserGuide/how-it-works.html) | Review supported Oracle offerings and which activities belong to AWS, Oracle and the customer. Compare this design with RDS for Oracle using compatibility and operational requirements. |
| [Private ODB connectivity](https://docs.aws.amazon.com/odb/latest/UserGuide/configuring.html) | An ODB network connects to selected AWS VPCs through ODB peering. Review route tables, DNS, CIDRs and connectivity prerequisites for the intended topology. |
| [Region, onboarding and licensing](https://docs.oracle.com/en-us/iaas/Content/database-at-aws/oaaws-regions.htm) | Confirm that the workload’s Region and service offering are available. Check account and procurement prerequisites, licensing, vendor ownership and recovery design before planning any deployment. |

### Bring a fictional Oracle ledger closer to the application

**Design exercise** using fictional inputs.

A fictional ledger uses an Oracle option unavailable in its present migration design and must keep low-latency connectivity to an application in AWS.

Compare RDS for Oracle and the relevant Oracle Database@AWS offering against the option and Region. Plan private connectivity between the app VPC and an ODB network with non-overlapping ranges. Assign who handles the Oracle database, AWS network and support escalation.

Keeping familiar Oracle capabilities can reduce application changes. Cross-provider setup and operations add dependencies and need a tested ownership handoff.

The paper design specifies the peering and DNS path, source/target availability, recovery assumptions, and who will prove each dependency before a migration.

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| The app resolves a name but cannot connect | Check peering state, both ends of the route, permitted CIDRs, network controls and listener configuration. Separate reachability from authentication and wallet or TLS handling. | [AWS guidance](https://docs.aws.amazon.com/odb/latest/UserGuide/configuring.html) |
| An offering is missing in the intended Region | Compare AWS and Oracle regional prerequisites, onboarding status and offering availability before changing the VPC plan. | [AWS guidance](https://docs.oracle.com/en-us/iaas/Content/database-at-aws/oaaws-regions.htm) |

## Videos and training

Use console and CLI recordings as viewing material. Check current AWS documentation for supported features and interface differences.

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Oracle Database@AWS Overview](https://www.youtube.com/watch?v=Sp8urQa1HyU) | Oracle | 2025-01 | Product overview and division of responsibilities. |
| [Getting Started with Oracle Database@AWS - Architecture and Key Components \| Let's Talk About Data](https://www.youtube.com/watch?v=tAGPtg3OfVI) | AWS Events | 2025-09 | Architecture and network components. Verify current supported Regions and offerings. |
| [ThatFinnishGuy - Firing up Exadata VM Cluster on Oracle Database@AWS](https://www.youtube.com/watch?v=f8z84_env6k) | ThatFinnishGuy | 2025-12 | Independent Exadata VM cluster walkthrough. |
| [AWS re:Invent 2024-Transform your data with Oracle Database@AWS, featuring State Street (DAT246-NEW)](https://www.youtube.com/watch?v=Q7fAAcGgO-c) | AWS Events | 2024-12 | Historical launch-period enterprise case study. Use current product documentation for availability. |

Video terminology and availability reflect the recording date. Review the current AWS user guide and [Oracle regional availability](https://docs.oracle.com/en-us/iaas/Content/database-at-aws/oaaws-regions.htm) for the selected offering.

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| AWS CloudFormation | Review the ODB network, peering and service resources available for the selected offering. Plan integration boundaries and approvals alongside existing AWS network IaC. | [CloudFormation OdbNetwork](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-odb-odbnetwork.html) |
| Terraform AWS provider | Review the ODB network, address space, and integration before provisioning the selected Oracle offering. Track AWS and Oracle delivery ownership separately. | [Terraform odb_network](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/odb_network) |
| AWS CLI and SDK | Read ODB network status and address ranges. Compare DNS, route reachability and listener evidence before changing either platform's configuration. | [CLI get-odb-network](https://docs.aws.amazon.com/cli/latest/reference/odb/get-odb-network.html) · [Boto3 odb](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/odb.html) · [Oracle Database@AWS API](https://docs.aws.amazon.com/odb/latest/APIReference/Welcome.html) |
| CI/CD or operational review | Compare fictional application-to-database routes and identity dependencies, then rehearse a held cutover and rollback. Assign a named support owner for each hop. | [Oracle Database@AWS documentation](https://docs.aws.amazon.com/odb/latest/UserGuide/what-is-odb.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Network boundaries and cross-platform ownership | Document responsibilities across Oracle, AWS and the workload team. Verify the entitlement and support process, TLS and backup ownership, and RTO/RPO expectations across both environments. [Getting started with Oracle Database@AWS](https://docs.aws.amazon.com/odb/latest/UserGuide/getting-started.html) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Compare features and availability | Build a compatibility matrix for the fictional ledger, including feature licensing and regional availability. |
| 2 | Map the connection path | Draw an app-to-ODB connection path and identify which team owns each hop. |
| 3 | Rehearse the cutover checklist | Write a cutover checklist that covers both support paths and an explicit rollback decision. |

## Start-here bookmarks

- [AWS user guide](https://docs.aws.amazon.com/odb/latest/UserGuide/what-is-odb.html) for the service model and setup requirements.
- [Product and service boundary](https://docs.aws.amazon.com/odb/latest/UserGuide/how-it-works.html) before reviewing the worked design.
- [The app resolves a name but cannot connect](https://docs.aws.amazon.com/odb/latest/UserGuide/configuring.html) for the first troubleshooting scenario.
