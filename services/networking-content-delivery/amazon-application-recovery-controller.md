# Amazon Application Recovery Controller (ARC)

[Networking & Content Delivery](README.md) · [Amazon Route 53](amazon-route-53.md) · [Elastic Load Balancing](elastic-load-balancing.md) · [Amazon VPC](amazon-vpc.md)

Amazon Application Recovery Controller gives operators tools to shift traffic and coordinate application recovery. Learn to choose the right recovery mechanism and prove that the destination can carry traffic before moving it.

References reviewed December 9, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [ARC Developer Guide](https://docs.aws.amazon.com/r53recovery/latest/dg/) · [FAQ](https://aws.amazon.com/application-recovery-controller/faqs/) · [Pricing](https://aws.amazon.com/application-recovery-controller/pricing/) | Find the product guide, operating questions and pricing for the recovery capabilities you plan to use. |
| [Compare recovery capabilities](https://docs.aws.amazon.com/r53recovery/latest/dg/compare-capabilities.html) · [Region switch plans](https://docs.aws.amazon.com/r53recovery/latest/dg/region-switch-plans.html) · [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/arc.html) | Compare zonal and Regional options, then check plan structure and service limits. |
| [Routing control API](https://docs.aws.amazon.com/recovery-cluster/latest/api/what-is-recovery-control.html) · [ARC zonal shift CLI](https://docs.aws.amazon.com/cli/latest/reference/arc-zonal-shift/) | Separate Regional recovery controls from the zonal shift API surface. |

## Topic-wise references

| Topic | What to learn | References |
| --- | --- | --- |
| Zonal shift and autoshift | For supported resources, a zonal shift diverts traffic away from an Availability Zone for a limited period. Autoshift handles supported cases automatically after configuration. Check load balancer behavior, healthy capacity in the remaining zones, practice runs and how to end a shift. | [Multi-AZ recovery](https://docs.aws.amazon.com/r53recovery/latest/dg/multi-az.html) · [How zonal shift works](https://docs.aws.amazon.com/r53recovery/latest/dg/arc-zonal-shift.how-it-works.html) |
| Routing control | ARC routing control states can influence configured Route 53 DNS routing. Safety rules help guard combinations of states. Review cluster endpoints, client DNS caching and preauthorized operators before a disaster. | [Routing control API](https://docs.aws.amazon.com/recovery-cluster/latest/api/what-is-recovery-control.html) |
| Region switch | A Region switch plan coordinates a recovery workflow across Regions and dependencies. Separate traffic movement from data readiness, application startup and post-shift verification. A traffic shift cannot establish that the new Region has sufficiently current data. | [Region switch plans](https://docs.aws.amazon.com/r53recovery/latest/dg/region-switch-plans.html) |

### Evaluate a fictional Region switch preflight

**Verification** Simulated.

- **Requirements.** A recovery Region must handle 600 requests per second. Its replication lag must be at most five minutes before the application owner approves a traffic change.
- **Design.** Evaluate both conditions against a synthetic incident report before advancing to a DNS step.
- **Trade-off.** Conservative gating protects the recovery point and hot path. An incident commander still needs a documented decision process when availability and data recovery objectives conflict.
- **Expected result.** Capacity alone passes. Stale data or insufficient capacity blocks a move.

Save the example locally and run it with Python 3. It uses synthetic inputs and the standard library without network access.

```python
target_capacity = 600
maximum_lag = 5
cases = {"ready": (650, 3), "data late": (650, 9), "capacity low": (450, 2)}
decision = {
    name: capacity >= target_capacity and lag <= maximum_lag
    for name, (capacity, lag) in cases.items()
}
assert decision == {"ready": True, "data late": False, "capacity low": False}
for name, eligible in decision.items():
    print(f"{name}: {'ready for approval' if eligible else 'hold traffic'}")
```

```text
ready: ready for approval
data late: hold traffic
capacity low: hold traffic
```

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| Traffic persists after a move | Check shift status, endpoint health, long-lived connections and client DNS cache. Verify a fresh client's route against production metrics. | [Compare capabilities](https://docs.aws.amazon.com/r53recovery/latest/dg/compare-capabilities.html) |
| A routing control transition is rejected | Verify the requested state against the safety rules and confirm the data-plane endpoint and authorization. | [Routing control API](https://docs.aws.amazon.com/recovery-cluster/latest/api/what-is-recovery-control.html) · [CLI list-routing-controls](https://docs.aws.amazon.com/cli/latest/reference/route53-recovery-cluster/list-routing-controls.html) |
| Region switch halts partway | Review the failed workflow step, its permissions and the resulting resource state before deciding whether to resume or reverse. | [Region switch plans](https://docs.aws.amazon.com/r53recovery/latest/dg/region-switch-plans.html) · [CLI get-plan-execution](https://docs.aws.amazon.com/cli/latest/reference/arc-region-switch/get-plan-execution.html) |

## Videos and training

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [How to use Region switch for multi-Region application recovery \| Amazon Web Services](https://www.youtube.com/watch?v=AlyFfuTpMt8) | Amazon Web Services | 2025-08 | Walk through a Region switch plan and note where a step verifies progress. |
| [Amazon Route 53 Application Recovery Controller \| Amazon Web Services](https://www.youtube.com/watch?v=wDryTTMKJfo) | Amazon Web Services | 2021-07 | See launch-era routing control concepts. The recording uses the older service name. |
| [AWS re:Invent 2023 - Using zonal autoshift to automatically recover from an AZ impairment (ARC309)](https://www.youtube.com/watch?v=_0F-wdwiqZo) | AWS Events | 2023-12 | Trace autoshift and practice-run behavior for an AZ disruption. |
| [AWS Supports You \| Using Amazon Route 53 Application Recovery Controller](https://www.youtube.com/watch?v=rMFE-iu5dI0) | Amazon Web Services | 2022-09 | Follow the AWS support walkthrough for routing-control operations. Check the historical terminology and workflow against the current ARC capability documentation. |

These public walkthroughs cover three ARC capabilities. Use the [capability comparison](https://docs.aws.amazon.com/r53recovery/latest/dg/compare-capabilities.html) and [Region switch plans](https://docs.aws.amazon.com/r53recovery/latest/dg/region-switch-plans.html) for current support and step definitions.

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| AWS CloudFormation | Review the recovery plan execution blocks, permissions and Regional prerequisites. | [CloudFormation ARC Region Switch Plan](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-arcregionswitch-plan.html) |
| Terraform AWS provider | Inspect routing control ownership, control panels and safety rules before changing a control. | [Terraform route53recoverycontrolconfig_routing_control](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/route53recoverycontrolconfig_routing_control) |
| AWS CLI and SDK | Read back the plan before review and distinguish plan configuration from a plan execution or a routing control’s state. | [CLI get-plan](https://docs.aws.amazon.com/cli/latest/reference/arc-region-switch/get-plan.html) · [Boto3 ARC Region Switch](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/arc-region-switch.html) · [CLI list-routing-controls](https://docs.aws.amazon.com/cli/latest/reference/route53-recovery-cluster/list-routing-controls.html) |
| CI/CD or operational review | Review a fictional switch plan against data freshness and target capacity gates. Define the owner who can authorize a traffic move and the evidence for recovery or rollback. | [Region switch plans](https://docs.aws.amazon.com/r53recovery/latest/dg/region-switch-plans.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Recovery and authorization ownership | Separate permission to configure controls from incident permission to execute a move. Give operators a tested fallback access path and audit both shifting and restoration. |
| Failure domains and recovery evidence | Use dedicated dashboards for preflight, traffic shift and recovery results. Compare capacity needs and ARC feature pricing for the chosen recovery design. [ARC pricing](https://aws.amazon.com/application-recovery-controller/pricing/) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Compare [ARC capabilities](https://docs.aws.amazon.com/r53recovery/latest/dg/compare-capabilities.html) for an AZ problem and a regional failure. | Select the capability appropriate for a zonal impairment and the one suited to a Regional recovery workflow. |
| 2 | Run the [preflight model](#evaluate-a-fictional-region-switch-preflight). | Explain what should be reviewed before issuing any traffic change. |
| 3 | Sketch a recovery sequence with data readiness, traffic control, customer validation and restoration. | Identify the dependency, traffic action and observation that must succeed before each transition. |

## Start-here bookmarks

- [Compare ARC capabilities](https://docs.aws.amazon.com/r53recovery/latest/dg/compare-capabilities.html) for mechanism selection.
- [Region switch plans](https://docs.aws.amazon.com/r53recovery/latest/dg/region-switch-plans.html) for orchestration.
