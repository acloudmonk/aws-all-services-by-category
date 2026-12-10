# Amazon Personalize

[Machine Learning & Artificial Intelligence](README.md) · [Amazon SageMaker AI](amazon-sagemaker-ai.md) · [AWS Glue](../analytics/aws-glue.md)

Amazon Personalize builds recommenders from interaction data and can use item or user data. Compare ranking quality and explicit eligibility rules. Choose an interaction data model and a recommendation strategy, then evaluate filters and release behavior. References reviewed December 8, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [User guide](https://docs.aws.amazon.com/personalize/latest/dg/what-is-personalize.html) | Read the core service model and supported workflows. |
| [Official FAQ](https://aws.amazon.com/personalize/faqs/) | Check common questions and service scope. |
| [Pricing](https://aws.amazon.com/personalize/pricing/) | Review billing units and related charges. |
| [API reference](https://docs.aws.amazon.com/personalize/latest/dg/API_Reference.html) | Review request shapes, operations, and configuration settings. |
| [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/personalize.html) | Check regional connectivity and service limits. |
| [Getting started](https://docs.aws.amazon.com/personalize/latest/dg/getting-started.html) | Walk through the first supported workflow. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Datasets, recipes and serving](https://docs.aws.amazon.com/personalize/latest/dg/terms.html) | Connect interactions, items and users to a domain recommender or a custom recipe and solution version. Choose online or batch delivery based on the product surface. |
| [Recommendation filters](https://docs.aws.amazon.com/personalize/latest/dg/filter.html) | Define eligibility requirements such as inventory or geography separately from ranking. Monitor the inventory and interactions that affect filter results. |
| [Batch recommendations](https://docs.aws.amazon.com/personalize/latest/dg/getting-batch-recommendations.html) | Record batch input and output identity, how frequently the output changes, and how the consumer handles a missing or stale batch. |
| [Streaming interactions and freshness](https://docs.aws.amazon.com/personalize/latest/dg/recording-events.html) | Compare bulk history with real-time events for the selected use case. Keep identities, timestamps and event types consistent across recording and serving. Test how new users and late-arriving events are handled. |
| [Offline metrics and live experiments](https://docs.aws.amazon.com/personalize/latest/dg/working-with-training-metrics.html) | Use offline precision, ranking and coverage metrics to screen versions. Evaluate user-facing changes with a measured A/B design that records exposure, fallback frequency, and the chosen outcome. |
| [Keeping recommendations relevant](https://docs.aws.amazon.com/personalize/latest/dg/maintaining-relevance.html) | Review when recommendations react to events, when data needs updating, and when retraining or a new model is needed for the selected resource. |

### Review recommendations for a small catalog

**Design exercise** using fictional inputs.

A mock bookseller expects a candidate list for one synthetic reader. Its first ranked item goes out of stock before the recommendation is shown.

Keep ranking and eligibility separate. Compare candidate order with the current inventory rule, and define a fallback for a list that becomes too short.

Filtering can honor current catalog constraints and reduce coverage. A generic fallback maintains the panel and may lower relevance, so measure it separately.

Out-of-stock book B1 is suppressed. Book B2 can appear if eligible. A test with all candidates removed uses the agreed fallback.

| Candidate rank | Item | Eligible under the toy stock rule | Result |
| ---: | --- | --- | --- |
| 1 | B1 | No | Suppress. |
| 2 | B2 | Yes | Display first among eligible items. |
| 3 | B3 | No | Suppress. |

Track that one of three ranked candidates was eligible, separately from whether the reader clicks B2. For a new reader with no history, compare the approved fallback and the evaluated recommender response. A spike in fallback calls may suggest an inventory or event-ingestion issue rather than a weaker ranking model.

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| Recommendation list shrinks suddenly | Check candidate count, filter events, item attribute updates and whether the failure affects only cold users or a whole cohort. | [AWS guidance](https://docs.aws.amazon.com/personalize/latest/dg/filter.html) |
| New interactions do not influence the list as expected | Review event ingestion, supported recipe behavior, user identifier and request context. Compare a new session with a user whose behavior is already represented. | [AWS guidance](https://docs.aws.amazon.com/personalize/latest/dg/recording-events.html) |
| An offline ranking metric improves, but online conversion falls | Check that the exposure group saw the intended version and review coverage, fallback rate and sample mix before assigning the change to ranking. | [AWS guidance](https://docs.aws.amazon.com/personalize/latest/dg/working-with-training-metrics.html) |

## Videos and training

Use public recordings as viewing material. Check documentation for current behavior, interface details, and supported options.

### Foundations

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Amazon Personalize Overview and Demo: Build Custom Recommendations with AWS \| AWS For Everyone](https://www.youtube.com/watch?v=qdpNYn110Bo) | Sahil Mahajan | 2025-01 | Map interaction data to recommended items. |

### Topic deep dives

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Use Amazon Personalize Recommenders for Common Business Use Cases \| Amazon Web Services](https://www.youtube.com/watch?v=NN6sM0Dj_Cg) | Amazon Web Services | 2023-01 | Compare recommender types across common use cases. |
| [A/B Testing with Amazon Personalize](https://aws.amazon.com/video/watch/f6222dcb153/) | Amazon Web Services | 2024-11 | Plan how to measure recommendation changes in an A/B comparison. |
| [Amazon Personalize Best Practices Guide](https://aws.amazon.com/video/watch/119072824c7/) | Amazon Web Services | 2024-11 | Identify checks for data preparation and serving changes. |

### Architecture and project walkthroughs

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Amazon Personalize for E-commerce Recommendations](https://aws.amazon.com/video/watch/806a3c9e0e2/) | Amazon Web Services | 2024-11 | Follow the data-to-product workflow for an ecommerce example. |
| [AWS On Air ft. Real-time Personalized Recommendations with Amazon Personalize](https://www.youtube.com/watch?v=us9Imf51e3Q) | AWS Events | 2022-08 | Connect a real-time recommendation experience to its event and feedback path. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| Configuration and change review | Version dataset schema, event mappings, recipe, filters and evaluation outcomes. Agree a holdout or A/B decision rule and a fallback model. | [Personalize solution version workflow](https://docs.aws.amazon.com/personalize/latest/dg/create-solution.html) |
| AWS CLI and SDK | Inspect the request and response for `describe-campaign`. Compare service state and identifiers with those expected in the worked example. | [CLI describe-campaign](https://docs.aws.amazon.com/cli/latest/reference/personalize/describe-campaign.html) · [Boto3 personalize](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/personalize.html) |
| CI/CD or operational review | Use the worked example to define the expected result and the evidence required before approving a configuration change. Review the rollback or handoff where applicable. | [Personalize solution version workflow](https://docs.aws.amazon.com/personalize/latest/dg/create-solution.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Security and operational ownership | Pseudonymize interaction identities, scope ingestion and serving permissions, and assign owners for data freshness, ranking assessment and opt-out policies. [Personalize security](https://docs.aws.amazon.com/personalize/latest/dg/security.html) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Read and map the core concepts | Match each data field to the right dataset. |
| 2 | Work through the example | Filter one ranked list by current inventory. |
| 3 | Check operational evidence | Explain how to measure ranking and fallback quality independently. |

## Start-here bookmarks

- [Overview](https://docs.aws.amazon.com/personalize/latest/dg/what-is-personalize.html) for service boundaries and terminology.
- [Datasets, recipes and serving](https://docs.aws.amazon.com/personalize/latest/dg/terms.html) for the first design decision.
- [Batch recommendations](https://docs.aws.amazon.com/personalize/latest/dg/getting-batch-recommendations.html) for a workflow or operating concern to review next.
