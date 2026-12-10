# Amazon Connect Decisions

[Business Applications](README.md) · [AWS Supply Chain](aws-supply-chain.md) · [Amazon S3](../storage/amazon-s3.md) · [Amazon EventBridge](../application-integration/amazon-eventbridge.md)

Amazon Connect Decisions supports supply chain planning and exception review. Build a planning workflow grounded in versioned demand, supply and inventory inputs, and decide what recommendations require planner approval.

References reviewed December 9, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [Service guide](https://docs.aws.amazon.com/connect-decisions/latest/userguide/what-is-amazon-connect-decisions.html) | Read the service model and prerequisites. |
| [Service FAQ](https://aws.amazon.com/products/connect/decisions/faqs/) | Review common use cases and operating constraints. |
| [Pricing](https://aws.amazon.com/products/connect/decisions/pricing/) | Check the cost model and billing dimensions. |
| [Endpoints and quotas](https://docs.aws.amazon.com/connect-decisions/latest/adminguide/supported-regions.html) | Confirm limits, endpoint scope and Regional availability. |
| [Getting started](https://docs.aws.amazon.com/connect-decisions/latest/adminguide/connecting-your-data.html) | Read the service model and prerequisites. |
| [Current and legacy documentation](https://docs.aws.amazon.com/connect-decisions/) | Distinguishes Connect Decisions from the AWS Supply Chain legacy guidance |

## Topic-wise references

| Topic | What to learn | References |
| --- | --- | --- |
| Planning inputs and provenance | Map source system IDs to product, site and planning horizon. Track data freshness, unit of measure and extract identity before preparing any decision workflow. | [Planning inputs and provenance](https://docs.aws.amazon.com/connect-decisions/latest/adminguide/connecting-your-data.html) |
| Demand planning | Compare baseline demand and reviewed adjustments with the same bucket and units. Present the source and reason for an adjustment and give planners a place to approve or reject it. | [Demand planning](https://docs.aws.amazon.com/connect-decisions/latest/userguide/plans-demand-planning.html) |
| Supply planning and feasibility | Review inventory, lead time and inbound commitments over a fixed horizon. Make assumptions visible, since an apparent shortage can come from stale records or stock arriving after the decision window. | [Supply planning and feasibility](https://docs.aws.amazon.com/connect-decisions/latest/userguide/data-requirements-for-supply-planning.html) |
| Decision workflow and human review | Separate detection, suggested response, approval and execution. Assign responsibility to the planner or operational owner, and compare a no-action baseline with the proposed result before changing the plan. | [Decision workflow and human review](https://docs.aws.amazon.com/connect-decisions/latest/userguide/key-concepts-and-terminology.html) |

### Review a synthetic inventory shortage

**Verification** Design exercise.

- **Requirements.** A store forecasts demand for 90 units this week. Its snapshot has 62 on hand and 18 confirmed units arriving this week. Another 12 arrive next week.
- **Design.** Compare this week's demand with stock and eligible arrivals. Flag the 10-unit shortfall and submit a proposed transfer for human review. Keep the next-week shipment visible as context.
- **Trade-off.** A more aggressive transfer may improve service level and incur cost or expose a second site to shortages. A planner reviews both sites before approval.
- **Expected result.** The plan marks a 10-unit shortfall this week. A proposal to transfer 12 leaves two units of headroom if approved and delivered during the week.

| Planning item | In this week’s supply? | Units |
| --- | --- | ---: |
| On hand | Yes | 62 |
| Confirmed arrival this week | Yes | 18 |
| Confirmed arrival next week | No | 12 |
| Forecast this week | Demand | 90 |
| Shortfall before review | Requires review | 10 |

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| A shortage recommendation differs from the planner's records | Compare snapshot times, SKU and site keys, unit conversion, expected receipt dates and planning buckets before changing the model or approving a transfer. | [Troubleshooting reference](https://docs.aws.amazon.com/connect-decisions/latest/userguide/data-requirements-for-supply-planning.html) |

## Videos and training

### Foundations

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Amazon Connect Decisions: Supply Chain Planning and Intelligence \| Amazon Web Services](https://www.youtube.com/watch?v=DA3EdVUmzT0) | Amazon Web Services | 2026-04 | Identify demand, supply and exception planning capabilities. Compare any recommendation shown with the required source and review evidence in the fixture. |

The service overview covers the product at a high level. Use the written [data connection guide](https://docs.aws.amazon.com/connect-decisions/latest/adminguide/connecting-your-data.html) and [supply planning data requirements](https://docs.aws.amazon.com/connect-decisions/latest/userguide/data-requirements-for-supply-planning.html) for detailed planning and validation.

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| Planning integration configuration | Version source mappings and the accepted planning dimensions. Reconcile a known input and output example before promoting schema changes and record the plan revision. | [Planning integration configuration](https://docs.aws.amazon.com/connect-decisions/latest/adminguide/connecting-your-data.html) |
| CI/CD or operational review | Use this expected result as the acceptance check. The plan marks a 10-unit shortfall this week. A proposal to transfer 12 leaves two units of headroom if approved and delivered during the week. | [Planning integration configuration](https://docs.aws.amazon.com/connect-decisions/latest/adminguide/connecting-your-data.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Administration and control ownership | Assign source ownership and planning approval separately. Protect pricing and inventory information, define who may publish decisions, and retain an audit trail from input revision to approval. [Administration and control ownership](https://docs.aws.amazon.com/connect-decisions/) |

## Study plan

| Step | Study or activity |
| --- | --- |
| 1 | Read about [Planning inputs and provenance](https://docs.aws.amazon.com/connect-decisions/latest/adminguide/connecting-your-data.html) and watch [Amazon Connect Decisions: Supply Chain Planning and Intelligence \| Amazon Web Services](https://www.youtube.com/watch?v=DA3EdVUmzT0). Sketch the planning data inputs and distinguish a forecast from an approval. |
| 2 | Work through [Review a synthetic inventory shortage](#review-a-synthetic-inventory-shortage). Calculate the shortage and compare it with this week's eligible arrivals. |
| 3 | Describe what changes in the recommendation if a source is stale, a transfer is delayed or a planner declines it. |

## Start-here bookmarks

- [Service guide](https://docs.aws.amazon.com/connect-decisions/latest/userguide/what-is-amazon-connect-decisions.html) for service boundaries.
- [Planning inputs and provenance](https://docs.aws.amazon.com/connect-decisions/latest/adminguide/connecting-your-data.html) for the first design decisions.
- [Review a synthetic inventory shortage](#review-a-synthetic-inventory-shortage) for a worked example and expected evidence.
