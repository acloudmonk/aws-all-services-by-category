# AWS IoT TwinMaker

[Internet of Things (IoT)](README.md) · [AWS IoT SiteWise](aws-iot-sitewise.md) · [AWS IoT Core](aws-iot-core.md) · [Amazon S3](../storage/amazon-s3.md)

AWS IoT TwinMaker represents physical systems as linked entities and components. Model a warehouse aisle, bind its live data to a scene, and distinguish stale readings from a broken data binding.

References reviewed December 9, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [Service guide](https://docs.aws.amazon.com/iot-twinmaker/latest/guide/what-is-twinmaker.html) | Read the service model and prerequisites. |
| [Service FAQ](https://aws.amazon.com/iot-twinmaker/faqs/) | Review common use cases and operating constraints. |
| [Pricing](https://aws.amazon.com/iot-twinmaker/pricing/) | Check the cost model and billing dimensions. |
| [API reference](https://docs.aws.amazon.com/iot-twinmaker/latest/apireference/Welcome.html) | Review the supported operations and the permissions they require. |
| [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/iot-twinmaker.html) | Confirm limits, endpoint scope and Regional availability. |
| [Getting started](https://docs.aws.amazon.com/iot-twinmaker/latest/guide/twinmaker-gs.html) | Read the service model and prerequisites. |
| [Time-series connector guide](https://docs.aws.amazon.com/iot-twinmaker/latest/guide/time-series-data-connectors.html) | For tracing the time range and result schema between TwinMaker and a source |

## Topic-wise references

| Topic | What to learn | References |
| --- | --- | --- |
| Workspaces and entity-component modeling | A workspace groups the twin model and its resources. Define an entity for the physical aisle and a component type that describes the telemetry shared by aisles. Keep a stable mapping from the entity to its equipment identifier. | [Workspaces and entity-component modeling](https://docs.aws.amazon.com/iot-twinmaker/latest/guide/twinmaker-gs-entity.html) |
| Data connectors and time series | Use the SiteWise integration when the data is already modeled there. A custom connector introduces query translation, permissions, latency and error-handling decisions. Trace which system owns the measurements. | [Data connectors and time series](https://docs.aws.amazon.com/iot-twinmaker/latest/guide/data-connector-interface.html) |
| Scene composition and data binding | Treat the 3D scene as a view of the model. Bind scene annotations to the correct entity, component and property so a visual label identifies the same sensor an operator sees in the trend. | [Scene composition and data binding](https://docs.aws.amazon.com/iot-twinmaker/latest/guide/scenes-creation.html) |
| Grafana views and freshness | Use the scene for location and a time-series panel for diagnosis. Define freshness thresholds per signal and handle missing or old values as distinct states. | [Grafana views and freshness](https://docs.aws.amazon.com/iot-twinmaker/latest/guide/grafana-integration.html) |

### Diagnose a fictional warehouse twin display

**Verification** Design exercise.

- **Requirements.** The operator needs to identify the aisle and see the latest source timestamp. A sample more than two minutes old is stale by design.
- **Design.** Map the aisle entity to the SiteWise temperature property. Display the value, units and event time in a scene annotation and a trend panel.
- **Trade-off.** A 3D view adds asset management and delivery overhead. Keep a simple trend view available for diagnosis.
- **Expected result.** At 14:03 UTC, the 14:02 UTC reading is fresh and displays 24.0 °C. At 14:05 UTC with no new sample it is stale. A wrong entity binding shows no matching data.

| Observation | First place to look |
| --- | --- |
| Trend and scene show 24.0 °C at source time 14:02 UTC | Check the dashboard clock against the freshness threshold. |
| Trend is correct but annotation is empty | Inspect the scene binding. |
| Both views are empty for the same time range | Check the connector query and its permissions. |

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| Scene loads but its annotation is empty | Compare the scene binding with the entity, component and property IDs. Then query that property over the same time range. A successful query indicates a presentation binding issue, while a failed query points to the connector or permissions. | [Reference](https://docs.aws.amazon.com/iot-twinmaker/latest/apireference/API_GetPropertyValueHistory.html) |

## Videos and training

### Foundations

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS IoT TwinMaker Tutorial \| Digital Twins Introduction & Demo](https://www.youtube.com/watch?v=P7cEi6oZTeM) | Architecture Bytes - AI | 2023-10 | Follow an independent introduction to digital twins and a simple demo. |
| [Create Digital Twins with IoT TwinMaker](https://aws.amazon.com/video/watch/f2257e7f57b/) | Amazon Web Services | 2024-11 | Identify the twin model, its data sources and the operator view. |

### Topic deep dives

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS IoT TwinMaker for Smart Manufacturing](https://www.youtube.com/watch?v=T3jAWgvLdWI) | AWS IoT | 2023-07 | Follow a manufacturing example and identify which data is linked to the twin. |

### Architecture and project walkthroughs

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Immersive Digital Twins with AWS IoT](https://aws.amazon.com/video/watch/021c2302a61/) | Amazon Web Services | 2024-11 | Observe how visual and operational context fit together in a twin application. |
| [Build a Digital Twin using the Smart Territory Framework and AWS IoT TwinMaker \| Amazon Web Services](https://www.youtube.com/watch?v=iSFtl46h6Vw) | Amazon Web Services | 2022-09 | Compare how the Smart Territory example connects scene objects, a physical model and source data. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| CloudFormation IoTTwinMaker Workspace | Review the workspace role and S3 location. Track entity IDs and connector versions explicitly across environments. | [CloudFormation IoTTwinMaker Workspace](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-iottwinmaker-workspace.html) |
| AWS CLI and SDK | Inspect the request and response for `get-workspace`. Compare service state and identifiers with those expected in the worked example. | [CLI get-workspace](https://docs.aws.amazon.com/cli/latest/reference/iottwinmaker/get-workspace.html) · [Boto3 iottwinmaker](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/iottwinmaker.html) |
| CI/CD or operational review | Use this expected result as the acceptance check. At 14:03 UTC, the 14:02 UTC reading is fresh and displays 24.0 °C. At 14:05 UTC with no new sample it is stale. A wrong entity binding shows no matching data. | [CloudFormation IoTTwinMaker Workspace](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-iottwinmaker-workspace.html) |

## Security and enterprise architecture

- **TwinMaker security.** Separate the permissions for model authors, connector execution and dashboard viewers. Scope access to the relevant workspace and data sources and check whether the viewer role can fetch the scene assets. [TwinMaker security](https://docs.aws.amazon.com/iot-twinmaker/latest/guide/security.html)
- A connector can return a valid query result with an old timestamp. Monitor timestamp age separately from authorization errors and query latency. [TwinMaker data connector interface](https://docs.aws.amazon.com/iot-twinmaker/latest/guide/data-connector-interface.html)

## Study plan

| Step | Study or activity |
| --- | --- |
| 1 | Watch the [digital twin walkthrough](https://aws.amazon.com/video/watch/f2257e7f57b/) and read the [entity setup guide](https://docs.aws.amazon.com/iot-twinmaker/latest/guide/twinmaker-gs-entity.html). Map the warehouse workspace, aisle entity and temperature property. |
| 2 | Read the [time-series connector guide](https://docs.aws.amazon.com/iot-twinmaker/latest/guide/time-series-data-connectors.html). Compare the query time range and property identifiers used by the trend and scene. |
| 3 | Use the [fictional display](#diagnose-a-fictional-warehouse-twin-display) to explain how the operator distinguishes fresh, stale and missing data in the same view. |

## Start-here bookmarks

- [Start with the service guide](https://docs.aws.amazon.com/iot-twinmaker/latest/guide/what-is-twinmaker.html) to map the main components.
- [Data connectors and time series](https://docs.aws.amazon.com/iot-twinmaker/latest/guide/data-connector-interface.html) for the first design decisions.
- [Diagnose a fictional warehouse twin display](#diagnose-a-fictional-warehouse-twin-display) to apply the design to a fixed example.
