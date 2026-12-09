# Amazon Q Developer in chat applications

[Management & Governance](README.md) · [Amazon CloudWatch](amazon-cloudwatch.md) · [AWS User Notifications](aws-user-notifications.md)

Amazon Q Developer in chat applications delivers AWS notifications and interactive operational assistance in supported chat platforms. Design how AWS events reach chat and decide whether responders should have read-only or interactive access. References reviewed December 9, 2026.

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

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| Alarm arrived in SNS but not chat | Check topic subscription, event format, channel mapping, and any applicable topic or KMS policy. Distinguish a delivery problem from a denied command. | [AWS guidance](https://docs.aws.amazon.com/chatbot/latest/adminguide/chatbot-troubleshooting.html) |

## Videos and training

Use public recordings as viewing material. Consult the linked AWS documentation for current service behavior and interface details.

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS Chatbot Overview](https://www.youtube.com/watch?v=0jUSEfHbTYk) | Amazon Web Services | 2019-12 | Overview under the historical AWS Chatbot name. |
| [AWS Chatbot Slack Integration: Step by Step Tutorial](https://www.youtube.com/watch?v=pE1bssj-BC0) | Nova | 2025-03 | Slack delivery setup under the historical AWS Chatbot name. |
| [ChatOps with Amazon Q Developer \| Send Application Metric Alarms to Slack via SNS (Demo)](https://www.youtube.com/watch?v=s-WsCQmUI9k) | Enlear Academy | 2025-10 | Trace a metric alarm from CloudWatch through SNS to Slack. Review publishing permissions, channel authorization and routing independently. |

For channel permissions, guardrails, and supported actions after the Chatbot rename, read the [current administrator guide](https://docs.aws.amazon.com/chatbot/latest/adminguide/what-is.html).

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| AWS CloudFormation | Review IamRoleArn, GuardrailPolicies, SnsTopicArns, and who can administer channel configuration. | [Implementation reference](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-chatbot-slackchannelconfiguration.html) |
| Terraform AWS provider | Review the role, guardrail policies and SNS topics. Keep permission to configure a channel separate from access to the chat workspace. | [Terraform chatbot_slack_channel_configuration](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/chatbot_slack_channel_configuration) |
| AWS CLI and SDK | Read channel configuration, SNS subscriptions and guardrails. Confirm that the expected workspace, channel and role are represented. | [CLI describe-slack-channel-configurations](https://docs.aws.amazon.com/cli/latest/reference/chatbot/describe-slack-channel-configurations.html) · [Boto3 chatbot](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/chatbot.html) |
| CI/CD or operational review | Trace a mock alarm to the intended topic and destination. Verify that a read-only responder cannot use actions outside the approved scope. | [Amazon Q Developer chat documentation](https://docs.aws.amazon.com/chatbot/latest/adminguide/what-is.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Channel permissions and responder boundaries | Minimize alert payloads, share links to protected evidence, and use dedicated incident channels with managed membership. [AWS architecture or security guidance](https://docs.aws.amazon.com/chatbot/latest/adminguide/security.html) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Read the service guide and compare the components in the topic table. | Read the user guide and explain the difference between events and delivery and channel permissions in this service. |
| 2 | Work through [Operations channel](#operations-channel). | Trace one alarm from event source to chat and list the controls for publishing and reading it. |
| 3 | Review the troubleshooting evidence and the change decision. | Use the sample symptom, “Alarm arrived in SNS but not chat”, to choose the first check and explain how its result would change the next check. |

## Start-here bookmarks

- [User guide](https://docs.aws.amazon.com/chatbot/latest/adminguide/what-is.html) for the supported workflow and the prerequisites.
- [Events and delivery](https://docs.aws.amazon.com/chatbot/latest/adminguide/related-services.html) before sketching the worked design.
- [Troubleshooting reference](https://docs.aws.amazon.com/chatbot/latest/adminguide/chatbot-troubleshooting.html) when reviewing the fictional symptom.
