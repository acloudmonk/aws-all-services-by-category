# AWS IoT Greengrass

[Internet of Things (IoT)](README.md) · [AWS IoT Core](aws-iot-core.md) · [AWS IoT Device Management](aws-iot-device-management.md) · [AWS IoT SiteWise](aws-iot-sitewise.md) · [FreeRTOS](freertos.md)

AWS IoT Greengrass V2 runs versioned components on edge core devices. Review local messaging, rollout safety, bounded buffering and recovery through an intermittent connection.

The runtime discussed here is Greengrass V2.

References reviewed December 9, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [Service guide](https://docs.aws.amazon.com/greengrass/v2/developerguide/what-is-iot-greengrass.html) | Read the service model and prerequisites. |
| [Service FAQ](https://aws.amazon.com/greengrass/faqs/) | Review common use cases and operating constraints. |
| [Pricing](https://aws.amazon.com/greengrass/pricing/) | Check the cost model and billing dimensions. |
| [API reference](https://docs.aws.amazon.com/greengrass/v2/APIReference/Welcome.html) | Review the supported operations and the permissions they require. |
| [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/greengrassv2.html) | Confirm limits, endpoint scope and Regional availability. |
| [Getting started](https://docs.aws.amazon.com/greengrass/v2/developerguide/getting-started.html) | Read the service model and prerequisites. |
| [Greengrass V1 migration guide](https://docs.aws.amazon.com/greengrass/v2/developerguide/migrate-from-v1.html) | For interpreting an older architecture. Use the V2 developer guide for current deployments |

## Topic-wise references

| Topic | What to learn | References |
| --- | --- | --- |
| Core runtime and components | Identify the nucleus, component recipes, artifacts, dependencies and runtime platform. Inspect how the run user and system configuration affect what the component can use. | [Core runtime and components](https://docs.aws.amazon.com/greengrass/v2/developerguide/greengrass-components.html) |
| Component recipes and versioning | Pin artifacts and dependency versions, and review lifecycle and configuration changes. Use a small representative device cohort to verify compatibility before a wider deployment. | [Component recipes and versioning](https://docs.aws.amazon.com/greengrass/v2/developerguide/component-recipe-reference.html) |
| Local messaging and cloud exchange | Choose an appropriate local IPC or approved cloud messaging operation. Scope the component's access and decide which messages should leave the site. Keep local state useful during a WAN outage. | [Local messaging and cloud exchange](https://docs.aws.amazon.com/greengrass/v2/developerguide/interprocess-communication.html) |
| Buffering and replay | Assess the documented stream manager capabilities for a supported destination, or design explicit storage for an application spool. Set capacity and retention, define what happens when storage fills, and acknowledge durable acceptance before removing a buffered record. Estimate the lower bound as bytes per record × peak records per second × expected outage duration. Allow additional headroom for metadata, growth and the time it takes to clear the backlog after reconnect. | [Buffering and replay](https://docs.aws.amazon.com/greengrass/v2/developerguide/manage-data-streams.html) |
| Deployments and failure policy | Choose the target device or group, component versions and failure-handling behavior. Confirm rollout state and component health on the actual device cohort before moving to more devices. | [Deployments and failure policy](https://docs.aws.amazon.com/greengrass/v2/developerguide/create-deployments.html) |
| Operations and version transitions | Use the V2 docs for components, permissions and deployment state. Map prior dependencies and local messaging behavior when reviewing a V1 installation. [AWS lists V1 in full shutdown](https://docs.aws.amazon.com/general/latest/gr/full_shutdown_services.html). | [Operations and version transitions](https://docs.aws.amazon.com/greengrass/v2/developerguide/migrate-from-v1.html) |

### Replay buffered readings from a fictional gateway

**Verification** Simulated.

- **Requirements.** Sensor-17 generates three temperature readings as the WAN goes offline. The gateway has room for three records. When the link returns, the first acknowledgment is lost and one accepted record is retried.
- **Design.** Keep stable event IDs, source timestamps and a bounded local spool. Retain the record until the sink acknowledges it. Have the receiving application recognize identical duplicates and reject conflicting payloads while preserving the original.
- **Trade-off.** Buffering preserves recent readings during a short outage and creates a capacity limit. Sending more often reduces buffering delay and increases connection and network work. Use a documented overflow and stale-data policy.
- **Expected result.** The local exercise delivers three unique events, records one retry as a duplicate, exposes a changed body under an existing ID, and preserves a 22.0 degree Celsius average.

The script uses Python 3 and synthetic readings. Copy it into a local Python file and run it.

```python
from dataclasses import dataclass
from statistics import mean


@dataclass(frozen=True)
class Reading:
    event_id: str
    source_time: str
    celsius: float


def buffer(pending, reading, capacity):
    if len(pending) >= capacity:
        return False
    pending.append(reading)
    return True


def receive(ledger, reading):
    existing = ledger.get(reading.event_id)
    if existing is None:
        ledger[reading.event_id] = reading
        return "accepted"
    if existing == reading:
        return "duplicate"
    raise ValueError(f"Conflicting event ID: {reading.event_id}")


readings = [
    Reading("sensor-17-101", "14:00 UTC", 20.0),
    Reading("sensor-17-102", "14:01 UTC", 22.0),
    Reading("sensor-17-103", "14:02 UTC", 24.0),
]
pending = []
ledger = {}

# WAN outage. Keep the existing backlog when the queue fills.
for reading in readings:
    if not buffer(pending, reading, capacity=3):
        raise RuntimeError("The expected readings must fit in the queue")
extra = Reading("sensor-17-104", "14:03 UTC", 26.0)
overflow_accepted = buffer(pending, extra, capacity=3)
assert not overflow_accepted
assert pending == readings and not ledger

# Reconnect. The sink accepts the first reading, but its acknowledgment is lost.
first_attempt = receive(ledger, pending[0])
assert first_attempt == "accepted"
outcomes = []
while pending:
    outcomes.append(receive(ledger, pending[0]))
    pending.pop(0)

changed = Reading(readings[0].event_id, readings[0].source_time, 99.0)
try:
    receive(ledger, changed)
except ValueError:
    print("Conflicting event rejected")
else:
    raise AssertionError("Changed payload was accepted under an existing ID")

assert list(ledger.values()) == readings
assert outcomes == ["duplicate", "accepted", "accepted"]
assert not pending
average = mean(reading.celsius for reading in ledger.values())
assert average == 22.0
print(f"{len(ledger)} unique readings, {outcomes.count('duplicate')} duplicate, mean {average:.1f} C")
```

The script prints these two lines.

```text
Conflicting event rejected
3 unique readings, 1 duplicate, mean 22.0 C
```

The local exercise uses an in-memory queue and ledger to model the application’s own storage and acknowledgment behavior. A gateway design needs durable storage, a power-loss recovery test, and explicit limits for retention and write volume.

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| Deployment remains queued or fails on one site | Compare the local nucleus and deployment logs, network path, versions, artifact permissions, recipe dependencies and device capacity. Compare with a device of the same platform in the pilot. | [Reference](https://docs.aws.amazon.com/greengrass/v2/developerguide/check-deployment-status.html) |
| Outage ends and buffered data does not catch up | Check component health, spool capacity and acknowledgments, and compare them with destination acceptance and the selected stream retry or retention policy. | [Reference](https://docs.aws.amazon.com/greengrass/v2/developerguide/troubleshooting.html) |
| Cloud shows duplicate readings after reconnect | Compare event keys and original source timestamps with retry logs. Verify idempotent handling and keep conflicts separate from identical retries. | [Reference](https://docs.aws.amazon.com/greengrass/v2/developerguide/manage-data-streams.html) |

## Videos and training

### Foundations

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS IoT Greengrass V2 \| Installation and First Deployment \| Michael Dombrowski](https://www.youtube.com/watch?v=DcppAQ9ENvA) | Michael | 2021-12 | Identify the initial Greengrass V2 installation and deployment steps. |
| [AWS IoT: Getting started with AWS IoT Greengrass nucleus lite](https://www.youtube.com/watch?v=5g5nSFciYk0) | AWS IoT | 2025-04 | Review the nucleus lite deployment flow and compare its requirements with those of the standard nucleus. |

### Topic deep dives

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Greengrass V2 Component Development with Local Debug Console](https://www.youtube.com/watch?v=adx3zUGRoWw) | Michael | 2023-08 | Watch a component debug cycle and pair it with current Greengrass logs. |
| [Debug AWS IoT Greengrass V2 Component - Python](https://www.youtube.com/watch?v=RNz7ZdBOEic) | AWS IoT | 2023-09 | Follow a Python component debugging workflow and identify which errors surface outside the nucleus log. |
| [Connect MQTT Client Devices to AWS IoT Greengrass V2](https://www.youtube.com/watch?v=tN0DQlQy2kM) | Michael | 2023-08 | Trace local client device connections and component setup. |
| [AWS IoT Greengrass V2 \| MQTT Applications \| Michael Dombrowski](https://www.youtube.com/watch?v=hAZ-nlAaSvw) | Michael | 2021-12 | Follow a native component as it sends and receives cloud MQTT messages. |
| [AWS IoT Greengrass コンポーネント開発編【AWS Black Belt】](https://www.youtube.com/watch?v=kCcACt5JUZk) | Amazon Web Services Japan 公式 | 2026-03 | Study the component development walkthrough in this Japanese-language AWS Black Belt session. |

For retention, export and size limits, start with the [Stream manager guide](https://docs.aws.amazon.com/greengrass/v2/developerguide/configure-stream-manager.html).

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| CloudFormation GreengrassV2 Deployment | Version recipe, artifact, target cohort and rollout policy together. Rehearse deployment, rollback and a disconnect with a bounded backlog before approval. | [CloudFormation GreengrassV2 Deployment](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-greengrassv2-deployment.html) |
| AWS CLI and SDK | Inspect the request and response for `get-deployment`. Compare service state and identifiers with those expected in the worked example. | [CLI get-deployment](https://docs.aws.amazon.com/cli/latest/reference/greengrassv2/get-deployment.html) · [Boto3 greengrassv2](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/greengrassv2.html) |
| CI/CD or operational review | Use this expected result as the acceptance check. The local exercise delivers three unique events, records one retry as a duplicate, exposes a changed body under an existing ID, and preserves a 22.0 degree Celsius average. | [CloudFormation GreengrassV2 Deployment](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-greengrassv2-deployment.html) |

## Security and enterprise architecture

- **Greengrass V2 security.** Use scoped component and device permissions. Protect local stored telemetry and establish ownership for supported runtimes, secure updates, and operating-system maintenance. [Greengrass V2 security](https://docs.aws.amazon.com/greengrass/v2/developerguide/security.html)
- Check IPC authorization and cloud policy separately. A component can publish locally while the bridge or cloud action lacks access. Compare stream retention and target retries with the site’s disk budget, peak rate and recovery interval. [Stream manager configuration](https://docs.aws.amazon.com/greengrass/v2/developerguide/configure-stream-manager.html)

## Study plan

| Step | Study or activity |
| --- | --- |
| 1 | Read about [Greengrass components](https://docs.aws.amazon.com/greengrass/v2/developerguide/greengrass-components.html) and watch the [first deployment walkthrough](https://www.youtube.com/watch?v=DcppAQ9ENvA). Map the core, component, local data source and cloud destination. |
| 2 | Run the [offline replay](#replay-buffered-readings-from-a-fictional-gateway). Explain which state belongs to the edge application and which state belongs to the receiver. |
| 3 | Use the [deployment guide](https://docs.aws.amazon.com/greengrass/v2/developerguide/create-deployments.html) to outline the evidence you need before expanding a rollout and after a failed deployment. |

## Start-here bookmarks

- [Start with the service guide](https://docs.aws.amazon.com/greengrass/v2/developerguide/what-is-iot-greengrass.html) to map the main components.
- [Component recipes and versioning](https://docs.aws.amazon.com/greengrass/v2/developerguide/component-recipe-reference.html) for the first design decisions.
- [Replay buffered readings from a fictional gateway](#replay-buffered-readings-from-a-fictional-gateway) to apply the design to a fixed example.
