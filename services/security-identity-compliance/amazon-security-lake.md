# Amazon Security Lake

[Security, Identity & Compliance](README.md) · [Amazon S3](../storage/amazon-s3.md) · [Amazon Athena](../analytics/amazon-athena.md) · [AWS Security Hub](aws-security-hub.md)

Amazon Security Lake centralizes supported security records in a data lake and uses the Open Cybersecurity Schema Framework (OCSF). Learn to design sources, subscriber scope and visibility checks for defensive analytics.

References reviewed December 9, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [Security Lake User Guide](https://docs.aws.amazon.com/security-lake/latest/userguide/what-is-security-lake.html) | Trace source data through normalization, storage and subscribers. |
| [FAQ](https://aws.amazon.com/security-lake/faqs/) | Check supported source and subscriber types and Region behavior. |
| [Pricing](https://aws.amazon.com/security-lake/pricing/) | Estimate ingestion and normalization separately from storage and analysis. |
| [CLI](https://docs.aws.amazon.com/cli/latest/reference/securitylake/) | Find operations for data lakes, sources and subscribers. |
| [Concepts and terminology](https://docs.aws.amazon.com/security-lake/latest/userguide/service-concepts.html) | Define rollup Regions, data lake sources and subscriber terms. |

## Topic-wise references

| Topic | What to learn | References |
| --- | --- | --- |
| Sources and normalization | Review supported AWS sources and custom data providers. Map records to a compatible OCSF class and schema version. Track original event time, ingestion lag and source coverage. | [Security Lake sources](https://docs.aws.amazon.com/security-lake/latest/userguide/source-management.html) |
| Storage and regions | Plan retention, Regional data handling and any rollup according to policy. Choose time-based query bounds to reduce scan cost and compare freshness by source. | [Security Lake rollup Regions](https://docs.aws.amazon.com/security-lake/latest/userguide/add-rollup-region.html) |
| Subscribers | Choose the supported access model for the consumer. Scope source, Region, account and Lake Formation or delivery permissions for the workflow. Verify subscriber access separately from ingestion. | [Security Lake subscribers](https://docs.aws.amazon.com/security-lake/latest/userguide/subscriber-management.html) |

### Review a fictional security data feed

**Verification** Design exercise.

- **Requirements.** Two accounts send audit events. A subscriber should read only approved audit data, and one account missed the last hour.
- **Design.** Use a coverage matrix by source, account and hour. Check data delivery independently from resource permissions.
- **Trade-off.** Central analytics simplifies queries but can make missing partitions easy to miss.
- **Expected result.** Events from one account remain queryable, and the gap from the other is visible as missing coverage.

| Observation | First check or decision |
| --- | --- |
| Ingest succeeds and read is authorized | Query the data within the intended time window |
| Expected data absent for one account | Mark coverage incomplete |
| Ingest complete and consumer denied | Check subscriber grants rather than altering source configuration |

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| A query returns no records | Check source enablement, time partition, schema version and subscriber access. | [CLI get-data-lake-sources](https://docs.aws.amazon.com/cli/latest/reference/securitylake/get-data-lake-sources.html) |
| A single account stops appearing | Review source Region, organization enrollment and freshness metrics. | [CLI list-log-sources](https://docs.aws.amazon.com/cli/latest/reference/securitylake/list-log-sources.html) |
| A query scans far more than expected | Check selected partitions, fields, retention and data volume. | [CLI get-subscriber](https://docs.aws.amazon.com/cli/latest/reference/securitylake/get-subscriber.html) |

## Videos and training

### Foundations

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [What is Amazon Security Lake? \| Amazon Web Services](https://www.youtube.com/watch?v=j6IxULE7_4k) | Amazon Web Services | 2022-11 | Draw the service, source and subscriber data path. |
| [Amazon Security Lake Custom Source \| Amazon Web Services](https://www.youtube.com/watch?v=8MDP3LX2A-A) | Amazon Web Services | 2023-04 | Review onboarding and normalization for a custom source. |

### Topic walkthroughs and architecture

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Amazon Security Lake with Amazon Athena and Amazon QuickSight \| Amazon Web Services](https://www.youtube.com/watch?v=M0GviMezp3w) | Amazon Web Services | 2023-02 | Trace a scoped analytics use case and data freshness. |
| [AWS re:Invent 2023 - Streamlining security investigations with Amazon Security Lake (SEC234)](https://www.youtube.com/watch?v=g5uIrAod910) | AWS Events | 2023-12 | Study investigations against organized security telemetry. |
| [Amazon Security Lake - SCS-C03](https://www.youtube.com/watch?v=rlHZEbZRpXo) | Cybr | 2026-03 | Use an independent overview to check the ingestion and subscriber responsibilities. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| AWS CloudFormation | Inspect encryption, lifecycle configuration and replication settings in the proposed data lake definition. Version source configuration, schema mappings and time-bounded canned queries. Validate custom records with synthetic fixtures before ingestion design review. | [CloudFormation datalake](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-securitylake-datalake.html) |
| Terraform | Review subscriber identity, access type and intended sources before granting access. | [AWS provider securitylake_subscriber](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/securitylake_subscriber) |
| AWS CLI and SDK | Review the request inputs and response fields for get data lake sources. Use synthetic values for any local readback checks. | [CLI get-data-lake-sources](https://docs.aws.amazon.com/cli/latest/reference/securitylake/get-data-lake-sources.html) · [Boto3 securitylake](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/securitylake.html) |
| CI/CD or operational review | Validate synthetic OCSF records and sample query filters before publishing a custom source. Verify that the subscriber is entitled only to the intended data. Keep a subscriber readback check and a budget for storage, normalization and analytics. | [Collecting data from custom sources](https://docs.aws.amazon.com/security-lake/latest/userguide/custom-sources.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Ownership and access | Separate lake administration from scoped log consumption. Minimize sensitive context exposed to subscribers and review retention by Region. |
| Design and operational trade-offs | Use logs and coverage checks as evidence rather than treating a missing record as proof the behavior did not occur. |
| Supporting constraints | Review source and subscriber Region support in the Security Lake documentation before designing rollups. |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Draw a source through normalization, storage and subscriber. | Trace where normalization, retention and read authorization are applied. |
| 2 | Work through [review a fictional security data feed](#review-a-fictional-security-data-feed). | Identify a signal for late delivery and another for authorization failure. |
| 3 | Design a freshness report for three approved sources. | List the expected time window, owner and stale-feed criterion for each source. |

## Start-here bookmarks

- [Security Lake User Guide](https://docs.aws.amazon.com/security-lake/latest/userguide/what-is-security-lake.html) for the operating model.
- [Concepts and terminology](https://docs.aws.amazon.com/security-lake/latest/userguide/service-concepts.html) for service-specific constraints.
- [Review a fictional security data feed](#review-a-fictional-security-data-feed) for a worked example.
