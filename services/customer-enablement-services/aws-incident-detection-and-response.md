# AWS Incident Detection and Response

[Customer Enablement Services](README.md) · [AWS Support](aws-support.md) · [AWS Managed Services](aws-managed-services.md) · [Amazon CloudWatch](../management-governance/amazon-cloudwatch.md) · [AWS CloudTrail](../management-governance/aws-cloudtrail.md)

AWS Incident Detection and Response helps eligible workloads prepare for and coordinate incidents. Define alarms, runbooks, contacts and success criteria before handing a workload to the service. References reviewed December 9, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [User guide](https://docs.aws.amazon.com/IDR/latest/userguide/) | Review core capabilities and applicable workflows. |
| [Product and eligibility information](https://aws.amazon.com/premiumsupport/aws-incident-detection-response/) | Review the service-specific offering, benefits and prerequisites. |
| [Support and IDR pricing](https://aws.amazon.com/premiumsupport/pricing/) | Compare Enterprise Support add-on charges and what Unified Operations includes. |
| [Region availability](https://docs.aws.amazon.com/IDR/latest/userguide/idr-availability.html) | Confirm supported Regions and other availability requirements. |
| [Workload onboarding](https://docs.aws.amazon.com/IDR/latest/userguide/idr-gs-onboard-workload.html) | Review workload and alarm prerequisites. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Eligibility and workload onboarding](https://docs.aws.amazon.com/IDR/latest/userguide/manage-workloads-idr.html) | AWS lists IDR as a paid option for eligible Enterprise Support accounts and included with Unified Operations. Check the applicable plan, selected workloads, supported Regions and documented onboarding path before relying on coverage. |
| [Unified Operations workload incident management](https://docs.aws.amazon.com/awssupport/latest/user/uops-workload-inc-management.html) | Review the current workload incident workflow and its onboarding requirements for the selected plan. Preserve one shared timeline across workload alarms, contact paths and AWS Support case updates. |
| [Alarm definition and quality](https://docs.aws.amazon.com/IDR/latest/userguide/idr-gs-alarm-definition.html) | Select an actionable signal that reflects user impact. Review the metric, dimensions, threshold, expected traffic and alarm-status transition. Test owner routing with controlled examples. |
| [Runbooks and roles](https://docs.aws.amazon.com/IDR/latest/userguide/idr-workloads-dev-runbook.html) | Document impact checks, named contacts, communication routes and authorized recovery actions. Rehearse who investigates, advises, approves a rollback, and confirms restoration. |
| [Alarm-triggered and customer-initiated engagement](https://docs.aws.amazon.com/IDR/latest/userguide/incidents-idr.html) | Identify which monitored events reach the agreed incident workflow and how to request a response when an alarm is absent or weak. Keep event, case and workload identity consistent during handoff. |
| [Incident responsibilities and closeout](https://docs.aws.amazon.com/IDR/latest/userguide/idr-raci.html) | Review service responsibilities and customer decisions before the incident. Track detection, engagement, mitigation, observed recovery, and closeout separately. Record follow-up tickets for the control that failed. |

### Rehearse response to a fictional checkout outage

**Design exercise** using fictional inputs.

Checkout exhibits the same release v42 error rate as the AWS Support case. The first affected window is observed at 14:10 UTC. The second breaching window triggers an illustrative alarm at 14:15 UTC.

Use the agreed contacts to acknowledge and assess the incident. Tie the failing release, metrics and support case packet to one incident ID. Let the application owner authorize rollback and require two healthy windows before closeout.

A sensitive alarm can surface short user-visible failures and also increase pages. Two healthy windows add verification time. Owners need a separate override path if baseline conditions change or monitoring becomes unreliable.

| Time (UTC) | Fictional event | Owner or evidence |
| --- | --- | --- |
| 14:10 | The team observes elevated checkout failures. | Application metrics show 48 failures in 800 requests. |
| 14:15 | A second window breaches the service threshold. | The workload alarm enters its agreed response path. |
| 14:17 | A responder acknowledges the alert. | The incident lead starts the timeline and assigns the AWS Support liaison. |
| 14:19 | The application owner authorizes rollback. | Deployment evidence records the point and approved target version. |
| 14:23 | Health begins to recover. | The observer starts validating complete windows. |
| 14:30 and 14:35 | The next two complete windows meet the fictional closeout rule. | The first has 8 failures in 820 requests. The second has 7 in 840. |

The example uses two consecutive five-minute windows with at least 100 requests and an error rate at or below 2% to confirm recovery. The fictional team owns these closeout criteria. Consult the AWS service documentation for plan commitments. Use the [AWS Support case example](aws-support.md#write-a-case-packet-for-a-fictional-checkout-incident) for the handoff.

The Python example below calculates the incident timings and tests the fictional closeout rule locally.

```python
from datetime import time


def minutes(value):
    stamp = time.fromisoformat(value)
    return stamp.hour * 60 + stamp.minute


def can_close(recovery, windows):
    if len(windows) < 2:
        return False
    previous, latest = windows[-2:]
    consecutive = minutes(latest[0]) - minutes(previous[0]) == 5
    fully_after_recovery = minutes(previous[0]) - 5 >= minutes(recovery)
    healthy = all(requests >= 100 and failures * 100 <= requests * 2
                  for _, requests, failures in (previous, latest))
    return consecutive and fully_after_recovery and healthy


alarm = "14:15"
acknowledgment = "14:17"
observed_recovery = "14:23"
windows = [("14:30", 820, 8), ("14:35", 840, 7)]
assert minutes(acknowledgment) - minutes(alarm) == 2
assert minutes(observed_recovery) - minutes(alarm) == 8
assert not can_close(observed_recovery, windows[:1])
assert not can_close(observed_recovery, [windows[0], ("14:35", 0, 0)])
assert can_close(observed_recovery, windows)
print("Acknowledgment: 2 min. Observed recovery: 8 min. Closeout eligible at 14:35 UTC.")
```

The mock timeline detects first impact, measures a two-minute alarm-to-acknowledgment interval and confirms recovery after two healthy intervals. With only one healthy interval, the sample keeps the incident open.

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| Alarm is breaching but no responder is engaged | Trace alarm Region, account, configured routing and onboarding approval. Verify the contact roster and use the documented inbound path if the situation requires assistance. | [AWS guidance](https://docs.aws.amazon.com/IDR/latest/userguide/inbound-incident-idr.html) |
| Responder has the alarm but cannot determine scope | Check the runbook's owner and dependency list. Match the alarm dimensions, release and Region with baseline telemetry and update the case packet. | [AWS guidance](https://docs.aws.amazon.com/IDR/latest/userguide/idr-workloads-dev-runbook.html) |
| Recovery is declared while errors still recur | Compare two windows at normal traffic with the report and confirm the rollback is active. Keep the owner and next update explicit until recovery is supported. | [AWS guidance](https://docs.aws.amazon.com/IDR/latest/userguide/incidents-idr.html) |

## Videos and training

Use public recordings as viewing material. Consult the AWS sources for current policy, availability, and configuration.

The recordings show onboarding, alert review and customer experience at different times. Use current AWS terms and availability pages for plan eligibility and response commitments.

### Foundations

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS support Incident Detection and Response - What is it? How does it work? \| Amazon Web Services](https://www.youtube.com/watch?v=aOucA-SIm-M) | Amazon Web Services | 2026-02 | Identify the workload, alarm and response team responsibilities. |

### Topic deep dives

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS Supports You \| Onboarding Your Workloads with Incident Detection and Response (IDR)](https://www.youtube.com/watch?v=52KLe4TkQZo) | Amazon Web Services | 2023-03 | Walk through workload onboarding and compare it with the alarm and contacts checklist. |
| [The Tale of AWS Incident Detection & Response \| AWS Tech Tales](https://www.youtube.com/watch?v=8QHs7ftP98c) | AWS Events | 2026-03 | Compare the human handoff points in an incident response walkthrough. |

### Architecture and project walkthroughs

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS re:Invent 2022 - AWS Incident Detection and Response (SUP201)](https://www.youtube.com/watch?v=IbSgM4IP9IE) | AWS Events | 2022-12 | Review the historical incident workflow and how workload preparation informs response. |
| [How Salesforce improved their case resolution process by leveraging AWS IDR \| Amazon Web Services](https://www.youtube.com/watch?v=D1x5j7rEEqQ) | Amazon Web Services | 2025-04 | Study a customer case focused on incident coordination and case resolution. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| Configuration and change review | Version the alarm definition with workload scope, response plan, and reviewed contact references. Test an alert and failover of the communication route before relying on the setup. | [IDR alarm review and feedback](https://docs.aws.amazon.com/IDR/latest/userguide/idr-gs-alarm-review.html) |
| CI/CD or operational review | Use the worked example to define the expected result and the evidence required before approving a configuration change. Review the rollback or handoff where applicable. | [IDR alarm review and feedback](https://docs.aws.amazon.com/IDR/latest/userguide/idr-gs-alarm-review.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Security and operational ownership | Scope monitoring and case access and separate mitigation authorization from triage and communications. Agree where sanitized logs are stored and who can amend the response plan. [IDR roles and responsibilities](https://docs.aws.amazon.com/IDR/latest/userguide/idr-raci.html) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Read and map the core concepts | Review current eligibility and map the fictional workload's dependencies and alarm. |
| 2 | Work through the example | Run the timeline fixture and prepare the corresponding Support case packet. |
| 3 | Check operational evidence | Rehearse authorizing a rollback, proving recovery, and recording follow-up work. |

## Start-here bookmarks

- [Overview](https://docs.aws.amazon.com/IDR/latest/userguide/) for scope and supported workflows.
- [Eligibility and workload onboarding](https://docs.aws.amazon.com/IDR/latest/userguide/manage-workloads-idr.html) to prepare the first scenario decision.
- [Incident responsibilities and closeout](https://docs.aws.amazon.com/IDR/latest/userguide/idr-raci.html) for an operational decision to review next.
