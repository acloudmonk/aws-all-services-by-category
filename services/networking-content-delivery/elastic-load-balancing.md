# Elastic Load Balancing

[Networking & Content Delivery](README.md) · [Amazon VPC](amazon-vpc.md) · [Amazon EC2](../compute/amazon-ec2.md) · [Amazon CloudFront](amazon-cloudfront.md)

Elastic Load Balancing distributes traffic to targets. Learn to choose a load balancer family, trace listener and target behavior, and safely roll out application changes across Availability Zones.

References reviewed December 9, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [ELB User Guide](https://docs.aws.amazon.com/elasticloadbalancing/latest/userguide/what-is-load-balancing.html) · [FAQ](https://aws.amazon.com/elasticloadbalancing/faqs/) · [Pricing](https://aws.amazon.com/elasticloadbalancing/pricing/) | Compare load-balancer families, common questions and the relevant charges. |
| [How ELB works](https://docs.aws.amazon.com/elasticloadbalancing/latest/userguide/how-elastic-load-balancing-works.html) · [Elastic Load Balancing v2 API](https://docs.aws.amazon.com/elasticloadbalancing/latest/APIReference/) · [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/elb.html) | Understand listeners, routing and target behavior and locate the applicable service limits. |
| [Application target groups](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-target-groups.html) · [NLB health checks](https://docs.aws.amazon.com/elasticloadbalancing/latest/network/target-group-health-checks.html) · [GWLB health checks](https://docs.aws.amazon.com/elasticloadbalancing/latest/gateway/health-checks.html) | Check protocol and health-check settings for application, network and gateway targets. |

## Topic-wise references

| Family | Decision factors |
| --- | --- |
| Application Load Balancer | HTTP-oriented routing by listener rules such as host and path. Review TLS handling, target types, response and application health. |
| Network Load Balancer | Transport-layer routing for applicable TCP, TLS, UDP and other supported listener protocols. Review network entry address requirements, target configuration and client IP behavior. |
| Gateway Load Balancer | Network appliance integration and transparent inspection for applicable architectures. Validate appliance registration, forwarding path and inspection health. |
| Classic Load Balancer | Earlier family for existing estate. Evaluate feature and target compatibility before migration. |

Trace the path from listener to rule and target group. Compare enabled zones, target registration and health separately from client-facing status. Review cross-zone attributes, draining, fail-open behavior and client flow longevity for the actual load balancer type. [How ELB works](https://docs.aws.amazon.com/elasticloadbalancing/latest/userguide/how-elastic-load-balancing-works.html) · [ELB FAQ](https://aws.amazon.com/elasticloadbalancing/faqs/)

### Evaluate a fictional ALB canary rollout

**Verification** Design exercise.

- **Requirements.** Route /api to two target groups for a canary, with one ready group in each of two AZs during normal operation. Keep a stable path available during rollout.
- **Design.** Define a host-and-path rule with weighted forwarding. Simulate a 90/10 split over 100 equally sized requests as a planning target. Compare the observed canary cohort with its health and error rate before increasing traffic.
- **Trade-off.** Weighted routing isolates a new version, but readiness and dependency failures can make a nominal share unsafe. Treat the split as an expected share. Review weighted-forwarding behavior for empty or unhealthy groups and make rollback ownership explicit.
- **Expected result.** Route an initial expected 10 requests to the canary, monitor independently and roll back the allocation if the canary becomes unhealthy.

| Stage | Stable and canary weights | Evidence |
| --- | --- | --- |
| Before deployment | 100 and 0 | Stable target capacity and baseline |
| Evaluate | 90 and 10 | Target health, application errors, latency and request counts by cohort |
| Roll back | 100 and 0 | Stable service recovered and canary traffic drained |

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| Requests match the wrong backend | Review listener protocol, ordered rule conditions, host/path and target group mapping. | [Application target groups](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-target-groups.html) |
| New targets remain unhealthy | Verify health check protocol, port, path, response code, and security group access. | [NLB health checks](https://docs.aws.amazon.com/elasticloadbalancing/latest/network/target-group-health-checks.html) |
| Delay after target removal | Inspect deregistration delay, connection lifetime and the deployment controller's health and draining sequence. | [How ELB works](https://docs.aws.amazon.com/elasticloadbalancing/latest/userguide/how-elastic-load-balancing-works.html) |

## Videos and training

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS Elastic Load Balancing (ELB) Overview - ALB, NLB, GWLB Explained for Beginners](https://www.youtube.com/watch?v=aOzC0pEmhqI) | CodeLucky | 2025-10 | Compare the three current load balancer families from a third-party overview. |
| [AWS re:Invent 2025 - Deep dive: The evolution of AWS load balancing and new capabilities (NET334)](https://www.youtube.com/watch?v=0sg7KtCuhh0) | AWS Events | 2025-12 | Use a recent AWS architecture session to trace current supported patterns. |
| [AWS re:Invent 2024 - Optimizing ELB traffic distribution for high availability (NET401)](https://www.youtube.com/watch?v=EhbFossuQhI) | AWS Events | 2024-12 | Study failure domains and target distribution during a disruption. |
| [What AWS Actually Uses Behind Its Load Balancers (ALB, NLB, GWLB Internals Explained)](https://www.youtube.com/watch?v=uei9WAszbiA) | DevXOps Tech | 2026-04 | Compare an independent view of traffic paths with the official family documentation. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| AWS CloudFormation | Review listener rule priority, conditions, actions and the intended weighted target groups. | [CloudFormation ListenerRule](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-elasticloadbalancingv2-listenerrule.html) |
| Terraform AWS provider | Compare forwarding settings, rule priority and the owning application. Keep rollback capacity in the original target group. | [Terraform lb_listener_rule](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/lb_listener_rule) |
| AWS CLI and SDK | Check which targets are healthy and why a target is unavailable. Read listener rule order separately to confirm which target group can receive the request. | [CLI describe-target-health](https://docs.aws.amazon.com/cli/latest/reference/elbv2/describe-target-health.html) · [Boto3 elbv2](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/elbv2.html) · [CLI describe-rules](https://docs.aws.amazon.com/cli/latest/reference/elbv2/describe-rules.html) |
| CI/CD or operational review | Use expected host and path cases plus healthy and unhealthy synthetic target results before promoting a rule. Define the signal for shifting traffic back. | [Application Load Balancer rule actions](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/rule-action-types.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Ingress and application ownership | Choose whether the load balancer is internal or internet-facing. Scope access to expected listeners and allow target access only for the applicable network path. Review TLS certificate and log ownership. |
| Health, availability and cost | Evaluate healthy capacity under zone impairment, and model load balancer hours, capacity units and related data processing. [ELB pricing](https://aws.amazon.com/elasticloadbalancing/pricing/) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Choose an ALB, NLB or GWLB for three workloads using [How ELB works](https://docs.aws.amazon.com/elasticloadbalancing/latest/userguide/how-elastic-load-balancing-works.html). | Match the request type, protocol and inspection requirement to an appropriate load balancer family. |
| 2 | Work through the [canary design](#evaluate-a-fictional-alb-canary-rollout). | Define a rollback signal before moving traffic. |
| 3 | Describe how listener rule order and target health each affect client observations. | Distinguish unexpected rule selection from a correctly selected but unhealthy target. |

## Start-here bookmarks

- [How Elastic Load Balancing works](https://docs.aws.amazon.com/elasticloadbalancing/latest/userguide/how-elastic-load-balancing-works.html) for component relationships.
- [Application target groups](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-target-groups.html) for health and routing.
- [Pricing](https://aws.amazon.com/elasticloadbalancing/pricing/) for capacity-unit models.
