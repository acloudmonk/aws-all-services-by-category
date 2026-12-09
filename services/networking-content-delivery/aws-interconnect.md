# AWS Interconnect

[Networking & Content Delivery](README.md) · [AWS Direct Connect](aws-direct-connect.md) · [AWS Transit Gateway](aws-transit-gateway.md) · [AWS VPN](aws-vpn.md)

AWS Interconnect joins AWS networking to supported providers through a managed interconnect. Learn to compare multicloud and last-mile connectivity, choose a supported provider and capacity, and validate the handoff and application path.

References reviewed December 9, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [Interconnect User Guide](https://docs.aws.amazon.com/interconnect/latest/userguide/what-is-interconnect.html) · [FAQ](https://aws.amazon.com/interconnect/faqs/) | Compare Last Mile and Multicloud responsibilities, locations and supported paths. |
| [Multicloud pricing](https://aws.amazon.com/interconnect/multicloud/pricing/) · [Last-mile pricing](https://aws.amazon.com/interconnect/lastmile/pricing/) · [Interconnect pricing and billing](https://docs.aws.amazon.com/interconnect/latest/userguide/interconnect-pricing.html) | Review bandwidth and billing separately for the two offerings and verify any additional provider costs. |
| [API reference](https://docs.aws.amazon.com/interconnect/latest/api/) · [Quotas](https://docs.aws.amazon.com/interconnect/latest/userguide/quotas_for_aws_interconnect.html) · [Supported offerings and launch details](https://aws.amazon.com/blogs/aws/aws-interconnect-is-now-generally-available-with-a-new-option-to-simplify-last-mile-connectivity/) | Find connection operations and limits, then verify availability for the intended providers, locations and Regions. |

## Topic-wise references

| Topic | What to learn | References |
| --- | --- | --- |
| Multicloud versus last mile | Multicloud connects AWS VPCs to supported external cloud networks. Last mile reaches branch, data center and remote locations through a qualified delivery partner. Review service availability and billing for the intended provider, AWS Region and partner region or metro. | [Interconnect overview](https://docs.aws.amazon.com/interconnect/latest/userguide/what-is-interconnect.html) |
| Managed handoff | AWS and the provider manage the underlying network connections and present a single logical interconnect. The activation workflow requires authorization on both sides. The customer still owns the connected network, route intent, address plan and application verification. | [Interconnect overview](https://docs.aws.amazon.com/interconnect/latest/userguide/what-is-interconnect.html) |
| Resiliency and security boundaries | The documented managed infrastructure uses diverse devices and facilities, with MACsec on the AWS-to-partner physical links. Verify the rest of the application path, encryption boundaries and consequences of customer-side or provider-side dependencies separately. | [Interconnect overview](https://docs.aws.amazon.com/interconnect/latest/userguide/what-is-interconnect.html) |

### Compare fictional interconnect workloads

**Verification** Design exercise.

- **Requirements.** Analytics needs sustained private connectivity to a supported peer cloud. A branch needs access to AWS through an approved regional carrier. Assume the addresses are nonoverlapping and both destinations must satisfy application TLS requirements.
- **Design.** Evaluate multicloud and last mile separately. Select one candidate pair for each and mark the provider handoff, route approval, telemetry check and fallback owner.
- **Trade-off.** A managed handoff reduces physical and BGP operational burden. Provider coverage, commercial terms and available bandwidth still govern the design.
- **Expected result.** Multicloud is the candidate for analytics and last mile is the candidate for the branch, subject to separate route and reachability testing.

| Request | Candidate | Evidence before acceptance |
| --- | --- | --- |
| Analytics replication to a peer cloud | Multicloud | Supported pairing and bandwidth, intended private prefixes, application TLS and tested return path |
| Branch to AWS | Last mile | Qualified provider and metro, last-mile contract, branch reachability, fallback and escalation ownership |

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| An interconnect stays incomplete | Verify provider choice, compatible region or metro and supported capacity, then verify the approved activation handoff state. | [Interconnect overview](https://docs.aws.amazon.com/interconnect/latest/userguide/what-is-interconnect.html) |
| Interconnect is provisioned but one network is unreachable | Check network attachments, prefix policies, return paths and workload security in each environment. | [Interconnect overview](https://docs.aws.amazon.com/interconnect/latest/userguide/what-is-interconnect.html) |
| Cost changes after adding a second path | Reconcile billed capacity, provider charges and traffic usage under the documented offering. | [Pricing](https://docs.aws.amazon.com/interconnect/latest/userguide/interconnect-pricing.html) |

## Videos and training

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Simplify On-Premises Connectivity to AWS with AWS Interconnect Last Mile & Lumen](https://www.youtube.com/watch?v=z73RpEk3ihk) | AWS Events | 2026-04 | Follow a last-mile design with a named carrier. |
| [AWS Interconnect Multicloud Demo: Connect AWS to Google Cloud in Minutes \| Step-by-Step Tutorial](https://www.youtube.com/watch?v=_cct9qRT7oU) | CloudDeepDive | 2026-01 | Trace a third-party Google Cloud pairing and its provider handoff. |
| [AWS and Azure Mulicloud Interconnect - Architecture and Hands-on Lab](https://www.youtube.com/watch?v=r6KkEAAAH4U) | AWS with Chetan | 2026-11 | Compare the Azure example with current provider availability. |
| [How Private Connectivity Simplifies Multicloud Networking](https://www.youtube.com/watch?v=Z3yiyQm13k0) | Equinix | 2026-08 | Use this partner perspective to compare private multicloud connectivity options. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| AWS CloudFormation | Use the resource documentation to confirm supported peers, connection parameters and replacement behavior before a provider change. | [CloudFormation Interconnect Connection](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-interconnect-connection.html) |
| Terraform AWS Cloud Control provider | Review the connection using the AWS Cloud Control provider. Confirm peer parameters, region support and state handling before promotion. | [Terraform interconnect_connection](https://registry.terraform.io/providers/hashicorp/awscc/latest/docs/resources/interconnect_connection) |
| AWS CLI and SDK | Read the connection state and provider-side setup information. Keep activation material out of readback artifacts and share only the status needed by operators. | [CLI get-connection](https://docs.aws.amazon.com/cli/latest/reference/interconnect/get-connection.html) · [Boto3 interconnect](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/interconnect.html) · [API reference](https://docs.aws.amazon.com/interconnect/latest/api/) |
| CI/CD or operational review | Review synthetic expected and observed connectivity and bandwidth for each provider path. Keep activation material out of logs and record which provider owns the remaining setup. | [CloudFormation for AWS Interconnect](https://docs.aws.amazon.com/interconnect/latest/userguide/creating-resources-with-cloudformation.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Provider trust and shared responsibility | Limit connectivity requests to approved identities and treat the activation key as sensitive. Review allowed routes, network overlap and encryption boundaries on both sides. [Interconnect overview](https://docs.aws.amazon.com/interconnect/latest/userguide/what-is-interconnect.html) |
| Path diversity and operating cost | Define backup behavior during provider or workload disruptions and validate useful throughput. Compare any independent VPN or Direct Connect alternatives with supported coverage, charges and ownership. |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Read [What is AWS Interconnect?](https://docs.aws.amazon.com/interconnect/latest/userguide/what-is-interconnect.html) and identify who operates each hop. | List the AWS-side, provider-side and customer-side responsibilities for a sample connection. |
| 2 | Work through the [workload comparison](#compare-fictional-interconnect-workloads). | Identify one check that changes by provider pairing. |
| 3 | Compare managed capacity, network requirements and operating responsibility with [Direct Connect](aws-direct-connect.md). | Explain which provisioning responsibilities are managed and which circuit, route and failover checks remain with the customer. |

## Start-here bookmarks

- [Interconnect overview](https://docs.aws.amazon.com/interconnect/latest/userguide/what-is-interconnect.html) for scope and provisioning.
- [Quotas](https://docs.aws.amazon.com/interconnect/latest/userguide/quotas_for_aws_interconnect.html) and [pricing](https://docs.aws.amazon.com/interconnect/latest/userguide/interconnect-pricing.html) for planning.
