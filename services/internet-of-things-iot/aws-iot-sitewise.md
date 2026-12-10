# AWS IoT SiteWise

[Internet of Things (IoT)](README.md) · [AWS IoT Core](aws-iot-core.md) · [AWS IoT Greengrass](aws-iot-greengrass.md) · [AWS IoT TwinMaker](aws-iot-twinmaker.md) · [Amazon Athena](../analytics/amazon-athena.md)

AWS IoT SiteWise collects and models equipment data. Map a device reading to an asset property, preserve timestamp and quality evidence, and review collection, modeling and visualization separately.

References reviewed December 9, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [Service guide](https://docs.aws.amazon.com/iot-sitewise/latest/userguide/what-is-sitewise.html) | Read the service model and prerequisites. |
| [Service FAQ](https://aws.amazon.com/iot-sitewise/faqs/) | Review common use cases and operating constraints. |
| [Pricing](https://aws.amazon.com/iot-sitewise/pricing/) | Check the cost model and billing dimensions. |
| [API reference](https://docs.aws.amazon.com/iot-sitewise/latest/APIReference/Welcome.html) | Review the supported operations and the permissions they require. |
| [Endpoints and quotas](https://docs.aws.amazon.com/iot-sitewise/latest/userguide/endpoints-and-quotas.html) | Confirm limits, endpoint scope and Regional availability. |
| [Getting started](https://docs.aws.amazon.com/iot-sitewise/latest/userguide/industrial-data-ingestion.html) | Read the service model and prerequisites. |
| [Data Processing Pack availability](https://docs.aws.amazon.com/iot-sitewise/latest/userguide/iotsitewise-dpp-availability-change.html) · [SiteWise Monitor availability](https://docs.aws.amazon.com/iot-sitewise/latest/appguide/iotsitewise-monitor-availability-change.html) | And |

## Topic-wise references

| Topic | What to learn | References |
| --- | --- | --- |
| Asset models, assets and hierarchies | Define a reusable equipment model, then distinguish assets and the hierarchy used to navigate them. Keep logical equipment identity and the measurement contract stable across sensor replacement. | [Asset models, assets and hierarchies](https://docs.aws.amazon.com/iot-sitewise/latest/userguide/create-asset-models.html) |
| Attributes, measurements, transforms and metrics | Use attributes for reference information, measurements for observations, transforms for derived values, and metrics for configured aggregations. Verify unit, quality, type and time behavior with representative rows. | [Attributes, measurements, transforms and metrics](https://docs.aws.amazon.com/iot-sitewise/latest/userguide/asset-properties.html) |
| Cloud ingestion and identity mapping | Map a valid record to an asset property or approved alias and inspect per-entry errors. Preserve event time and quality before ingestion. Decide in the application how to treat repeated or conflicting measurements. | [Cloud ingestion and identity mapping](https://docs.aws.amazon.com/iot-sitewise/latest/userguide/ingest-api-batch-putasset.html) |
| Edge gateway and supported collection | Review supported gateway, source protocol, hardware and network requirements. Confirm the source can report the expected channels and test behavior when source data or cloud connectivity is unavailable. | [Edge gateway and supported collection](https://docs.aws.amazon.com/iot-sitewise/latest/userguide/configure-gateway-ggv2.html) |
| Real-time and buffered destinations | With an MQTT-enabled V3 gateway, apply path filters for sources that need real-time delivery or buffered delivery through Amazon S3. Choose using the signal's latency requirement, connection reliability and the expected ingest delay after reconnect. | [Gateway destinations and path filters](https://docs.aws.amazon.com/iot-sitewise/latest/userguide/gw-destinations.html) |
| Time-series queries and operator views | Compare raw property history with a derived metric. Confirm the exact asset, unit, timestamp window and quality filters in operational dashboards. Choose the visualization and storage paths that meet retention and cost requirements. | [Time-series queries and operator views](https://docs.aws.amazon.com/iot-sitewise/latest/userguide/query-industrial-data.html) |
| Availability of SiteWise features | The Data Processing Pack and SiteWise Monitor are in maintenance mode. Core SiteWise and the collection pack remain available. Compare the current edge collection path and the [SiteWise Monitor migration guidance](https://docs.aws.amazon.com/iot-sitewise/latest/appguide/iotsitewise-monitor-availability-change.html) before reusing earlier examples. | [Availability of SiteWise features](https://docs.aws.amazon.com/iot-sitewise/latest/userguide/iotsitewise-dpp-availability-change.html) |

### Validate a fictional warehouse temperature metric

**Verification** Design exercise.

- **Requirements.** The warehouse maps sensor-17 to an aisle asset's temperature measurement. The edge fixture contains 20, 22 and 24 degrees Celsius over three source timestamps plus one identical replay.
- **Design.** Preserve source time and quality, accept only reviewed values in degrees Celsius, and reconcile distinct event IDs before calculating a sample aggregate. Compare raw property history with the expected three readings from the Greengrass fixture.
- **Trade-off.** An average provides a compact trend and can hide missing readings or equipment differences. Review count, units, quality and time coverage next to the metric.
- **Expected result.** The sample contains three unique good readings with a mean of 22.0 degrees Celsius. The replay does not change the sample mean, and a late reading keeps its original timestamp.

| Event ID | Source time (UTC) | Temperature (°C) |
| --- | --- | ---: |
| `sensor-17-101` | 14:00 | 20.0 |
| `sensor-17-102` | 14:01 | 22.0 |
| `sensor-17-103` | 14:02 | 24.0 |

Use the [Greengrass replay exercise](aws-iot-greengrass.md#replay-buffered-readings-from-a-fictional-gateway) to calculate this fixture's sample count and mean. The result is the baseline for checking a SiteWise time window and quality filter.

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| Asset property is empty while source reports data | Check source connectivity for edge use, property alias or ID mapping, write permissions and per-entry ingestion results. Review one expected reading and timestamp at each boundary. | [Reference](https://docs.aws.amazon.com/iot-sitewise/latest/userguide/ingest-api-batch-putasset.html) |
| Dashboard metric differs from raw samples | Check property, unit, time window, aggregation and quality filter. Compare whether late or duplicate readings were handled before publishing the metric. | [Reference](https://docs.aws.amazon.com/iot-sitewise/latest/userguide/asset-properties.html) |
| Edge gateway is connected and a data source is missing | Review supported protocol, source route and identity, gateway components, and collector evidence. Verify that the source has the expected channels and addresses. | [Reference](https://docs.aws.amazon.com/iot-sitewise/latest/userguide/configure-gateway-ggv2.html) |

## Videos and training

### Foundations

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [How to Get Started with AWS IoT SiteWise - Intro (1/4)](https://www.youtube.com/watch?v=Q89oqK_nzFg) | Amazon Web Services | 2020-11 | Identify the service boundaries across industrial data collection and analytics. |

### Topic deep dives

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [How to Get Started with AWS IoT SiteWise - OPC UA and Gateway Configuration (2/4)](https://www.youtube.com/watch?v=MwLicv2GlSc) | Amazon Web Services | 2020-11 | Follow the OPC UA and gateway configuration. Compare the gateway setup with the current V3 documentation. |
| [How to Get Started with AWS IoT SiteWise - Asset Modeling and Metrics (3/4)](https://www.youtube.com/watch?v=axyT5v9PkpA) | Amazon Web Services | 2020-11 | Track how an asset model, properties and metrics fit together. |
| [How to Get Started with AWS IoT SiteWise - SiteWise Monitor Configuration & Dashboarding (4/4)](https://www.youtube.com/watch?v=8mtSOIEsGrY) | Amazon Web Services | 2020-11 | Use this historical Monitor lesson for dashboard concepts and consult the availability notice for current options. |
| [How to troubleshoot AWS IoT SiteWise Edge Gateway Issues](https://www.youtube.com/watch?v=DwUYQYEoWFA) | AWS IoT | 2023-09 | Use the gateway troubleshooting sequence to separate source, component and connectivity failures. |
| [How to Get Started with AWS IoT SiteWise - Native Anomaly Detection \| Amazon Web Services](https://www.youtube.com/watch?v=H3jswB2pr20) | Amazon Web Services | 2025-07 | Identify how modeled measurements become inputs to anomaly detection. Verify current prerequisites in the SiteWise guide. |

### Architecture and project walkthroughs

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS IoT SiteWise Tutorial - A Step by Step Guide to Connecting an OPC UA Server to AWS Cloud](https://www.youtube.com/watch?v=LYv9XQiIGuM) | Industry40tv | 2021-07 | Follow an independent OPC UA connection project. Check the current gateway steps before using its configuration. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| CloudFormation IoT SiteWise AssetModel | Version the model properties, types, units and metric expressions. Use a staged model update and verify sample readings and aliases before changing a dashboard or dependent integration. | [CloudFormation IoT SiteWise AssetModel](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-iotsitewise-assetmodel.html) |
| AWS CLI and SDK | Inspect the request and response for `describe-asset-model`. Compare service state and identifiers with those expected in the worked example. | [CLI describe-asset-model](https://docs.aws.amazon.com/cli/latest/reference/iotsitewise/describe-asset-model.html) · [Boto3 iotsitewise](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/iotsitewise.html) |
| CI/CD or operational review | Use this expected result as the acceptance check. The sample contains three unique good readings with a mean of 22.0 degrees Celsius. The replay does not change the sample mean, and a late reading keeps its original timestamp. | [CloudFormation IoT SiteWise AssetModel](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-iotsitewise-assetmodel.html) |

## Security and enterprise architecture

- **AWS IoT SiteWise security.** Separate equipment data roles, gateway identities and query access. Keep industrial network paths restricted and assign ownership for source quality, alias changes, retention and operational investigations. [AWS IoT SiteWise security](https://docs.aws.amazon.com/iot-sitewise/latest/userguide/security.html)
- Define an ingestion owner and a separate operator view. Compare the asset hierarchy, raw measurement attributes and dashboard query window before making a change. [SiteWise industrial asset modeling](https://aws.amazon.com/blogs/iot/modeling-your-industrial-assets-at-scale-using-aws-iot-sitewise/)

## Study plan

| Step | Study or activity |
| --- | --- |
| 1 | Read about [asset properties](https://docs.aws.amazon.com/iot-sitewise/latest/userguide/asset-properties.html) and watch the [modeling and metrics lesson](https://www.youtube.com/watch?v=axyT5v9PkpA). Define the aisle model, measurement property and unit. |
| 2 | Reconcile the [three source points](#validate-a-fictional-warehouse-temperature-metric) against the expected mean. Explain how a different window or invalid measurement changes the comparison. |
| 3 | Read [gateway destinations and filters](https://docs.aws.amazon.com/iot-sitewise/latest/userguide/gw-destinations.html) and watch the [gateway troubleshooting guide](https://www.youtube.com/watch?v=DwUYQYEoWFA). Identify where you would check a missing source, dropped property or incorrect visualization. |

## Start-here bookmarks

- [Start with the service guide](https://docs.aws.amazon.com/iot-sitewise/latest/userguide/what-is-sitewise.html) to map the main components.
- [Attributes, measurements, transforms and metrics](https://docs.aws.amazon.com/iot-sitewise/latest/userguide/asset-properties.html) for the first design decisions.
- [Validate a fictional warehouse temperature metric](#validate-a-fictional-warehouse-temperature-metric) to apply the design to a fixed example.
