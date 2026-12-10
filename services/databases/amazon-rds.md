# Amazon Relational Database Service (RDS)

[Databases](README.md) · [Amazon Aurora](amazon-aurora.md) · [Amazon DynamoDB](amazon-dynamodb.md) · [Amazon VPC](../networking-content-delivery/amazon-vpc.md) · [Amazon CloudWatch](../management-governance/amazon-cloudwatch.md)

Amazon RDS provides managed relational database engines. This lesson uses RDS for PostgreSQL to choose a deployment topology, bound the amount of data lost after a mistake, and distinguish a database problem from an application connection problem. References reviewed December 10, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [Amazon RDS overview](https://aws.amazon.com/rds/) · [RDS User Guide](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Welcome.html) · [RDS FAQ](https://aws.amazon.com/rds/faqs/) | Compare engines, backups, availability, and operating responsibilities. |
| [Getting started with Amazon RDS](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/CHAP_GettingStarted.html) | Read the VPC, DB instance, and connection example. |
| [RDS pricing](https://aws.amazon.com/rds/pricing/) · [RDS endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/rds-service.html) | Check engine, Region, instance, storage, backup, and quota assumptions before estimating cost. |
| [RDS API reference](https://docs.aws.amazon.com/AmazonRDS/latest/APIReference/Welcome.html) · [AWS CLI RDS reference](https://docs.aws.amazon.com/cli/latest/reference/rds/) | Identify operations and supported parameters for DB instances, backups, and restores. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Engine and version support](https://docs.aws.amazon.com/AmazonRDS/latest/gettingstartedguide/concepts.html) | Choose an engine for extension, SQL, driver, and licensing requirements. Check versions supported in the intended Region and plan maintenance before support deadlines. |
| [Multi-AZ deployments](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.MultiAZ.html) · [Read replicas](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_ReadRepl.html) | A Multi-AZ DB instance uses a standby for failover. A supported Multi-AZ DB cluster also provides readable instances. An asynchronous read replica can offload suitable reads, with lag and separate promotion considerations. |
| [Automated backups and snapshots](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_WorkingWithAutomatedBackups.html) · [Point-in-time restore](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_PIT.html) | Availability and recovery address different failures. A point-in-time restore creates a new database. Validate the latest restorable time, restored data, and connection cutover. |
| [RDS Proxy](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/rds-proxy.html) · [RDS monitoring](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/MonitoringOverview.html) | Connection pooling can reduce bursts of new database sessions. Review pinning and proxy limits. Pair database load and wait evidence with application latency and errors. |

### Checkout orders and payment records

**Design exercise** using fictional inputs.

The checkout service must keep a unique order per checkout request and preserve its corresponding payment authorization reference. It must tolerate one AZ failure and the team has a fictional 15-minute recovery point objective (RPO) for a bad data change. A payment provider and the database have independent transaction boundaries.

| Decision | Design and expected result |
| --- | --- |
| Write integrity | Give the order a unique checkout request ID and give its payment record a foreign key to the order. In one PostgreSQL transaction, insert the order and the local payment record. A failed insert rolls back both. On a retry, reconcile with the existing request ID and payment-provider idempotency record before doing further work. |
| Availability | Put the DB instance in a private DB subnet group spanning AZs and choose a Multi-AZ DB instance. The app uses the RDS endpoint and handles reconnections during failover. Budget for standby capacity and expect some interruption to sessions. |
| Read load | If reporting grows, consider a read replica for lag-tolerant reports. Fetch a just-committed order on the primary when the query must reflect the write. |
| Bad data change | At 14:12 UTC a fictional deployment modifies order status incorrectly. Restore a new instance to an available point just before the change. Validate rows and reconcile valid updates after that point before switching the app. A restore point 12 minutes before the incident fits the fictional 15-minute RPO, but recovery time includes restoring, validating, and switching endpoints. |

[PostgreSQL constraints](https://www.postgresql.org/docs/current/ddl-constraints.html) · [Multi-AZ failover](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.MultiAZ.Failover.html) · [RDS restore workflow](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_PIT.html)

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| Checkout waits for a database connection | Check DNS resolution, routing, and the security-group rule to the database port. If TCP succeeds, check certificate trust, database credentials, role privileges, and the connection pool separately. | [RDS connectivity troubleshooting](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_ConnectToInstance.Troubleshooting.html) |
| CPU is flat yet checkout latency rises | Check connection count, storage latency, database load, and waits. A lock wait may point to a long transaction. Storage pressure and a poor query plan call for different investigation. | [CloudWatch Database Insights](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/Database-Insights.html) |
| An order appears to be missing from reports | Compare the writer and replica endpoints and check ReplicaLag and write timestamps before suspecting a lost transaction. Confirm that the report is allowed to lag. | [Read replicas](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_ReadRepl.html) |
| A Blue/Green switchover check fails while the target is healthy | Inspect replication state, database load and long-running transactions. Compare the switchover requirements for the selected engine before retrying. | [RDS Blue/Green deployments](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/blue-green-deployments.html) |

## Videos and training

Use console and CLI recordings as viewing material. Check current AWS documentation for supported features and interface differences.

### Foundations

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Amazon/AWS RDS Tutorial for Beginners \| Setup, Security, Backup & Connect with EC2](https://www.youtube.com/watch?v=yVVBpCddG40) | DheerajTechInsight | 2025-11 | Independent instance, networking, and backup basics. |
| [Introduction to Amazon RDS Multi-AZ deployments \| Amazon Web Services](https://www.youtube.com/watch?v=_MROZtLtCcA) | Amazon Web Services | 2023-01 | Multi-AZ deployment types and high-availability choices. |

### Topic deep dives

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [How to Configure Your Amazon RDS Database Instance for High Availability](https://www.youtube.com/watch?v=uiiS1h4PSI8) | Amazon Web Services | 2017-09 | Inspect a DB instance failover configuration. Pair it with current deployment-type documentation. |
| [How do I restore data from an Amazon RDS database snapshot?](https://www.youtube.com/watch?v=vJQ5Q3LOQOw) | Amazon Web Services | 2021-03 | Snapshot restore walkthrough. Compare separately with point-in-time restore. |
| [Centralized Authorization with IAM Authentication and RDS Proxy](https://www.youtube.com/watch?v=CdtLwsIGKfg) | Amazon Web Services | 2021-07 | RDS Proxy, IAM authentication, and the application connection path. |
| [How do I troubleshoot PostgreSQL performance problems on Amazon RDS or Aurora?](https://www.youtube.com/watch?v=URV5hiGHUE4) | Amazon Web Services | 2026-10 | PostgreSQL performance triage in RDS and Aurora. |
| [Analyze RDS Postgres logs using CloudWatch Logs Insights \| Amazon Web Services](https://www.youtube.com/watch?v=mD9RKq-J478) | Amazon Web Services | 2022-12 | Using CloudWatch Logs Insights to examine PostgreSQL logs. |
| [Amazon RDS Performance Monitoring and Diagnostics](https://aws.amazon.com/video/watch/151f7faf1b5/) | Amazon Web Services | 2024-11 | Observability and diagnostic concepts. Use current CloudWatch Database Insights documentation for the interface. |

### Architecture and project walkthroughs

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Day 8 - Amazon RDS Tutorial [Complete Hands ON!]](https://www.youtube.com/watch?v=2kMGY-SZMGA) | Cloud Champ | 2024-09 | Independent RDS setup walkthrough and connection checkpoints. |
| [Optimize RDS Costs with ElastiCache](https://aws.amazon.com/video/watch/a661876a957/) | Amazon Web Services | 2024-11 | Explore where caching can reduce repeated relational reads. |
| [02 - AWS \|\| RDS - Blue Green Deployment \|\| Real-World Project](https://www.youtube.com/watch?v=H7S6y4g4joY) | The CloudLearn | 2026-05 | Use the Blue/Green project to trace pre-cutover checks, switchover and client validation. Check current engine support and switchover constraints. |

Some diagnostic videos use the former Performance Insights console terminology. Use [CloudWatch Database Insights](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/Database-Insights.html) and the RDS guide for the current workflow.

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| AWS CloudFormation | In a reviewed DB instance change, inspect `DBSubnetGroupName`, `VPCSecurityGroups`, `MultiAZ`, `BackupRetentionPeriod`, and the update behavior for any stateful property. Check whether the change requires replacement. Define a safe snapshot or retention policy and rehearse the app connection change on paper. Use a separate application role and keep secret values out of parameters and outputs. | [CloudFormation RDS DBInstance](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-rds-dbinstance.html) · [DeletionPolicy](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-attribute-deletionpolicy.html) |
| Terraform AWS provider | Review engine, subnet group, backup retention and Multi-AZ settings. Evaluate replacement behavior and the restore timeline before applying a stateful change. | [Terraform db_instance](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/db_instance) |
| AWS CLI and SDK | Read instance state, endpoints, networking and pending modifications. Check connection waits and application transactions independently of instance CPU. | [CLI describe-db-instances](https://docs.aws.amazon.com/cli/latest/reference/rds/describe-db-instances.html) · [Boto3 rds](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/rds.html) |
| CI/CD or operational review | Rehearse a fictional cutover with replication and database checks, a client reconnection test and an explicit hold decision. Treat rollback as a separate data and routing plan. | [RDS Blue/Green deployments](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/blue-green-deployments.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Network, database and application responsibilities | The platform team owns private routing, DB subnet groups, key policies, certificates, patch windows, and backups. App owners control schemas, SQL privileges, connection pools, and transient error handling. Audit DB roles alongside IAM permissions for RDS management operations. [RDS security](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/UsingWithRDS.html) |
| Availability and recovery objectives | Define availability, RPO, and recovery time objective (RTO) separately. Treat a standby switch, data restore, and cross-Region recovery as different runbooks with different evidence. [RDS working with backups](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/CHAP_CommonTasks.BackupRestore.html) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Trace order writes | Draw the order and payment relationship. Trace a failed insert and a duplicate request. |
| 2 | Choose Availability Zone topology | Choose a Multi-AZ topology and mark which endpoint serves each read. |
| 3 | Review restore and cutover | Walk the restore timeline and explain where data reconciliation and application cutover fit. |
| 4 | Triage connection or query latency | Use the symptom table to distinguish a blocked network path, authentication failure, replica lag, and a database wait. |

## Start-here bookmarks

- [RDS FAQ](https://aws.amazon.com/rds/faqs/) for engine and topology choices.
- [Multi-AZ deployments](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.MultiAZ.html) for failover and read capacity distinctions.
- [Point-in-time restore](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_PIT.html) for the checkout recovery exercise.
