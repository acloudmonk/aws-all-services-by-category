# Amazon Security Lake

[Security, Identity & Compliance](README.md) · [Amazon S3](../storage/amazon-s3.md) · [Amazon Athena](../analytics/amazon-athena.md) · [AWS Security Hub](aws-security-hub.md)

Amazon Security Lake centralizes supported security records in a data lake and uses the Open Cybersecurity Schema Framework (OCSF). Learn to design sources, subscriber scope and visibility checks for defensive analytics.

References reviewed December 9, 2026.

## Official documentation and service essentials

- [Security Lake User Guide](https://docs.aws.amazon.com/security-lake/latest/userguide/what-is-security-lake.html)
- [FAQ](https://aws.amazon.com/security-lake/faqs/)
- [Pricing](https://aws.amazon.com/security-lake/pricing/)
- [CLI](https://docs.aws.amazon.com/cli/latest/reference/securitylake/)
- [Concepts and terminology](https://docs.aws.amazon.com/security-lake/latest/userguide/service-concepts.html)

## Topic-wise references

- **Sources and normalization.** Review supported AWS sources and custom data providers. Map records to a compatible OCSF class and schema version. Track original event time, ingestion lag and source coverage.
- **Storage and regions.** Plan retention, Regional data handling and any rollup according to policy. Choose time-based query bounds to reduce scan cost and compare freshness by source.
- **Subscribers.** Choose the supported access model for the consumer. Scope source, Region, account and Lake Formation or delivery permissions for the workflow. Verify subscriber access separately from ingestion.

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

| Symptom | Evidence to inspect |
| --- | --- |
| A query returns no records | Check source enablement, time partition, schema version and subscriber access. |
| A single account stops appearing | Review source Region, organization enrollment and freshness metrics. |
| A query scans far more than expected | Check selected partitions, fields, retention and data volume. |

## Videos and training

### Foundations

- [What is Amazon Security Lake?](https://www.youtube.com/watch?v=j6IxULE7_4k) · Amazon Web Services. Draw the service, source and subscriber data path.
- [Amazon Security Lake Custom Source](https://www.youtube.com/watch?v=8MDP3LX2A-A) · Amazon Web Services. Review onboarding and normalization for a custom source.

### Topic walkthroughs and architecture

- [Amazon Security Lake with Amazon Athena and Amazon QuickSight](https://www.youtube.com/watch?v=M0GviMezp3w) · Amazon Web Services. Trace a scoped analytics use case and data freshness.
- [AWS re:Invent 2023 - Streamlining security investigations with Amazon Security Lake (SEC234)](https://www.youtube.com/watch?v=g5uIrAod910) · AWS Events. Study investigations against organized security telemetry.
- [Amazon Security Lake - SCS-C03](https://www.youtube.com/watch?v=rlHZEbZRpXo) · Cybr. Use an independent overview to check the ingestion and subscriber responsibilities.

## DevOps and infrastructure as code

- Version source configuration, schema mappings and time-bounded canned queries. Validate custom records with synthetic fixtures before ingestion design review.
- Keep a subscriber readback check and a budget for storage, normalization and analytics.

## Security and enterprise architecture

- Separate lake administration from scoped log consumption. Minimize sensitive context exposed to subscribers and review retention by Region.
- Use logs and coverage checks as evidence rather than treating a missing record as proof the behavior did not occur.
- Review source and subscriber Region support in the Security Lake documentation before designing rollups.

## Study plan

1. Draw a source through normalization, storage and subscriber.
2. Work through [review a fictional security data feed](#review-a-fictional-security-data-feed). Identify a signal for late delivery and another for authorization failure.
3. Design a freshness report for three approved sources.

## Start-here bookmarks

- [Security Lake User Guide](https://docs.aws.amazon.com/security-lake/latest/userguide/what-is-security-lake.html) for the operating model.
- [Concepts and terminology](https://docs.aws.amazon.com/security-lake/latest/userguide/service-concepts.html) for service-specific constraints.
- [Review a fictional security data feed](#review-a-fictional-security-data-feed) for a worked example.
