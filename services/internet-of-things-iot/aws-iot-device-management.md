# AWS IoT Device Management

[Internet of Things (IoT)](README.md) · [AWS IoT Core](aws-iot-core.md) · [AWS IoT Device Defender](aws-iot-device-defender.md) · [AWS IoT Greengrass](aws-iot-greengrass.md)

AWS IoT Device Management helps register, organize, observe and update connected devices. Design a staged rollout with explicit device states, abort criteria and application checks.

References reviewed December 9, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [AWS IoT Device Management overview](https://aws.amazon.com/iot-device-management/) | Read the service model and prerequisites. |
| [Service FAQ](https://aws.amazon.com/iot-device-management/faqs/) | Review common use cases and operating constraints. |
| [Pricing](https://aws.amazon.com/iot-device-management/pricing/) | Check the cost model and billing dimensions. |
| [IoT API reference](https://docs.aws.amazon.com/iot/latest/apireference/Welcome.html) | Review the supported operations and the permissions they require. |
| [IoT Core endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/iot-core.html) | Confirm limits, endpoint scope and Regional availability. |
| [Features](https://aws.amazon.com/iot-device-management/features/) | Read the service model and prerequisites. |
| [Fleet indexing](https://docs.aws.amazon.com/iot/latest/developerguide/iot-indexing.html) · [IoT Jobs](https://docs.aws.amazon.com/iot/latest/developerguide/jobs-what-is.html) · [AWS lifecycle list](https://docs.aws.amazon.com/general/latest/gr/full_shutdown_services.html) | ,  and . Fleet Hub reached end of support in October 2025. Use current fleet indexing and Jobs documentation for operations |

## Topic-wise references

| Topic | What to learn | References |
| --- | --- | --- |
| Inventory, grouping and onboarding | Give each device a stable name and record its hardware revision, site and intended cohort. Review static or dynamic group behavior before using a group as a rollout target. | [Inventory, grouping and onboarding](https://docs.aws.amazon.com/iot/latest/developerguide/thing-groups.html) |
| Fleet indexing and evidence | Choose approved attributes and signals for fleet queries. Check source updates, freshness, and group membership before treating a query result as proof of device health. | [Fleet indexing and evidence](https://docs.aws.amazon.com/iot/latest/developerguide/iot-indexing.html) |
| Jobs and execution lifecycle | Trace scheduled or requested work, device acknowledgment, execution state and status reports. Make the client idempotent if it has to receive a job or status update more than once. | [Jobs and execution lifecycle](https://docs.aws.amazon.com/iot/latest/developerguide/iot-jobs-lifecycle.html) |
| Rollout rate, abort and recovery | Use staged cohorts, reviewed execution-rate limits and test-specific abort thresholds. Define who can resume a rollout and how devices report post-update recovery. | [Rollout rate, abort and recovery](https://docs.aws.amazon.com/iot/latest/developerguide/jobs-configurations-details.html) |
| Remote support path | Evaluate whether a vetted support session is needed and document operator permissions, session duration and audit evidence. Keep support access tied to an approved device and incident. | [Remote support path](https://docs.aws.amazon.com/iot/latest/developerguide/secure-tunneling.html) |

### Release a fictional sensor firmware update

**Verification** Design exercise.

- **Requirements.** The warehouse has eight sensors, including two in the pilot group. One of the two reports it cannot read its local configuration after an update.
- **Design.** Target the two pilot devices, verify firmware and telemetry independently, and stop before a broader rollout if a critical function fails. Record which firmware each sensor actually runs and follow the approved recovery procedure for the failed pilot.
- **Trade-off.** A gradual rollout takes longer and confines the impact of a bad update. A device's job status helps coordinate the rollout. Application health and expected telemetry supply independent evidence.
- **Expected result.** The wider six-device wave remains on hold. The team can identify the failing pilot, validate the other sensor, and decide when to resume after the controlled recovery.

| Cohort | Job evidence | Application evidence | Decision |
| --- | --- | --- | --- |
| Pilot A | Update reports success | Sends the expected temperature reading | Keep under observation. |
| Pilot B | Update ran | Cannot read local configuration | Pause and start device recovery. |
| Remaining six devices | Held for the next wave | Existing firmware is still active | Keep this cohort on hold. |

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| A job shows pending and the device appears online | Check current group membership, job target and execution state, status topics, and the device client's ability to receive and acknowledge the job. | [Reference](https://docs.aws.amazon.com/iot/latest/developerguide/iot-jobs-lifecycle.html) |
| An update succeeds and telemetry stops | Verify active firmware, configuration and boot health. Compare application evidence with the job status and trigger the approved hold while investigating. | [Reference](https://docs.aws.amazon.com/iot/latest/developerguide/jobs-configurations-details.html) |

## Videos and training

### Foundations

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Managing a connected AWS IoT device fleet \| Amazon Web Services](https://www.youtube.com/watch?v=_r40i-gGFL8) | Amazon Web Services | 2023-11 | Follow an operator workflow across devices and inventory. |

### Topic deep dives

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [How to Get Started with Fleet Indexing for AWS IoT Device Management](https://www.youtube.com/watch?v=iOYwadjxENg) | Amazon Web Services | 2020-10 | Inspect how searchable device state supports cohort selection. |
| [How to Get Started with Thing Groups for AWS IoT Device Management](https://www.youtube.com/watch?v=fRFJLnfK_0I) | Amazon Web Services | 2020-10 | Choose static groups for rollout cohorts and compare them with dynamic groups driven by indexed state. |

### Architecture and project walkthroughs

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Managing AWS IoT Device Fleets](https://aws.amazon.com/video/watch/d06026b1648/) | Amazon Web Services | 2024-11 | Trace the design choices for an operator managing an evolving fleet. |
| [Automating IoT Device Provisioning with AWS](https://aws.amazon.com/video/watch/e1eab3865e2/) | Amazon Web Services | 2024-11 | Compare onboarding for individually registered and mass-produced devices. |

For details on staged firmware and abort behavior, use the [Jobs configuration guide](https://docs.aws.amazon.com/iot/latest/developerguide/jobs-configurations-details.html).

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| IoT CreateJob API | Version the job document, artifact identity, targeting, rate and abort behavior. Review offline compatibility and post-update checks before the operator starts a fleet rollout. | [IoT CreateJob API](https://docs.aws.amazon.com/iot/latest/apireference/API_CreateJob.html) |
| AWS CloudFormation | Review the resource properties and update behavior before applying a change. Compare them with the approved iot device management design. | [CloudFormation resource](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-iot-thinggroup.html) |
| Terraform AWS provider | Review device group membership and which registered devices may receive an approved fleet operation. | [Terraform iot_thing_group](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/iot_thing_group) |
| AWS CLI and SDK | Inspect the request and response for `describe-thing-group`. Compare service state and identifiers with those expected in the worked example. | [CLI describe-thing-group](https://docs.aws.amazon.com/cli/latest/reference/iot/describe-thing-group.html) · [Boto3 iot](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/iot.html) |
| CI/CD or operational review | Use this expected result as the acceptance check. The wider six-device wave remains on hold. The team can identify the failing pilot, validate the other sensor, and decide when to resume after the controlled recovery. | [IoT CreateJob API](https://docs.aws.amazon.com/iot/latest/apireference/API_CreateJob.html) |

## Security and enterprise architecture

- **AWS IoT security.** Restrict firmware and job administration to release roles. Keep support session authorization and data access scoped and assign ownership for failure, recovery and retirement. [AWS IoT security](https://docs.aws.amazon.com/iot/latest/developerguide/iot-security.html)
- Use an immutable, authenticated firmware artifact and a device client that can verify it and recover locally. Review rollout, timeout and abort settings against device availability and an independent health check. [IoT Jobs configuration](https://docs.aws.amazon.com/iot/latest/developerguide/jobs-configurations-details.html)

## Study plan

| Step | Study or activity |
| --- | --- |
| 1 | Watch the [thing groups walkthrough](https://www.youtube.com/watch?v=fRFJLnfK_0I) and read [fleet indexing](https://docs.aws.amazon.com/iot/latest/developerguide/iot-indexing.html). Choose a fixed pilot cohort from the fictional inventory. |
| 2 | Use the [Jobs configuration guide](https://docs.aws.amazon.com/iot/latest/developerguide/jobs-configurations-details.html) to choose a rollout rate and an abort condition for the [firmware scenario](#release-a-fictional-sensor-firmware-update). |
| 3 | Read the [job lifecycle](https://docs.aws.amazon.com/iot/latest/developerguide/iot-jobs-lifecycle.html). Classify both pilot outcomes, then specify which independent telemetry checks must pass before the next wave. |

## Start-here bookmarks

- [Start with the service guide](https://aws.amazon.com/iot-device-management/) to map the main components.
- [Fleet indexing and evidence](https://docs.aws.amazon.com/iot/latest/developerguide/iot-indexing.html) for the first design decisions.
- [Release a fictional sensor firmware update](#release-a-fictional-sensor-firmware-update) to apply the design to a fixed example.
