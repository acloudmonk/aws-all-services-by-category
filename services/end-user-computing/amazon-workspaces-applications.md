# Amazon WorkSpaces Applications

[End User Computing](README.md) · [Amazon WorkSpaces](amazon-workspaces.md) · [Amazon WorkSpaces Secure Browser](amazon-workspaces-secure-browser.md) · [Amazon VPC](../networking-content-delivery/amazon-vpc.md) · [Amazon CloudWatch](../management-governance/amazon-cloudwatch.md)

Amazon WorkSpaces Applications, formerly AppStream 2.0, streams desktop apps and supported desktop experiences to users. Design the identity-to-stack path, choose a fleet type and separate login failures from allocation or application failures.

References reviewed December 9, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [WorkSpaces Applications Administration Guide](https://docs.aws.amazon.com/appstream2/latest/developerguide/what-is-appstream.html) | Read the service model and prerequisites. |
| [WorkSpaces Applications FAQ](https://aws.amazon.com/workspaces/applications/faqs/) | Review common use cases and operating constraints. |
| [Application streaming pricing](https://aws.amazon.com/workspaces/applications/pricing/) | Check the cost model and billing dimensions. |
| [WorkSpaces Applications API](https://docs.aws.amazon.com/appstream2/latest/APIReference/Welcome.html) | Read the service model and prerequisites. |
| [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/aas2.html) | Confirm limits, endpoint scope and Regional availability. |
| [Get started with application streaming](https://docs.aws.amazon.com/appstream2/latest/developerguide/getting-started.html) | Read the service model and prerequisites. |
| [WorkSpaces Applications quotas](https://docs.aws.amazon.com/appstream2/latest/developerguide/limits.html) · [AWS Well-Architected fleet-type guidance](https://docs.aws.amazon.com/wellarchitected/latest/end-user-computing-lens/eucsus01-bp01.title.html) | And the . Some references still use the AppStream 2.0 product name and `appstream` API namespace |

## Topic-wise references

| Topic | What to learn | References |
| --- | --- | --- |
| Stacks, fleets and images | A stack provides the user-facing configuration and links users to streaming resources. A fleet runs sessions, and an image or app-block workflow supplies software. Keep the role of each resource clear when testing a newly assigned app. | [Stacks, fleets and images](https://docs.aws.amazon.com/appstream2/latest/developerguide/what-is-appstream.html) |
| Fleet modes and demand | Compare Always-On, On-Demand and Elastic fleet types for the required application, operating system, start delay and cost model. Check which deployment features and capacity controls apply to the chosen mode. | [Fleet modes and demand](https://docs.aws.amazon.com/appstream2/latest/developerguide/fleet-type.html) |
| Images, app blocks and updates | Track image revisions and application dependencies. Where an Elastic fleet uses app blocks, review how an app package is versioned and attached. Use a pilot stack and exercise application start under expected user permissions before promotion. | [Images, app blocks and updates](https://docs.aws.amazon.com/appstream2/latest/developerguide/appstream-app-blocks-create.html) |
| SAML and application entitlement | Federate the user with the intended identity provider and route them to a stack. Then check application entitlements when assigning a specific catalog entry. A successful sign-in says little about fleet availability or application start. | [SAML and application entitlement](https://docs.aws.amazon.com/appstream2/latest/developerguide/external-identity-providers-setting-up-saml.html) |
| Sessions and user data | Decide what files and app settings survive session replacement. Review supported persistence features for the fleet and client. Limit file transfer, printing and clipboard paths according to the data policy. | [Sessions and user data](https://docs.aws.amazon.com/appstream2/latest/developerguide/home-folders.html) |
| Capacity and evidence | Compare configured capacity with in-use capacity, available capacity and insufficient-capacity evidence. Review fleet quotas and scaling timing in addition to CPU or memory. Check pricing and session policy before using spare capacity as the only remedy. | [Capacity and evidence](https://docs.aws.amazon.com/appstream2/latest/developerguide/monitoring-with-cloudwatch.html) |

### Simulate shift-start capacity and session failures

**Verification** Simulated.

- **Requirements.** A fictional order desk expects 24 concurrent users. Planning adds 25 percent spare capacity. The exercise assumes one usable session per slot, with 28 usable slots reported before shift start.
- **Design.** Calculate the planning target, then read the fictional telemetry in order. Check identity, assignment, capacity and application start and report the first failure or missing measurement.
- **Trade-off.** The spare capacity target trades idle cost for a lower wait risk. Telemetry gaps require an explicit unknown state, and per-session evidence helps target fixes.
- **Expected result.** The target is 30 slots, two above the simulated available capacity. The healthy session succeeds, four failures are classified by stage, and missing entitlement evidence is reported as unknown.

The capacity worksheet and the six session traces are independent fixtures. The capacity snapshot covers expected demand for 24 users with four spare slots and falls two slots below the planning target. The failing capacity trace represents a separate launch where no slot was available.

Copy the script into a file and run it locally with Python 3.10 or later.

```python
from dataclasses import dataclass
from fractions import Fraction
from math import ceil


@dataclass(frozen=True)
class Launch:
    name: str
    identity: bool | None
    assignment: bool | None
    capacity: bool | None
    application: bool | None


def diagnose(launch):
    checkpoints = (
        ("identity", launch.identity),
        ("assignment", launch.assignment),
        ("capacity", launch.capacity),
        ("application", launch.application),
    )
    for stage, observed in checkpoints:
        if observed is False:
            return f"failed at {stage}"
        if observed is None:
            return f"unknown at {stage}"
    return "ready"


peak = 24
reserve_percent = 25
available_slots = 28
target = ceil(peak * Fraction(100 + reserve_percent, 100))
gap = max(0, target - available_slots)
assert (target, gap) == (30, 2)
print(f"Planning target: {target} slots, available: {available_slots}, shortfall: {gap}")

cases = [
    (Launch("healthy", True, True, True, True), "ready"),
    (Launch("sign-in denied", False, None, None, None), "failed at identity"),
    (Launch("app not assigned", True, False, None, None), "failed at assignment"),
    (Launch("no slot", True, True, False, None), "failed at capacity"),
    (Launch("launch error", True, True, True, False), "failed at application"),
    (Launch("missing telemetry", True, None, None, None), "unknown at assignment"),
]
for launch, expected in cases:
    actual = diagnose(launch)
    assert actual == expected, (launch.name, actual)
    print(f"{launch.name}: {actual}")
```

The script prints the following output.

```text
Planning target: 30 slots, available: 28, shortfall: 2
healthy: ready
sign-in denied: failed at identity
app not assigned: failed at assignment
no slot: failed at capacity
launch error: failed at application
missing telemetry: unknown at assignment
```

Use real fleet and session metrics when comparing a deployed system. The ordered checks are a triage exercise. Multiple conditions can fail during an actual incident.

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| Users authenticate and the newly published app is missing | Compare identity-provider attributes, assigned stack and application entitlement with a known allowed user. If the app appears but fails to start, move to fleet, image or package evidence. | [Troubleshooting reference](https://docs.aws.amazon.com/appstream2/latest/developerguide/application-entitlements-saml.html) |
| A launch succeeds off-peak and fails at shift start | Inspect fleet and session metrics around the same time as the failed launches. Separate shortage or startup delay from app failure after a session is allocated. | [Troubleshooting reference](https://docs.aws.amazon.com/appstream2/latest/developerguide/troubleshooting-user-issues.html) |

## Videos and training

### Foundations

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Getting Started with Amazon AppStream 2.0](https://www.youtube.com/watch?v=HAiHo0xWCw8) | AWS Events | 2021-03 | Follow the original AppStream configuration path from image through fleet to stack and a user session. Compare its console with the current guide. |
| [AWS End User Computing Day: AWS On Air ft. Converting desktop applications to a cloud service](https://www.youtube.com/watch?v=gnNu-Xr5Yzc) | AWS Events | 2023-10 | Identify the application, fleet and streaming boundaries and the workload assumptions in this earlier AppStream discussion. |

### Topic deep dives

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AppStream 2.0 Application Entitlements \| Amazon Web Services](https://www.youtube.com/watch?v=Nqmo_N38iZM) | Amazon Web Services | 2025-03 | Trace identity-provider attributes and application assignment for a user who can sign in but cannot see an app. |
| [Amazon AppStream 2.0 Fleet Auto Scaling](https://www.youtube.com/watch?v=MDiQgqolZHA) | Amazon Web Services | 2020-09 | Review how scaling policies respond to demand. Check the current fleet type and CloudWatch metric documentation before applying older interface steps. |
| [How can I troubleshoot an AppStream 2.0 image builder that is stuck in Pending status?](https://www.youtube.com/watch?v=rSvB8Z2Rbjc) | Amazon Web Services | 2022-06 | Identify what image builder status can tell you about networking, platform state and investigation order. |
| [How can I reduce costs for my Amazon AppStream 2.0 Deployment on AWS](https://www.youtube.com/watch?v=-Yjw607j5lM) | AWS Events | 2021-03 | Compare capacity consumption, idle time and workload scheduling for the chosen fleet type. |
| [Delivering zero trust environments with Amazon AppStream 2.0](https://www.youtube.com/watch?v=6DgjQ78i0Jw) | AWS Events | 2021-03 | Review how identity, application entitlement and network access work together for streamed apps. |

### Architecture and project walkthroughs

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Best Practices to Automate your Amazon End User Computing Deployments - AWS Online Tech Talks](https://www.youtube.com/watch?v=dC4aDkdYX4Q) | AWS Developers | 2020-02 | Identify which infrastructure and image promotion checks can be automated. Compare resource definitions against the current API. |
| [AWS re:Invent 2020: Scaling and optimizing Amazon AppStream 2.0](https://www.youtube.com/watch?v=w76wM0emHVU) | AWS Events | 2021-02 | Trace the architecture and capacity signals in this historical scaling session. Verify current metrics and scaling options. |
| [AWS re:Invent 2019: Why GE Renewable Energy and Multiview stream their desktop applications (EUC341)](https://www.youtube.com/watch?v=HdsnvtXeazo) | AWS Events | 2019-12 | Compare two application-streaming case studies and identify platform and application readiness checks you would add to a pilot. |

Review [app blocks](https://docs.aws.amazon.com/appstream2/latest/developerguide/appstream-app-blocks-create.html) and [fleet types](https://docs.aws.amazon.com/appstream2/latest/developerguide/fleet-type.html) in the current documentation. AppStream 2.0 tutorials illustrate service concepts and older consoles.

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| CloudFormation AppStream Fleet and Stack | Review fleet type, image reference, VPC and capacity configuration together. Version the stack association and entitlement mapping. Keep the currently approved image or package available for rollback. | [CloudFormation AppStream Fleet and Stack](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-appstream-fleet.html) |
| Terraform AWS provider | Review the resource arguments, state and documented update behavior alongside the guide’s design requirements. | [Terraform appstream_fleet](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/appstream_fleet) |
| AWS CLI and SDK | Inspect the request and response for `describe-fleets`. Compare service state and identifiers with those expected in the worked example. | [CLI describe-fleets](https://docs.aws.amazon.com/cli/latest/reference/appstream/describe-fleets.html) · [Boto3 appstream](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/appstream.html) |
| CI/CD or operational review | Use this expected result as the acceptance check. The target is 30 slots, two above the simulated available capacity. The healthy session succeeds, four failures are classified by stage, and missing entitlement evidence is reported as unknown. | [CloudFormation AppStream Fleet and Stack](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-appstream-fleet.html) |

## Security and enterprise architecture

- **Security and identity in WorkSpaces Applications.** Assign owners for app images, identity, network controls and fleet capacity. Scope app execution and session access, and review clipboard, files and persistence against roles. Compare launch wait, consumption and actual concurrency when tuning capacity. [Security and identity in WorkSpaces Applications](https://docs.aws.amazon.com/appstream2/latest/developerguide/security.html)
- Define a session launch objective and keep a current baseline for concurrency. A fleet can satisfy utilization targets while users wait during ramp-up. Review start-time evidence alongside remaining capacity and the chosen fleet's minimum, maximum and scaling settings. [WorkSpaces Applications Fleet Auto Scaling](https://docs.aws.amazon.com/appstream2/latest/developerguide/autoscaling.html)

## Study plan

| Step | Study or activity |
| --- | --- |
| 1 | Start with the [WorkSpaces Applications Administration Guide](https://docs.aws.amazon.com/appstream2/latest/developerguide/what-is-appstream.html) and [Getting Started with Amazon AppStream 2.0](https://www.youtube.com/watch?v=HAiHo0xWCw8). Draw the user-to-application path and place the stack, fleet and app image on it. |
| 2 | Work through [Simulate shift-start capacity and session failures](#simulate-shift-start-capacity-and-session-failures). Run the synthetic capacity and launch checks. Explain why two missing planning slots are different from the separate evidence for a capacity rejection. |
| 3 | Use the entitlement and monitoring references to design the next check for a user who signed in but cannot launch the expected application. |

## Start-here bookmarks

- [WorkSpaces Applications Administration Guide](https://docs.aws.amazon.com/appstream2/latest/developerguide/what-is-appstream.html) for the main components and dependencies.
- [Stacks, fleets and images](https://docs.aws.amazon.com/appstream2/latest/developerguide/what-is-appstream.html) for the first design decisions.
- [Simulate shift-start capacity and session failures](#simulate-shift-start-capacity-and-session-failures) for a concrete design and its expected evidence.
