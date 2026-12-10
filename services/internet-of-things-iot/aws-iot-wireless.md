# AWS IoT Wireless

[Internet of Things (IoT)](README.md) · [AWS IoT Core](aws-iot-core.md) · [AWS IoT Device Management](aws-iot-device-management.md) · [AWS IoT SiteWise](aws-iot-sitewise.md)

AWS IoT Wireless exposes APIs for LoRaWAN and Amazon Sidewalk integrations in AWS IoT Core. Trace a wireless uplink from registration to payload decoding and identify the stage at which it fails.

References reviewed December 9, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [LoRaWAN Developer Guide](https://docs.aws.amazon.com/iot-wireless/latest/developerguide/what-is-iot-lorawan.html) | Read the service model and prerequisites. |
| [IoT Core FAQ](https://aws.amazon.com/iot-core/faqs/) | Review common use cases and operating constraints. |
| [IoT Core pricing](https://aws.amazon.com/iot-core/pricing/) | Check the cost model and billing dimensions. |
| [AWS IoT Wireless API reference](https://docs.aws.amazon.com/iot-wireless/latest/apireference/Welcome.html) | Review the supported operations and the permissions they require. |
| [AWS IoT Wireless endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/iot-lorawan.html) | Confirm limits, endpoint scope and Regional availability. |
| [LoRaWAN device onboarding](https://docs.aws.amazon.com/iot-wireless/latest/developerguide/lorawan-onboard-end-devices.html) | Read the service model and prerequisites. |
| [LoRaWAN pricing and features overview](https://aws.amazon.com/iot-core/lorawan/) · [AWS IoT Core for Amazon Sidewalk documentation](https://docs.aws.amazon.com/iot-wireless/latest/developerguide/iot-sidewalk.html) | And . Use the shared IoT Core pricing page for wireless usage charges |

## Topic-wise references

| Topic | What to learn | References |
| --- | --- | --- |
| Gateways, devices and network coverage | A LoRaWAN gateway relays radio traffic to the network server. Review radio coverage and regulatory parameters alongside the gateway's backhaul and identity. The application receives data through a destination. | [Gateways, devices and network coverage](https://docs.aws.amazon.com/iot-wireless/latest/developerguide/iot-lorawan.html) |
| Device and service profiles | Profiles describe device capabilities and network service characteristics. Confirm the device configuration and regional parameters before interpreting a join failure or changing the application rule. | [Device and service profiles](https://docs.aws.amazon.com/iot-wireless/latest/developerguide/lorawan-define-profiles.html) |
| Destinations, payload format and decoding | A destination selects rule processing. Decode the application bytes using the sensor’s documented payload version, then attach units, source identity and a timestamp before validating the measurement. | [Destinations, payload format and decoding](https://docs.aws.amazon.com/iot-wireless/latest/developerguide/lorawan-destination-rules.html) |
| Downlinks and delivery constraints | Inspect queued downlinks and the device class before interpreting delayed delivery. For Class A, receive windows follow an uplink, so remote settings need realistic latency expectations. | [Downlinks and delivery constraints](https://docs.aws.amazon.com/iot-wireless/latest/developerguide/lorawan-downlink-queue.html) |
| Amazon Sidewalk | Review Sidewalk coverage and device onboarding separately from LoRaWAN. A Sidewalk destination can invoke an IoT rule directly or publish to a broker topic for multiple consumers. Choose the application path based on whether the decoded data needs MQTT fan-out. | [Sidewalk destinations](https://docs.aws.amazon.com/iot-wireless/latest/developerguide/iot-sidewalk-destination-create.html) · [Amazon Sidewalk](https://docs.aws.amazon.com/iot-wireless/latest/developerguide/iot-sidewalk.html) |

### Decode an uplink from a fictional warehouse meter

**Verification** Design exercise.

- **Requirements.** A meter supplies two application bytes. The example contract decodes an unsigned big-endian integer in tenths of a litre, with a known payload version.
- **Design.** Send the uplink through a destination and validate length and version before the decoder publishes the value. Retain device identity and application sequence as separate fields.
- **Trade-off.** Compact binary telemetry reduces radio payload size and requires a maintained, versioned decoder. Route malformed payloads to diagnostics.
- **Expected result.** The bytes 0x01 0x2C equal 300, so the decoded volume is 30.0 L. A one-byte payload is rejected. Repeated application events should produce a single stored reading under the chosen deduplication policy.

| Fixture | Decoding result |
| --- | --- |
| Version 1, bytes `01 2C` | Valid, 30.0 L |
| Version 1, bytes `01` | Invalid length |
| Unknown version, bytes `01 2C` | Route for investigation |

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| The gateway is online but the device never joins | Check gateway association, regional settings and device profile before inspecting application code. Use join evidence to separate a radio or onboarding issue from decoder behavior. | [Reference](https://docs.aws.amazon.com/iot-wireless/latest/developerguide/network-analyzer-create.html) |
| Uplinks arrive but decoded values are implausible | Compare the payload bytes, port, and decoder version with a known fixture. Compare rule errors with radio and device diagnostics so a valid uplink with invalid application data is easy to recognize. | [Reference](https://docs.aws.amazon.com/iot-wireless/latest/developerguide/lorawan-uplink-metadata-format.html) |

## Videos and training

### Foundations

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Getting Started with AWS IoT Core for LoRaWAN](https://www.youtube.com/watch?v=6-ZrdRjqdTk) | Amazon Web Services | 2021-02 | Identify the registration and connectivity stages for devices and gateways. |

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Introduction to Amazon Sidewalk](https://www.youtube.com/watch?v=FoCGFmnXHao) | Nordic Semiconductor | 2023-11 | Compare the Sidewalk network model with the LoRaWAN gateway path and review the current AWS onboarding guide. |

### Topic deep dives

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Get started with AWS IoT Core for LoRaWAN FUOTA \| Amazon Web Services](https://www.youtube.com/watch?v=0Yd6PFwL-IM) | Amazon Web Services | 2022-04 | Follow a wireless firmware update workflow and identify the device capabilities it needs. |
| [Get Started with AWS IoT Core for LoRaWAN Network Analyzer \| Amazon Web Services](https://www.youtube.com/watch?v=Qk9pkhL8xjc) | Amazon Web Services | 2022-04 | Identify what Network Analyzer can establish about a gateway or a wireless device. |

For the Sidewalk-specific onboarding and network path, use the [Amazon Sidewalk getting started guide](https://docs.aws.amazon.com/iot-wireless/latest/developerguide/sidewalk-getting-started.html).

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| CloudFormation IoTWireless Destination | Review `ExpressionType`, `Expression` and `RoleArn` together. An expression can point to a rule or to an MQTT topic. Review the trusted role and the receiver before assigning the destination to devices. | [CloudFormation IoTWireless Destination](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-iotwireless-destination.html) |
| AWS CLI and SDK | Inspect the request and response for `get-destination`. Compare service state and identifiers with those expected in the worked example. | [CLI get-destination](https://docs.aws.amazon.com/cli/latest/reference/iotwireless/get-destination.html) · [Boto3 iotwireless](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/iotwireless.html) |
| CI/CD or operational review | Use this expected result as the acceptance check. The bytes 0x01 0x2C equal 300, so the decoded volume is 30.0 L. A one-byte payload is rejected. Repeated application events should produce a single stored reading under the chosen deduplication policy. | [CloudFormation IoTWireless Destination](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-iotwireless-destination.html) |

## Security and enterprise architecture

- **AWS IoT Wireless security.** Keep provisioning keys in approved secret storage and separate installer, network administrator, decoder and downstream roles. Plan for gateway outages and measure successful joins and valid decoded messages independently. [AWS IoT Wireless security](https://docs.aws.amazon.com/iot-wireless/latest/developerguide/security.html)
- Assign a schema owner for decoder changes and review what metadata leaves the wireless service. Base availability checks on multiple sample uplinks, since a reachable gateway alone gives limited evidence of application delivery. [LoRaWAN uplink format](https://docs.aws.amazon.com/iot-wireless/latest/developerguide/lorawan-uplink-metadata-format.html)

## Study plan

| Step | Study or activity |
| --- | --- |
| 1 | Watch the [LoRaWAN onboarding overview](https://www.youtube.com/watch?v=6-ZrdRjqdTk) and the [Sidewalk introduction](https://www.youtube.com/watch?v=FoCGFmnXHao). Draw each path and mark where the application destination receives data. |
| 2 | Use the [warehouse meter fixture](#decode-an-uplink-from-a-fictional-warehouse-meter) to decode a valid sample, reject an unknown version and choose an application deduplication key. |
| 3 | Watch the [Network Analyzer walkthrough](https://www.youtube.com/watch?v=Qk9pkhL8xjc). Choose what evidence separates a LoRaWAN join failure, a healthy uplink and a decoder failure. |

## Start-here bookmarks

- [Start with the service guide](https://docs.aws.amazon.com/iot-wireless/latest/developerguide/what-is-iot-lorawan.html) to map the main components.
- [Device and service profiles](https://docs.aws.amazon.com/iot-wireless/latest/developerguide/lorawan-define-profiles.html) for the first design decisions.
- [Decode an uplink from a fictional warehouse meter](#decode-an-uplink-from-a-fictional-warehouse-meter) to apply the design to a fixed example.
