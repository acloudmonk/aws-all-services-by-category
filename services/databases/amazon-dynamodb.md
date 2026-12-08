# Amazon DynamoDB

[Databases](README.md) · [Serverless](../serverless/README.md) · [Amazon RDS](amazon-rds.md) · [AWS Lambda](../compute/aws-lambda.md) · [AWS IAM](../security-identity-compliance/aws-iam.md)

Amazon DynamoDB provides managed key-value and document tables. Model a shopping cart from its access patterns, then choose capacity, consistency, and a safe update strategy for concurrent edits. References reviewed December 8, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [DynamoDB overview](https://aws.amazon.com/dynamodb/) · [DynamoDB Developer Guide](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Introduction.html) · [DynamoDB FAQ](https://aws.amazon.com/dynamodb/faqs/) | Understand the table and item model, limits, and operational choices. |
| [Getting started](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/GettingStartedDynamoDB.html) · [DynamoDB Local](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/DynamoDBLocal.html) | Follow the data model as a reading exercise. Local emulation is available for further study and has documented differences from the service. |
| [DynamoDB pricing](https://aws.amazon.com/dynamodb/pricing/) · [DynamoDB endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/ddb.html) | Account for read and write size, consistency, indexes, backups, exports, streams, and global replication where relevant. |
| [DynamoDB API](https://docs.aws.amazon.com/amazondynamodb/latest/APIReference/Welcome.html) · [AWS CLI DynamoDB reference](https://docs.aws.amazon.com/cli/latest/reference/dynamodb/) | Review item request parameters, conditional writes, and error handling. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Primary keys and items](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/HowItWorks.CoreComponents.html) · [Query key conditions](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Query.KeyConditionExpressions.html) | A partition key locates an item collection. A sort key orders items within that collection. Design for the requested key and sort range before reaching for a Scan with filters. |
| [Secondary indexes](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/SecondaryIndexes.html) · [Read consistency](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/HowItWorks.ReadConsistency.html) | Add an index for an additional access pattern and include its storage and write costs. Strongly consistent reads are supported on tables and local secondary indexes, with global secondary indexes providing eventually consistent reads. |
| [Transactions](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/transactions.html) · [Condition expressions](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Expressions.ConditionExpressions.html) | A version check detects conflicting edits. Use a transaction for an invariant spanning multiple items and handle transaction conflicts and conditional failures explicitly. |
| [Capacity modes](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/capacity-mode.html) · [Partition key design](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/bp-partition-key-design.html) | On-demand and provisioned modes meter differently. A hot key or index can throttle despite healthy table-wide totals. Check access skew and the size of the most active items. |
| [TTL](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/TTL.html) · [Streams](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Streams.html) · [Global tables](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/GlobalTables.html) | Treat TTL deletion as asynchronous, design idempotent event consumers, and check Region, consistency mode, and feature compatibility before replicating globally. |

### Model shopping carts from reads and writes

**Design exercise** using fictional inputs.

The cart service lists a shopper’s cart, updates quantities, and expires inactive carts. The checkout ledger from the RDS lesson remains authoritative for orders and payments. Catalog prices must be checked again at checkout.

| Access pattern | Key or condition | Expected behavior |
| --- | --- | --- |
| Open cart `42` | Query `PK = CART#42` and use sort keys `META` and `ITEM#<sku>`. | One partition-key query returns the matching item collection. Paginate where required. A strongly consistent table read is available for this regional design when the UI must see a just-completed write. |
| Change quantity for `SKU-7` | Update `ITEM#SKU-7` only if its stored version still equals the version read by the client. Increment the version on success. | Two devices reading version 5 cannot both write version 6 using that condition. The loser reloads the item and reconciles the edit. |
| Preserve an invariant across two items | When a write must update both metadata and a line item, put both actions and their conditions in a transaction. | Either both changes succeed or neither succeeds. An application-level retry policy handles conflict without creating a duplicate order. |
| Hide an expired cart | Check the expiration timestamp in the application. Use TTL to remove expired items eventually and set expiration on all entries that need it. | Expired data is hidden at read time. The service can still store an expired item while asynchronous cleanup is pending. |

| Sample item | PK | SK | Version | Quantity |
| --- | --- | --- | ---: | ---: |
| Cart metadata | `CART#42` | `META` | 2 | — |
| Sample line item | `CART#42` | `ITEM#SKU-7` | 5 | 2 |
| Another shopper’s item | `CART#99` | `ITEM#SKU-7` | 1 | 1 |

Check why an order by shopper and time would need a different key design or a secondary index. This cart table serves cart operations with a small item collection and incurs write overhead for each item update. [DynamoDB schema design examples](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/data-modeling-online-shop.html) · [Transactions](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/transactions.html)

## Development and troubleshooting tools

| Symptom | First checks |
| --- | --- |
| Requests throttle with low aggregate utilization | Inspect the returned throttling reason and target ARN. Identify the affected table or index and check whether a small number of keys dominate traffic before changing table capacity. [Throttling diagnosis](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/TroubleshootingThrottling.html) |
| An update fails a condition | Compare the version or attribute in the request with the stored record. Reload and reconcile expected conflicts before retrying any side effect. [Condition expressions](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Expressions.ConditionExpressions.html) |
| An index misses a fresh update | Check the partition key and index projection, and account for eventual consistency. Route a correctness-critical read to an appropriate table key when stronger consistency is needed. [DynamoDB read consistency](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/HowItWorks.ReadConsistency.html) |

## Videos and training

Use console and CLI recordings as viewing material. Check current AWS documentation for supported features and interface differences.

### Foundations

| Video | Creator | What to watch for |
| --- | --- | --- |
| [Amazon/AWS DynamoDB Tutorial for Beginners \| Create Your First DynamoDB Table and Items](https://www.youtube.com/watch?v=FQrN5aJWa_U) | Tiny Technical Tutorials | Independent hands-on orientation to tables, items, and keys. |
| [DynamoDB Data Modeling for Beginners](https://aws.amazon.com/video/watch/991246caba7/) | Amazon Web Services | How to derive a key schema from access patterns. |

### Topic deep dives

| Video | Creator | What to watch for |
| --- | --- | --- |
| [Fundamentals of Amazon DynamoDB Single Table Design with Rick Houlihan](https://www.youtube.com/watch?v=KYy8X8t4MB8) | Serverless Land | Single-table design trade-offs and entity access patterns. |
| [Advanced DynamoDB Data Modeling Techniques](https://aws.amazon.com/video/watch/6eb88e0e11d/) | Amazon Web Services | Advanced data modeling alternatives for additional access patterns. |
| [DynamoDB Design Puzzlers: Optimizing Performance](https://aws.amazon.com/video/watch/357534ecb50/) | Amazon Web Services | Performance decisions and their effects on workloads. |
| [What is a DynamoDB Transaction?](https://www.youtube.com/watch?v=Mm1XmTc63hg) | Be A Better Dev | Transactions and why item-level atomicity alone can be insufficient. |
| [Amazon DynamoDB global tables with multi-Region strong consistency \| Amazon Web Services](https://www.youtube.com/watch?v=DwkvNG4nFSw) | Amazon Web Services | Multi-Region strong consistency and global table design. |
| [AWS re:Invent 2024 - Dive deep into Amazon DynamoDB (DAT406)](https://www.youtube.com/watch?v=Qzs8mU5dgx4) | AWS Events | Service internals, scaling, and capacity considerations. |

### Architecture and project walkthroughs

| Video | Creator | What to watch for |
| --- | --- | --- |
| [AWS DynamoDB Streams to Lambda Tutorial in Python \| Step by Step Guide](https://www.youtube.com/watch?v=RhLUyJxS8Tk) | Be A Better Dev | Trace a DynamoDB Streams record into an independent Lambda walkthrough. |
| [NoSQL Workbench for DynamoDB Data Modeling](https://aws.amazon.com/video/watch/7147e4531a3/) | Amazon Web Services | Build a visual model of access patterns with NoSQL Workbench. |
| [Amazon DynamoDB Global Tables \| Serverless Office Hours](https://www.youtube.com/watch?v=eKN5TgxA4R8) | AWS Events | Global tables workloads, multi-Region routing, and service considerations. Verify current modes in the docs. |

## DevOps and infrastructure as code

Inspect `KeySchema`, `BillingMode`, `GlobalSecondaryIndexes`, `PointInTimeRecoverySpecification`, and `TimeToLiveSpecification`. Work through how the app would move to a replacement table before changing the primary key design. Keep the cart’s writer role separate from any stream consumer, and give the consumer its own idempotency strategy. [CloudFormation DynamoDB Table](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-dynamodb-table.html) · [Lambda event processing with DynamoDB](https://docs.aws.amazon.com/lambda/latest/dg/with-ddb.html)

## Security and enterprise architecture

- Scope the cart role to the necessary API actions and table or index resources. Validate user ownership before accepting a cart ID. Keep payment details out of cart items and query logs. [DynamoDB identity-based policies](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/security_iam_id-based-policy-examples.html)
- Plan point-in-time recovery and rehearse how to route the app to a restored table. For global tables, explicitly weigh the supported consistency mode, latency, and recovery objectives. [DynamoDB point-in-time recovery](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Point-in-time-recovery.html) · [Global tables core concepts](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/globaltables-CoreConcepts.html)

## Study plan

| Session | Outcome |
| --- | --- |
| 1 | Derive a Query from the sample cart keys and explain where pagination would appear. |
| 2 | Trace concurrent version-5 edits and state which one must be reconciled. |
| 3 | Explain when an additional index is worth the write cost and why its reads may lag. |
| 4 | Choose a response to a simulated hot partition, then distinguish TTL expiry from recovery. |

## Start-here bookmarks

- [Core components](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/HowItWorks.CoreComponents.html) for the table and key model.
- [Data modeling examples](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/data-modeling-online-shop.html) for additional access patterns.
- [Best practices for partition keys](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/bp-partition-key-design.html) for traffic distribution.
