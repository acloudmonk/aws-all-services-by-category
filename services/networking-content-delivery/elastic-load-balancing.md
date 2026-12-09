# Elastic Load Balancing

[Networking & Content Delivery](README.md) · [Amazon VPC](amazon-vpc.md) · [Amazon EC2](../compute/amazon-ec2.md) · [Amazon CloudFront](amazon-cloudfront.md)

Elastic Load Balancing distributes traffic to targets. Learn to choose a load balancer family, trace listener and target behavior, and safely roll out application changes across Availability Zones.

References reviewed December 9, 2026.

## Official documentation and service essentials

- [ELB User Guide](https://docs.aws.amazon.com/elasticloadbalancing/latest/userguide/what-is-load-balancing.html) · [FAQ](https://aws.amazon.com/elasticloadbalancing/faqs/) · [Pricing](https://aws.amazon.com/elasticloadbalancing/pricing/)
- [How ELB works](https://docs.aws.amazon.com/elasticloadbalancing/latest/userguide/how-elastic-load-balancing-works.html) · [Elastic Load Balancing v2 API](https://docs.aws.amazon.com/elasticloadbalancing/latest/APIReference/) · [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/elb.html)
- [Application target groups](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-target-groups.html) · [NLB health checks](https://docs.aws.amazon.com/elasticloadbalancing/latest/network/target-group-health-checks.html) · [GWLB health checks](https://docs.aws.amazon.com/elasticloadbalancing/latest/gateway/health-checks.html)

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

| Symptom | Evidence to inspect |
| --- | --- |
| Requests match the wrong backend | Review listener protocol, ordered rule conditions, host/path and target group mapping. [Application target groups](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-target-groups.html) |
| New targets remain unhealthy | Verify health check protocol, port, path, response code, and security group access. [NLB health checks](https://docs.aws.amazon.com/elasticloadbalancing/latest/network/target-group-health-checks.html) |
| Delay after target removal | Inspect deregistration delay, connection lifetime and the deployment controller's health and draining sequence. [How ELB works](https://docs.aws.amazon.com/elasticloadbalancing/latest/userguide/how-elastic-load-balancing-works.html) |

## Videos and training

- [AWS Elastic Load Balancing (ELB) Overview - ALB, NLB, GWLB Explained for Beginners](https://www.youtube.com/watch?v=aOzC0pEmhqI) · CodeLucky. Compare the three current load balancer families from a third-party overview.
- [AWS re:Invent 2025 - Deep dive: The evolution of AWS load balancing and new capabilities (NET334)](https://www.youtube.com/watch?v=0sg7KtCuhh0) · AWS Events. Use a recent AWS architecture session to trace current supported patterns.
- [AWS re:Invent 2024 - Optimizing ELB traffic distribution for high availability (NET401)](https://www.youtube.com/watch?v=EhbFossuQhI) · AWS Events. Study failure domains and target distribution during a disruption.
- [What AWS Actually Uses Behind Its Load Balancers (ALB, NLB, GWLB Internals Explained)](https://www.youtube.com/watch?v=uei9WAszbiA) · DevXOps Tech. Compare an independent view of traffic paths with the official family documentation.

## DevOps and infrastructure as code

- Version listener and target-group properties, health checks and rollout weights. Review target readiness and rollback capacity before shifting production traffic. [CloudFormation ListenerRule](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-elasticloadbalancingv2-listenerrule.html)
- Track backend and load balancer metrics separately. Validate representative hostnames and endpoints using planned regression checks.

## Security and enterprise architecture

- Choose whether the load balancer is internal or internet-facing. Scope access to expected listeners and allow target access only for the applicable network path. Review TLS certificate and log ownership.
- Evaluate healthy capacity under zone impairment, and model load balancer hours, capacity units and related data processing. [ELB pricing](https://aws.amazon.com/elasticloadbalancing/pricing/)

## Study plan

1. Choose an ALB, NLB or GWLB for three workloads using [How ELB works](https://docs.aws.amazon.com/elasticloadbalancing/latest/userguide/how-elastic-load-balancing-works.html).
2. Work through the [canary design](#evaluate-a-fictional-alb-canary-rollout) and define a rollback signal before moving traffic.
3. Describe how listener rule order and target health each affect client observations.

## Start-here bookmarks

- [How Elastic Load Balancing works](https://docs.aws.amazon.com/elasticloadbalancing/latest/userguide/how-elastic-load-balancing-works.html) for component relationships.
- [Application target groups](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-target-groups.html) for health and routing.
- [Pricing](https://aws.amazon.com/elasticloadbalancing/pricing/) for capacity-unit models.
