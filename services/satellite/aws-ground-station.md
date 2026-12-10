# AWS Ground Station

[Satellite](README.md) · [Amazon S3](../storage/amazon-s3.md) · [Amazon EC2](../compute/amazon-ec2.md) · [Amazon EventBridge](../application-integration/amazon-eventbridge.md) · [Amazon CloudWatch](../management-governance/amazon-cloudwatch.md)

AWS Ground Station provides managed antennas and scheduling for satellite communications. Learn how a contact window becomes a scheduled operation, how a mission profile routes the resulting data, and how to verify delivery independently of contact status. The worked example uses a fictional station and local Python.

References reviewed December 9, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [AWS Ground Station product overview](https://aws.amazon.com/ground-station/) · [User Guide](https://docs.aws.amazon.com/ground-station/latest/ug/) · [FAQ](https://aws.amazon.com/ground-station/faqs/) | Review common use cases and operating constraints. |
| [Getting started and onboarding](https://docs.aws.amazon.com/ground-station/latest/ug/getting-started.html) · [Ground Station antenna locations](https://docs.aws.amazon.com/ground-station/latest/ug/aws-ground-station-antenna-locations.html) | Read the service model and prerequisites. |
| [Regional API endpoints and service quotas](https://docs.aws.amazon.com/general/latest/gr/gs.html) · [API reference](https://docs.aws.amazon.com/ground-station/latest/APIReference/Welcome.html) · [CLI reference](https://docs.aws.amazon.com/cli/latest/reference/groundstation/) | Confirm limits, endpoint scope and Regional availability. |
| [Pricing and scheduling options](https://aws.amazon.com/ground-station/pricing/) · [Contact billing and cancellation rules](https://docs.aws.amazon.com/ground-station/latest/ug/contacts.billing.html) | Check the cost model and billing dimensions. |
| [AWS service lifecycle sources](../../README.md#aws-sources) | For service availability updates |

## Topic-wise references

### Contacts, schedules and configurations

- **Contact windows.** A contact is a scheduled opportunity to communicate with an onboarded satellite through a ground antenna. Review the available windows for the satellite, ground station and mission profile, then treat successful reservation as a distinct state from availability. Persist the returned contact ID so operators can check status before reacting to an apparent scheduling timeout. [Work with contacts](https://docs.aws.amazon.com/ground-station/latest/ug/contacts.html) · [DescribeContact](https://docs.aws.amazon.com/ground-station/latest/APIReference/API_DescribeContact.html)
- **Mission profiles and configs.** A mission profile ties together tracking, contact timing parameters and dataflow edges. Configs describe individual stages, and each edge connects a source to a destination. Review the edge and its endpoint together when checking that a configuration will produce the expected output. [Mission profiles](https://docs.aws.amazon.com/ground-station/latest/ug/how-it-works-mission-profile.html) · [Configs](https://docs.aws.amazon.com/ground-station/latest/ug/how-it-works.config.html)
- **Orbit inputs and revisions.** An ephemeris describes the expected spacecraft position over time. Check which source Ground Station selects if a candidate window changes. Record the contact's current version when reconciling updates so stale scheduling information is visible. [Ephemeris selection](https://docs.aws.amazon.com/ground-station/latest/ug/which-ephemeris-is-used.html) · [Contact versioning](https://docs.aws.amazon.com/ground-station/latest/ug/contacts.versioning.html)

### Delivery, monitoring and cost choices

| Decision | When it fits and what to check |
| --- | --- |
| Asynchronous Amazon S3 delivery | Choose S3 when post-pass object processing and replay meet the latency target. Confirm the recording format, destination bucket, role and prefix. Start downstream work when the expected objects are available. [Ground Station dataflows](https://docs.aws.amazon.com/ground-station/latest/ug/dataflows.html) · [S3 configuration](https://docs.aws.amazon.com/ground-station/latest/ug/dataflows.s3-configuration.html) |
| Streaming to a receiver | Consider an EC2-based receiver when processing must start during the pass. Budget for receiver readiness, compute and operating effort, then check which delivery interface fits the dataflow. [Ground Station Agent](https://docs.aws.amazon.com/ground-station/latest/ug/how-it-works.gs-agent.html) · [EC2 configuration](https://docs.aws.amazon.com/ground-station/latest/ug/dataflows.ec2-configuration.html) |
| Antenna location and AWS Region | Check antenna capability, scheduling availability and data destination independently. Cross-Region delivery depends on the dataflow and supported locations. [Antenna locations](https://docs.aws.amazon.com/ground-station/latest/ug/aws-ground-station-antenna-locations.html) · [Cross-Region data delivery](https://docs.aws.amazon.com/ground-station/latest/ug/dataflows.cross-region-data-delivery.html) |
| On-demand and reserved scheduling | Compare expected monthly antenna minutes and the reservation commitment. Include related compute, storage, processing and any applicable transfer charges in the forecast. [Pricing](https://aws.amazon.com/ground-station/pricing/) · [Billing](https://docs.aws.amazon.com/ground-station/latest/ug/contacts.billing.html) |

Track scheduling, antenna signal and application data as distinct evidence. For example, a `COMPLETED` contact indicates that the contact completed without error. Check the delivered objects and your application's completeness criteria separately. AWS Ground Station's digital twin can exercise scheduling, configuration and lifecycle integration after onboarding. Its documented scope excludes data and telemetry delivery. [Contact lifecycle](https://docs.aws.amazon.com/ground-station/latest/ug/contacts.lifecycle.html) · [Digital twin scope](https://docs.aws.amazon.com/ground-station/latest/ug/digital-twin.html)

### Reconcile a fictional contact schedule and delivery reports

**Verification** Simulated.

- **Requirements.** One fictional station has capacity for one contact at a time. An image archive can process a batch after each pass and needs a record of missing data.
- **Design.** Use S3 delivery in the architecture sketch. In the local model, evaluate candidate windows in input order. Allow back-to-back windows by treating them as half-open intervals. Compare planned data with synthetic delivery reports and process identical reports once.
- **Trade-off.** Batch delivery and replay fit the latency requirement. The example's first-come scheduling policy and fixed data rate are teaching assumptions. A real plan uses AWS contact availability and validates application-specific delivery evidence.
- **Expected result.** Accept two windows and reject one overlap. Both accepted contacts are marked `COMPLETED`, but they account for 47 MiB against 52 MiB planned. A repeated report adds no volume.

| Fictional contact | Relative minutes | Planned amount | Outcome |
| --- | --- | ---: | --- |
| `demo-01` | 0–8 | 32 MiB | Scheduled, 32 MiB delivered |
| `demo-02` | 6–10 | 16 MiB | Rejected because it overlaps `demo-01` |
| `demo-03` | 12–17 | 20 MiB | Scheduled, 15 MiB delivered |

Save the following script to a local file and run it with Python 3. It uses fixed in-memory fixtures and requires no packages, network calls or credentials.

```python
windows = [("demo-01", 0, 8), ("demo-02", 6, 10), ("demo-03", 12, 17)]
accepted = []
rejected = []

for contact_id, start, end in windows:
    overlaps = any(start < booked_end and booked_start < end
                   for _, booked_start, booked_end in accepted)
    if overlaps:
        rejected.append(contact_id)
    else:
        accepted.append((contact_id, start, end))

rate_mib_per_minute = 4
planned = {
    contact_id: (end - start) * rate_mib_per_minute
    for contact_id, start, end in accepted
}

contact_status = {"demo-01": "COMPLETED", "demo-03": "COMPLETED"}
reports = [
    ("report-a", "demo-01", 32),
    ("report-a", "demo-01", 32),
    ("report-b", "demo-03", 15),
]

received = dict.fromkeys(planned, 0)
seen_reports = {}
duplicates = 0
for report_id, contact_id, received_mib in reports:
    payload = (contact_id, received_mib)
    if report_id in seen_reports:
        if seen_reports[report_id] != payload:
            raise ValueError(f"Conflicting report ID: {report_id}")
        duplicates += 1
        continue
    seen_reports[report_id] = payload
    received[contact_id] += received_mib

shortfalls = {
    contact_id: planned_mib - received[contact_id]
    for contact_id, planned_mib in planned.items()
    if received[contact_id] < planned_mib
}

assert list(planned) == ["demo-01", "demo-03"] and rejected == ["demo-02"]
assert len(seen_reports) == 2 and duplicates == 1
assert sum(planned.values()) == 52 and sum(received.values()) == 47
assert shortfalls == {"demo-03": 5}

print("Accepted:", ", ".join(planned))
print("Overlap rejected:", ", ".join(rejected))
print(f"Unique delivery reports: {len(seen_reports)}, duplicates: {duplicates}")
print(f"Planned {sum(planned.values())} MiB, received {sum(received.values())} MiB")
for contact_id, shortfall in shortfalls.items():
    print(f"Shortfall: {contact_id} ({contact_status[contact_id]}, {shortfall} MiB)")
```

```text
Accepted: demo-01, demo-03
Overlap rejected: demo-02
Unique delivery reports: 2, duplicates: 1
Planned 52 MiB, received 47 MiB
Shortfall: demo-03 (COMPLETED, 5 MiB)
```

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| The expected contact never reaches `SCHEDULED` | Capture the contact ID when available. Use `DescribeContact` to check status and reservation details. If an update failed, compare the requested and current contact versions. | [Contact lifecycle](https://docs.aws.amazon.com/ground-station/latest/ug/contacts.lifecycle.html) · [Troubleshoot failed updates](https://docs.aws.amazon.com/ground-station/latest/ug/troubleshooting-failed-to-update-contacts.html) |
| Contact completes and the archive has no objects | Compare the intended dataflow and destination with the mission profile. Check the bucket and prefix, the delivery role's permissions, signal metrics and the documented no-data symptoms. | [S3 configuration](https://docs.aws.amazon.com/ground-station/latest/ug/dataflows.s3-configuration.html) · [No-data troubleshooting](https://docs.aws.amazon.com/ground-station/latest/ug/troubleshooting-no-data-received.html) |
| Streaming starts and the receiver falls behind | Compare contact timing and data stream metrics with receiver health around the same window. Check whether the agent and destination path were ready before the pass. | [Ground Station metrics](https://docs.aws.amazon.com/ground-station/latest/ug/monitoring.metrics.html) · [Ground Station Agent](https://docs.aws.amazon.com/ground-station/latest/ug/how-it-works.gs-agent.html) |
| A notification is missing or processed twice | Reconcile the persisted contact state with the service API and check the EventBridge rule, target and failure handling. Record a stable event or artifact identity so retrying a downstream action is safe. | [Ground Station EventBridge events](https://docs.aws.amazon.com/eventbridge/latest/ref/events-ref-groundstation.html) · [EventBridge retry policy](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-rule-retry-policy.html) |

## Videos and training

### Ground station and scheduling foundations

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Tracking satellites at the speed of light](https://www.youtube.com/watch?v=MCpGy2v0tIA) | European Space Agency, ESA | 2025-10 | Learn why a ground station network is part of a mission's communications architecture. |
| [Half a century of European satellite tracking - Estrack](https://www.youtube.com/watch?v=oNJRRD4HoGY) | European Space Agency, ESA | 2025-05 | Compare the role of the distributed tracking network with the mission operations centre. This is ground-segment context outside AWS. |
| [AWS Ground Station Overview](https://www.youtube.com/watch?v=YhZe6eOPoRQ) | Amazon Web Services | 2019-06 | Trace onboarding, contact scheduling and the path from reception to cloud processing. Use the current guide for console and onboarding steps. |

### Architecture walkthroughs

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Connecting Satellites to the Cloud With AWS Ground Station](https://www.youtube.com/watch?v=ZCbL-m_RY1E) | Amazon re:MARS | 2019-06 | Follow Capella's Earth observation example from downlink to processing, then compare its streaming path with asynchronous S3 delivery. |
| [D-Orbit uses AWS to Deploy Satellites](https://www.youtube.com/watch?v=qeXdIH0yU0c) | AWS Events | 2024-01 | See how a mission-control platform integrates communications and processing across locations. |

The public videos above cover concepts and architecture. For step-by-step depth on current S3 dataflows and testing boundaries, use the [S3 setup guide](https://docs.aws.amazon.com/ground-station/latest/ug/dataflows.s3-configuration.html), the [digital twin guide](https://docs.aws.amazon.com/ground-station/latest/ug/digital-twin.html) and the [AWS Earth observation walkthrough](https://aws.amazon.com/blogs/publicsector/earth-observation-using-aws-ground-station/) as reading.

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| Version configs and mission profiles together | Review each `DataflowEdges` source and destination alongside the tracking config and pass timing. Use CloudFormation change sets to review profile and resource changes when planning a deployment. Keep environment-specific resource identifiers out of shared lesson examples. | [CloudFormation MissionProfile](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-groundstation-missionprofile.html) · [CloudFormation Config](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-groundstation-config.html) |
| Reconcile the workflow | Model availability, reservation, contact state and artifact receipt as separate records joined by the contact ID. Treat lifecycle events as useful signals and the API as a way to reconcile contact state. Version tests for duplicate reports, incomplete delivery and rescheduling. | [Contact API operations](https://docs.aws.amazon.com/ground-station/latest/APIReference/Welcome.html) · [Ground Station EventBridge events](https://docs.aws.amazon.com/eventbridge/latest/ref/events-ref-groundstation.html) |
| AWS CLI and SDK | Inspect the request and response for `get-mission-profile`. Compare service state and identifiers with those expected in the worked example. | [CLI get-mission-profile](https://docs.aws.amazon.com/cli/latest/reference/groundstation/get-mission-profile.html) · [Boto3 groundstation](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/groundstation.html) |
| CI/CD or operational review | Use this expected result as the acceptance check. Accept two windows and reject one overlap. Both accepted contacts are marked `COMPLETED`, but they account for 47 MiB against 52 MiB planned. A repeated report adds no volume. | [CloudFormation MissionProfile](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-groundstation-missionprofile.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Separate scheduling and data access | Give mission operators contact permissions and give application processors access to the appropriate delivery prefix. Inspect the recording role's trust and resource permissions. For Agent streaming, review the mission profile's KMS key and role settings alongside receiver access. [IAM actions and resource types](https://docs.aws.amazon.com/service-authorization/latest/reference/list_groundstation.html) · [S3 configuration](https://docs.aws.amazon.com/ground-station/latest/ug/dataflows.s3-configuration.html) · [Mission profile encryption settings](https://docs.aws.amazon.com/ground-station/latest/ug/how-it-works-mission-profile.html) |
| Budget for missed windows | Set an acceptable delivery delay and a procedure for reviewing the next supported window when a contact is cancelled or data is incomplete. Compare regional delivery constraints, receiver readiness and the cost of idle capacity. Preserve an audit record of the scheduled and actual outcomes, and retain original objects only as long as your replay and retention requirements call for. [Cross-Region delivery](https://docs.aws.amazon.com/ground-station/latest/ug/dataflows.cross-region-data-delivery.html) · [Contact lifecycle and retention](https://docs.aws.amazon.com/ground-station/latest/ug/contacts.lifecycle.html) · [Pricing](https://aws.amazon.com/ground-station/pricing/) |

## Study plan

| Step | Study or activity |
| --- | --- |
| 1 | Watch the [AWS Ground Station Overview](https://www.youtube.com/watch?v=YhZe6eOPoRQ) and read [Work with contacts](https://docs.aws.amazon.com/ground-station/latest/ug/contacts.html). Draw how an available window becomes a scheduled contact. |
| 2 | Read [Work with dataflows](https://docs.aws.amazon.com/ground-station/latest/ug/dataflows.html). Choose batch or streaming delivery for two fictional latency targets and name the evidence that would confirm each succeeded. |
| 3 | Run the [local simulation](#reconcile-a-fictional-contact-schedule-and-delivery-reports). Explain how the duplicate and shortfall affect the total, then predict what happens if a window starts exactly when another ends. |
| 4 | Use the [contact lifecycle](https://docs.aws.amazon.com/ground-station/latest/ug/contacts.lifecycle.html) to write a short triage note that distinguishes a failed reservation, a configuration failure and a successful contact with missing data. |

## Start-here bookmarks

- [Ground Station User Guide](https://docs.aws.amazon.com/ground-station/latest/ug/) for service scope and terminology.
- [Mission profiles](https://docs.aws.amazon.com/ground-station/latest/ug/how-it-works-mission-profile.html) for the link between scheduling, configs and destinations.
- [Ground Station pricing](https://aws.amazon.com/ground-station/pricing/) for scheduling and cost trade-offs.
- [Reconcile a fictional contact schedule and delivery reports](#reconcile-a-fictional-contact-schedule-and-delivery-reports) for a locally reproducible example.
