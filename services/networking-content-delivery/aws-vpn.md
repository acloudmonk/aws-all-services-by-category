# AWS VPN

[Networking & Content Delivery](README.md) · [Amazon VPC](amazon-vpc.md) · [AWS Transit Gateway](aws-transit-gateway.md) · [AWS Direct Connect](aws-direct-connect.md) · [AWS Verified Access](aws-verified-access.md)

AWS offers Client VPN for remote access and Site-to-Site VPN for IPsec connectivity between networks. Learn to choose the correct model and analyze route, authorization and tunnel evidence independently.

References reviewed December 9, 2026.

## Official documentation and service essentials

- [AWS VPN FAQ](https://aws.amazon.com/vpn/faqs/) · [Pricing](https://aws.amazon.com/vpn/pricing/) · [Client VPN guide](https://docs.aws.amazon.com/vpn/latest/clientvpn-admin/how-it-works.html) · [Site-to-Site VPN guide](https://docs.aws.amazon.com/vpn/latest/s2svpn/how_it_works.html)
- [Client VPN CLI](https://docs.aws.amazon.com/cli/latest/reference/ec2/create-client-vpn-endpoint.html) · [Site-to-Site VPN CLI](https://docs.aws.amazon.com/cli/latest/reference/ec2/create-vpn-connection.html) · [Site-to-Site quotas](https://docs.aws.amazon.com/vpn/latest/s2svpn/vpn-limits.html) · [Client VPN quotas](https://docs.aws.amazon.com/vpn/latest/clientvpn-admin/limits.html)
- [Get started with Client VPN](https://docs.aws.amazon.com/vpn/latest/clientvpn-admin/cvpn-getting-started.html) · [Monitor Site-to-Site VPN](https://docs.aws.amazon.com/vpn/latest/s2svpn/monitoring-overview-vpn.html)

## Topic-wise references

- **Client VPN.** A client authenticates to an endpoint. Review the target network association, endpoint routing, authorization rules and destination security controls. Split-tunnel behavior changes what routes the client receives and how other traffic leaves the client. [How Client VPN works](https://docs.aws.amazon.com/vpn/latest/clientvpn-admin/how-it-works.html) · [Client authorization rules](https://docs.aws.amazon.com/vpn/latest/clientvpn-admin/cvpn-working-rules.html)
- **Site-to-Site VPN.** The connection uses two AWS-side tunnels and a customer gateway configuration. Choose the appropriate virtual private gateway or transit gateway and static or dynamic route model where supported. Test both tunnels, route advertisements and return reachability. [How Site-to-Site VPN works](https://docs.aws.amazon.com/vpn/latest/s2svpn/how_it_works.html)
- **Layered diagnostics.** A tunnel can be up while the route or security policy still blocks an application. Inspect client or IKE/IPsec status, routes and authorization, then host and service telemetry. [Site-to-Site monitoring](https://docs.aws.amazon.com/vpn/latest/s2svpn/monitoring-overview-vpn.html)

### Design separate paths for staff and a branch

**Verification** Design exercise.

- **Requirements.** Remote staff need access to a reporting subnet. A branch network needs routed connectivity to shared applications and must tolerate one tunnel outage.
- **Design.** Use Client VPN with identity and destination authorization for staff. Peer the branch through a Site-to-Site VPN with both tunnels configured and a known return route. Assume nonoverlapping test address ranges and approved cryptographic settings.
- **Trade-off.** Internet VPN provides an alternate path without a dedicated circuit. Test throughput, jitter and backup paths before relying on it for critical traffic.
- **Expected result.** The staff connection without subnet authorization is triaged independently from a branch with a down tunnel and working backup.

| Scenario | First check | Outcome |
| --- | --- | --- |
| Staff authentication succeeds, reporting subnet denied | Compare client routes, group authorization and destination rules | Fix the approved access path |
| Branch tunnel A fails while B is healthy | Check routing and throughput on B | Verify continuity on the backup |
| Both branch tunnels show up but app unreachable | Compare routes in both directions and application reachability | Investigate routing or application policy |

## Development and troubleshooting tools

| Symptom | Evidence to inspect |
| --- | --- |
| Staff connects but sees no private application | Verify the configured target network, client routes and authorization. [Client authorization rules](https://docs.aws.amazon.com/vpn/latest/clientvpn-admin/cvpn-working-rules.html) |
| Site tunnel flaps | Use tunnel status and logs to separate IKE/IPsec failures from BGP or route convergence. [CloudWatch VPN monitor](https://docs.aws.amazon.com/vpn/latest/s2svpn/monitoring-cloudwatch-vpn.html) |
| Traffic works only in one direction | Review route propagation and return path plus network security controls. [How Site-to-Site VPN works](https://docs.aws.amazon.com/vpn/latest/s2svpn/how_it_works.html) |

## Videos and training

### Foundations

- [Setup an AWS Site-to-Site Virtual Private Network (VPN)](https://www.youtube.com/watch?v=7tTrN8WXMlg) · Digital Cloud Training. Follow an independent Site-to-Site VPN setup.
- [AWS to On-premises Site-to-Site VPN Setup](https://www.youtube.com/watch?v=mD6rUZ8DXbo) · AWS with Chetan. Map the customer gateway and on-premises responsibilities.
- [AWS Client VPN | AWS Networking](https://www.youtube.com/watch?v=S9BpR6ewLhs) · Cloud Guru. Study remote user authentication and AWS Client VPN routing.

### Architecture and troubleshooting

- [AWS Site-to-Site VPN: Tunnel Endpoint Lifecycle Control and Tunnel Logs](https://www.youtube.com/watch?v=dEsQLKZ-E6g) · Amazon Web Services. Use tunnel logs to distinguish IPsec lifecycle and path health.
- [How do I check the current status of my VPN tunnel?](https://www.youtube.com/watch?v=EjpRCTqGqaI) · Amazon Web Services. Identify the AWS evidence that confirms which tunnel is up.

## DevOps and infrastructure as code

- Version Client VPN authorization and association separately from customer tunnel routing. Document owner, change sequencing and test destinations. [CloudFormation VPNConnection](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-ec2-vpnconnection.html)
- Alarm on individual tunnel state and monitor synthetic app checks over each permitted path. Keep connection logs under the applicable retention policy.

## Security and enterprise architecture

- Protect client certificates or workload credentials, require appropriate user authentication, and separate network access approval from tunnel operations.
- Use approved IPsec configurations and secure handling of secrets. Validate both tunnels, nonoverlapping prefixes and applicable endpoint, association or connection charges. [VPN FAQ](https://aws.amazon.com/vpn/faqs/) · [Pricing](https://aws.amazon.com/vpn/pricing/)

## Study plan

1. Map remote-user and branch-network use cases to the appropriate VPN model.
2. Work through the [two-path design](#design-separate-paths-for-staff-and-a-branch) and name the first failing layer in each case.
3. Compare VPN with [Direct Connect](aws-direct-connect.md) for a steady hybrid load.

## Start-here bookmarks

- [Client VPN guide](https://docs.aws.amazon.com/vpn/latest/clientvpn-admin/how-it-works.html) for client access.
- [Site-to-Site VPN guide](https://docs.aws.amazon.com/vpn/latest/s2svpn/how_it_works.html) for routed tunnels.
- [VPN pricing](https://aws.amazon.com/vpn/pricing/) for model-specific charges.
