# AWS AppFabric

[Business Applications](README.md) · [Amazon S3](../storage/amazon-s3.md) · [Amazon CloudWatch](../management-governance/amazon-cloudwatch.md) · [AWS IAM](../security-identity-compliance/aws-iam.md)

AWS AppFabric for security collects supported SaaS audit data and can normalize it for downstream security analysis. Trace authorization, ingestion, normalization and destination delivery and design coverage checks for each step.

References reviewed December 9, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [Service guide](https://docs.aws.amazon.com/appfabric/latest/adminguide/what-is-appfabric-security.html) | Read the service model and prerequisites. |
| [Service FAQ](https://aws.amazon.com/appfabric/faqs/) | Review common use cases and operating constraints. |
| [Pricing](https://aws.amazon.com/appfabric/pricing/) | Check the cost model and billing dimensions. |
| [API reference](https://docs.aws.amazon.com/appfabric/latest/api/Welcome.html) | Review the supported operations and the permissions they require. |
| [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/appfabric.html) | Confirm limits, endpoint scope and Regional availability. |
| [Getting started](https://docs.aws.amazon.com/appfabric/latest/adminguide/getting-started-security.html) | Read the service model and prerequisites. |
| [Prerequisites](https://docs.aws.amazon.com/appfabric/latest/adminguide/prerequisites.html) · [AppFabric for security concepts](https://docs.aws.amazon.com/appfabric/latest/adminguide/terminology.html) | And  for supported setup and event schemas |

## Topic-wise references

| Topic | What to learn | References |
| --- | --- | --- |
| App bundle and authorizations | An app bundle groups authorizations and audit ingestions. Check supported SaaS plans, connector permissions and ownership. An authorized connector has a separate downstream ingestion state. | [App bundle and authorizations](https://docs.aws.amazon.com/appfabric/latest/adminguide/terminology.html) |
| Audit ingestion and destinations | Configure the ingestion and a supported destination. Review encryption and delivery authorization and identify who sees source, normalized and destination evidence. | [Audit ingestion and destinations](https://docs.aws.amazon.com/appfabric/latest/adminguide/getting-started-security.html) |
| Raw and OCSF representations | Use Open Cybersecurity Schema Framework (OCSF) to align supported event fields for common queries, and retain raw evidence where policy permits. Test how applications identify actors, targets and events before writing a cross-source rule. | [Raw and OCSF representations](https://docs.aws.amazon.com/appfabric/latest/adminguide/what-is-appfabric-security.html) |
| Event delay and coverage | Track source authorization, expected event cadence, normalized record coverage and destination writes separately. Infrequent events and delayed arrival can look like gaps unless compared with source timestamps. | [Event delay and coverage](https://docs.aws.amazon.com/appfabric/latest/adminguide/prerequisites.html) |

### Verify a fictional SaaS audit pipeline

**Verification** Design exercise.

- **Requirements.** Two authorized SaaS applications log a synthetic sign-in and one access change. A reviewer expects to see every source event in the destination with an unambiguous source and UTC time.
- **Design.** Compare source event identifiers with the normalized destination fixtures. Use a fixed window and a delayed-event case. Record unknown mappings separately instead of silently assigning them to a generic success outcome.
- **Trade-off.** A normalized schema helps teams compare events but can omit source-specific detail. Select raw storage only when needed and set a separate retention rule.
- **Expected result.** Three source events reconcile to three destination records. A delayed second source is flagged for investigation until the event arrives.

| Evidence | Expected record |
| --- | --- |
| Two fictional sign-ins | One normalized record for each source. |
| One approved access change | One normalized record with actor, change and source time. |
| A delayed event in a follow-up sample | Record the pending source evidence and reconcile after delivery. |

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| One source disappears while another keeps writing | Check the specific connector's access, ingestion status, expected source frequency and destination paths. Keep shared destination and source-specific faults separate in the investigation. | [Troubleshooting reference](https://docs.aws.amazon.com/appfabric/latest/adminguide/getting-started-security.html) |

## Videos and training

### Foundations

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Introducing AWS AppFabric \| Amazon Web Services](https://www.youtube.com/watch?v=vDWSdBN9Fu4) | Amazon Web Services | 2023-06 | Identify the SaaS authorization, ingestion and destination boundaries. |

### Topic deep dives

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS AppFabric demo: Improve security observability across SaaS applications \| AWS Events](https://www.youtube.com/watch?v=iNlYPH7xZYw) | AWS Events | 2023-08 | Follow an audit observability walkthrough and identify where authorization and delivery evidence are checked. |
| [AWS Applications Innovation Day- AWS AppFabric demo: Quickly analyze events across SaaS applications](https://www.youtube.com/watch?v=kzTTJclgm-s) | AWS Events | 2023-08 | Review how related events from different SaaS apps can be queried using a common schema. |

### Architecture and project walkthroughs

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS re:Invent 2023 - OCSF for security at the edge with AWS AppFabric and Barracuda XDR (SEC103)](https://www.youtube.com/watch?v=QQVyFdTsZWM) | AWS Events | 2023-11 | Compare the security analysis use case with the synthetic coverage fixture and verify the current connector list. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| AppFabric CreateIngestion API | Review bundle identity, SaaS tenant identity and ingestion type. Version destination and schema assumptions and keep connector credentials out of templates. | [AppFabric CreateIngestion API](https://docs.aws.amazon.com/appfabric/latest/api/API_CreateIngestion.html) |
| Terraform AWS provider | Review the resource arguments, state and documented update behavior alongside the guide’s design requirements. | [Terraform appfabric_app_bundle](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/appfabric_app_bundle) |
| AWS CLI and SDK | Inspect the request and response for `get-app-bundle`. Compare service state and identifiers with those expected in the worked example. | [CLI get-app-bundle](https://docs.aws.amazon.com/cli/latest/reference/appfabric/get-app-bundle.html) · [Boto3 appfabric](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/appfabric.html) |
| CI/CD or operational review | Use this expected result as the acceptance check. Three source events reconcile to three destination records. A delayed second source is flagged for investigation until the event arrives. | [AppFabric CreateIngestion API](https://docs.aws.amazon.com/appfabric/latest/api/API_CreateIngestion.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| AppFabric and Security Lake | Scope collector and consumer access separately. Minimize retained personal identifiers and protect destination access. Define alert ownership for stalled ingestion and schema mismatches. [AppFabric and Security Lake](https://docs.aws.amazon.com/appfabric/latest/adminguide/security-lake.html) |

## Study plan

| Step | Study or activity |
| --- | --- |
| 1 | Read about [App bundle and authorizations](https://docs.aws.amazon.com/appfabric/latest/adminguide/terminology.html) and watch [Introducing AWS AppFabric \| Amazon Web Services](https://www.youtube.com/watch?v=vDWSdBN9Fu4). Map the path from SaaS authorization through ingestion to a destination. |
| 2 | Work through [Verify a fictional SaaS audit pipeline](#verify-a-fictional-saas-audit-pipeline). Reconcile the three synthetic source events against normalized records, with a distinct interpretation for delay. |
| 3 | Propose an alert and owner for a missing connector, a stale feed and a blocked destination write. |

## Start-here bookmarks

- [Service guide](https://docs.aws.amazon.com/appfabric/latest/adminguide/what-is-appfabric-security.html) for service boundaries.
- [App bundle and authorizations](https://docs.aws.amazon.com/appfabric/latest/adminguide/terminology.html) for the first design decisions.
- [Verify a fictional SaaS audit pipeline](#verify-a-fictional-saas-audit-pipeline) for a worked example and expected evidence.
