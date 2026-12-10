# AWS Mainframe Modernization

[Migration & Transfer](README.md) · [AWS Transform](aws-transform.md) · [AWS Migration Hub](aws-migration-hub.md) · [AWS Database Migration Service (DMS)](aws-database-migration-service.md)

AWS Mainframe Modernization documentation covers application refactoring and replatforming paths, with different runtime lifecycles. Review compatibility and parity for batch and online workloads before moving them. References reviewed December 9, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [User guide](https://docs.aws.amazon.com/m2/latest/userguide/what-is-m2.html) | Read the core service model and supported workflows. |
| [Runtime component lifecycle](https://docs.aws.amazon.com/m2/latest/userguide/lifecycle-m2.html) | Review component lifecycles separately from new-customer availability. |
| [Pricing](https://aws.amazon.com/mainframe-modernization/pricing/) | Review billable usage and costs of related services. |
| [API reference](https://docs.aws.amazon.com/m2/latest/APIReference/Welcome.html) | Review operations and supported configuration. |
| [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/m2.html) | Check regional endpoints and applicable limits. |
| [Runtime availability notice](https://docs.aws.amazon.com/m2/latest/userguide/mainframe-modernization-availability-change.html) | Check onboarding restrictions and transition paths for the individual runtime experiences. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Path selection and lifecycle](https://docs.aws.amazon.com/m2/latest/userguide/mainframe-modernization-availability-change.html) | AWS lists both the self-managed experience and the Managed Runtime Environment experience as closed to new customers. Review the notice for each path. Compare AWS Transform or vendor-direct options when planning a new modernization. |
| [Application decomposition and dependencies](https://docs.aws.amazon.com/m2/latest/userguide/modernization-m2.html) | Group applications by batch schedules, online interactions, data feeds and external systems. Preserve job dependencies, restart checkpoints and operational contacts in the modernization backlog. |
| [Refactoring and compatibility testing](https://docs.aws.amazon.com/m2/latest/userguide/refactoring-m2.html) | Verify application behavior after compilation succeeds. Validate data encoding, decimal precision, date rules, job output and error paths with independent fixtures. |
| [Runtime deployment and operating model](https://docs.aws.amazon.com/m2/latest/userguide/environments-m2.html) | Review who owns the runtime, security, capacity, change windows, backups, and observability. Record what must be available at each stop, restart, and recovery boundary. |

### Reconcile a fictional nightly settlement batch

**Design exercise** using fictional inputs.

The legacy checkout settlement processes three invented rows, produces a total in integer cents, and emits a separate exception file. An interrupted run may be retried after its last approved checkpoint.

Compare mapped source and target records at a fixed processing date. Check input order, normalized amounts, exception records and an idempotent replay step. Review reference outputs before selecting a supported runtime.

Replatforming may retain more legacy contract details. Refactoring can reduce dependencies and changes more behavior that requires testing. Compare time spent on equivalence tests with operating and migration constraints.

| Settlement record | Expected handling |
| --- | --- |
| Fictional order 104, fulfilled USD 1,250 cents | Include in the daily total. |
| Fictional order 106, fulfilled USD 2,500 cents | Include in the daily total. |
| Fictional order 108, amount field invalid | Put one record in the exception output. |

Compare 3,750 cents and one exception at the same logical processing date. A replay should converge on a single approved output key based on that date and job version. Treat partial output as incomplete until the reconciliation and restart checks pass.

The target produces the same total and exception count for the fixture. The interrupted replay publishes only one approved settlement output and leaves distinct evidence for rejected input.

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| Batch output differs by one unit | Check record encoding, scale and rounding convention, and where the exchange or business-date logic is evaluated. Trace the affected source record through both calculations. | [AWS guidance](https://docs.aws.amazon.com/m2/latest/userguide/modernization-m2.html) |
| Deployment passes and the next cycle fails | Review secrets and input paths, schedule dependencies, job identity and batch recovery behavior. Compare the restart point with the approved checkpoint. | [AWS guidance](https://docs.aws.amazon.com/m2/latest/userguide/applications-m2-deploy.html) |

## Videos and training

Use public recordings as viewing material. Review the official documentation for current options and availability.

The older runtime and vendor recordings show workflows in use at publication. Apply the parity and testing lessons and check the availability notice for any new project.

### Foundations

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS Mainframe Modernization Overview \| Amazon Web Services](https://www.youtube.com/watch?v=4_6MqYJEfOU) | Amazon Web Services | 2024-10 | Review the historical service family and distinguish refactoring from replatforming. |

### Topic deep dives

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS Mainframe Modernization - Micro Focus Replatforming Demo - AWS Online Tech Talks](https://www.youtube.com/watch?v=-sE2jIQ1lrQ) | AWS Developers | 2022-09 | Trace a historical runtime replatform demo and check current vendor and service availability. |
| [AWS Mainframe Modernization - Blu Age Refactoring Demo - AWS Online Tech Talks](https://www.youtube.com/watch?v=51lc6igyDwc) | AWS Developers | 2022-09 | Review a refactoring demonstration and identify what still needs a parity test. |
| [AWS Transform for Mainframe \| Amazon Web Services](https://www.youtube.com/watch?v=eAKjiI9UdEg) | Amazon Web Services | 2025-05 | Orient yourself to the current AWS Transform for mainframe workflow. |

### Architecture and project walkthroughs

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS re:Invent 2024 - Accelerate your mainframe exit with AWS Mainframe Modernization (MAM114)](https://www.youtube.com/watch?v=W1cHcB1qnX0) | AWS Events | 2024-12 | Compare program-level modernization phases and their operational dependencies. |
| [AWS Mainframe Modernization: transform telco legacy systems \| Amazon Web Services](https://www.youtube.com/watch?v=M8xNsq_bT_Y) | Amazon Web Services | 2025-05 | Review a customer scenario for the constraints that influence modernization sequencing. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| Configuration and change review | Keep build inputs, converted artifacts, job dependencies and parity outputs in review. Preserve a release identity for each supported runtime and each critical batch path. | [Mainframe Modernization application deployment](https://docs.aws.amazon.com/m2/latest/userguide/applications-m2-deploy.html) |
| AWS CLI and SDK | Inspect the request and response for `get-application`. Compare service state and identifiers with those expected in the worked example. | [CLI get-application](https://docs.aws.amazon.com/cli/latest/reference/m2/get-application.html) · [Boto3 m2](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/m2.html) |
| CI/CD or operational review | Use the worked example to define the expected result and the evidence required before approving a configuration change. Review the rollback or handoff where applicable. | [Mainframe Modernization application deployment](https://docs.aws.amazon.com/m2/latest/userguide/applications-m2-deploy.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Security and operational ownership | Give runtime, data migration, and production acceptance separate owners. Scope identities for batch access and protect reports and supporting input records. Keep approved recovery boundaries and cycle signoff evidence. [AWS Mainframe Modernization security](https://docs.aws.amazon.com/m2/latest/userguide/security.html) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Read and map the core concepts | Map batch, online, and external dependency groups for the sample. |
| 2 | Work through the example | Compare a refactor and a replatform with three output tests. |
| 3 | Check operational evidence | Use the current notice to identify current options and plan a rollback rehearsal. |

## Start-here bookmarks

- [Overview](https://docs.aws.amazon.com/m2/latest/userguide/what-is-m2.html) for the service boundary.
- [Path selection and lifecycle](https://docs.aws.amazon.com/m2/latest/userguide/mainframe-modernization-availability-change.html) for the first design decision.
- [Runtime deployment and operating model](https://docs.aws.amazon.com/m2/latest/userguide/environments-m2.html) for the related operational or lifecycle decision.
