# AWS Managed Services

[Customer Enablement Services](README.md) · [AWS Support](aws-support.md) · [AWS Incident Detection and Response](aws-incident-detection-and-response.md) · [Amazon CloudWatch](../management-governance/amazon-cloudwatch.md) · [Amazon EC2](../compute/amazon-ec2.md)

AWS Managed Services helps operate eligible AWS environments through monitoring and operational processes. Define which resources are included, who authorizes changes, and what evidence proves recovery. References reviewed December 9, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [User guide](https://docs.aws.amazon.com/managedservices/latest/accelerate-guide/) | Review core capabilities and applicable workflows. |
| [Official FAQ](https://aws.amazon.com/managed-services/faqs/) | Check common questions, scope, and eligibility. |
| [AMS billing reports](https://docs.aws.amazon.com/managedservices/latest/accelerate-guide/reporting-billing-details.html) | Review how account and service charges appear in AMS billing details. |
| [Systems Manager documents for Accelerate](https://docs.aws.amazon.com/managedservices/latest/accelerate-guide/ssm-documents.html) | Review where managed automation runs and which AWS documents apply. |
| [Accelerate service description](https://docs.aws.amazon.com/managedservices/latest/accelerate-guide/acc-sd.html) | Check features, responsibilities and boundaries for the agreed operating plan. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Operating model and managed scope](https://docs.aws.amazon.com/managedservices/latest/accelerate-guide/acc-what-is.html) | Identify accounts, eligible resource types, monitoring and patch coverage, and who still owns the application. Use the agreed service description and permissions to define the boundary before relying on coverage. |
| [Onboarding and resource inclusion](https://docs.aws.amazon.com/managedservices/latest/accelerate-guide/acc-get-feature-patching-onboarding.html) | Check the approved account and instance configuration and how the documented tagging or configuration rules include a resource. Review exceptions and proof that the required management agents are healthy. |
| [Monitoring and escalation](https://docs.aws.amazon.com/managedservices/latest/accelerate-guide/how-monitoring-works.html) | Trace an alarm from resource telemetry to AMS and the customer's service owner. Review which alarms are managed, which are application-owned, and where notifications and handoffs land. |
| [Patching and recovery](https://docs.aws.amazon.com/managedservices/latest/accelerate-guide/acc-patching.html) | Separate baseline approval, maintenance schedule, rollback responsibility and application smoke tests. Review what operators can do when a patch fails or a node never returns to service. |
| [Backup and restore responsibilities](https://docs.aws.amazon.com/managedservices/latest/accelerate-guide/acc-sd.html) | Check backup eligibility, retention, restore approval and who runs application-level recovery tests. Treat job success and proven data recovery as separate evidence. |
| [Transition from AMS Advanced](https://docs.aws.amazon.com/managedservices/latest/userguide/transition-to-accelerate.html) | AWS says AMS Advanced reaches end of support June 30, 2027. Inventory which operating functions move to Accelerate and which the customer takes over before the old management layer is removed. |

### Rehearse a patch window for a fictional checkout worker

**Design exercise** using fictional inputs.

A checkout worker fleet has two fictional production instances and one test instance. One production worker does not return after a patch, and the application owner needs to keep queue processing available.

Check scope and the maintenance window for each node. Patch the isolated test node first, then rehearse a staggered production rollout with a health gate. On failure, pause the next wave and retain enough evidence for the operations owner and application owner to decide on recovery.

A staged window can protect active capacity and extend total maintenance time. Managed patching can reduce routine work while the application owner still needs rollback authority and an acceptance test.

| Stage | Evidence to record | Expected decision |
| --- | --- | --- |
| Test worker | Patch status, operating-system readiness, and a synthetic message check. | Proceed only after the application smoke test succeeds. |
| First production worker | Patched host status and remaining worker's queue health. | Hold the second production patch if the first worker fails. |
| Recovery | Replacement or rollback evidence and expected processing rate. | Resume the patch plan only after owner approval. |

Compare the maintenance record with application acknowledgments and backlog. The application owner can use those signals to show why a reported patch completion alone is insufficient for this sample.

One production worker remains healthy while the patched node is investigated. The next patch step stays on hold until the verified health check and approval are present.

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| An expected instance is missing from the patch cohort | Verify the approved account, resource eligibility, tags, maintenance configuration and management agent registration. Compare the current population with the reviewed matrix. | [AWS guidance](https://docs.aws.amazon.com/managedservices/latest/accelerate-guide/acc-get-feature-patching-onboarding.html) |
| Patch completion is reported and the application is unhealthy | Check patch events, instance readiness and the business smoke test. Follow the documented notification and remediation path before approving the next node. | [AWS guidance](https://docs.aws.amazon.com/managedservices/latest/accelerate-guide/acc-patch-mon-remediate.html) |
| Application alerts do not reach the expected owner | Confirm which alarms are managed by AMS and which remain with the application team. Check resource scope, alarm routing, and the on-call contact in the simulated rehearsal. | [AWS guidance](https://docs.aws.amazon.com/managedservices/latest/accelerate-guide/how-monitoring-works.html) |

## Videos and training

Use public recordings as viewing material. Consult the AWS sources for current policy, availability, and configuration.

Some recordings show the historical AMS operating model. Compare them with the current Accelerate guide and the Advanced transition notice before planning operations.

### Foundations

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Use Cases for AWS Managed Services \| Amazon Web Services](https://www.youtube.com/watch?v=wtoI49B-wwU) | Amazon Web Services | 2022-05 | Identify workloads and operating tasks that fit a managed operations model. |
| [Meets the AWS Managed Services team (AMS)](https://www.youtube.com/watch?v=-T6mvivmmfA) | Amazon Web Services | 2022-05 | Identify the roles in managed operations and who handles customer handoff. |

### Topic deep dives

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS Managed Services: Use Cases & Scaling \| Amazon Web Services](https://www.youtube.com/watch?v=53ZcolwiZDo) | Amazon Web Services | 2025-04 | Review how the operating model scales and separate current coverage from historical examples. |
| [AWS Systems Manager Patching at Scale](https://aws.amazon.com/video/watch/5c64c6a2a17/) | Amazon Web Services | 2024-11 | Use this related Systems Manager session to understand patch rollout and maintenance controls. |

### Architecture and project walkthroughs

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS re:Invent 2021 - Cloud operations at scale with AWS Managed Services](https://www.youtube.com/watch?v=OCK8GCImWZw) | AWS Events | 2021-12 | Use the historical architecture session to review fleet ownership, automation and operations at scale. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| Configuration and change review | Version the resource tagging policy, patch waves, maintenance windows, and evidence checklist. Track which configuration is customer-controlled and require a reviewed recovery plan for critical services. | [AMS Accelerate patch management](https://docs.aws.amazon.com/managedservices/latest/accelerate-guide/acc-patching.html) |
| CI/CD or operational review | Use the worked example to define the expected result and the evidence required before approving a configuration change. Review the rollback or handoff where applicable. | [AMS Accelerate patch management](https://docs.aws.amazon.com/managedservices/latest/accelerate-guide/acc-patching.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Security and operational ownership | Define management roles, instance access, logging, break-glass authority and patch approval. Keep application-level access and retention rules separate from the managed operations scope. [AMS Accelerate service description](https://docs.aws.amazon.com/managedservices/latest/accelerate-guide/acc-sd.html) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Read and map the core concepts | Map service ownership and included resources in the fictional fleet. |
| 2 | Work through the example | Trace a patch failure from notification to hold and recovery. |
| 3 | Check operational evidence | Review an AMS Advanced transition item and decide how it will be handled in Accelerate or by the workload team. |

## Start-here bookmarks

- [Overview](https://docs.aws.amazon.com/managedservices/latest/accelerate-guide/) for scope and supported workflows.
- [Operating model and managed scope](https://docs.aws.amazon.com/managedservices/latest/accelerate-guide/acc-what-is.html) to prepare the first scenario decision.
- [Transition from AMS Advanced](https://docs.aws.amazon.com/managedservices/latest/userguide/transition-to-accelerate.html) for an operational decision to review next.
