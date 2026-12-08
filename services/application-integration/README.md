# Application Integration

[All categories](../../README.md#categories) · [Learning roadmap](../../ROADMAP.md)

Start with [EventBridge](amazon-eventbridge.md), [SQS](amazon-sqs.md), [Step Functions](aws-step-functions.md), and [SNS](amazon-sns.md). Their fictional checkout extends the [Databases example](../databases/README.md) from a committed order to a confirmed fulfillment and two independent notifications.

```mermaid
flowchart LR
    Ledger["RDS order and outbox"] -->|OrderAccepted| Bus["EventBridge"]
    Bus --> Work["SQS fulfillment queue"]
    Work --> Starter["Lambda starts workflow"]
    Starter --> Fulfill["Step Functions"]
    Fulfill -->|OrderFulfilled via event relay| Bus
    Bus --> Notify["SNS topic"]
    Notify --> Customer["Customer communications queue"]
    Notify --> Finance["Finance queue"]
```

## Services

Service names link to lessons as they are published. **Existing customers only** marks restricted onboarding. See the [AWS lifecycle sources](../../README.md#aws-sources) for details.

| S. No. | Service name | Description |
| ---: | --- | --- |
| 1 | [Amazon AppFlow](amazon-appflow.md) | Moves data between software-as-a-service applications and AWS destinations through configured flows. |
| 2 | [Amazon EventBridge](amazon-eventbridge.md) | Routes events from applications and AWS services to configured targets using event rules. |
| 3 | [Amazon Managed Workflows for Apache Airflow (MWAA)](amazon-mwaa.md) | Hosts Apache Airflow environments for scheduling and monitoring dependency-based workflows. |
| 4 | [Amazon MQ](amazon-mq.md) | Runs managed ActiveMQ or RabbitMQ brokers for applications that use standard messaging protocols. |
| 5 | [Amazon Simple Notification Service (SNS)](amazon-sns.md) | Publishes messages to subscribers through topics, including queues, functions, and notification endpoints. |
| 6 | [Amazon Simple Queue Service (SQS)](amazon-sqs.md) | Buffers messages in queues so producers and consumers can run independently. |
| 7 | [Amazon Simple Workflow Service (SWF)](amazon-swf.md) | Coordinates distributed tasks and tracks the state of long-running workflows. |
| 8 | [AWS B2B Data Interchange](aws-b2b-data-interchange.md) | Transforms electronic data interchange documents used in business-to-business transactions. |
| 9 | [AWS Step Functions](aws-step-functions.md) | Orchestrates AWS services and application steps with state machines, retries, and branching. |
