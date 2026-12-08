# Amazon Aurora DSQL

[Databases](README.md) · [Amazon Aurora](amazon-aurora.md) · [Amazon Relational Database Service (RDS)](amazon-rds.md) · [AWS IAM](../security-identity-compliance/aws-iam.md)

Aurora DSQL provides serverless, distributed SQL with a PostgreSQL-compatible interface. Decide whether a PostgreSQL-compatible distributed SQL workload fits the service, then handle a conflicting commit without duplicating a business action. References reviewed December 8, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [User guide](https://docs.aws.amazon.com/aurora-dsql/latest/userguide/) | Read the service model and supported configurations. |
| [FAQ](https://aws.amazon.com/rds/aurora/dsql/faqs/) | Check common questions and product scope. |
| [Pricing](https://aws.amazon.com/rds/aurora/dsql/pricing/) | Identify the billable dimensions relevant to the worked design. |
| [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/dsql.html) | Check Region, account, and service limits for the design. |
| [API reference](https://docs.aws.amazon.com/aurora-dsql/latest/APIReference/Welcome.html) | Review the available resource and management operations. |
| [Product overview](https://aws.amazon.com/rds/aurora/dsql/) | Confirm availability and understand how the service fits the workload. |
| [Getting started](https://docs.aws.amazon.com/aurora-dsql/latest/userguide/getting-started.html) | Read the setup and connection steps using the design assumptions. |
| [DSQL cluster quotas and database limits](https://docs.aws.amazon.com/aurora-dsql/latest/userguide/CHAP_quotas.html) | Review transaction, schema, connection, and cluster limits before designing the workload. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [PostgreSQL compatibility](https://docs.aws.amazon.com/aurora-dsql/latest/userguide/working-with.html) | Check supported SQL, data types, extensions, isolation and transactions before porting a PostgreSQL schema or driver. |
| [Optimistic concurrency](https://docs.aws.amazon.com/aurora-dsql/latest/userguide/working-with-concurrency-control.html) | Concurrent transactions can encounter conflicts at commit. Replay the transaction from its first read with bounded backoff and a stable request identifier. |
| [Multi-Region topology](https://docs.aws.amazon.com/aurora-dsql/latest/userguide/multi-region-aws-sdks.html) | A multi-Region cluster uses linked endpoints and a witness Region. Plan eligible Regions, authorization and routing together. |

### Prevent two regions from selling the last item

**Design exercise** using fictional inputs.

A fictional inventory has one unit of a seasonal item. East and West each receive a request while both clients can reach their local endpoint.

Keep the decision and reservation update inside one short transaction against the same inventory row. Give the reservation a unique request ID. Both sessions can observe one unit, then only one commits its update. The other handles the conflict and re-reads current stock.

A central inventory row is easy to reason about and can become a contention point. For higher throughput, consider reallocating inventory by product or location and compare how that changes the guarantee.

A client that retries sees zero stock or its previously committed reservation. Keep payment-provider calls outside a replayable database transaction and reconcile them using the request ID.

## Development and troubleshooting tools

| Symptom | First checks |
| --- | --- |
| Commits fail under bursts | Check the SQLSTATE and transaction duration, then identify whether concurrent updates touch the same keys. A connection failure needs a separate check of token age, endpoint, and Region. [AWS guidance](https://docs.aws.amazon.com/aurora-dsql/latest/userguide/working-with-concurrency-control.html) |
| A PostgreSQL feature fails on migration | Check the compatibility table and transaction limits, then isolate the feature in a sample schema. Reassess the design if it depends on an unsupported function or extension. [AWS guidance](https://docs.aws.amazon.com/aurora-dsql/latest/userguide/considerations.html) |

## Videos and training

Use console and CLI recordings as viewing material. Check current AWS documentation for supported features and interface differences.

| Video | Creator | What to watch for |
| --- | --- | --- |
| [How to spend $1 on Aurora DSQL \| A decade of innovation with Amazon Aurora](https://www.youtube.com/watch?v=axKfomqr2ac) | AWS Events | How the service meters a small workload. |
| [Amazon Aurora Distributed SQL (DSQL): How it works & when Aurora DSQL makes sense \[CM #124\]](https://www.youtube.com/watch?v=G6FaetwKtFA) | DoiT | Distributed SQL workload fit and design trade-offs. |
| [Amazon Aurora DSQL optimistic locking: How it differs from traditional databases](https://www.youtube.com/watch?v=20kqh3wgqrw) | DoiT | Optimistic locking and commit conflicts. |
| [How multi-Region active-active works in Aurora DSQL \| A decade of innovation with Amazon Aurora](https://www.youtube.com/watch?v=y-2qE9joRN0) | AWS Events | How the active-active multi-Region topology works. |

## DevOps and infrastructure as code

Review deletion protection, encryption, and multi-Region properties. In application code, review driver support and distinguish retryable transaction conflicts from failures needing intervention. [CloudFormation DSQL Cluster](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-dsql-cluster.html)

## Security and enterprise architecture

Use supported IAM authentication and scope the database role. Give regional teams explicit ownership of routing, retry behavior, and recovery decisions. Compare constraints and cost before choosing distributed SQL for a workload already served by Aurora. [Database authentication](https://docs.aws.amazon.com/aurora-dsql/latest/userguide/authentication-authorization.html)

## Study plan

| Session | Outcome |
| --- | --- |
| 1 | Map two concurrent transactions and their retry or no-stock outcomes. |
| 2 | Compare the intended PostgreSQL schema with DSQL compatibility and transaction limits. |
| 3 | Explain what happens when one regional application endpoint is unavailable. |

## Start-here bookmarks

- [User guide](https://docs.aws.amazon.com/aurora-dsql/latest/userguide/) for the service model and setup requirements.
- [PostgreSQL compatibility](https://docs.aws.amazon.com/aurora-dsql/latest/userguide/working-with.html) before reviewing the worked design.
- [Commits fail under bursts](https://docs.aws.amazon.com/aurora-dsql/latest/userguide/working-with-concurrency-control.html) for the first troubleshooting scenario.
