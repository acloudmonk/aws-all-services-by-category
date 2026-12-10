# Amazon Simple Notification Service (SNS)

[Application Integration](README.md) · [Amazon EventBridge](amazon-eventbridge.md) · [Amazon SQS](amazon-sqs.md) · [AWS Step Functions](aws-step-functions.md) · [AWS IAM](../security-identity-compliance/aws-iam.md)

Amazon SNS delivers a published message to matching subscriptions. Learn to design fan-out with separate consumers, choose between topic types, and trace filtering, permissions, and delivery failures for a specific subscriber. References reviewed December 8, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [SNS overview](https://aws.amazon.com/sns/) · [Developer Guide](https://docs.aws.amazon.com/sns/latest/dg/welcome.html) · [FAQ](https://aws.amazon.com/sns/faqs/) | Compare topic types, subscription protocols, and message delivery behavior. |
| [Getting started](https://docs.aws.amazon.com/sns/latest/dg/sns-getting-started.html) | Read the publish and subscribe workflow. |
| [Pricing](https://aws.amazon.com/sns/pricing/) · [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/sns.html) | Review publishes, delivery, filtering and payload demand, and quotas for the required topic type. |
| [API reference](https://docs.aws.amazon.com/sns/latest/api/Welcome.html) · [CLI reference](https://docs.aws.amazon.com/cli/latest/reference/sns/) | Check topic and subscription attributes and the publish contract. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [SNS and SQS fan-out](https://docs.aws.amazon.com/sns/latest/dg/sns-sqs-as-subscriber.html) | A topic sends a copy to each eligible subscription. An SQS queue gives each team its own backlog, rate and retry controls. |
| [Subscription filtering](https://docs.aws.amazon.com/sns/latest/dg/sns-message-filtering.html) · [Raw delivery](https://docs.aws.amazon.com/sns/latest/dg/sns-large-payload-raw-message-delivery.html) | Decide whether the subscription tests message attributes or the JSON message body, and verify the exact field and type. Choose the SNS envelope or raw delivery deliberately. Filters route messages and preserve the original message content. |
| [FIFO topics](https://docs.aws.amazon.com/sns/latest/dg/sns-fifo-topics.html) · [FIFO delivery](https://docs.aws.amazon.com/sns/latest/dg/fifo-message-delivery.html) | Review ordering, deduplication, and supported endpoints together for each path. A Standard topic fits independent status updates in this example. |
| [Delivery retries](https://docs.aws.amazon.com/sns/latest/dg/sns-message-delivery-retries.html) · [Subscription DLQs](https://docs.aws.amazon.com/sns/latest/dg/sns-dead-letter-queues.html) | SNS retry policy depends on the endpoint protocol and failure. A subscription DLQ captures failures delivering to that endpoint. Work rejected after queue delivery has its own consumer retry path. |

### Notify customer communications and finance independently

**Design exercise** using fictional inputs.

The fulfillment workflow records shipment and sends an `OrderFulfilled` event through EventBridge to a Standard SNS topic. The JSON message contains `detail-type = OrderFulfilled` and `detail.eventId = evt-104-fulfilled-v1`, plus an order ID and channel. Keep the event free of contact and payment details. Each consumer uses the order ID to look up only what it is authorized to see.

| Subscriber | Subscription choice | Expected result |
| --- | --- | --- |
| Customer communications SQS queue | Set `FilterPolicyScope` to `MessageBody`. Use a policy matching `detail-type` = `OrderFulfilled` and nested `detail.channel` = `web`. | The queue receives matching web checkout notices. In-store notices go elsewhere under the design. |
| Finance SQS queue | Use a policy matching `detail-type` = `OrderFulfilled`, with no channel condition. | Finance receives every fulfilled order independently of customer communications progress. |
| One queue policy blocks delivery | Keep a dedicated SNS subscription DLQ for the failed endpoint delivery. | The other subscription can keep receiving messages. After fixing the policy, use a reviewed recovery that targets the affected branch and respects the stable event ID. |

The customer communications body filter is:

```json
{
  "detail-type": ["OrderFulfilled"],
  "detail": {
    "channel": ["web"]
  }
}
```

The finance filter keeps only the `detail-type` condition. A web fulfillment matches both filters. A store fulfillment matches only finance. An order that has only been accepted matches neither.

Independent queues isolate normal processing lag. They add message copies and operational work. If finance and customer updates require materially different data, publish explicitly minimized messages for each contract instead of relying on subscription filtering to remove fields. [Filter policy scope](https://docs.aws.amazon.com/sns/latest/dg/sns-message-filtering-scope.html) · [SNS with SQS](https://docs.aws.amazon.com/sns/latest/dg/sns-sqs-as-subscriber.html)

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| Topic accepts the publish but one subscriber receives nothing | Check if the subscription is active, then compare filter scope, actual attributes or body, field names, and types. Account for filter policy propagation before attributing behavior to new rules. | [Subscription filtering](https://docs.aws.amazon.com/sns/latest/dg/sns-message-filtering.html) |
| Delivery failed to an encrypted SQS queue | Check the SQS resource policy with the topic as source and the applicable KMS key policy. Compare delivery metrics and subscription DLQ evidence. | [SNS server-side encryption](https://docs.aws.amazon.com/sns/latest/dg/sns-server-side-encryption.html) |
| Consumer cannot find the event fields | Determine whether it receives the SNS envelope or raw message, then inspect what the consumer parses. Check publishing or input transformation separately. | [Raw message delivery](https://docs.aws.amazon.com/sns/latest/dg/sns-large-payload-raw-message-delivery.html) |

## Videos and training

Use public recordings as viewing material. Check the current AWS documentation for supported options and interface details.

### Foundations

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [What is AWS SNS (Simple Notification Service)? (1/13)](https://www.youtube.com/watch?v=bktTomENEX8) | Be A Better Dev | 2020-10 | Publish/subscribe and topic concepts from an independent creator. |
| [AWS SNS Explained: Send Notifications & Trigger Lambda](https://www.youtube.com/watch?v=6RiogPIMrdU) | AWS with Jaymit | 2026-06 | Topic creation and Lambda delivery workflow. |

### Topic deep dives

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Message Filtering using AWS SNS Filter Policy \| Overview](https://www.youtube.com/watch?v=HmJ8GSlDTnA) | Be A Better Dev | 2019-09 | Subscription filter policy behavior. |
| [Creating an AWS SNS Subscription Filter Policy (9/13)](https://www.youtube.com/watch?v=ezrHUimmkzo) | Be A Better Dev | 2020-10 | Configure a filter policy in a worked example and compare with the current message-body scope docs. |
| [Why aren't messages from my Amazon SNS topic being delivered to my Amazon SQS encrypted queue?](https://www.youtube.com/watch?v=EwNRmMcKrBo) | Amazon Web Services | 2025-11 | Diagnose delivery to an encrypted SQS queue. |
| [How do I configure my cross-account Amazon SQS endpoint to an Amazon SNS topic?](https://www.youtube.com/watch?v=xIcNTObKIuc) | Amazon Web Services | 2025-04 | Cross-account topic and queue policy configuration. |
| [Day 449 \| AWS SNS Standard vs FIFO Explained 🔥 \| What’s the Real Difference? \| AWS SNS Tutorial](https://www.youtube.com/watch?v=-vZ3smc5Nzg) | CloudFolks HUB English | 2026-03 | Independent comparison of Standard and FIFO topics. Confirm endpoint support and ordering in the current SNS documentation. |

### Architecture and project walkthroughs

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Back to Basics: Building Fan-Out Serverless Architectures Using SNS, SQS and Lambda](https://www.youtube.com/watch?v=CEj0yyubNgQ) | Amazon Web Services | 2024-08 | Fan-out with independent queues and Lambda consumers. |
| [Day 47: Integrating AWS SQS and SNS for Reliable Messaging \| 100 Days of Cloud (AWS)](https://www.youtube.com/watch?v=XZjQmCv_NcE) | CloudRider | 2026-01 | Independent SNS-to-SQS integration walkthrough. |
| [Event-Driven Architecture with AWS Services](https://aws.amazon.com/video/watch/39babe11395/) | Amazon Web Services | 2024-11 | Compare SNS fan-out with other components of an event-driven design. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| AWS CloudFormation | Review `Endpoint`, `Protocol`, `FilterPolicyScope`, `RawMessageDelivery`, and `RedrivePolicy` together in the subscription definition. Keep a matching queue policy scoped to the topic ARN and test fixture payloads when changing filters or envelope shape. | [CloudFormation SNS Subscription](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-sns-subscription.html) |
| Terraform AWS provider | Review endpoint, protocol, filter policy and raw-message delivery. Verify expected matches against example events. | [Terraform sns_topic_subscription](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/sns_topic_subscription) |
| AWS CLI and SDK | Inspect filter policy scope and endpoint state, then compare synthetic message attributes and body against the subscription filter. | [CLI get-subscription-attributes](https://docs.aws.amazon.com/cli/latest/reference/sns/get-subscription-attributes.html) · [Boto3 sns](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/sns.html) |
| CI/CD or operational review | Use the worked example to define the expected result and the evidence required before approving a configuration change. Review the rollback or handoff where applicable. | [CloudFormation SNS Subscription](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-sns-subscription.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Security and operational ownership | Control who may publish, create subscriptions, and read DLQs. Review subscriber-side queue and encryption policy as well as topic permissions. Assign ownership for notification contract changes and recovery. Use separate consumption queues and a stable event ID when a repeat delivery could trigger an external notification twice. [SNS security](https://docs.aws.amazon.com/sns/latest/dg/security.html) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Read and map the core concepts | Predict which subscribers receive web, store, and malformed event fixtures. |
| 2 | Work through the example | Draw the scope of publish, delivery, and consumer permissions for the two queues. |
| 3 | Check operational evidence | Distinguish a filtered message, delivery failure, and failure processing a message already in SQS. |

## Start-here bookmarks

- [SNS fan-out with SQS](https://docs.aws.amazon.com/sns/latest/dg/sns-sqs-as-subscriber.html) for the independent queues.
- [Subscription filtering](https://docs.aws.amazon.com/sns/latest/dg/sns-message-filtering.html) for the channel rule.
- [Delivery retries](https://docs.aws.amazon.com/sns/latest/dg/sns-message-delivery-retries.html) for recovery planning.
