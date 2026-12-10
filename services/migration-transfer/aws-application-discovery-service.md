# AWS Application Discovery Service

[Migration & Transfer](README.md) · [AWS Migration Hub](aws-migration-hub.md) · [AWS Transform](aws-transform.md) · [AWS Transform MGN (formerly AWS Application Migration Service)](aws-transform-mgn.md)

AWS Application Discovery Service collects inventory and utilization evidence for migration planning. Interpret existing discovery data and verify the dependencies needed for a move. References reviewed December 9, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [User guide](https://docs.aws.amazon.com/application-discovery/latest/userguide/what-is-appdiscovery.html) | Read the core service model and supported workflows. |
| [Availability and FAQs](https://docs.aws.amazon.com/application-discovery/latest/userguide/application-discovery-service-availability-change.html) | Check existing-customer usage and transition guidance. |
| [AWS Transform pricing](https://aws.amazon.com/transform/pricing/) | Review current costs for the successor workflow. For legacy discovery, see the [AWS architecture overview](https://aws.amazon.com/blogs/architecture/accelerating-your-migration-to-aws/). |
| [API reference](https://docs.aws.amazon.com/application-discovery/latest/APIReference/Welcome.html) | Review operations and supported configuration. |
| [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/appdiscserv.html) | Check regional endpoints and applicable limits. |
| [Agentless Collector prerequisites](https://docs.aws.amazon.com/application-discovery/latest/userguide/agentless-collector-gs-prerequisites.html) | Understand the historical environment before working from an export. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Collector and agent coverage](https://docs.aws.amazon.com/application-discovery/latest/userguide/agentless-collector.html) | Review the inventory, performance and discovery coverage each collector can provide for an eligible source. Compare it with application-owner evidence, especially for unsupported or intermittently connected workloads. |
| [Agent evidence and sampling](https://docs.aws.amazon.com/application-discovery/latest/userguide/discovery-agent.html) | Inspect data origin, server identifiers and time windows when reconciling a connection or process observation. Avoid treating a single sampling window as complete dependency coverage. |
| [Availability and successor workflow](https://docs.aws.amazon.com/application-discovery/latest/userguide/application-discovery-service-availability-change.html) | AWS closed onboarding on November 7, 2025. Use the notice to understand existing-project support and the AWS Transform workflow available for new migrations. |

### Plan a migration wave from a legacy inventory export

**Design exercise** using fictional inputs.

The checkout worker appears in a fictional inventory and a sampled connection to orders-db is visible. The quarterly settlement dependency appears only in the application owner's checklist.

Normalize unique server identities, source timestamps and connection evidence. Include both dependencies in the wave review and flag the seasonal dependency as an explicit rehearsal case.

Collection coverage helps estimate scope. Low-frequency or externally managed dependencies need an independent source. Retaining raw exports also creates retention and privacy work.

| Synthetic evidence | Interpretation | Review action |
| --- | --- | --- |
| The collector observed a checkout worker connection to `orders-db` during business hours. | A dependency was visible in the sampled window. | Confirm the target database and business owner before sequencing a wave. |
| A process owner lists a quarterly settlement call that was absent during sampling. | The sample did not cover its schedule. | Add a named test for the next dry run. |
| Two records share an old hostname. | Inventory identity is ambiguous. | Reconcile stable source identifiers before counting servers. |

The dependency report lists both orders-db and the quarterly settlement endpoint with evidence quality and an accountable owner. The wave holds until both readiness checks are agreed.

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| A server appears twice or disappears from a report | Compare source identifiers and collector coverage periods. Check import and export definitions before manually changing the wave inventory. | [AWS guidance](https://docs.aws.amazon.com/application-discovery/latest/userguide/what-is-appdiscovery.html) |

## Videos and training

Use public recordings as viewing material. Review the official documentation for current options and availability.

The recordings show eligible legacy workflows. Review the current availability notice and the [AWS Transform discovery and planning guide](https://docs.aws.amazon.com/transform/latest/userguide/transform-migrations-discover-assess-plan.html) for a supported new-project path.

### Foundations

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS Application Discovery Service Explained \| Inventory, Analyze and Mapping Your Migration Plan](https://www.youtube.com/watch?v=5tt6Y89oH74) | Everything at Cloud ☁️ | 2025-12 | Map legacy inventory and discovery evidence to a planned migration wave. |

### Topic deep dives

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS Application Discovery Service Database Inventory](https://aws.amazon.com/video/watch/fa47d85dc8e/) | Amazon Web Services | 2024-11 | Review the historical database inventory workflow and compare its coverage with the dependency checklist in this guide. |

### Architecture and project walkthroughs

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Plan and Monitor Application Migration Using AWS Migration Hub](https://www.youtube.com/watch?v=T4AqU1lXI0s) | Amazon Web Services | 2020-08 | See how discovery records were used by Migration Hub for inventory and status tracking. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| Service API or SDK | Version the normalization and grouping decisions separately from raw data exports. Track collection source, time, and evidence limitations in the planning artifacts. | [Application Discovery Service exports](https://docs.aws.amazon.com/application-discovery/latest/APIReference/API_StartExportTask.html) |
| AWS CLI and SDK | Inspect the request and response for `describe-agents`. Compare service state and identifiers with those expected in the worked example. | [CLI describe-agents](https://docs.aws.amazon.com/cli/latest/reference/discovery/describe-agents.html) · [Boto3 discovery](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/discovery.html) |
| CI/CD or operational review | Use the worked example to define the expected result and the evidence required before approving a configuration change. Review the rollback or handoff where applicable. | [Application Discovery Service exports](https://docs.aws.amazon.com/application-discovery/latest/APIReference/API_StartExportTask.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Security and operational ownership | Scope access to discovery inventories and limit how process and network details are shared. Set a retention owner and document migration of existing reports before replacing the collector. [Application Discovery Service security](https://docs.aws.amazon.com/application-discovery/latest/userguide/security.html) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Read and map the core concepts | Compare the documented sources and collection boundaries. |
| 2 | Work through the example | Reconcile the operational evidence with an application-owner checklist. |
| 3 | Check operational evidence | Propose a repeatable acceptance review for replacement discovery data. |

## Start-here bookmarks

- [Overview](https://docs.aws.amazon.com/application-discovery/latest/userguide/what-is-appdiscovery.html) for the service boundary.
- [Collector and agent coverage](https://docs.aws.amazon.com/application-discovery/latest/userguide/agentless-collector.html) for the first design decision.
- [Availability and successor workflow](https://docs.aws.amazon.com/application-discovery/latest/userguide/application-discovery-service-availability-change.html) for the related operational or lifecycle decision.
