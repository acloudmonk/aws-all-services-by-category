# AWS IoT FleetWise

[Internet of Things (IoT)](README.md) · [AWS IoT Core](aws-iot-core.md) · [AWS IoT Greengrass](aws-iot-greengrass.md) · [AWS IoT SiteWise](aws-iot-sitewise.md) · [Amazon S3](../storage/amazon-s3.md)

AWS IoT FleetWise models and selectively collects vehicle telemetry for eligible existing customers. Trace signal definitions, decoder versions and collection conditions before choosing a successor workflow.

Use the service material to understand an existing FleetWise design. AWS links to Connected Mobility guidance for new implementations.

References reviewed December 9, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [Developer Guide](https://docs.aws.amazon.com/iot-fleetwise/latest/developerguide/what-is-iotfleetwise.html) | Read the service model and prerequisites. |
| [Service FAQ](https://aws.amazon.com/iot-fleetwise/faqs/) | Review common use cases and operating constraints. |
| [Pricing](https://aws.amazon.com/iot-fleetwise/pricing/) | Check the cost model and billing dimensions. |
| [API reference](https://docs.aws.amazon.com/iot-fleetwise/latest/APIReference/Welcome.html) | Review the supported operations and the permissions they require. |
| [Supported AWS Regions](https://docs.aws.amazon.com/iot-fleetwise/latest/developerguide/fleetwise-regions.html) | Confirm limits, endpoint scope and Regional availability. |
| [Getting started tutorial](https://docs.aws.amazon.com/iot-fleetwise/latest/developerguide/fleetwise-getting-started.html) | Read the service model and prerequisites. |
| [Existing customer availability](https://docs.aws.amazon.com/iot-fleetwise/latest/developerguide/iotfleetwise-availability-change.html) · [Guidance for Connected Mobility on AWS](https://docs.aws.amazon.com/guidance/latest/connected-mobility-on-aws/solution-overview.html) | And  for teams designing a successor pipeline |

## Topic-wise references

| Topic | What to learn | References |
| --- | --- | --- |
| Signal catalog, model and decoder | Document the signal meaning and unit in a catalog. Link the vehicle model to a compatible decoder version and verify how the source signal becomes an application value. | [Signal catalog, model and decoder](https://docs.aws.amazon.com/iot-fleetwise/latest/developerguide/decoder-manifests.html) |
| Campaign conditions and destination | Review what signals to collect, when to collect them, which fleet is targeted, and where records are delivered. Keep eligibility and destination access in review. | [Campaign conditions and destination](https://docs.aws.amazon.com/iot-fleetwise/latest/developerguide/campaigns.html) |
| Store-and-forward and availability | Check supported behavior for the selected campaign and Edge version. Keep recording time and delivery time distinct and review the service availability notice before designing an adoption or replacement path. | [Store-and-forward and availability](https://docs.aws.amazon.com/iot-fleetwise/latest/developerguide/store-and-forward.html) |

### Review a fictional warehouse cart telemetry campaign

**Verification** Design exercise.

- **Requirements.** A synthetic cart simulator reports a battery status and a motor temperature. Existing operations retain only the approved temperature signal when a sample condition holds. The collection design is read-only.
- **Design.** Define a stable signal name, unit and decoder version. Check the simulated campaign filter and confirm where the allowed observations land. Compare a candidate replacement using the same recorded input and destination contract.
- **Trade-off.** Narrow signal selection reduces data handling and relies on a correct filter and decoder. Broader collection adds cost and can expose unnecessary data. Replay old inputs to identify unnoticed format and timing assumptions.
- **Expected result.** The sample produces one expected temperature record with correct units. An unapproved signal stays outside the output, and the replacement can be tested against the same fixture.

| Input | Collection rule | Expected record |
| --- | --- | --- |
| Motor temperature of 44 °C | Below the example threshold of 50 °C | No record |
| Motor temperature of 52 °C | Meets the example threshold | 52 °C with timestamp and decoder version |
| Battery state of 70% | Outside the approved campaign signals | No record |

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| A campaign is active and one vehicle returns unexpected values | Check vehicle model, activated decoder version, signal unit, collection condition and destination evidence. Compare a known canned input before updating the filter. | [Reference](https://docs.aws.amazon.com/iot-fleetwise/latest/developerguide/campaigns.html) |

## Videos and training

### Foundations

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS IoT FleetWise Overview](https://www.youtube.com/watch?v=SkrMnurmzJU) | AWS IoT | 2023-09 | Identify signal catalog, vehicle model and campaign boundaries. This overview predates the restriction on new customers. |

### Topic deep dives

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS IoT FleetWise EW22 Demo](https://www.youtube.com/watch?v=HKcnb7CqpW8) | AWS IoT | 2022-08 | Trace collection and visualization in this historical embedded world demo. |
| [AWS IoT FleetWise Basics 2023 - Part 3 CLI Commands](https://www.youtube.com/watch?v=gZuUv0ZZ6_4) | AWS IoT | 2023-05 | Follow CLI-era campaign setup and identify which resource IDs the commands depend on. Check current customer eligibility before reusing the steps. |

### Architecture and project walkthroughs

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Visualize vehicle trends from S3 on AWS IoT FleetWise](https://www.youtube.com/watch?v=KallQ6ki6QU) | AWS IoT | 2023-11 | Trace S3 output into a vehicle trend visualization. |

Use the [Connected Mobility guidance](https://docs.aws.amazon.com/guidance/latest/connected-mobility-on-aws/solution-overview.html) to study migration and compare current architecture options.

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| CloudFormation IoT FleetWise Campaign | Version campaign selection, model and decoder references, retention, and expected output. Use the same fixture to assess migration parity and controlled rollback. | [CloudFormation IoT FleetWise Campaign](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-iotfleetwise-campaign.html) |
| AWS CLI and SDK | Inspect the request and response for `get-campaign`. Compare service state and identifiers with those expected in the worked example. | [CLI get-campaign](https://docs.aws.amazon.com/cli/latest/reference/iotfleetwise/get-campaign.html) · [Boto3 iotfleetwise](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/iotfleetwise.html) |
| CI/CD or operational review | Use this expected result as the acceptance check. The sample produces one expected temperature record with correct units. An unapproved signal stays outside the output, and the replacement can be tested against the same fixture. | [CloudFormation IoT FleetWise Campaign](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-iotfleetwise-campaign.html) |

## Security and enterprise architecture

- **FleetWise access control.** Scope campaign, fleet and destination roles. Limit collection to approved telemetry and assign ownership for classification, retention and the lifecycle transition. [FleetWise access control](https://docs.aws.amazon.com/iot-fleetwise/latest/developerguide/controlling-access.html)
- Trace engineering parity during a move from FleetWise. Compare signal names, units, timestamps, sampling conditions and destination schema under the same fixture. [Connected Mobility architecture](https://docs.aws.amazon.com/guidance/latest/connected-mobility-on-aws/solution-overview.html)

## Study plan

| Step | Study or activity |
| --- | --- |
| 1 | Watch the [FleetWise overview](https://www.youtube.com/watch?v=SkrMnurmzJU) and read the [decoder manifest guide](https://docs.aws.amazon.com/iot-fleetwise/latest/developerguide/decoder-manifests.html). Distinguish the signal definition, vehicle model, decoder and collection campaign. |
| 2 | Apply the [fictional campaign](#review-a-fictional-warehouse-cart-telemetry-campaign) to each input and identify evidence for a wrong unit, a failed filter or a missing destination record. |
| 3 | Read the [connected mobility architecture](https://docs.aws.amazon.com/guidance/latest/connected-mobility-on-aws/solution-overview.html). Write parity checks for the same inputs, timestamps and destination schema before moving an existing workload. |

## Start-here bookmarks

- [Start with the service guide](https://docs.aws.amazon.com/iot-fleetwise/latest/developerguide/what-is-iotfleetwise.html) to map the main components.
- [Campaign conditions and destination](https://docs.aws.amazon.com/iot-fleetwise/latest/developerguide/campaigns.html) for the first design decisions.
- [Review a fictional warehouse cart telemetry campaign](#review-a-fictional-warehouse-cart-telemetry-campaign) to apply the design to a fixed example.
