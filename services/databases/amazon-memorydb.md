# Amazon MemoryDB

[Databases](README.md) · [Amazon ElastiCache](amazon-elasticache.md) · [Amazon VPC](../networking-content-delivery/amazon-vpc.md)

Amazon MemoryDB provides a durable, in-memory database compatible with Valkey and Redis OSS. Choose a durable in-memory database topology and identify which client reads must see a confirmed write. References reviewed December 10, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [User guide](https://docs.aws.amazon.com/memorydb/latest/devguide/what-is-memorydb.html) | Read the service model and supported configurations. |
| [FAQ](https://aws.amazon.com/memorydb/faqs/) | Check common questions and product scope. |
| [Pricing](https://aws.amazon.com/memorydb/pricing/) | Identify the billable dimensions relevant to the worked design. |
| [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/memorydb-service.html) | Check Region, account, and service limits for the design. |
| [API reference](https://docs.aws.amazon.com/memorydb/latest/APIReference/Welcome.html) | Review the available resource and management operations. |
| [Product overview](https://aws.amazon.com/memorydb/) | Confirm availability and understand how the service fits the workload. |
| [Getting started](https://docs.aws.amazon.com/memorydb/latest/devguide/getting-started.html) | Read the setup and connection steps using the design assumptions. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Durable in-memory data](https://docs.aws.amazon.com/memorydb/latest/devguide/what-is-memorydb.html) | MemoryDB combines in-memory operations with a durable Multi-AZ transaction log. Compare the workload’s durability expectation with a cache backed by another database. |
| [Shards, nodes, and client routing](https://docs.aws.amazon.com/memorydb/latest/devguide/replication.html) | A shard has a primary with optional replicas. Review client behavior, readiness during failover, and read consistency when routing to replicas. |
| [Commands and key distribution](https://docs.aws.amazon.com/memorydb/latest/devguide/engine-versions.html) | Check engine-version capabilities and plan multi-key operations around cluster key placement. Review the separate [multi-Region command restrictions](https://docs.aws.amazon.com/memorydb/latest/devguide/multi-Region.SupportedCommands.html) if you use that deployment model. |

### Keep game scores in a low-latency store

**Design exercise** using fictional inputs.

A fictional game updates each player’s score and shows an immediate confirmation. A leaderboard may lag briefly.

Use primary operations when the app must see its latest score update and choose the data structure from the leaderboard query. Keep leaderboard scope bounded, for example per tournament, and test how a popular tournament concentrates traffic.

A leaderboard per tournament is easy to query. A highly popular tournament can create a hot key. Sharding the model may need additional read-side aggregation.

After a successful update, route confirmation to the primary. A replica may show an older value until it catches up. Document reconnection behavior during a shard failover.

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| Multi-key command fails in a clustered client | Check command support, the targeted slots and client responses. For a hot sorted set, compare shard-level request load and memory before resizing the entire cluster. | [AWS guidance](https://docs.aws.amazon.com/memorydb/latest/devguide/engine-versions.html) |
| Read returns a previous score | Check the endpoint, node role, read preference and replica lag. Distinguish an eventually consistent replica result from a failed primary write. | [AWS guidance](https://docs.aws.amazon.com/memorydb/latest/devguide/consistency.html) |

## Videos and training

Use console and CLI recordings as viewing material. Check current AWS documentation for supported features and interface differences.

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS On Air ft. Amazon MemoryDB \| AWS Events](https://www.youtube.com/watch?v=WimfSXJxTG4) | AWS Events | 2021-08 | MemoryDB introduction from AWS On Air. |
| [Introducing Valkey for Amazon ElastiCache and Amazon MemoryDB \| The Data Dive on AWS OnAir S01](https://www.youtube.com/watch?v=NxMK5X8lR74) | AWS Events | 2024-10 | Valkey support and the distinction between MemoryDB and ElastiCache. |
| [AWS re:Invent 2023 - Powering high-speed workloads with Amazon MemoryDB for Redis (DAT332)](https://www.youtube.com/watch?v=Grb6Z_RZ9PU) | AWS Events | 2023-12 | Architecture of high-speed workloads and operational trade-offs. |
| [Building High-Performance Gaming with Redis](https://aws.amazon.com/video/watch/d4e6f06c786/) | Amazon Web Services | 2024-11 | Gaming workload and in-memory data design. |
| [In-Memory Solutions on AWS: ElastiCache, Valkey, and MemoryDB Explained](https://www.youtube.com/watch?v=qwVvFPzcqkE) | Sebastien Stormacq | 2025-02 | Compare a cache backed by another data store with a durable MemoryDB design. Map which system owns recovery for each use case. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| AWS CloudFormation | Inspect NumShards, NumReplicasPerShard, ACLName, backup settings and subnet group. Review what the client supports during scaling and failover. | [CloudFormation MemoryDB Cluster](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-memorydb-cluster.html) |
| Terraform AWS provider | Review shard and replica counts, ACL, TLS and recovery settings. Verify client compatibility before changing the topology. | [Terraform memorydb_cluster](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/memorydb_cluster) |
| AWS CLI and SDK | Read shard and replica state, cluster endpoint and ACL references. Review command routing and use writer or replica reads according to consistency requirements. | [CLI describe-clusters](https://docs.aws.amazon.com/cli/latest/reference/memorydb/describe-clusters.html) · [Boto3 memorydb](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/memorydb.html) |
| CI/CD or operational review | Test fictional ranked-score changes and reconnects on paper. Verify which updates survive failover and which reads can accept an older value. | [MemoryDB clusters](https://docs.aws.amazon.com/memorydb/latest/devguide/clusters.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Durability, ACL scope and client routing | Scope access with network controls and supported ACLs, use TLS, and assign ownership for snapshot retention and slot-aware client behavior. [MemoryDB security](https://docs.aws.amazon.com/memorydb/latest/devguide/security.html) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Design tournament keys | Choose a key structure for two fictional tournaments and explain the hot-key risk. |
| 2 | Trace write and read visibility | Trace update confirmation versus a lag-tolerant leaderboard read. |
| 3 | Choose recovery ownership | Compare recovery ownership when using MemoryDB versus using ElastiCache with an authoritative database. |

## Start-here bookmarks

- [User guide](https://docs.aws.amazon.com/memorydb/latest/devguide/what-is-memorydb.html) for the service model and setup requirements.
- [Durable in-memory data](https://docs.aws.amazon.com/memorydb/latest/devguide/what-is-memorydb.html) before reviewing the worked design.
- [Multi-key command fails in a clustered client](https://docs.aws.amazon.com/memorydb/latest/devguide/engine-versions.html) for the first troubleshooting scenario.
