# Amazon MQ

[Application Integration](README.md) · [Amazon Simple Queue Service (SQS)](amazon-sqs.md) · [Amazon Simple Notification Service (SNS)](amazon-sns.md) · [Amazon VPC](../networking-content-delivery/amazon-vpc.md)

Amazon MQ hosts managed message brokers for Apache ActiveMQ and RabbitMQ. Decide when a standard protocol or broker feature matters, then plan a migration that tolerates broker failover and message redelivery. References reviewed December 8, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [Product overview](https://aws.amazon.com/amazon-mq/) | Check supported use cases and the service scope. |
| [Developer Guide](https://docs.aws.amazon.com/amazon-mq/latest/developer-guide/) · [Official FAQ](https://aws.amazon.com/amazon-mq/faqs/) | Read the core workflow and common configuration questions. |
| [Pricing](https://aws.amazon.com/amazon-mq/pricing/) · [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/amazon-mq.html) | Check billable usage dimensions and environment-specific limits. |
| [API reference](https://docs.aws.amazon.com/amazon-mq/latest/api-reference/welcome.html) · [Getting-started reference](https://docs.aws.amazon.com/amazon-mq/latest/developer-guide/getting-started-rabbitmq.html) | Review the resource model and workflow using the fictional scenario. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Broker and protocol choice](https://docs.aws.amazon.com/amazon-mq/latest/developer-guide/) | Match the expected wire protocol, client library, broker engine, routing model and operational needs. Check supported engine versions and features rather than assuming self-managed settings transfer intact. |
| [Deployment topology](https://docs.aws.amazon.com/amazon-mq/latest/developer-guide/rabbitmq-broker-architecture.html) | Compare RabbitMQ deployment options and appropriate queue types. ActiveMQ has its own single-instance and active/standby deployment choices. |
| [Durability and recovery](https://docs.aws.amazon.com/amazon-mq/latest/developer-guide/best-practices-broker-setup.html) | Choose durable queues, a supported confirmation and acknowledgement policy, and client reconnection behavior. Account for redelivery during failures. |

### Move a fictional supplier's RabbitMQ integration

**Design exercise** using fictional inputs.

A supplier uses AMQP with named exchanges and routing keys. It needs to keep its client library and handle transient connection loss without dropping deliveries.

Retain the supported RabbitMQ routing contract and use a broker topology that satisfies the availability objective. Compare queue types and placement. Use a publisher confirm policy, stable shipment IDs and consumer acknowledgements after durable handling.

Keeping the protocol reduces application changes while preserving broker capacity and lifecycle work. Replacing the broker with a cloud-native queue could remove some operations but require client, routing and delivery changes.

If a worker commits a shipment update and disconnects before its acknowledgement, the broker can redeliver. The worker uses the same shipment ID and returns the existing result.

## Development and troubleshooting tools

| Symptom | First checks |
| --- | --- |
| Messages publish but the consumer stays idle | Check the virtual host, exchange, routing key, binding and queue, then verify connection and receive permissions and queue depth. Confirm what a positive publisher result proves for the selected publish mode. [AWS guidance](https://docs.aws.amazon.com/amazon-mq/latest/developer-guide/rabbitmq-on-amazon-mq.html) |
| Broker failover leaves connections unavailable | Confirm broker state, client recovery and reconnect backoff, DNS and TLS. Check queue replication and engine-specific failover behavior before inferring message loss. [AWS guidance](https://docs.aws.amazon.com/amazon-mq/latest/developer-guide/rabbitmq-broker-architecture.html) |

## Videos and training

Use public recordings as viewing material. Check the current AWS documentation for supported options and interface details.

| Video | Creator | What to watch for |
| --- | --- | --- |
| [AWS re:Invent Launchpad 2017 - Announcement: Amazon MQ](https://www.youtube.com/watch?v=K7z0rYtTqgc) | Amazon Web Services | Historical service launch and rationale for a managed broker. Use current docs for engine and deployment options. |
| [Amazon MQ Demo - AWS](https://www.youtube.com/watch?v=ibvCmegX0Io) | Amazon Web Services | AWS broker demonstration and configuration choices. |
| [How to Create AWS MQ User \| Amazon MQ RabbitMQ Tutorial, AWS Amazon MQ User Setup Step-by-Step](https://www.youtube.com/watch?v=29YjQtCd0cc) | aryan computer | Independent RabbitMQ user and broker administration walkthrough. |
| [AWS on Air 2020: AWS What’s Next ft. Amazon MQ for RabbitMQ](https://www.youtube.com/watch?v=bipwQa8shqk) | AWS Events | RabbitMQ launch context and how broker workloads fit. |
| [AWS re:Invent 2020: Application migration & hybrid cloud with RabbitMQ](https://www.youtube.com/watch?v=swhjsFalvLg) | AWS Events | Application migration and hybrid messaging patterns with RabbitMQ. |

## DevOps and infrastructure as code

Review EngineType, EngineVersion, DeploymentMode, SubnetIds and PubliclyAccessible. Keep credentials out of templates and plan queue creation, bindings and client settings as separate rollout steps. [CloudFormation Amazon MQ Broker](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-amazonmq-broker.html)

## Security and enterprise architecture

Use private access as required, limit broker and application permissions, grant TLS client access intentionally and assign ownership for broker alarms, maintenance and dead-letter recovery. [Amazon MQ security](https://docs.aws.amazon.com/amazon-mq/latest/developer-guide/security.html)

## Study plan

| Session | Outcome |
| --- | --- |
| 1 | Trace a published AMQP message through exchange, binding and queue. |
| 2 | Explain the outcome of a broker disconnect before a consumer acknowledgement. |
| 3 | Compare the protocol-preserving design with a move to SQS and SNS. |

## Start-here bookmarks

- [Developer Guide](https://docs.aws.amazon.com/amazon-mq/latest/developer-guide/) for supported configurations.
- [Broker and protocol choice](https://docs.aws.amazon.com/amazon-mq/latest/developer-guide/) before reviewing the worked design.
- [Messages publish but the consumer stays idle](https://docs.aws.amazon.com/amazon-mq/latest/developer-guide/rabbitmq-on-amazon-mq.html) for the sample diagnostic.
