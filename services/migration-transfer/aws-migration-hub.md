# AWS Migration Hub

[Migration & Transfer](README.md) · [AWS Application Discovery Service](aws-application-discovery-service.md) · [AWS Transform](aws-transform.md) · [AWS Transform MGN (formerly AWS Application Migration Service)](aws-transform-mgn.md)

AWS Migration Hub tracks migration status for eligible existing customers. Interpret status across tools and define the evidence a wave needs before acceptance. References reviewed December 9, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [User guide](https://docs.aws.amazon.com/migrationhub/latest/ug/whatishub.html) | Read the core service model and supported workflows. |
| [Availability and FAQs](https://docs.aws.amazon.com/migrationhub/latest/ug/migrationhub-availability-change.html) | Check existing-customer usage and transition guidance. |
| [AWS Transform pricing](https://aws.amazon.com/transform/pricing/) | Review costs for the successor workflow. The [Migration Hub launch overview](https://aws.amazon.com/blogs/aws/aws-migration-hub-plan-track-enterprise-application-migration/) describes its original pricing model. |
| [API reference](https://docs.aws.amazon.com/migrationhub/latest/ug/api-reference.html) | Review operations and supported configuration. |
| [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/migrationhubn.html) | Check regional endpoints and applicable limits. |
| [Home Region setup](https://docs.aws.amazon.com/migrationhub/latest/ug/home-region.html) | Review how existing migration and discovery records use a home Region. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Home Region and inventory association](https://docs.aws.amazon.com/migrationhub/latest/ug/home-region.html) | Check the account and home Region used for discovery and tracking. Associate source servers, migrations, and applications using a reviewed inventory key. |
| [Progress, evidence and exceptions](https://docs.aws.amazon.com/migrationhub/latest/ug/migrate-wt-track.html) | Compare tool status with application-owner signoff, rehost or replication evidence, and smoke tests. Keep stale and incomplete entries visible instead of describing a wave as ready on a single status line. |
| [Availability and future workflows](https://docs.aws.amazon.com/migrationhub/latest/ug/migrationhub-availability-change.html) | AWS closed onboarding to new customers on November 7, 2025. Preserve access to the records used by ongoing projects, and review AWS Transform for a new discovery, assessment, and planning workflow. |

### Review migration wave status before acceptance

**Design exercise** using fictional inputs.

A fictional dashboard lists a worker as migrated and its database in progress. The worker's original signoff has no recent application check and shared DNS remains open.

Require a single application-level view of required systems and external dependencies. Record who owns each unresolved state, its last evidence timestamp, and the explicit condition for changing wave status.

A centralized dashboard simplifies reporting and can remain stale or lose context when combining tools. Supplement tool updates with application acceptance and release evidence.

| Wave dependency | Evidence | Status to report |
| --- | --- | --- |
| Worker launch | Migration tool reports complete. Smoke test is stale. | Awaiting application validation. |
| Checkout database | Replication and final row comparison still running. | In progress. |
| Shared DNS | New name is prepared. The network owner has not signed off. | Hold traffic switch. |

Use one accountable owner and one current evidence link per dependency. Report wave completion only after application acceptance and remaining shared changes have been reviewed.

The wave remains on hold until the approved database checks and a fresh worker smoke test pass. Status transitions are attributable to the right source systems and owners.

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| A migration status is missing or stale | Check the home Region, application association and connected migration tool. Confirm the underlying timestamps and task identity before correcting the dashboard view. | [AWS guidance](https://docs.aws.amazon.com/migrationhub/latest/ug/home-region.html) |

## Videos and training

Use public recordings as viewing material. Review the official documentation for current options and availability.

These recordings describe existing-customer Migration Hub workflows. Use the current availability notice when comparing a successor.

### Foundations

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Plan and Monitor Application Migration Using AWS Migration Hub](https://www.youtube.com/watch?v=T4AqU1lXI0s) | Amazon Web Services | 2020-08 | Trace a historical migration from discovery evidence to status reporting. |

### Topic deep dives

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS On Air ft. Migration Hub Strategy Recommendations \| AWS Events](https://www.youtube.com/watch?v=TzIT31u26yg) | AWS Events | 2022-01 | Review the legacy Strategy Recommendations workflow and check the current transition guidance. |
| [Migration Hub Journeys \| Amazon Web Services](https://www.youtube.com/watch?v=KZP0VWnN5K4) | Amazon Web Services | 2024-01 | Inspect how owners and steps were tracked in an existing migration journey. |

### Architecture and project walkthroughs

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Templates and Journeys \| Amazon Web Services](https://www.youtube.com/watch?v=AMUo3IQvvKk) | Amazon Web Services | 2024-01 | Compare reusable templates and a concrete migration journey. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| Configuration and change review | Version inventory keys, wave definitions, and status reporting assumptions. Keep archived evidence independent of the tracking tool while migrating to a supported process. | [AWS Migration Hub API and integration contract](https://docs.aws.amazon.com/migrationhub/latest/ug/api-reference.html) |
| CI/CD or operational review | Use the worked example to define the expected result and the evidence required before approving a configuration change. Review the rollback or handoff where applicable. | [AWS Migration Hub API and integration contract](https://docs.aws.amazon.com/migrationhub/latest/ug/api-reference.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Security and operational ownership | Limit access to inventories and migration status, and retain just the accepted evidence required by the organization. Assign owners for updating stale records and reporting cutover readiness. [AWS Migration Hub security](https://docs.aws.amazon.com/migrationhub/latest/ug/security.html) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Read and map the core concepts | Identify how inventory and source status reach the wave view. |
| 2 | Work through the example | Prepare the example wave hold and acceptance checklist. |
| 3 | Check operational evidence | Plan what discovery and migration evidence should be preserved during a transition. |

## Start-here bookmarks

- [Overview](https://docs.aws.amazon.com/migrationhub/latest/ug/whatishub.html) for the service boundary.
- [Home Region and inventory association](https://docs.aws.amazon.com/migrationhub/latest/ug/home-region.html) for the first design decision.
- [Availability and future workflows](https://docs.aws.amazon.com/migrationhub/latest/ug/migrationhub-availability-change.html) for the related operational or lifecycle decision.
