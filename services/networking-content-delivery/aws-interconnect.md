# AWS Interconnect

[Networking & Content Delivery](README.md) · [AWS Direct Connect](aws-direct-connect.md) · [AWS Transit Gateway](aws-transit-gateway.md) · [AWS VPN](aws-vpn.md)

AWS Interconnect joins AWS networking to supported providers through a managed interconnect. Learn to compare multicloud and last-mile connectivity, choose a supported provider and capacity, and validate the handoff and application path.

References reviewed December 9, 2026.

## Official documentation and service essentials

- [Interconnect User Guide](https://docs.aws.amazon.com/interconnect/latest/userguide/what-is-interconnect.html) · [FAQ](https://aws.amazon.com/interconnect/faqs/)
- [Multicloud pricing](https://aws.amazon.com/interconnect/multicloud/pricing/) · [Last-mile pricing](https://aws.amazon.com/interconnect/lastmile/pricing/) · [Interconnect pricing and billing](https://docs.aws.amazon.com/interconnect/latest/userguide/interconnect-pricing.html)
- [API reference](https://docs.aws.amazon.com/interconnect/latest/api/) · [Quotas](https://docs.aws.amazon.com/interconnect/latest/userguide/quotas_for_aws_interconnect.html) · [Supported offerings and launch details](https://aws.amazon.com/blogs/aws/aws-interconnect-is-now-generally-available-with-a-new-option-to-simplify-last-mile-connectivity/)

## Topic-wise references

- **Multicloud versus last mile.** Multicloud connects AWS VPCs to supported external cloud networks. Last mile reaches branch, data center and remote locations through a qualified delivery partner. Review service availability and billing for the intended provider, AWS Region and partner region or metro. [Interconnect overview](https://docs.aws.amazon.com/interconnect/latest/userguide/what-is-interconnect.html)
- **Managed handoff.** AWS and the provider manage the underlying network connections and present a single logical interconnect. The activation workflow requires authorization on both sides. The customer still owns the connected network, route intent, address plan and application verification. [Interconnect overview](https://docs.aws.amazon.com/interconnect/latest/userguide/what-is-interconnect.html)
- **Resiliency and security boundaries.** The documented managed infrastructure uses diverse devices and facilities, with MACsec on the AWS-to-partner physical links. Verify the rest of the application path, encryption boundaries and consequences of customer-side or provider-side dependencies separately. [Interconnect overview](https://docs.aws.amazon.com/interconnect/latest/userguide/what-is-interconnect.html)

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

| Symptom | Evidence to inspect |
| --- | --- |
| An interconnect stays incomplete | Verify provider choice, compatible region or metro and supported capacity, then verify the approved activation handoff state. [Interconnect overview](https://docs.aws.amazon.com/interconnect/latest/userguide/what-is-interconnect.html) |
| Interconnect is provisioned but one network is unreachable | Check network attachments, prefix policies, return paths and workload security in each environment. [Interconnect overview](https://docs.aws.amazon.com/interconnect/latest/userguide/what-is-interconnect.html) |
| Cost changes after adding a second path | Reconcile billed capacity, provider charges and traffic usage under the documented offering. [Pricing](https://docs.aws.amazon.com/interconnect/latest/userguide/interconnect-pricing.html) |

## Videos and training

- [Simplify On-Premises Connectivity to AWS with AWS Interconnect Last Mile & Lumen](https://www.youtube.com/watch?v=z73RpEk3ihk) · AWS Events. Follow a last-mile design with a named carrier.
- [AWS Interconnect Multicloud Demo: Connect AWS to Google Cloud in Minutes | Step-by-Step Tutorial](https://www.youtube.com/watch?v=_cct9qRT7oU) · CloudDeepDive. Trace a third-party Google Cloud pairing and its provider handoff.
- [AWS and Azure Mulicloud Interconnect - Architecture and Hands-on Lab](https://www.youtube.com/watch?v=r6KkEAAAH4U) · AWS with Chetan. Compare the Azure example with current provider availability.
- [How Private Connectivity Simplifies Multicloud Networking](https://www.youtube.com/watch?v=Z3yiyQm13k0) · Equinix. Use this partner perspective to compare private multicloud connectivity options.

## DevOps and infrastructure as code

- Version provider and Regions, bandwidth, intended prefixes and ownership in the design record. Verify readback after provisioning with the [API reference](https://docs.aws.amazon.com/interconnect/latest/api/).
- Track the status of provider-side changes without copying activation keys into automation logs. Run synthetic reachability and bandwidth checks on each approved path.

## Security and enterprise architecture

- Limit connectivity requests to approved identities and treat the activation key as sensitive. Review allowed routes, network overlap and encryption boundaries on both sides. [Interconnect overview](https://docs.aws.amazon.com/interconnect/latest/userguide/what-is-interconnect.html)
- Define backup behavior during provider or workload disruptions and validate useful throughput. Compare any independent VPN or Direct Connect alternatives with supported coverage, charges and ownership.

## Study plan

1. Read [What is AWS Interconnect?](https://docs.aws.amazon.com/interconnect/latest/userguide/what-is-interconnect.html) and identify who operates each hop.
2. Work through the [workload comparison](#compare-fictional-interconnect-workloads) and identify one check that changes by provider pairing.
3. Compare managed capacity, network requirements and operating responsibility with [Direct Connect](aws-direct-connect.md).

## Start-here bookmarks

- [Interconnect overview](https://docs.aws.amazon.com/interconnect/latest/userguide/what-is-interconnect.html) for scope and provisioning.
- [Quotas](https://docs.aws.amazon.com/interconnect/latest/userguide/quotas_for_aws_interconnect.html) and [pricing](https://docs.aws.amazon.com/interconnect/latest/userguide/interconnect-pricing.html) for planning.
