# AWS Supply Chain

[Business Applications](README.md) · [Amazon Connect Decisions](amazon-connect-decisions.md) · [Amazon S3](../storage/amazon-s3.md) · [Amazon EventBridge](../application-integration/amazon-eventbridge.md)

AWS Supply Chain documents the legacy experience for ingesting operational data and surfacing inventory risks. Trace a legacy ingestion and insights workflow and compare its data contracts with the current Amazon Connect Decisions documentation.

References reviewed December 9, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [Legacy AWS Supply Chain Administrator Guide](https://docs.aws.amazon.com/connect-decisions/legacy/adminguide/what-is-service.html) | Read the service model and prerequisites. |
| [Legacy user guide](https://docs.aws.amazon.com/connect-decisions/legacy/userguide/) | Read the service model and prerequisites. |
| [Connect Decisions pricing](https://aws.amazon.com/products/connect/decisions/pricing/) | Check the cost model and billing dimensions. |
| [Legacy Supply Chain API reference](https://docs.aws.amazon.com/aws-supply-chain/latest/APIReference/Welcome.html) | Review the supported operations and the permissions they require. |
| [Legacy data connections](https://docs.aws.amazon.com/connect-decisions/legacy/userguide/data-connections.html) | Read the service model and prerequisites. |
| [AWS Supply Chain legacy documentation and Amazon Connect Decisions](https://docs.aws.amazon.com/connect-decisions/) | Check current AWS guidance for availability and terms for the deployment you are reviewing |

## Topic-wise references

| Topic | What to learn | References |
| --- | --- | --- |
| Data connections and source mapping | Map external records to the expected product, site, inventory and order data model. Distinguish connection health from source freshness and the completion of a data import. | [Data connections and source mapping](https://docs.aws.amazon.com/connect-decisions/legacy/userguide/data-connections.html) |
| Inventory visibility and alerts | Trace inventory and expected receipts to a risk signal. Confirm the relevant timestamps, units and location before assigning an action based on an alert. | [Inventory visibility and alerts](https://docs.aws.amazon.com/connect-decisions/legacy/userguide/insights.html) |
| Data reconciliation and workflow migration | Compare the legacy and current guides and identify which feature, data contract and approval steps require separate validation. Preserve documented feed ownership, keys and known output cases during the move. | [Data reconciliation and workflow migration](https://docs.aws.amazon.com/connect-decisions/) |

### Support an existing inventory exception workflow

**Verification** Design exercise.

- **Requirements.** A planning team receives a feed with two warehouse sites. A source mapping uses a case of 12 units at one site, and the second site reports individual units. Two cases belong to a fictional source row.
- **Design.** Apply the intended unit mapping to a fixture before comparing warehouse inventory. Preserve event time and source and route ambiguous unit codes for review. Compare this result when evaluating a successor workflow.
- **Trade-off.** Accepting a late or ambiguous row immediately can reduce alert delay and introduce misleading stock levels. A quarantine and stewardship check costs response time.
- **Expected result.** Two cases resolve to 24 units in the correct site. An ambiguous row enters review and cannot change the inventory total.

| Source row | Output |
| --- | --- |
| Correct site, two cases of 12 | 24 units at that site |
| Other site, 10 individual units | 10 units at the other site |
| Missing unit code | Route for review |

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| The inventory view drops a location after a feed update | Check whether the extract was complete, site lookup succeeded, timestamps were interpreted consistently and mapping used the correct source keys before reviewing the insight rule. | [Troubleshooting reference](https://docs.aws.amazon.com/connect-decisions/legacy/userguide/data-connections.html) |

## Videos and training

### Foundations

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS Supply Chain Overview \| Amazon Web Services](https://www.youtube.com/watch?v=U8PwQ3hsHmY) | Amazon Web Services | 2024-06 | Identify planning and visibility components in the legacy service. Use the Connect Decisions docs for the current experience. |

### Topic deep dives

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS Supply Chain data ingestion powered by Amazon Bedrock and generative AI \| Amazon Web Services](https://www.youtube.com/watch?v=TxG6pWb2k0o) | Amazon Web Services | 2024-04 | Review legacy data ingestion and mapping. Confirm supported connectors in the current guide for the selected product. |

### Architecture and project walkthroughs

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Inside AWS Supply Chain: A Deep Dive with VP Diego Pantoja Navajas](https://www.youtube.com/watch?v=YnvS4_I6B-k) | Tom Raftery: Sustainability & Climate Talks | 2023-11 | Use the vendor interview for historical architecture and process context. Apply the current AWS docs to deployment and migration choices. |

The videos show the earlier AWS Supply Chain experience. Use the [AWS documentation index](https://docs.aws.amazon.com/connect-decisions/) for current and legacy reference paths.

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| Legacy source integration and mapping | Version the data contract and acceptance fixtures. Compare a migration using the same inventory, site and time keys and retain reconciliation evidence with the data revision. | [Legacy source integration and mapping](https://docs.aws.amazon.com/connect-decisions/legacy/userguide/data-connections.html) |
| AWS CLI and SDK | Inspect the request and response for `get-instance`. Compare service state and identifiers with those expected in the worked example. | [CLI get-instance](https://docs.aws.amazon.com/cli/latest/reference/supplychain/get-instance.html) · [Boto3 supplychain](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/supplychain.html) |
| CI/CD or operational review | Use this expected result as the acceptance check. Two cases resolve to 24 units in the correct site. An ambiguous row enters review and cannot change the inventory total. | [Legacy source integration and mapping](https://docs.aws.amazon.com/connect-decisions/legacy/userguide/data-connections.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| AWS Supply Chain Administration Guide | Separate the source owner, mapping reviewer and planner. Restrict raw operational records to approved consumers and check ingestion recovery and review ownership during a transition. [AWS Supply Chain Administration Guide](https://docs.aws.amazon.com/connect-decisions/legacy/adminguide/what-is-service.html) |

## Study plan

| Step | Study or activity |
| --- | --- |
| 1 | Read about [Data connections and source mapping](https://docs.aws.amazon.com/connect-decisions/legacy/userguide/data-connections.html) and watch [AWS Supply Chain Overview \| Amazon Web Services](https://www.youtube.com/watch?v=U8PwQ3hsHmY). Identify the legacy ingestion workflow and its correspondence with the current documentation. |
| 2 | Work through [Support an existing inventory exception workflow](#support-an-existing-inventory-exception-workflow). Reconcile site keys and units for the two legacy inputs and reject the ambiguous source row. |
| 3 | Write the three data parity checks you would require before switching an existing dashboard or alert. |

## Start-here bookmarks

- [Legacy AWS Supply Chain Administrator Guide](https://docs.aws.amazon.com/connect-decisions/legacy/adminguide/what-is-service.html) for service boundaries.
- [Data connections and source mapping](https://docs.aws.amazon.com/connect-decisions/legacy/userguide/data-connections.html) for the first design decisions.
- [Support an existing inventory exception workflow](#support-an-existing-inventory-exception-workflow) for a worked example and expected evidence.
