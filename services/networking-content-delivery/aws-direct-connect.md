# AWS Direct Connect

[Networking & Content Delivery](README.md) · [AWS Transit Gateway](aws-transit-gateway.md) · [AWS VPN](aws-vpn.md) · [AWS Interconnect](aws-interconnect.md)

AWS Direct Connect provides dedicated or partner-hosted connectivity into AWS. Learn to distinguish the physical connection, VLAN and virtual interface, and to design a hybrid route that stays usable when a physical component fails.

References reviewed December 9, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [User Guide](https://docs.aws.amazon.com/directconnect/latest/UserGuide/Welcome.html) · [FAQ](https://aws.amazon.com/directconnect/faqs/) · [Pricing](https://aws.amazon.com/directconnect/pricing/pay-as-you-go/) | Review connection options and how recurring, capacity or transfer costs apply to the selected model. |
| [API reference](https://docs.aws.amazon.com/directconnect/latest/APIReference/) · [Endpoints](https://docs.aws.amazon.com/general/latest/gr/dc.html) · [Direct Connect quotas](https://docs.aws.amazon.com/directconnect/latest/UserGuide/limits.html) | Look up operation inputs, endpoints and VIF or gateway limits before choosing a connection design. |
| [Virtual interfaces](https://docs.aws.amazon.com/directconnect/latest/UserGuide/WorkingWithVirtualInterfaces.html) · [Resiliency Toolkit](https://docs.aws.amazon.com/directconnect/latest/UserGuide/max-resiliency-set-up.html) · [Direct Connect flat-rate pricing](https://aws.amazon.com/directconnect/pricing/flat-rate/) | Compare virtual interfaces and redundancy options, then check whether flat-rate pricing fits the design. |

## Topic-wise references

| Topic | What to learn | References |
| --- | --- | --- |
| Connection and VIF | Select a physical or hosted connection and appropriate location. The virtual interface defines the logical handoff above VLAN and BGP. A private VIF reaches private VPC connectivity through the documented gateway path. A public VIF reaches supported public AWS prefixes. A transit VIF is used with a Direct Connect gateway and transit gateways. | [Virtual interfaces](https://docs.aws.amazon.com/directconnect/latest/UserGuide/WorkingWithVirtualInterfaces.html) |
| Routing and path diversity | Verify BGP adjacency, permitted prefixes, return reachability and preference from both sides. Use separate devices and locations where the resiliency target warrants it. Capacity on the surviving link or VPN needs independent validation. | [Maximum resiliency setup](https://docs.aws.amazon.com/directconnect/latest/UserGuide/max-resiliency-set-up.html) |
| Traffic protection | A private physical route and encryption solve different requirements. Consider supported MACsec, VPN or application TLS for the applicable segment and hardware. Review network encryption scope at both ends. | [MACsec](https://docs.aws.amazon.com/directconnect/latest/UserGuide/MACsec.html) |

### Check capacity after losing a Direct Connect path

**Verification** Design exercise.

- **Requirements.** A data transfer normally needs 600 Mbps and must tolerate one location outage. Two fictional paths can sustain 800 Mbps each. The office Internet VPN backup can sustain 250 Mbps.
- **Design.** Model path availability separately from aggregate normal throughput. A surviving 800 Mbps path remains adequate after one facility fails, provided that the routing changes converge and devices are independent.
- **Trade-off.** Redundant capacity increases port, provider and transfer costs. The VPN offers a degraded fallback when both circuits are impaired.
- **Expected result.** The single-location failure satisfies demand, while the VPN-only case needs traffic shaping or deferred jobs.

| Test | Available path | Expected capacity decision |
| --- | --- | --- |
| Both locations up | Two independent 800 Mbps paths | Establish routing and confirm normal throughput |
| One location down | One 800 Mbps path | Meets 600 Mbps target after convergence |
| Both locations down | 250 Mbps VPN | Protect priority traffic and defer high-volume transfers |

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| Physical link is up but the VIF is down | Verify VLAN, addressing, ASN and BGP state on both sides. | [Virtual interfaces](https://docs.aws.amazon.com/directconnect/latest/UserGuide/WorkingWithVirtualInterfaces.html) |
| BGP is up and app traffic still fails | Compare advertised and received prefixes, gateway associations, return routes and firewall policy. | [Virtual interfaces](https://docs.aws.amazon.com/directconnect/latest/UserGuide/WorkingWithVirtualInterfaces.html) |
| Failover overloads the backup | Compare actual traffic offered to the surviving circuit's tested capacity and review routing convergence. | [Resiliency Toolkit](https://docs.aws.amazon.com/directconnect/latest/UserGuide/max-resiliency-set-up.html) |

## Videos and training

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS Direct Connect Architecture (Designing For Performance, Availability and Scalability)](https://www.youtube.com/watch?v=JgX3FA-nuBA) | Go Cloud Architects | 2021-01 | Compare an independent review of design options and failure domains. |
| [AWS re:Invent 2025 - Hybrid connectivity at scale: A deep dive into AWS Direct Connect (NET403)](https://www.youtube.com/watch?v=OXfOwjDd6lY) | AWS Events | 2025-12 | Trace virtual interfaces, routing and hybrid architecture at scale. |
| [AWS Direct Connect 詳細編 〜オンプレミスとの冗長化接続〜](https://www.youtube.com/watch?v=PhceHTJ3xK4) | Amazon Web Services Japan 公式 | 2026-06 | Use this Japanese-language deep dive to study redundant on-premises paths. |
| [How can I troubleshoot BGP connection issues over Direct Connect?](https://www.youtube.com/watch?v=jkBL_XygQ5w) | Amazon Web Services | 2023-02 | Follow the official BGP triage sequence. |
| [AWS Site-to-Site VPN: Tunnel Endpoint Lifecycle Control and Tunnel Logs \| Amazon Web Services](https://www.youtube.com/watch?v=dEsQLKZ-E6g) | Amazon Web Services | 2025-08 | Use the VPN tunnel lifecycle and metrics walkthrough to reason about a backup hybrid path. Check tunnel state, route advertisements and backup capacity separately. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| AWS CloudFormation | Review the VLAN, ASN, address family and Direct Connect gateway reference with the network owner. | [CloudFormation TransitVirtualInterface](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-directconnect-transitvirtualinterface.html) |
| Terraform AWS provider | Compare virtual-interface settings with the circuit inventory. Review replacement or handoff impact with the provider. | [Terraform dx_transit_virtual_interface](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/dx_transit_virtual_interface) |
| AWS CLI and SDK | Read the VIF state, peer addresses and BGP peer state for the intended circuit. Confirm advertised routes with the network operator. | [CLI describe-virtual-interfaces](https://docs.aws.amazon.com/cli/latest/reference/directconnect/describe-virtual-interfaces.html) · [Boto3 directconnect](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/directconnect.html) · [Direct Connect API](https://docs.aws.amazon.com/directconnect/latest/APIReference/) |
| CI/CD or operational review | Review a fictional circuit failure with intended prefix advertisements, BGP state and backup path capacity. Define a provider contact and an out-of-band rollback channel. | [Direct Connect Resiliency Toolkit](https://docs.aws.amazon.com/directconnect/latest/UserGuide/max-resiliency-set-up.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Traffic protection and circuit ownership | Constrain route advertisements on both sides, audit account and gateway associations, and scope credential and network device access. |
| Redundancy, failover and cost | Review distinct power, device, facility and provider failure domains. Monitor path health and back-up capacity, and include port and data-transfer charges. [Direct Connect pricing](https://aws.amazon.com/directconnect/pricing/pay-as-you-go/) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Draw a physical connection, VLAN and VIF. Label where BGP and the gateway fit. | Label the physical circuit, BGP relationship, VIF and the AWS gateway in a path diagram. |
| 2 | Walk the [capacity exercise](#check-capacity-after-losing-a-direct-connect-path). | Explain which measurements demonstrate success. |
| 3 | Compare [MACsec](https://docs.aws.amazon.com/directconnect/latest/UserGuide/MACsec.html) and [VPN](aws-vpn.md) for protecting different parts of the path. | Explain which traffic segments each protection option covers and who owns the remaining boundaries. |

## Start-here bookmarks

- [Virtual interfaces](https://docs.aws.amazon.com/directconnect/latest/UserGuide/WorkingWithVirtualInterfaces.html) for network handoff.
- [Direct Connect resiliency](https://docs.aws.amazon.com/directconnect/latest/UserGuide/max-resiliency-set-up.html) for failure domains.
- [Pricing](https://aws.amazon.com/directconnect/pricing/pay-as-you-go/) for cost decisions.
