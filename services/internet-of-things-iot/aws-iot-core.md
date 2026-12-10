# AWS IoT Core

[Internet of Things (IoT)](README.md) · [AWS IoT Device Management](aws-iot-device-management.md) · [AWS IoT Device Defender](aws-iot-device-defender.md) · [AWS IoT Greengrass](aws-iot-greengrass.md) · [AWS IoT SiteWise](aws-iot-sitewise.md)

AWS IoT Core authenticates devices, exchanges messages and routes device data to services. Design a device identity and message path, then distinguish connection, policy and downstream delivery failures.

References reviewed December 9, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [Service guide](https://docs.aws.amazon.com/iot/latest/developerguide/what-is-aws-iot.html) | Read the service model and prerequisites. |
| [Service FAQ](https://aws.amazon.com/iot-core/faqs/) | Review common use cases and operating constraints. |
| [Pricing](https://aws.amazon.com/iot-core/pricing/) | Check the cost model and billing dimensions. |
| [API reference](https://docs.aws.amazon.com/iot/latest/apireference/Welcome.html) | Review the supported operations and the permissions they require. |
| [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/iot-core.html) | Confirm limits, endpoint scope and Regional availability. |
| [Getting started](https://docs.aws.amazon.com/iot/latest/developerguide/iot-gs.html) | Read the service model and prerequisites. |
| [IoT Well-Architected Lens](https://docs.aws.amazon.com/wellarchitected/latest/iot-lens/) | For architecture reviews |
| [Designing MQTT topics](https://docs.aws.amazon.com/whitepapers/latest/designing-mqtt-topics-aws-iot-core/welcome.html) | For scoping topic names, subscriptions and message patterns |

## Topic-wise references

| Topic | What to learn | References |
| --- | --- | --- |
| Things, certificates, and onboarding | Distinguish the registry thing, the device identity used for authentication, and the permissions applied to it. Plan unique identity, activation, rotation and revocation before connecting a fleet. | [Things, certificates, and onboarding](https://docs.aws.amazon.com/iot/latest/developerguide/iot-provision.html) |
| MQTT sessions and delivery | Choose topic names, client identity, and quality of service for the workload. Plan reconnect and retry behavior explicitly. QoS 1 allows repeats, so keep an application event ID and handle duplicates at the consumer. | [MQTT sessions and delivery](https://docs.aws.amazon.com/iot/latest/developerguide/mqtt.html) |
| Authorization and tenant boundaries | Review Connect, Publish, Subscribe and Receive separately. A topic filter belongs to the subscription authorization check and an actual topic belongs to the message check. Scope device actions to their permitted identities and paths. | [Authorization and tenant boundaries](https://docs.aws.amazon.com/iot/latest/developerguide/iot-policies.html) |
| Rules, routing, and error actions | Use a rule to select traffic and map the required payload fields into the downstream contract. Review destination-role permissions and error handling. A message accepted by the broker can still fail to reach an action's destination. | [Rules, routing, and error actions](https://docs.aws.amazon.com/iot/latest/developerguide/iot-rules.html) |
| Broker routing and Basic Ingest | Use a regular MQTT topic when devices or applications subscribe to the same stream. If telemetry only feeds an IoT rule, Basic Ingest uses the rule's reserved topic and bypasses the broker, avoiding broker messaging charges on that path. Its QoS 1 acknowledgment confirms delivery to the rules engine. Check rule action results separately for downstream delivery. | [Basic Ingest](https://docs.aws.amazon.com/iot/latest/developerguide/iot-basic-ingest.html) |
| Desired and reported state | Use a shadow for device state. Separate the requested configuration from the state confirmed by the device, and use versions and timestamps to review stale updates. Keep historical measurements in a telemetry path. | [Desired and reported state](https://docs.aws.amazon.com/iot/latest/developerguide/iot-device-shadows.html) |
| Monitoring, quotas, and cost | Review connection, authorization and rule-action evidence with timestamps and client identifiers. Estimate messaging, connectivity, rules, and connected service costs. Check endpoint, Region, and account limits for expected fleet load. | [Monitoring, quotas, and cost](https://docs.aws.amazon.com/iot/latest/developerguide/cloud-watch-logs.html) |

### Route fictional warehouse sensor readings

**Verification** Design exercise.

- **Requirements.** A sensor named sensor-17 reports aisle temperature through a fictional MQTT topic. During a reconnect it resends an event. Its companion sensor-22 should only publish for its own device identity.
- **Design.** Permit each sensor to use its own client ID and telemetry path, use a rule for expected schema fields, and route invalid records to a review queue. Give each measurement an event ID and preserve its source timestamp through the consumer.
- **Trade-off.** A shared rule reduces maintenance and needs explicit validation of scope and schema. QoS 1 supports at-least-once delivery, so the destination still needs replay handling. Keep state changes separate from time-series measurements.
- **Expected result.** The sample accepts sensor-17's own publish, denies a publish to sensor-22's path, and records exactly one downstream measurement for a repeated event ID.

| Event | Check | Expected evidence |
| --- | --- | --- |
| `sensor-17` publishes to `warehouse/sensors/sensor-17/temperature` | Device identity and topic match | Rule receives a valid reading with a stable event ID. |
| `sensor-17` publishes to `warehouse/sensors/sensor-22/temperature` | Topic falls outside that device's publish scope | Policy denies the publish. |
| Relay resends `sensor-17-101` after reconnect | Destination looks up the event ID | A duplicate is counted and the first reading remains intact. |

The [Greengrass replay exercise](aws-iot-greengrass.md#replay-buffered-readings-from-a-fictional-gateway) demonstrates destination deduplication. The policy decisions in this table are a design exercise.

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| TLS succeeds and the MQTT connection or publish is denied | Verify that the authorized client identity, certificate state, service endpoint and effective IoT policy match the request. Check the action and resource type before changing the policy. | [Reference](https://docs.aws.amazon.com/iot/latest/developerguide/iot-authorization.html) |
| Subscribers can see a message and the downstream store is empty | Compare the published topic with the rule, rule action metrics, execution role and destination permissions. Inspect the error action before replaying source records. | [Reference](https://docs.aws.amazon.com/iot/latest/developerguide/iot-rules.html) |
| Desired settings and reported settings diverge | Check device connectivity, shadow version, consumption of delta events and the reported-state update path. | [Reference](https://docs.aws.amazon.com/iot/latest/developerguide/iot-device-shadows.html) |

## Videos and training

### Foundations

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Back to Basics: Ingest, Secure, and Make Sense of Data From Your IoT Devices](https://www.youtube.com/watch?v=d0Dlc-wS18Q) | Amazon Web Services | 2024-09 | Trace device identity, ingestion and the downstream data path. |
| [AWS IoT Core Tutorial for Beginners \| Connect & Publish MQTT Messages using NodeJS](https://www.youtube.com/watch?v=Lsms7HE3HCw) | Proto Coders Point | 2026-02 | Observe a Node.js client connect and publish. Use the current IoT docs for certificate and endpoint setup. |
| [AWS IoT Core Explained: Beginner’s Step-by-Step Guide for IoT Device Connectivity & Security](https://www.youtube.com/watch?v=3dAkXAZmNVc) | Vihaan IoT Gateway | 2025-06 | Follow device connectivity and security settings from a beginner's perspective. |

### Topic deep dives

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Get started with AWS IoT Core provisioning console experience - New console experience](https://www.youtube.com/watch?v=qAoKQfrkMgc) | AWS IoT | 2022-08 | Locate the provisioning workflow and identify the resources it creates. |
| [AWS Tutorials - Understanding Device Shadow Service in AWS IoT Core](https://www.youtube.com/watch?v=mPcvcsSL664) | AWS Tutorials | 2020-07 | Follow desired and reported state. Compare the demonstration with current shadow topic and version behavior. |
| [Automating IoT Device Provisioning with AWS](https://aws.amazon.com/video/watch/e1eab3865e2/) | Amazon Web Services | 2024-11 | Compare device provisioning workflows and their factory assumptions. |
| [How to Get Started with Rules Engine for AWS IoT Core](https://www.youtube.com/watch?v=JD16rVBUF-8) | Amazon Web Services | 2020-11 | Follow the rule query and destination action. Pair it with the error action docs to plan failure handling. |
| [Master the Edge: Introduction to AWS IoT Core](https://www.youtube.com/watch?v=eOA8NlnNU8U) | Bahati Daudi | 2026-05 | Follow a second walkthrough of the device-to-cloud MQTT path and compare it with the AWS setup guide. |

### Architecture and project walkthroughs

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Managing AWS IoT Device Fleets](https://aws.amazon.com/video/watch/d06026b1648/) | Amazon Web Services | 2024-11 | Connect registration, fleet state and operations to the messaging foundation. |
| [Building Resilient IoT Apps with .NET](https://aws.amazon.com/video/watch/250ea33b025/) | Amazon Web Services | 2024-11 | Follow a .NET application example and review how the client recovers from failures. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| CloudFormation IoT TopicRule | Review `TopicRulePayload.Sql`, `Actions` and `ErrorAction` together. Scope the action role to the intended destination, then validate a matching topic, an out-of-scope device and a destination error against the proposed change. | [CloudFormation IoT TopicRule](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-iot-topicrule.html) |
| Terraform AWS provider | Review topic filters and actions alongside permissions to publish to each destination. | [Terraform iot_topic_rule](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/iot_topic_rule) |
| AWS CLI and SDK | Inspect the request and response for `get-topic-rule`. Compare service state and identifiers with those expected in the worked example. | [CLI get-topic-rule](https://docs.aws.amazon.com/cli/latest/reference/iot/get-topic-rule.html) · [Boto3 iot](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/iot.html) |
| CI/CD or operational review | Use this expected result as the acceptance check. The sample accepts sensor-17's own publish, denies a publish to sensor-22's path, and records exactly one downstream measurement for a repeated event ID. | [CloudFormation IoT TopicRule](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-iot-topicrule.html) |

## Security and enterprise architecture

- **AWS IoT Core security.** Scope certificates and policies by device, bound the logs and data exposure, and assign owners for provisioning, certificate incidents and destination authorization. Use synthetic telemetry and public reference documents in learning examples. [AWS IoT Core security](https://docs.aws.amazon.com/iot/latest/developerguide/iot-security.html)
- Follow a publish through MQTT authentication, the IoT policy, the topic matching the SQL rule, and the action role. For a subscription, distinguish the topic filter resource used by `iot:Subscribe` from the topic resource used by `iot:Receive`. [Publish and subscribe policy examples](https://docs.aws.amazon.com/iot/latest/developerguide/pub-sub-policy.html)

## Study plan

| Step | Study or activity |
| --- | --- |
| 1 | Read the [MQTT guide](https://docs.aws.amazon.com/iot/latest/developerguide/mqtt.html) and watch the [ingestion overview](https://www.youtube.com/watch?v=d0Dlc-wS18Q). Draw the certificate, IoT policy, broker, rule and destination in request order. |
| 2 | Use the [warehouse design](#route-fictional-warehouse-sensor-readings) to predict the permitted and denied publishes. Decide whether the telemetry path still needs MQTT subscribers before considering Basic Ingest. |
| 3 | Use the [rule error action guide](https://docs.aws.amazon.com/iot/latest/developerguide/rule-error-handling.html) and [Greengrass replay exercise](aws-iot-greengrass.md#replay-buffered-readings-from-a-fictional-gateway) to explain which acknowledgment confirms receipt and which evidence confirms downstream storage. |

## Start-here bookmarks

- [Start with the service guide](https://docs.aws.amazon.com/iot/latest/developerguide/what-is-aws-iot.html) to map the main components.
- [MQTT sessions and delivery](https://docs.aws.amazon.com/iot/latest/developerguide/mqtt.html) for the first design decisions.
- [Route fictional warehouse sensor readings](#route-fictional-warehouse-sensor-readings) to apply the design to a fixed example.
