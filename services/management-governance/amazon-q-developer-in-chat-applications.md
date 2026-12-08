# Amazon Q Developer in chat applications

[Management & Governance](README.md) · [Amazon CloudWatch](amazon-cloudwatch.md) · [AWS User Notifications](aws-user-notifications.md)

Amazon Q Developer in chat applications delivers AWS notifications and interactive operational assistance in supported chat platforms. Design how AWS events reach chat and decide whether responders should have read-only or interactive access. References reviewed December 8, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [User guide](https://docs.aws.amazon.com/chatbot/latest/adminguide/what-is.html) | Read the service model, supported workflows, and getting-started material. |
| [Official product or reference page](https://aws.amazon.com/chatbot/) | Check common questions, availability, and product scope. |
| [API reference](https://docs.aws.amazon.com/chatbot/latest/APIReference/Welcome.html) | Check available operations, properties, or workflow prerequisites. |
| [Pricing](https://aws.amazon.com/chatbot/pricing/) | Check billable use and costs of linked AWS resources. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Events and delivery](https://docs.aws.amazon.com/chatbot/latest/adminguide/related-services.html) | A configured chat channel receives supported notifications through Amazon SNS. Confirm that the publisher, topic, and chat configuration agree. |
| [Channel permissions](https://docs.aws.amazon.com/chatbot/latest/adminguide/understanding-permissions.html) | Separate notifications from operations and account for the IAM role and channel guardrails when permitting commands. |

### Operations channel

**Design exercise** using fictional inputs.

A checkout alarm should notify on-call staff; routine dashboards stay in the monitoring workspace.

Route alarm notifications through a designated SNS topic. Grant only the approved read-only actions to responders who need to investigate from chat.

Read-only access speeds triage while preserving a separate, reviewed path for changes. Too many event sources make pages easy to miss.

A delivered message identifies the alarm and Region. A responder still needs the right role to read additional operational details.

## Development and troubleshooting tools

| Symptom | First checks |
| --- | --- |
| Alarm arrived in SNS but not chat | Check topic subscription, event format, channel mapping, and any applicable topic or KMS policy. Distinguish a delivery problem from a denied command. [AWS guidance](https://docs.aws.amazon.com/chatbot/latest/adminguide/chatbot-troubleshooting.html) |

## Videos and training

Use public recordings as viewing material. Consult the linked AWS documentation for current service behavior and interface details. The written reference below covers topics with limited public video coverage.

| Video | Creator | What to watch for |
| --- | --- | --- |
| [AWS Chatbot Overview](https://www.youtube.com/watch?v=0jUSEfHbTYk) | Amazon Web Services | Overview under the historical AWS Chatbot name. |
| [AWS Chatbot Slack Integration: Step by Step Tutorial](https://www.youtube.com/watch?v=pE1bssj-BC0) | Nova | Slack delivery setup under the historical AWS Chatbot name. |

For channel permissions, guardrails, and supported actions after the Chatbot rename, read the [current administrator guide](https://docs.aws.amazon.com/chatbot/latest/adminguide/what-is.html).

## DevOps and infrastructure as code

Review IamRoleArn, GuardrailPolicies, SnsTopicArns, and who can administer channel configuration. [Implementation reference](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-chatbot-slackchannelconfiguration.html)

## Security and enterprise architecture

Minimize alert payloads, share links to protected evidence, and use dedicated incident channels with managed membership. [AWS architecture or security guidance](https://docs.aws.amazon.com/chatbot/latest/adminguide/security.html)

## Study plan

| Session | Outcome |
| --- | --- |
| 1 | Read the user guide and explain the difference between events and delivery and channel permissions in this service. |
| 2 | Trace one alarm from event source to chat and list the controls for publishing and reading it. |
| 3 | Use the sample symptom, “Alarm arrived in SNS but not chat”, to choose the first check and explain how its result would change the next check. |

## Start-here bookmarks

- [User guide](https://docs.aws.amazon.com/chatbot/latest/adminguide/what-is.html) for the supported workflow and the prerequisites.
- [Events and delivery](https://docs.aws.amazon.com/chatbot/latest/adminguide/related-services.html) before sketching the worked design.
- [Troubleshooting reference](https://docs.aws.amazon.com/chatbot/latest/adminguide/chatbot-troubleshooting.html) when reviewing the fictional symptom.
