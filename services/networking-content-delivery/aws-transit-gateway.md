# AWS Transit Gateway

[Networking & Content Delivery](README.md) · [Amazon VPC](amazon-vpc.md) · [AWS Direct Connect](aws-direct-connect.md) · [AWS VPN](aws-vpn.md)

AWS Transit Gateway provides a central routing layer for connected VPCs and hybrid networks. Learn how table association, route propagation, route preference and return paths affect segmentation.

References reviewed December 9, 2026.

## Official documentation and service essentials

- [Transit Gateway guide](https://docs.aws.amazon.com/vpc/latest/tgw/what-is-transit-gateway.html) · [FAQ](https://aws.amazon.com/transit-gateway/faqs/) · [Pricing](https://aws.amazon.com/transit-gateway/pricing/)
- [How Transit Gateway works](https://docs.aws.amazon.com/vpc/latest/tgw/how-transit-gateways-work.html) · [CreateTransitGateway API](https://docs.aws.amazon.com/AWSEC2/latest/APIReference/API_CreateTransitGateway.html) · [Transit Gateway quotas](https://docs.aws.amazon.com/vpc/latest/tgw/transit-gateway-quotas.html)
- [Amazon VPC endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/vpc-service.html)

## Topic-wise references

- **Attachment and ingress table.** An attachment is associated with a transit gateway route table used for traffic entering the transit gateway from that attachment. Propagation populates prefixes in selected tables. Validate the VPC subnet route, attachment association, destination lookup and return path in sequence. [How Transit Gateway works](https://docs.aws.amazon.com/vpc/latest/tgw/how-transit-gateways-work.html)
- **Segmentation and priority.** Separate tables for production, development and shared services where their access differs. Review static routes, propagation, blackholes and longest-prefix behavior. AWS documents additional preferences for equal prefixes and different attachment types. [How Transit Gateway works](https://docs.aws.amazon.com/vpc/latest/tgw/how-transit-gateways-work.html)
- **Inspection and cost.** When routing through a stateful inspection VPC, confirm return symmetry and documented appliance-mode requirements. Review attachment-hour and data-processing costs against expected paths. [Transit Gateway guide](https://docs.aws.amazon.com/vpc/latest/tgw/what-is-transit-gateway.html) · [Pricing](https://aws.amazon.com/transit-gateway/pricing/)

### Evaluate fictional segmented transit routes

**Verification** Simulated.

- **Requirements.** An isolated development attachment can reach shared services but must not reach production.
- **Design.** Model a development ingress table with a default inspection route, an explicit shared-services route and a more specific production blackhole. Check longest prefix, then separately check return routes during design review.
- **Trade-off.** An explicit discard can prevent fallback through a broader route. It also needs ownership and review when new production ranges are allocated.
- **Expected result.** Shared services use their attachment, production is discarded and unrelated addresses use the explicit default. The local model uses synthetic addresses and omits equal-prefix priority.

Save the example locally and run it with Python 3. It uses synthetic inputs and the standard library without network access.

```python
from ipaddress import ip_address, ip_network

entries = [
    (ip_network("0.0.0.0/0"), "inspection"),
    (ip_network("10.20.0.0/16"), "shared services"),
    (ip_network("10.30.0.0/16"), "discard"),
]


def next_hop(destination):
    address = ip_address(destination)
    return max((entry for entry in entries if address in entry[0]),
               key=lambda entry: entry[0].prefixlen)[1]


cases = ["10.20.1.4", "10.30.1.4", "192.0.2.4"]
assert [next_hop(address) for address in cases] == ["shared services", "discard", "inspection"]
for address in cases:
    print(f"{address}: {next_hop(address)}")
```

```text
10.20.1.4: shared services
10.30.1.4: discard
192.0.2.4: inspection
```

## Development and troubleshooting tools

| Symptom | Evidence to inspect |
| --- | --- |
| The attachment is available but unreachable | Verify source VPC subnet route, source table association and destination route, then verify the reverse path. [How Transit Gateway works](https://docs.aws.amazon.com/vpc/latest/tgw/how-transit-gateways-work.html) |
| A new prefix reaches an unexpected domain | Review propagation scope, static routes and prefix specificity in the ingress table. [How Transit Gateway works](https://docs.aws.amazon.com/vpc/latest/tgw/how-transit-gateways-work.html) |
| Stateful inspection observes only one direction | Compare both directions' routes and the relevant appliance-mode configuration. [Transit Gateway guide](https://docs.aws.amazon.com/vpc/latest/tgw/what-is-transit-gateway.html) |

## Videos and training

- [AWS Transit Gateway Tutorial (Hands On)](https://www.youtube.com/watch?v=-bbAXe9NS4c) · Cloud Guru. Follow an independent attachment and route setup.
- [AWS Networking: Cross-Account VPC Connectivity with Transit Gateway | VPC Peering vs Transit Gateway](https://www.youtube.com/watch?v=0oFA85riqO4) · SuccPinn Cloud & DevOps + AI. Compare multi-account attachments with VPC peering.
- [AWS re:Invent 2024 - Dive into the depths of routing on AWS (NET318)](https://www.youtube.com/watch?v=2tHMnbTj4pw) · AWS Events. Trace route selection and return paths in a detailed architecture session.
- [AWS re:Invent 2020: Using AWS Transit Gateway for your multicast workloads](https://www.youtube.com/watch?v=7TOgcS4Uj2E) · AWS Events. Review multicast as a specialized transit gateway design. Verify present-day support before adopting it.

## DevOps and infrastructure as code

- Declare table association and propagation explicitly and review a before-and-after reachability matrix. [CloudFormation TransitGatewayRouteTableAssociation](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-ec2-transitgatewayroutetableassociation.html)
- Use flow evidence and inventory to verify the paths after a change. Track account ownership and ensure default association settings match the intended segmentation.

## Security and enterprise architecture

- Separate network-table administration and attachment requests. Review shared routing approval, permitted prefixes and inspection owner before accepting a new account.
- Design redundant paths and document asymmetric routing and overlapping CIDR risks. Include expected attachment and data processing charges. [Transit Gateway pricing](https://aws.amazon.com/transit-gateway/pricing/)

## Study plan

1. Draw a traffic path using the [Transit Gateway guide](https://docs.aws.amazon.com/vpc/latest/tgw/how-transit-gateways-work.html) and label the ingress table.
2. Run the [route lookup model](#evaluate-fictional-segmented-transit-routes) and explain which reverse route the result assumes.
3. Design a production and development route-table matrix for two VPCs and a hybrid connection.

## Start-here bookmarks

- [How Transit Gateway works](https://docs.aws.amazon.com/vpc/latest/tgw/how-transit-gateways-work.html) for propagation and preference.
- [Quotas](https://docs.aws.amazon.com/vpc/latest/tgw/transit-gateway-quotas.html) and [pricing](https://aws.amazon.com/transit-gateway/pricing/) for sizing.
