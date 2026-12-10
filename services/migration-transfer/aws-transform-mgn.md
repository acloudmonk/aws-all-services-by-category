# AWS Transform MGN (formerly AWS Application Migration Service)

[Migration & Transfer](README.md) · [AWS Transform](aws-transform.md) · [AWS Migration Hub](aws-migration-hub.md) · [Amazon Elastic VMware Service](amazon-elastic-vmware-service.md) · [Amazon EC2](../compute/amazon-ec2.md)

AWS Transform MGN provides server rehosting through replication and managed test and cutover launches. Plan the wave boundary, identify what must be tested, and retire source infrastructure after acceptance. References reviewed December 9, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [User guide](https://docs.aws.amazon.com/mgn/latest/ug/) | Read the core service model and supported workflows. |
| [Official FAQ](https://aws.amazon.com/application-migration-service/faqs/) | Check common questions, scope and availability. |
| [Pricing](https://aws.amazon.com/application-migration-service/pricing/) | Review billable usage and costs of related services. |
| [API reference](https://docs.aws.amazon.com/mgn/latest/APIReference/Welcome.html) | Review operations and supported configuration. |
| [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/mgn.html) | Check regional endpoints and applicable limits. |
| [Getting started](https://docs.aws.amazon.com/mgn/latest/ug/quick-start-guide-gs.html) | Walk through the prerequisites and initial workflow. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Product name and rehosting path](https://aws.amazon.com/about-aws/whats-new/2026/06/aws-transform-mgn-rebrand/) | Older tutorials use AWS Application Migration Service. Use the current Transform MGN documentation for rehosting and compare with AWS Transform workflows that modify application code or architecture. |
| [Source readiness and replication](https://docs.aws.amazon.com/mgn/latest/ug/migration-workflow-gs.html) | Check supported operating systems and replication prerequisites. Map source connectivity and the staging subnet separately from target VPC requirements. Explicitly define replication health evidence for each server. |
| [Launch settings and target security](https://docs.aws.amazon.com/mgn/latest/ug/launch-settings.html) | Review EC2 launch templates, subnet, security groups, storage, and instance settings. Identify which application configuration, service identity, and prelaunch or postlaunch actions must be reviewed. |
| [Test and cutover states](https://docs.aws.amazon.com/mgn/latest/ug/server-test-cutover-main.html) | Test launch in an approved environment and check service readiness and business behavior before marking ready for cutover. Time the pause or freeze and verify the cutover instance before finalizing. |
| [Monitoring and post-migration work](https://docs.aws.amazon.com/mgn/latest/ug/migration-dashboard.html) | Inspect replication, lifecycle, and launch evidence. Track source retirement, old routes and rollback readiness as separate tasks with owners and dates. |

### Rehost a fictional checkout worker wave

**Design exercise** using fictional inputs.

The checkout database is preparing its own migration. A worker VM runs a background fulfillment job and should have one active consumer after migration.

Replicate worker storage and launch a test VM into an isolated environment where it cannot consume production work. Verify boot, identity and read-only health. At cutover, stop the legacy consumer, settle in-flight work, confirm replication evidence, and start the approved target once.

Rehosting minimizes application rewrites and carries forward old operating-system and configuration assumptions. Short overlap improves rollback readiness and requires preventing two consumers from handling the same live work.

| Stage | Required evidence |
| --- | --- |
| Test launch | The target boots, resolves approved dependencies and passes a nonproduction health check. Live queue access is blocked by the test design. |
| Freeze and cutover | The source stops accepting new work and settles the in-flight job. Replication health and the target launch are confirmed. |
| Validate and finalize | One target worker processes one approved end-to-end job. Owners approve retirement of the source replication path only after acceptance. |

Define the fallback before cutover. If the target has started taking writes, reconcile them before returning the source to service. Keep test, cutover and retirement decisions separately auditable.

The isolated test instance boots but never consumes live messages. The cutover checklist requires one active consumer and one measured end-to-end job before finalization.

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| Replication remains unhealthy | Check source-side reachability, staging connectivity, replication status and disk or server prerequisites. Confirm that the state refers to the expected source system. | [AWS guidance](https://docs.aws.amazon.com/mgn/latest/ug/migration-dashboard.html) |
| Test instance launches and service is unhealthy | Compare launch template settings, VPC routes, security groups, startup configuration and dependency access. Keep the test environment isolated while investigating. | [AWS guidance](https://docs.aws.amazon.com/mgn/latest/ug/launch-settings.html) |
| Cutover arrives with an unverified launch | Hold the traffic switch. Check the migration lifecycle, target boot, application health and the current source-side recovery decision before marking complete. | [AWS guidance](https://docs.aws.amazon.com/mgn/latest/ug/launch-cutover.html) |

## Videos and training

Use public recordings as viewing material. Review the official documentation for current options and availability.

Older recordings use AWS Application Migration Service, the previous name for Transform MGN. Verify current launch, postlaunch and supported-source behavior in the guide.

### Foundations

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS Application Migration Service (MGN) Explained \| Migrate to the Cloud Seamlessly!](https://www.youtube.com/watch?v=tABIUDj0VYk) | SuccPinn Cloud & DevOps + AI | Unknown | Orient yourself to the server rehost workflow under its previous service name. |

### Topic deep dives

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Manage Large-Scale Migrations with AWS Application Migration Service \| Amazon Web Services](https://www.youtube.com/watch?v=QtprAMqsdN0) | Amazon Web Services | 2023-08 | Review how a larger migration is grouped into applications and coordinated waves. |
| [Add Custom Post-Launch Actions in AWS Application Migration Service \| Amazon Web Services](https://www.youtube.com/watch?v=sex_rlQQCd4) | Amazon Web Services | 2022-12 | Find where to configure reviewed postlaunch actions and reason about change scope. |

### Architecture and project walkthroughs

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS Application Migration Service (MGN) – End-to-End Migration Example](https://www.youtube.com/watch?v=aHauslEhFrw) | Mike's Cloud Solutions | 2026-03 | Trace a complete migration from source registration through test and cutover. |
| [Migrate a Virtual Machine from GCP to AWS using AWS Application Migration Service (MGN)](https://www.youtube.com/watch?v=oZOH9luR5rI) | Amazon Web Services | 2024-08 | Review an external VM source including network and test launch assumptions. |
| [AWS Application Migration Service - Technical session and demo](https://www.youtube.com/watch?v=lSBwvBlZ864) | My experiences on the IT "Battlefield" | 2021-07 | Use a technical demo to review replication health and the rehost execution path. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| Configuration and change review | Track launch template version, postlaunch actions and required tests per wave. Keep the source stop, target start, and fallback instructions in the same reviewed change. | [Transform MGN launch settings](https://docs.aws.amazon.com/mgn/latest/ug/launch-settings.html) |
| AWS CLI and SDK | Inspect the request and response for `describe-source-servers`. Compare service state and identifiers with those expected in the worked example. | [CLI describe-source-servers](https://docs.aws.amazon.com/cli/latest/reference/mgn/describe-source-servers.html) · [Boto3 mgn](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/mgn.html) |
| CI/CD or operational review | Use the worked example to define the expected result and the evidence required before approving a configuration change. Review the rollback or handoff where applicable. | [Transform MGN launch settings](https://docs.aws.amazon.com/mgn/latest/ug/launch-settings.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Security and operational ownership | Separate staging, test and production launch permissions. Review source network, service-linked roles, encrypted storage, and evidence retention. Assign one owner for when cutover is complete and when source retirement is authorized. [AWS Transform MGN security](https://docs.aws.amazon.com/mgn/latest/ug/security.html) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Read and map the core concepts | Trace the source, replication staging and target launch paths. |
| 2 | Work through the example | Decide how an isolated test proves readiness without consuming production work. |
| 3 | Check operational evidence | Write go, hold, and finalize conditions for the worker wave. |

## Start-here bookmarks

- [Overview](https://docs.aws.amazon.com/mgn/latest/ug/) for the service boundary.
- [Product name and rehosting path](https://aws.amazon.com/about-aws/whats-new/2026/06/aws-transform-mgn-rebrand/) for the first design decision.
- [Monitoring and post-migration work](https://docs.aws.amazon.com/mgn/latest/ug/migration-dashboard.html) for the related operational or lifecycle decision.
