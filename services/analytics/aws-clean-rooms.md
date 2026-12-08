# AWS Clean Rooms

[Analytics](README.md) · [AWS Entity Resolution](aws-entity-resolution.md) · [AWS Lake Formation](aws-lake-formation.md)

AWS Clean Rooms lets organizations collaborate on data under agreed analysis rules. Collaborations define which members contribute, run jobs or queries, and receive results. Design collaboration roles, approved queries and output rules around a synthetic aggregate result. References reviewed December 8, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [User guide](https://docs.aws.amazon.com/clean-rooms/latest/userguide/what-is.html) | Learn the service model and supported workflows. |
| [Official FAQ](https://aws.amazon.com/clean-rooms/faqs/) | Check common questions, availability, and product scope. |
| [Pricing](https://aws.amazon.com/clean-rooms/pricing/) | Identify billable usage and charges for connected services. |
| [API reference](https://docs.aws.amazon.com/clean-rooms/latest/apireference/Welcome.html) | Check operation inputs, status, and configuration options. |
| [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/clean-rooms.html) | Check supported Regions, connectivity, and design limits. |
| [Getting started](https://docs.aws.amazon.com/clean-rooms/latest/userguide/setting-up.html) | Read through the first workflow and its prerequisites. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Collaborations and membership](https://docs.aws.amazon.com/clean-rooms/latest/userguide/working-with-collaborations.html) | Choose members, configured tables and who may run or receive results. Review source grain and the responsibility for approved outputs. |
| [Analysis rules](https://docs.aws.amazon.com/clean-rooms/latest/userguide/analysis-rules.html) | Choose supported rules for the intended query, columns and outputs. Validate join keys, aggregation requirements and whether small groups are intentionally suppressed. |

### Compare checkout performance by partner cohort

**Design exercise** using fictional inputs.

Two fictional parties have compatible synthetic product and shipment fields. They need approved aggregate results by cohort and want to suppress groups below a chosen threshold.

Agree the approved join and aggregation and configure rules for the intended output. Model a minimum distinct cohort count of 10 where supported. Test synthetic groups of 9 and 12 records with unique contributors.

Minimum counts reduce exposure from small groups and can omit less common activity. Repeated queries and combinations still need review under the collaboration contract.

For the sample rule, count distinct participants per cohort. Nine rows that represent only seven unique participants still miss the threshold of ten. Review the intended join key and compare the suppressed output with the published group before granting permission for additional queries.

Only the cohort of 12 is included for the example policy. Participants can explain why the missing group differs from a source error.

## Development and troubleshooting tools

| Symptom | First checks |
| --- | --- |
| Query fails or a group is absent | Check membership and configured tables, analysis rule limits, join filters and the intended aggregation threshold. Compare returned groups with a synthetic count before changing rules. [AWS guidance](https://docs.aws.amazon.com/clean-rooms/latest/userguide/analysis-rules.html) |

## Videos and training

Use public recordings as viewing material. Consult the AWS documentation for current availability and behavior.

### Foundations

| Video | Creator | What to watch for |
| --- | --- | --- |
| [Back to Basics: Collaborating on Datasets with AWS Clean Rooms](https://www.youtube.com/watch?v=g-W5iOGDVbs) | Amazon Web Services | Orient yourself to the Clean Rooms collaboration model. |

### Topic deep dives

| Video | Creator | What to watch for |
| --- | --- | --- |
| [AWS Clean Rooms Differential Privacy: Protect user privacy with mathematically-backed controls \| S05](https://www.youtube.com/watch?v=vXGGSB4Y6n8) | AWS Events | Understand differential privacy as a separate design choice and compare its effect on repeat queries. |
| [Collaborate across multiple data sources and clouds in AWS Clean Rooms \| AWS OnAir 2025 E02](https://www.youtube.com/watch?v=b2Hk4fTiN6o) | AWS Events | Review collaboration when partners use different sources or clouds. |

### Architecture and project walkthroughs

| Video | Creator | What to watch for |
| --- | --- | --- |
| [Getting Started with AWS Clean Rooms \| Amazon Web Services](https://www.youtube.com/watch?v=Eugxv1ioZy0) | Amazon Web Services | Follow a Clean Rooms collaboration example. |
| [Nielsen enhances cross-platform advertising measurement using AWS Clean Rooms & Entity Resolution](https://www.youtube.com/watch?v=rKVqhIeQsaM) | Amazon Web Services | Review a measurement case that brings Entity Resolution and Clean Rooms together. |

## DevOps and infrastructure as code

Review columns and analysis rules alongside association and role settings. Keep approval records and sample outcomes versioned. [CloudFormation CleanRooms ConfiguredTable](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-cleanrooms-configuredtable.html)

## Security and enterprise architecture

Scope member and result access and document intended use and output retention. Review how derived outputs may be combined with other information. [AWS Clean Rooms security](https://docs.aws.amazon.com/clean-rooms/latest/userguide/security.html)

## Study plan

| Session | Outcome |
| --- | --- |
| 1 | Assign a role to each collaborator. |
| 2 | Evaluate the fictional threshold and source grain. |
| 3 | Choose evidence needed before changing an analysis rule. |

## Start-here bookmarks

- [Service overview](https://docs.aws.amazon.com/clean-rooms/latest/userguide/what-is.html) for the service model and capabilities.
- [Collaborations and membership](https://docs.aws.amazon.com/clean-rooms/latest/userguide/working-with-collaborations.html) for the first design decision.
- [Analysis rules](https://docs.aws.amazon.com/clean-rooms/latest/userguide/analysis-rules.html) for the next workflow or operating concern.
