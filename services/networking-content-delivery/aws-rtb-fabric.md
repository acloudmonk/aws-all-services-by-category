# AWS RTB Fabric

[Networking & Content Delivery](README.md) · [Amazon VPC](amazon-vpc.md) · [AWS PrivateLink](aws-privatelink.md) · [Elastic Load Balancing](elastic-load-balancing.md)

AWS RTB Fabric provides connectivity for advertising real-time bidding (RTB) applications and their partners. Learn to identify the requester and responder sides, choose link ownership and validate latency, delivery errors and partner isolation.

References reviewed December 9, 2026.

## Official documentation and service essentials

- [RTB Fabric User Guide](https://docs.aws.amazon.com/rtb-fabric/latest/userguide/what-is-rtb-fabric.html) · [FAQ](https://aws.amazon.com/rtb-fabric/faqs/) · [Pricing](https://aws.amazon.com/rtb-fabric/pricing/)
- [Getting started](https://docs.aws.amazon.com/rtb-fabric/latest/userguide/setting-up-aws-rtb-service.html) · [Gateways](https://docs.aws.amazon.com/rtb-fabric/latest/userguide/gateways.html) · [Links](https://docs.aws.amazon.com/rtb-fabric/latest/userguide/links.html) · [API reference](https://docs.aws.amazon.com/rtb-fabric/latest/api/)
- [Quotas and constraints](https://docs.aws.amazon.com/rtb-fabric/latest/userguide/quotas-and-constraints.html) · [High-availability architecture](https://aws.amazon.com/blogs/industries/building-highly-available-real-time-bidding-workloads-with-aws-rtb-fabric/)

## Topic-wise references

- **Requester and responder.** The requester initiates bid requests. The responder's gateway connects to its authorized application targets. A link connects the designated parties or supported endpoint model, and routing depends on gateway, link and application readiness. [What is RTB Fabric?](https://docs.aws.amazon.com/rtb-fabric/latest/userguide/what-is-rtb-fabric.html) · [Links](https://docs.aws.amazon.com/rtb-fabric/latest/userguide/links.html)
- **Latency budget and errors.** Track request and response time, timeouts, error classes and partner-specific load. A healthy link cannot establish that the partner application met its bid deadline. Inspect connection metrics and application processing independently. [High availability](https://aws.amazon.com/blogs/industries/building-highly-available-real-time-bidding-workloads-with-aws-rtb-fabric/)
- **Scope and availability.** Confirm Regions, gateways, target placement, link approval and rate limits for the partner path. Design a clear timeout fallback and prevent one partner's workload from affecting another. [Quotas and constraints](https://docs.aws.amazon.com/rtb-fabric/latest/userguide/quotas-and-constraints.html)

### Evaluate fictional bidder deadline budgets

**Verification** Simulated.

- **Requirements.** The requester has 100 ms to receive a response. Reserve 15 ms before the partner path and 10 ms for result handling. Two fictional partners have different network and service durations.
- **Design.** Add prep time, total network round trip, partner processing and finalization. Model each partner independently and classify its deadline.
- **Trade-off.** A shorter deadline frees requester capacity sooner while dropping slower responses. Production designs need distributions and timeout metrics alongside averages.
- **Expected result.** A 50 ms processing partner with 12 ms round trip fits at 87 ms. A 70 ms partner with the same network takes 107 ms and misses the deadline.

Save the example locally and run it with Python 3. It uses synthetic inputs and the standard library without network access.

```python
deadline = 100
local_work = 15 + 10
partners = {"demo-fast": (12, 50), "demo-slow": (12, 70)}
total_time = {
    partner: local_work + network_round_trip + service
    for partner, (network_round_trip, service) in partners.items()
}
assert total_time == {"demo-fast": 87, "demo-slow": 107}
for partner, elapsed in total_time.items():
    outcome = "within deadline" if elapsed <= deadline else "deadline missed"
    print(f"{partner}: {elapsed} ms, {outcome}")
```

```text
demo-fast: 87 ms, within deadline
demo-slow: 107 ms, deadline missed
```

## Development and troubleshooting tools

| Symptom | Evidence to inspect |
| --- | --- |
| No partner requests appear | Check gateway and link state, agreed endpoint path, authorization and responder target readiness. [Links](https://docs.aws.amazon.com/rtb-fabric/latest/userguide/links.html) |
| Deadline misses grow despite healthy gateways | Compare connection latency, responder processing and requester deadlines by partner. [RTB Fabric CloudWatch metrics](https://docs.aws.amazon.com/rtb-fabric/latest/userguide/monitoring-cloudwatch.html) · [High availability](https://aws.amazon.com/blogs/industries/building-highly-available-real-time-bidding-workloads-with-aws-rtb-fabric/) |
| Errors rise after onboarding another partner | Confirm per-link workload, quota and backend isolation. Validate partner scope before raising concurrency. [Quotas and constraints](https://docs.aws.amazon.com/rtb-fabric/latest/userguide/quotas-and-constraints.html) |

## Videos and training

- [Unlocking the Future of AdTech: Empowering the Community with AWS RTB Fabric](https://www.youtube.com/watch?v=RP03TjCUMQI) · AWS for Media & Entertainment. Identify the requester, responder and partner use cases.
- [AWS re:Invent 2025 - AWS RTB Fabric: Real-time bidding workloads with your AdTech partners (IND379)](https://www.youtube.com/watch?v=imnB4Cmob4g) · AWS Events. Trace partner onboarding and workload connectivity at launch.
- [Inside AWS’s RTB Fabric: Sergio Serra on Reinventing Ad Tech Infrastructure](https://www.youtube.com/watch?v=8WBp0zhXpDc) · MarketectureTV. Compare an independent industry discussion of latency and partner integration with current docs.

Use the [link configuration guide](https://docs.aws.amazon.com/rtb-fabric/latest/userguide/links.html) for partner link acceptance, logs and modules.

## DevOps and infrastructure as code

- Keep gateway ownership, link identifiers and partner routing assumptions in a controlled deployment record. Verify change results with the [RTB Fabric API](https://docs.aws.amazon.com/rtb-fabric/latest/api/).
- Test a fictional launch, timeout and partner failure locally before defining real service-level objectives. Monitor error cohorts and partner-specific tail latency.

## Security and enterprise architecture

- Approve each partner relationship and restrict responder networking to intended targets. Limit logged payloads, and protect the ownership metadata that connects partner links. [RTB Fabric gateways](https://docs.aws.amazon.com/rtb-fabric/latest/userguide/gateways.html)
- Plan capacity, regional availability and continuing cost against expected request volume. Keep fallback behavior independent for each partner. [Pricing](https://aws.amazon.com/rtb-fabric/pricing/)

## Study plan

1. Draw requester application, gateway, link, responder gateway and backend from [What is RTB Fabric?](https://docs.aws.amazon.com/rtb-fabric/latest/userguide/what-is-rtb-fabric.html).
2. Run the [local deadline model](#evaluate-fictional-bidder-deadline-budgets) and identify which owner can reduce each component.
3. Plan a safe rollout and a fallback for partner or gateway failure using the [availability guide](https://aws.amazon.com/blogs/industries/building-highly-available-real-time-bidding-workloads-with-aws-rtb-fabric/).

## Start-here bookmarks

- [Gateways](https://docs.aws.amazon.com/rtb-fabric/latest/userguide/gateways.html) and [Links](https://docs.aws.amazon.com/rtb-fabric/latest/userguide/links.html) for connection setup.
- [Availability architecture](https://aws.amazon.com/blogs/industries/building-highly-available-real-time-bidding-workloads-with-aws-rtb-fabric/) for redundancy.
- [Quotas and constraints](https://docs.aws.amazon.com/rtb-fabric/latest/userguide/quotas-and-constraints.html) for service limits.
