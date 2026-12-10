# Amazon Aurora

[Databases](README.md) · [Amazon RDS](amazon-rds.md) · [Amazon Aurora DSQL](amazon-aurora-dsql.md) · [Amazon CloudWatch](../management-governance/amazon-cloudwatch.md)

Amazon Aurora provides MySQL-compatible and PostgreSQL-compatible relational engines on Amazon RDS. Learn to route requests to a cluster writer or reader, choose provisioned or serverless capacity, and work through regional failover and cross-Region recovery. References reviewed December 10, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [Aurora overview](https://aws.amazon.com/rds/aurora/) · [Aurora User Guide](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/CHAP_AuroraOverview.html) · [Aurora FAQ](https://aws.amazon.com/rds/aurora/faqs/) | Review engine compatibility, cluster architecture, and cluster options. |
| [Getting started with Aurora](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/CHAP_GettingStartedAurora.html) · [RDS API reference](https://docs.aws.amazon.com/AmazonRDS/latest/APIReference/Welcome.html) | Trace cluster and instance configuration as a reading exercise. |
| [Aurora pricing](https://aws.amazon.com/rds/aurora/pricing/) · [Aurora endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/aurora.html) | Compare instance or serverless capacity, I/O, storage, backup, and global deployment charges and limits. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Cluster compute and storage](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Aurora.Overview.StorageReliability.html) | The writer and Aurora Replicas share the cluster volume. Keep a replica in another AZ when the availability target calls for a ready failover target. |
| [Cluster and reader endpoints](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Aurora.Overview.Endpoints.html) | The cluster endpoint follows the writer. The reader endpoint balances new connections across replicas where available. Pool design and read-after-write requirements influence query routing. |
| [Aurora Serverless v2 capacity](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-serverless-v2.how-it-works.html) · [Auto-pause](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-serverless-v2-auto-pause.html) | Choose a minimum and maximum capacity range, and verify engine-version support and incompatible features before assuming zero-capacity auto-pause. Account for resume time when the workload is latency sensitive. |
| [Global Database recovery](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-global-database-disaster-recovery.html) | A secondary Region serves local reads and can be promoted. Plan switchover or unplanned failover according to current health and replication lag. Document acceptable lost writes and client rerouting. |
| [Aurora PostgreSQL Limitless Database](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/limitless.html) | Treat sharding as an Aurora PostgreSQL architecture choice. Check query support and shard-key requirements before assuming an existing schema can move unchanged. |

### Scale the checkout ledger past its reporting peak

**Design exercise** using fictional inputs.

Orders and payment records still use the relational model from the RDS lesson. Reports peak at a different time from checkout writes. The team needs prompt regional failover and can tolerate a few seconds of lag on staff reports. An optional disaster recovery plan needs a secondary Region.

| Request or event | Design choice and result |
| --- | --- |
| Write a new order | Send the transaction through the cluster writer endpoint. Confirmations that require a fresh read use the same writer path. |
| Query historical reports | Use read-only credentials and the reader endpoint to reach a replica. Review replica lag and connection reuse before assuming balanced reports. |
| Lose the writer AZ | Select a replica in a second AZ as an appropriate promotion target. The app retries transient connection failures with bounded backoff and reopens writer connections. |
| Compare capacity models | Model sustained writes and spiky reading separately. Provisioned capacity can suit a steady load. Serverless v2 can adapt to variable load within configured bounds. Check projected ACU time and I/O in the cost model. |
| Lose the primary Region | Give a global secondary a recovery role if the regional outage requirement justifies it. On paper, compare a planned switchover to an unplanned failover with an explicit data-loss budget. |

[Endpoint routing](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Aurora.Overview.Endpoints.html) · [Aurora high availability](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Concepts.AuroraHighAvailability.html) · [Global Database recovery](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-global-database-disaster-recovery.html)

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| A write returns a read-only error | Verify the application’s connection target and whether pool connections survived a failover. Confirm writer role and DNS resolution before changing SQL or credentials. | [Aurora endpoint types](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Aurora.Overview.Endpoints.html) |
| Reporting queries slow checkout | Compare DB load, wait events, connection counts, and read replica capacity. Check which endpoint and instances actually receive the queries. | [RDS and Aurora monitoring](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/MonitoringOverview.html) |
| Serverless capacity stays at its ceiling | Check capacity metrics, load, and configured maximum. Look for spikes in connections, slow statements, or I/O before raising the maximum. | [Aurora Serverless v2 capacity](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-serverless-v2.how-it-works.html) |
| A writer has changed but checkout still sees connection errors | Compare the cluster writer role with the hostname used by the pool. Inspect DNS caching, stale sockets and client retry behavior before changing the topology. | [Aurora high availability](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Concepts.AuroraHighAvailability.html) |

## Videos and training

Use console and CLI recordings as viewing material. Check current AWS documentation for supported features and interface differences.

### Foundations

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Amazon Aurora Tutorial](https://www.youtube.com/watch?v=PjjvXVpTVgI) | Stephane Maarek | 2020-01 | Independent overview of cluster setup and configuration. |
| [Amazon Aurora Writer, Reader and Failover](https://www.youtube.com/watch?v=59HlNttVY5k) | AWSLearn (by Girish Mukim) | 2021-04 | Writer, reader and failover behavior in a short walkthrough. |

### Topic deep dives

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [How to Configure Your Amazon Aurora Database Cluster for Failover](https://www.youtube.com/watch?v=erEBSsEXGBU) | Amazon Web Services | 2017-09 | Replica placement and the supported failover workflow. |
| [Aurora Serverless V2: Simplify Database Management](https://aws.amazon.com/video/watch/0a660baa87a/) | Amazon Web Services | 2024-11 | Serverless v2 capacity and workload fit. |
| [Aurora Cost Optimization Best Practices](https://aws.amazon.com/video/watch/0518f6c90ca/) | Amazon Web Services | 2024-11 | Aurora cost model and cost optimization decisions. |
| [Aurora Global Database: Multi-Region Replication](https://aws.amazon.com/video/watch/653d857f7fa/) | Amazon Web Services | 2024-11 | Global Database replication and secondary Region design. |
| [Aurora MySQL Upgrade with Blue/Green Deployments](https://aws.amazon.com/video/watch/1757709a91b/) | Amazon Web Services | 2024-11 | Blue/Green deployment workflow for supported Aurora MySQL upgrades. |

### Architecture and project walkthroughs

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Aurora HA DR Global Resilience Patterns](https://aws.amazon.com/video/watch/2028d1e817e/) | Amazon Web Services | 2024-11 | High availability and disaster recovery patterns, including the trade-offs of regional and multi-Region choices. |
| [Hyperscaling Databases with Amazon Aurora](https://aws.amazon.com/video/watch/6371f37746c/) | Amazon Web Services | 2024-11 | Architecture decisions behind scaling relational workloads. |
| [AWS RDS Aurora Tutorial](https://www.youtube.com/watch?v=wzXcatDH7MI) | Cloud Guru Amit | 2024-07 | Independent configuration and connectivity walkthrough. |
| [Aurora PostgreSQL Blue/Green Deployment](https://www.youtube.com/watch?v=tNQbrvomFUA) | Yann Allandit | 2024-02 | Trace a PostgreSQL Blue/Green deployment, then compare replication and switchover criteria with current Aurora documentation. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| AWS CloudFormation | Review the cluster and compute instances together. Check the writer and reader endpoints consumed by the app, instance placement, `ServerlessV2ScalingConfiguration`, and backup retention. Examine the template’s replacement rules before applying an update to persistent data. Use the project walkthroughs to follow client routing and cutover decisions on paper. | [CloudFormation DBCluster](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-rds-dbcluster.html) · [CloudFormation DBInstance](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-rds-dbinstance.html) |
| Terraform AWS provider | Review cluster and instance ownership, engine family, backup retention and scaling. Review replacement and deletion behavior before promotion. | [Terraform rds_cluster](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/rds_cluster) |
| AWS CLI and SDK | Read writer and reader endpoint names, member roles and status. Check application DNS and connection pooling separately after failover. | [CLI describe-db-clusters](https://docs.aws.amazon.com/cli/latest/reference/rds/describe-db-clusters.html) · [Boto3 rds](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/rds.html) |
| CI/CD or operational review | Exercise fictional writer failure and client reconnection. Review separate acceptance criteria for replica lag, role change and checkout availability. | [Aurora high availability](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Concepts.AuroraHighAvailability.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Network and key boundaries | Keep cluster networking private, restrict database ports to approved clients, and require supported TLS. Manage access to encryption keys and secrets with separate operational roles. [Aurora security](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/UsingWithRDS.html) |
| Failover and recovery ownership | Define ownership for failover, DNS, application retries, and recovery validation. Compare backup recovery, cluster failover, and remote promotion separately, then measure each against RTO and RPO in the design. [Aurora high availability](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Concepts.AuroraHighAvailability.html) |
| Capacity, cost and upgrade compatibility | Review storage and I/O costs using the workload’s actual reporting pattern. Validate supported engine versions and recovery options before changing a persistent cluster. [Aurora pricing](https://aws.amazon.com/rds/aurora/pricing/) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Map checkout and reporting reads | Trace a checkout write and a historical report to the appropriate endpoints and explain why a fresh order lookup can remain on the writer. |
| 2 | Compare compute capacity models | Compare provisioned capacity with a serverless capacity range using a fictional traffic curve. |
| 3 | Plan local and Regional recovery | Explain the client behavior after a writer failure, then write a separate recovery outline for a regional outage. |

## Start-here bookmarks

- [Aurora cluster and storage architecture](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Aurora.Overview.StorageReliability.html) to understand the shared volume.
- [Aurora endpoints](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Aurora.Overview.Endpoints.html) for the routing exercise.
- [Aurora Global Database recovery](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-global-database-disaster-recovery.html) for the second-Region design.
