# AWS Network Firewall

[Security, Identity & Compliance](README.md) · [Amazon VPC](../networking-content-delivery/amazon-vpc.md) · [AWS Transit Gateway](../networking-content-delivery/aws-transit-gateway.md) · [AWS Firewall Manager](aws-firewall-manager.md)

AWS Network Firewall inspects and filters traffic routed through its endpoints. Learn to review routing symmetry, policy evaluation and diagnostic evidence for approved traffic.

References reviewed December 9, 2026.

## Official documentation and service essentials

- [Network Firewall Developer Guide](https://docs.aws.amazon.com/network-firewall/latest/developerguide/what-is-aws-network-firewall.html)
- [FAQ](https://aws.amazon.com/network-firewall/faqs/)
- [Pricing](https://aws.amazon.com/network-firewall/pricing/)
- [CLI](https://docs.aws.amazon.com/cli/latest/reference/network-firewall/)
- [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/network-firewall.html)

## Topic-wise references

- **Routing is an explicit dependency.** Trace the workload route, firewall endpoint and return path across Availability Zones. When using a centralized inspection VPC, confirm transit gateway routing and stateful symmetry. [How it works](https://docs.aws.amazon.com/network-firewall/latest/developerguide/how-it-works.html)
- **Stateless and stateful evaluation.** Read the rule engine and default actions together. A stateless decision can pass, drop or forward to stateful inspection according to policy. Match stateful policy ordering and logging to the intended design. [Rule engines](https://docs.aws.amazon.com/network-firewall/latest/developerguide/firewall-rules-engines.html)
- **Operational evidence.** Check endpoint status and expected routes before interpreting log presence. Scope logging by requirements and use sanitized test fixtures. [Network Firewall logging](https://docs.aws.amazon.com/network-firewall/latest/developerguide/firewall-logging.html)

### Trace approved traffic through an inspection path

**Verification** Design exercise.

- **Requirements.** An approved workload and service need two-way communication through a stateful inspection VPC.
- **Design.** Trace outbound and return hops and verify both use the same intended stateful path. Run the review as a design exercise.
- **Trade-off.** Central inspection makes policy consistent and adds dependencies on routing, capacity and endpoint health.
- **Expected result.** The symmetric path is eligible for inspection. An asymmetric design is held before rollout.

| Observation | First check or decision |
| --- | --- |
| Forward and reverse use the approved inspection path | Evaluate expected policy and record flow evidence |
| Return bypasses the inspection path | Hold rollout and ask the routing owner to reconcile both directions |
| Routes match, approved traffic still fails | Review documented stateful rule order and configured default action |

## Development and troubleshooting tools

| Symptom | Evidence to inspect |
| --- | --- |
| Traffic never appears in firewall logs | Check endpoint status, route matches and configured logging first. |
| Only replies fail | Trace both directions and check stateful inspection path and firewall policy. |
| A rollout blocks approved traffic | Compare observed action and rule order with the approved positive test matrix. |

## Videos and training

- [AWS Network Firewall — Deep Packet Inspection for Your VPC | AWS Security Specialty SCS-C02](https://www.youtube.com/watch?v=lqjorffcAY8) · Network Intelligence. Use a third-party overview to understand traffic inspection placement.
- [Solving with AWS Solutions: Firewall Automation for Network Traffic on AWS](https://www.youtube.com/watch?v=So_lZGByrBw) · Amazon Web Services. Review an AWS solution and its infrastructure boundaries.
- [AWS re:Invent 2020: Which inspection architecture is right for you?](https://www.youtube.com/watch?v=6TY7Ev9PhuE) · AWS Events. Compare inspection paths and confirm current deployment patterns.
- [AWS re:Invent 2020: Introducing AWS Network Firewall](https://www.youtube.com/watch?v=CISgqpVn75Q) · AWS Events. Use the launch overview for the two rule engines.

## DevOps and infrastructure as code

- Version firewall policy, configuration and route dependencies. Test expected allowed and denied traffic with synthetic inputs before a change.
- Keep rollback for both policies and routes. [Firewall endpoint management](https://docs.aws.amazon.com/network-firewall/latest/developerguide/firewall-managing.html)

## Security and enterprise architecture

- Restrict policy and route changes to approved operators. Scope logs and minimize sensitive network metadata exposure.
- Design endpoint redundancy and cost by Region and AZ, including inspection and related connectivity charges.

## Study plan

1. Trace an approved request and return through the intended endpoint.
2. Work through [trace approved traffic through an inspection path](#trace-approved-traffic-through-an-inspection-path). Locate the first bad assumption in a hypothetical asymmetric topology.
3. Write a preflight and rollback checklist for an inspection policy change.

## Start-here bookmarks

- [Network Firewall Developer Guide](https://docs.aws.amazon.com/network-firewall/latest/developerguide/what-is-aws-network-firewall.html) for the operating model.
- [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/network-firewall.html) for service-specific constraints.
- [Trace approved traffic through an inspection path](#trace-approved-traffic-through-an-inspection-path) for a worked example.
