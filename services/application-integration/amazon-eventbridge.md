# Amazon EventBridge

[Application Integration](README.md) · [Amazon SQS](amazon-sqs.md) · [Amazon SNS](amazon-sns.md) · [AWS Step Functions](aws-step-functions.md) · [Amazon RDS](../databases/amazon-rds.md)

Amazon EventBridge routes events according to their content. Learn to design a stable event envelope, choose between an event bus, Pipes, and Scheduler, and diagnose unmatched events and failed target deliveries. References reviewed December 8, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [EventBridge overview](https://aws.amazon.com/eventbridge/) · [User Guide](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-what-is.html) · [FAQ](https://aws.amazon.com/eventbridge/faqs/) | Review event sources, event buses, rules, Pipes, and Scheduler. |
| [Getting started with EventBridge](https://docs.aws.amazon.com/eventbridge/latest/userguide/event-bus-rule-get-started.html) | Follow the rule-and-target workflow as a reading exercise. |
| [Pricing](https://aws.amazon.com/eventbridge/pricing/) · [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/ev.html) | Model event and target volume, archive and replay, and the features used by the design. |
| [API reference](https://docs.aws.amazon.com/eventbridge/latest/APIReference/Welcome.html) · [CLI reference](https://docs.aws.amazon.com/cli/latest/reference/events/) | Review publish results and rule and target properties. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Event buses and rules](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-event-bus.html) · [Event patterns](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-event-patterns.html) | Events arrive on a bus. Each enabled matching rule can send the event to its targets. Check exact field names, nesting, string case, and how absent fields are handled. |
| [Pipes](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-pipes.html) · [Scheduler](https://docs.aws.amazon.com/scheduler/latest/UserGuide/what-is-scheduler.html) | Use a supported Pipe for a source-to-target path with optional filtering and enrichment. Use Scheduler for a one-time or recurring target invocation. Use a bus when different routing rules should react to the same event. |
| [Retry policy](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-rule-retry-policy.html) · [Target dead-letter queue](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-rule-dlq.html) | Target retries and a target DLQ cover failed delivery to the target. The destination's processing outcome and retries belong to that consumer. |
| [Archive and replay](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-archive.html) · [Replay tutorial](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-tutorial-archive-replay.html) | Replay sends archived events back to their source bus. Plan the scope and validate consumer idempotency before replaying, including when the original event was processed successfully. |
| [PutEvents](https://docs.aws.amazon.com/eventbridge/latest/APIReference/API_PutEvents.html) · [Transactional outbox pattern](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/transactional-outbox.html) | Look at per-entry publishing results. A relay can retry an accepted event if its result was lost, so keep a stable application event ID across attempts. |

### Route the accepted checkout order

**Design exercise** using fictional inputs.

Checkout records an order and payment authorization reference in the relational ledger. In the same transaction, it inserts an outbox record for `OrderAccepted`. A relay publishes the record to a custom bus. It marks the outbox entry sent after a successful per-entry result. A retry after a lost response can create another EventBridge envelope for the same business event.

```json
{
  "source": "example.checkout",
  "detail-type": "OrderAccepted",
  "detail": {
    "eventId": "evt-104-accepted-v1",
    "orderId": "order-104",
    "schemaVersion": 1
  }
}
```

| Rule pattern | Target | Expected result |
| --- | --- | --- |
| `source` is `example.checkout`, `detail-type` is `OrderAccepted`, and `detail.schemaVersion` is `1` | Fulfillment SQS queue | The consumer can start the fulfillment workflow. It keys its work by the stable application event ID or order and operation. |
| `source` is `example.fulfillment` and `detail-type` is `OrderFulfilled` | Notifications SNS topic | The SNS lesson shows how subscribers receive the confirmed fulfillment event. |
| The first rule receives a second envelope containing `evt-104-accepted-v1` | Fulfillment SQS queue | The event still matches. The consumer checks the existing processing record before attempting the same business action. |

The accepted-order rule uses this pattern:

```json
{
  "source": ["example.checkout"],
  "detail-type": ["OrderAccepted"],
  "detail": {
    "schemaVersion": [1]
  }
}
```

A version 2 event remains unmatched by this rule until consumers agree to support it. The SNS target receives the full fulfillment event in this design. [SNS topic as a rule target](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-custom-bus-target-sns.html)

A bus keeps producer and consumer changes independent, at the cost of a schema and failure contract that teams must maintain. Publish the stable ID and agreed version. Use a separate target DLQ for failures delivering the matching event to SQS. A message that reached SQS and fails processing follows the consumer queue's redrive policy. [Rule target permissions](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-use-resource-based.html) · [Target DLQs](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-rule-dlq.html)

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| Published event misses the rule | Check the bus, Region, publishing result, enabled rule and actual envelope. Compare the field names and nesting with the rule. Read the event-pattern test API as a reference. | [TestEventPattern](https://docs.aws.amazon.com/eventbridge/latest/APIReference/API_TestEventPattern.html) |
| Rule matches but the SQS target gets nothing | Check target invocation metrics and the EventBridge target DLQ. Verify the queue resource policy and applicable KMS permissions before changing the event pattern. | [EventBridge CloudWatch metrics](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-monitoring.html) |
| An archive replay repeats a business action | Compare the stable application `eventId` on the original event and replay. The routing envelope and replay metadata serve different purposes. Check that the target handles repeated input and that the replay covers only the intended time window and rules. | [Replay archived events](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-replay-archived-event.html) |

## Videos and training

Use public recordings as viewing material. Check the current AWS documentation for supported options and interface details.

### Foundations

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [How To Get Started With Amazon EventBridge](https://www.youtube.com/watch?v=ea9SCYDJIm4) | Amazon Web Services | 2020-02 | Independent getting-started walkthrough of event buses and rules. |
| [Introduction to Amazon EventBridge](https://www.youtube.com/watch?v=LIqqp99kixI) | Master AWS with Yan | 2022-07 | Service orientation and the relationship between events, rules and targets. |

### Topic deep dives

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [How can I create a custom event pattern for an EventBridge rule?](https://www.youtube.com/watch?v=MxFaPxvERMw) | Amazon Web Services | 2022-08 | Construct and test a custom event pattern. |
| [AWS re:Invent 2024 - Integrating applications with Amazon EventBridge Pipes (API218)](https://www.youtube.com/watch?v=FxMVkdBumfE) | AWS Events | 2024-12 | Source-to-target integration with EventBridge Pipes. |
| [How to Trigger an Event at a Specific Time with Amazon EventBridge Scheduler](https://www.youtube.com/watch?v=-WyNf_8Ke4E) | Be A Better Dev | 2022-12 | Choose EventBridge Scheduler for time-based invocations. |
| [Advanced EventBridge Patterns for Serverless Architecture](https://aws.amazon.com/video/watch/7041ab8ec0e/) | Amazon Web Services | 2024-11 | Advanced EventBridge design patterns and when they fit. |
| [Amazon EventBridge: Simplifying Event-Driven Applications](https://aws.amazon.com/video/watch/26422c76540/) | Amazon Web Services | 2024-11 | Service capabilities and event-driven application choices. |

### Architecture and project walkthroughs

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Building Event-Driven Applications with EventBridge](https://aws.amazon.com/video/watch/72d88daae62/) | Amazon Web Services | 2024-11 | Architecture patterns for event-driven applications. |
| [Designing Event-Driven Integrations with EventBridge](https://aws.amazon.com/video/watch/a1067db98e4/) | Amazon Web Services | 2024-11 | Design integrations around event ownership and routing. |
| [Exploring EventBridge: A Complete Guide (AWS) with Hands-on Demo](https://www.youtube.com/watch?v=hWA7zNZCPM0) | evidhai | 2024-01 | Independent hands-on EventBridge walkthrough. |

### Additional walkthroughs

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS EventBridge Pipes Explained: The Glue Your AWS Architecture Was Missing](https://www.youtube.com/watch?v=rhQviqhoQ5Q) | System Design Lab | 2026-04 | Trace a pipe from the source through filtering and enrichment to the target. Identify which failures should be observable in each hop. |
| [🆕 Amazon EventBridge Pipes: Enrichment and filter of events Demo with AWS SAM](https://www.youtube.com/watch?v=Txlv8H7c8wA) | FooBar Serverless | 2023-02 | Compare the infrastructure declaration with a sample event to see which records match and how enrichment modifies them. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| AWS CloudFormation | Review the rule's `EventBusName`, `EventPattern`, and targets as a unit with the target retry policy and DLQ. Scope the SQS queue policy to the rule ARN where supported. Use public event fixtures to check which rules match each schema version before changing the producer. | [CloudFormation EventBridge Rule](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-events-rule.html) · [CloudFormation EventBridge Pipe](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-pipes-pipe.html) |
| Terraform AWS provider | Review event pattern, rule state and targets separately. Test synthetic accepted and rejected events before promotion. | [Terraform cloudwatch_event_rule](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/cloudwatch_event_rule) |
| AWS CLI and SDK | Check rule state, pattern and event bus. Review target and permission details separately when a matching event is not delivered. | [CLI describe-rule](https://docs.aws.amazon.com/cli/latest/reference/events/describe-rule.html) · [Boto3 events](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/events.html) |
| CI/CD or operational review | Use the worked example to define the expected result and the evidence required before approving a configuration change. Review the rollback or handoff where applicable. | [CloudFormation EventBridge Rule](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-events-rule.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Security and operational ownership | The producer team owns the event schema and retry behavior. Rule owners maintain intended routing and delivery alerts, and consumer teams maintain processing recovery and idempotency. Limit bus publishing, target access, and archive replay permissions. Keep personal and payment data out of a broadly routed event. [EventBridge security](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-security.html) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Read and map the core concepts | Decide whether a business event, queue-to-service path, or timed job needs a bus, Pipe, or Scheduler. |
| 2 | Work through the example | Trace the accepted, rejected, and fulfilled event fixtures through both rules. |
| 3 | Check operational evidence | Explain how the outbox relay, target DLQ, consumer DLQ, and replay change the investigation. |

## Start-here bookmarks

- [Event patterns](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-event-patterns.html) for routing rules.
- [Transactional outbox](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/transactional-outbox.html) for the publishing gap.
- [Target DLQs](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-rule-dlq.html) for target delivery recovery.
