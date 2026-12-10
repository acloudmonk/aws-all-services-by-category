# Amazon ElastiCache

[Databases](README.md) · [Amazon Relational Database Service (RDS)](amazon-rds.md) · [Amazon MemoryDB](amazon-memorydb.md) · [Amazon VPC](../networking-content-delivery/amazon-vpc.md)

Amazon ElastiCache provides managed in-memory caching. Design a cache-aside read path, choose an engine or deployment model, and bound the impact of stale cache entries. References reviewed December 10, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [User guide](https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/WhatIs.html) | Read the service model and supported configurations. |
| [FAQ](https://aws.amazon.com/elasticache/faqs/) | Check common questions and product scope. |
| [Pricing](https://aws.amazon.com/elasticache/pricing/) | Identify the billable dimensions relevant to the worked design. |
| [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/elasticache-service.html) | Check Region, account, and service limits for the design. |
| [API reference](https://docs.aws.amazon.com/AmazonElastiCache/latest/APIReference/Welcome.html) | Review the available resource and management operations. |
| [Product overview](https://aws.amazon.com/elasticache/) | Confirm availability and understand how the service fits the workload. |
| [Getting started](https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/GettingStarted.html) | Read the setup and connection steps using the design assumptions. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Engine and deployment choice](https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/WhatIs.html) | Compare Valkey, Redis OSS, and Memcached capabilities and supported deployment types. Check supported engines for the version and Region. |
| [Caching patterns](https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/Strategies.html) | Lazy loading fills on a miss. Pair TTL and invalidation with the app’s freshness requirement and define behavior on a cache error. |
| [Shards and replication](https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/Replication.html) | Read capacity, high availability, and key placement depend on engine and topology. Review client support for the chosen cluster mode and routing. |

### Cache product display data

**Design exercise** using fictional inputs.

Checkout serves product descriptions read frequently. A two-minute stale display is acceptable, but payment authorization must use current pricing.

Use cache-aside for product display. On a miss, fetch the authoritative record and populate a short-lived cache entry. After a product update, invalidate relevant entries after the authoritative commit. Re-read prices at checkout.

A TTL adds a time bound for a cached copy under normal behavior. Invalidation races can repopulate stale data. Add versioned entries or another explicit freshness control where staleness is costly.

A cache outage degrades display traffic to the database within a controlled fallback budget. Checkout still validates price and inventory through their owning services.

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| Cache hit ratio falls after a release | Check cache key normalization and TTL, evictions and memory pressure, and distribution across shards. Confirm source DB capacity before allowing unlimited misses. | [AWS guidance](https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/CacheMetrics.html) |
| Client reconnects repeatedly after a change | Check whether the endpoint matches cluster mode, TLS settings and client library, then examine network reachability and node events. | [AWS guidance](https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/Endpoints.html) |

## Videos and training

Use console and CLI recordings as viewing material. Check current AWS documentation for supported features and interface differences.

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS ElastiCache Tutorial \| Redis & Memcached Explained with Live Demo](https://www.youtube.com/watch?v=h-lTTtf3A98) | Cloud Guru | 2025-12 | Independent engine and deployment introduction. Review current Valkey support in the docs. |
| [ElastiCache Serverless: Simplified Cache Management](https://aws.amazon.com/video/watch/59093b0492c/) | Amazon Web Services | 2024-11 | ElastiCache Serverless deployment concepts. |
| [ElastiCache Redis & EC2 Configuration with Python \| Data Storage & Retrieval](https://www.youtube.com/watch?v=Q1WQqxwsIMk) | Digital Cloud Training | 2023-06 | Application connection and data retrieval using an EC2-based Python walkthrough. |
| [Optimize RDS Costs with ElastiCache](https://aws.amazon.com/video/watch/a661876a957/) | Amazon Web Services | 2024-11 | How to use caching to reduce recurring reads from RDS. |
| [Build AI Virtual Assistant with ElastiCache](https://aws.amazon.com/video/watch/f64994e1297/) | Amazon Web Services | 2024-11 | A project example that illustrates using ElastiCache in an application architecture. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| AWS CloudFormation | Review Engine, TransitEncryptionEnabled, AutomaticFailoverEnabled, and cluster sizing where applicable. Put TTL, invalidation ordering, and miss fallback in application tests. | [CloudFormation ElastiCache ReplicationGroup](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-elasticache-replicationgroup.html) |
| Terraform AWS provider | Review engine, node groups, failover and encryption for node-based deployments. Check the separate serverless resource model before choosing it. | [Terraform elasticache_replication_group](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/elasticache_replication_group) |
| AWS CLI and SDK | Inspect primary or configuration endpoint, failover and member topology. Review TLS and client support for topology changes separately. | [CLI describe-replication-groups](https://docs.aws.amazon.com/cli/latest/reference/elasticache/describe-replication-groups.html) · [Boto3 elasticache](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/elasticache.html) |
| CI/CD or operational review | Use fictional cache hits, misses, stale values and dependency errors to review TTL, invalidation and fallback. Estimate the origin impact of a cold cache. | [ElastiCache best practices](https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/BestPractices.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Cache failure, encryption and data ownership | Keep access on approved subnets and use supported authentication and encryption. Keep authorization records and the only durable copy of application data in the intended system of record. [ElastiCache security](https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/encryption.html) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Walk a cache-aside flow | Trace a hit, miss, invalidation, and fallback for the product page. |
| 2 | Choose safe cached fields | Decide which checkout queries may serve cached data. |
| 3 | Read hit and eviction evidence | Use sample hit ratio and eviction evidence to distinguish cache key churn from a memory limit. |

## Start-here bookmarks

- [User guide](https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/WhatIs.html) for the service model and setup requirements.
- [Engine and deployment choice](https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/WhatIs.html) before reviewing the worked design.
- [Cache hit ratio falls after a release](https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/CacheMetrics.html) for the first troubleshooting scenario.
