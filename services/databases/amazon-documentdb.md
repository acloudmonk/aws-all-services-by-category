# Amazon DocumentDB (with MongoDB compatibility)

[Databases](README.md) · [Amazon DynamoDB](amazon-dynamodb.md) · [Amazon VPC](../networking-content-delivery/amazon-vpc.md)

Amazon DocumentDB stores documents and supports compatible MongoDB clients and APIs. Model a document catalog around a real query shape and evaluate compatibility before migrating a MongoDB client. References reviewed December 8, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [Developer guide](https://docs.aws.amazon.com/documentdb/latest/devguide/what-is.html) | Read the service model and supported configurations. |
| [FAQ](https://aws.amazon.com/documentdb/faqs/) | Check common questions and product scope. |
| [Pricing](https://aws.amazon.com/documentdb/pricing/) | Identify the billable dimensions relevant to the worked design. |
| [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/amazondocdb.html) | Check Region, account, and service limits for the design. |
| [API reference](https://docs.aws.amazon.com/documentdb/latest/APIReference/) | Review the available resource and management operations. |
| [Product overview](https://aws.amazon.com/documentdb/) | Confirm availability and understand how the service fits the workload. |
| [Getting started](https://docs.aws.amazon.com/documentdb/latest/devguide/get-started-guide.html) | Read the setup and connection steps using the design assumptions. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Document model and indexes](https://docs.aws.amazon.com/documentdb/latest/devguide/indexes.html) | Choose which attributes belong together and index the application’s most important predicates. An index consumes storage and adds work to writes. |
| [Compatibility checks](https://docs.aws.amazon.com/documentdb/latest/devguide/functional-differences.html) | MongoDB-compatible APIs support a subset and vary by engine version. Review operators, driver settings, index semantics, and application dependencies. |
| [Cluster connectivity](https://docs.aws.amazon.com/documentdb/latest/devguide/endpoints.html) | Choose a cluster or reader endpoint based on read preference and freshness requirements. Check client behavior during failover. |

### Product catalog with variable attributes

**Design exercise** using fictional inputs.

Fictional products have shared product IDs and categories, with clothing-specific and electronics-specific attributes. The hot query filters by category and sorts by update time.

Keep product-specific attributes in each document. Consider a compound index with category followed by updatedAt for the hot query, then compare candidate plans using representative data shape. Use primary reads for workflows that must immediately see a status update.

Embedding product attributes makes one product easy to retrieve. Duplicating frequently updated shared details across documents adds consistency and update work.

The fictional query plan can restrict results by category and sort order. The migration checklist still verifies each operator and the driver before cutover.

## Development and troubleshooting tools

| Symptom | First checks |
| --- | --- |
| Catalog query suddenly scans | Compare the exact filter and sort with index key order and use the documented explain output. Check data skew, selectivity and whether the application has changed its query shape. [AWS guidance](https://docs.aws.amazon.com/documentdb/latest/devguide/querying.html) |
| Client stops connecting after a version change | Distinguish DNS and security-group reachability from TLS trust and driver compatibility. Review the connection string, certificate path, and supported retryable write setting. [AWS guidance](https://docs.aws.amazon.com/documentdb/latest/devguide/connect_programmatically.html) |

## Videos and training

Use console and CLI recordings as viewing material. Check current AWS documentation for supported features and interface differences.

| Video | Creator | What to watch for |
| --- | --- | --- |
| [Getting Started with Amazon DocumentDB](https://www.youtube.com/watch?v=qk98rR08szU) | Amazon Web Services | Getting started with cluster and client concepts. |
| [Amazon DocumentDB: Scalable MongoDB-Compatible Database](https://aws.amazon.com/video/watch/6e76a10da46/) | Amazon Web Services | Engine compatibility and scaling considerations. |
| [Vector Search with Amazon DocumentDB](https://aws.amazon.com/video/watch/cbbcbe6f761/) | Amazon Web Services | An example of vector search using DocumentDB. |
| [AWS re:Invent 2021 - Amazon DocumentDB deep dive](https://www.youtube.com/watch?v=qKi3MHFNYIM) | AWS Events | Historical engine design and application trade-offs. Confirm current feature support in the docs. |
| [Best practices for migrating to Amazon DocumentDB- AWS Virtual Workshop](https://www.youtube.com/watch?v=LC35TxWv5fw) | AWS Developers | Migration compatibility, target query checks, and cutover planning. |

## DevOps and infrastructure as code

Inspect subnet group, backup retention, encryption and deletion protection. Review supported migration techniques with test query fixtures, result counts, and a rollback decision. [CloudFormation DocDB DBCluster](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-docdb-dbcluster.html)

## Security and enterprise architecture

Keep writer network access restricted, use TLS and appropriate database roles, and decide how client read preference affects user-facing correctness after failover. [DocumentDB security](https://docs.aws.amazon.com/documentdb/latest/devguide/security.html)

## Study plan

| Session | Outcome |
| --- | --- |
| 1 | Choose document boundaries and an index for the sample catalog browse. |
| 2 | Check one requested operator and driver option against the official compatibility guidance. |
| 3 | Separate likely causes of a failed connection from evidence of a slow query. |

## Start-here bookmarks

- [Developer guide](https://docs.aws.amazon.com/documentdb/latest/devguide/what-is.html) for the service model and setup requirements.
- [Document model and indexes](https://docs.aws.amazon.com/documentdb/latest/devguide/indexes.html) before reviewing the worked design.
- [Catalog query suddenly scans](https://docs.aws.amazon.com/documentdb/latest/devguide/querying.html) for the first troubleshooting scenario.
