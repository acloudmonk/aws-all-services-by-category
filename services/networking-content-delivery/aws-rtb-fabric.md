# AWS RTB Fabric

[Networking & Content Delivery](README.md) · [Amazon VPC](amazon-vpc.md) · [AWS PrivateLink](aws-privatelink.md) · [Elastic Load Balancing](elastic-load-balancing.md)

AWS RTB Fabric provides connectivity for advertising real-time bidding (RTB) applications and their partners. Learn to identify the requester and responder sides, choose link ownership and validate latency, delivery errors and partner isolation.

References reviewed December 9, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [RTB Fabric User Guide](https://docs.aws.amazon.com/rtb-fabric/latest/userguide/what-is-rtb-fabric.html) · [FAQ](https://aws.amazon.com/rtb-fabric/faqs/) · [Pricing](https://aws.amazon.com/rtb-fabric/pricing/) | Understand bidder and partner responsibilities, supported paths and charges. |
| [Getting started](https://docs.aws.amazon.com/rtb-fabric/latest/userguide/setting-up-aws-rtb-service.html) · [Gateways](https://docs.aws.amazon.com/rtb-fabric/latest/userguide/gateways.html) · [Links](https://docs.aws.amazon.com/rtb-fabric/latest/userguide/links.html) · [API reference](https://docs.aws.amazon.com/rtb-fabric/latest/api/) | Read gateway and link creation alongside the relevant request/response operations. |
| [Quotas and constraints](https://docs.aws.amazon.com/rtb-fabric/latest/userguide/quotas-and-constraints.html) · [High-availability architecture](https://aws.amazon.com/blogs/industries/building-highly-available-real-time-bidding-workloads-with-aws-rtb-fabric/) | Check quotas and failure domains before choosing a production bid path. |

## Topic-wise references

| Topic | What to learn | References |
| --- | --- | --- |
| Requester and responder | The requester initiates bid requests. The responder's gateway connects to its authorized application targets. A link connects the designated parties or supported endpoint model, and routing depends on gateway, link and application readiness. | [What is RTB Fabric?](https://docs.aws.amazon.com/rtb-fabric/latest/userguide/what-is-rtb-fabric.html) · [Links](https://docs.aws.amazon.com/rtb-fabric/latest/userguide/links.html) |
| Latency budget and errors | Track request and response time, timeouts, error classes and partner-specific load. A healthy link cannot establish that the partner application met its bid deadline. Inspect connection metrics and application processing independently. | [High availability](https://aws.amazon.com/blogs/industries/building-highly-available-real-time-bidding-workloads-with-aws-rtb-fabric/) |
| Scope and availability | Confirm Regions, gateways, target placement, link approval and rate limits for the partner path. Design a clear timeout fallback and prevent one partner's workload from affecting another. | [Quotas and constraints](https://docs.aws.amazon.com/rtb-fabric/latest/userguide/quotas-and-constraints.html) |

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

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| No partner requests appear | Check gateway and link state, agreed endpoint path, authorization and responder target readiness. | [Links](https://docs.aws.amazon.com/rtb-fabric/latest/userguide/links.html) |
| Deadline misses grow despite healthy gateways | Compare connection latency, responder processing and requester deadlines by partner. | [RTB Fabric CloudWatch metrics](https://docs.aws.amazon.com/rtb-fabric/latest/userguide/monitoring-cloudwatch.html) · [High availability](https://aws.amazon.com/blogs/industries/building-highly-available-real-time-bidding-workloads-with-aws-rtb-fabric/) |
| Errors rise after onboarding another partner | Confirm per-link workload, quota and backend isolation. Validate partner scope before raising concurrency. | [Quotas and constraints](https://docs.aws.amazon.com/rtb-fabric/latest/userguide/quotas-and-constraints.html) |

## Videos and training

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Unlocking the Future of AdTech: Empowering the Community with AWS RTB Fabric](https://www.youtube.com/watch?v=RP03TjCUMQI) | AWS for Media & Entertainment | 2025-11 | Identify the requester, responder and partner use cases. |
| [AWS re:Invent 2025 - AWS RTB Fabric: Real-time bidding workloads with your AdTech partners (IND379)](https://www.youtube.com/watch?v=imnB4Cmob4g) | AWS Events | 2025-12 | Trace partner onboarding and workload connectivity at launch. |
| [Inside AWS’s RTB Fabric: Sergio Serra on Reinventing Ad Tech Infrastructure](https://www.youtube.com/watch?v=8WBp0zhXpDc) | MarketectureTV | 2025-11 | Compare an independent industry discussion of latency and partner integration with current docs. |

Use the [link configuration guide](https://docs.aws.amazon.com/rtb-fabric/latest/userguide/links.html) for partner link acceptance, logs and modules.

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| AWS CloudFormation | Review gateway and peer link dependencies, partner acceptance and link settings before permitting traffic. | [CloudFormation RTB Fabric Link](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-rtbfabric-link.html) |
| Terraform AWS Cloud Control provider | Review the link and its gateway references using the AWS Cloud Control provider where supported. Keep partner identifiers and settings under change control. | [Terraform rtbfabric_link](https://registry.terraform.io/providers/hashicorp/awscc/latest/docs/resources/rtbfabric_link) |
| AWS CLI and SDK | Read link state and gateway references for the intended partner. Audit link acceptance and module or logging settings before moving traffic. | [CLI get-link](https://docs.aws.amazon.com/cli/latest/reference/rtbfabric/get-link.html) · [Boto3 rtbfabric](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/rtbfabric.html) · [RTB Fabric API](https://docs.aws.amazon.com/rtb-fabric/latest/api/) |
| CI/CD or operational review | Use fabricated bidder traffic to review tail latency, timeout boundaries and the per-partner fallback before changing a link. | [RTB Fabric link configuration](https://docs.aws.amazon.com/rtb-fabric/latest/userguide/links.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Partner access and traffic boundaries | Approve each partner relationship and restrict responder networking to intended targets. Limit logged payloads, and protect the ownership metadata that connects partner links. [RTB Fabric gateways](https://docs.aws.amazon.com/rtb-fabric/latest/userguide/gateways.html) |
| Latency, failure domains and cost | Plan capacity, regional availability and continuing cost against expected request volume. Keep fallback behavior independent for each partner. [Pricing](https://aws.amazon.com/rtb-fabric/pricing/) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Draw requester application, gateway, link, responder gateway and backend from [What is RTB Fabric?](https://docs.aws.amazon.com/rtb-fabric/latest/userguide/what-is-rtb-fabric.html). | Label which hop accepts requests, which link crosses the partner boundary and which backend returns a bid. |
| 2 | Run the [local deadline model](#evaluate-fictional-bidder-deadline-budgets). | Identify which owner can reduce each component. |
| 3 | Plan a safe rollout and a fallback for partner or gateway failure using the [availability guide](https://aws.amazon.com/blogs/industries/building-highly-available-real-time-bidding-workloads-with-aws-rtb-fabric/). | Specify what triggers a fallback, who owns it and which latency and error signals validate recovery. |

## Start-here bookmarks

- [Gateways](https://docs.aws.amazon.com/rtb-fabric/latest/userguide/gateways.html) and [Links](https://docs.aws.amazon.com/rtb-fabric/latest/userguide/links.html) for connection setup.
- [Availability architecture](https://aws.amazon.com/blogs/industries/building-highly-available-real-time-bidding-workloads-with-aws-rtb-fabric/) for redundancy.
- [Quotas and constraints](https://docs.aws.amazon.com/rtb-fabric/latest/userguide/quotas-and-constraints.html) for service limits.
