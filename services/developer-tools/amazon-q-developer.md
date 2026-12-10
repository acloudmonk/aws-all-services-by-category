# Amazon Q Developer

[Developer Tools](README.md) · [Amazon SQS](../application-integration/amazon-sqs.md) · [AWS Toolkit for Visual Studio Code](aws-toolkit-for-visual-studio-code.md)

Amazon Q Developer provides AI assistance for writing, understanding, and maintaining code and AWS workloads. Use a coding assistant for a bounded review and validate its changes against the project contract and AWS documentation. References reviewed December 8, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [Official guide](https://docs.aws.amazon.com/amazonq/latest/qdeveloper-ug/) | Review the current feature and setup model. |
| [Official FAQ](https://aws.amazon.com/q/developer/faqs/) | Check scope, prerequisites, and supported scenarios. |
| [Pricing](https://aws.amazon.com/q/developer/pricing/) | Check billable use for the intended configuration. |
| [Implementation reference](https://docs.aws.amazon.com/amazonq/latest/qdeveloper-ug/getting-started-q-dev.html) | Review supported operations, command options, and properties. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Development surfaces](https://docs.aws.amazon.com/amazonq/latest/qdeveloper-ug/getting-started-q-dev.html) | Select a supported interface and feature for the task. Review which code or instructions form the prompt and which permissions each interface uses. |
| [Review generated behavior](https://docs.aws.amazon.com/amazonq/latest/qdeveloper-ug/) | Treat a suggestion as a candidate change. Check library versions, input handling and failure cases with local tests and authoritative references. |

### Review a queue consumer change

**Design exercise** using fictional inputs.

A fictional checkout-worker diff makes a message invisible during processing and may acknowledge it early. Ask for a small repair and proof from fixtures.

Give the assistant the local worker and queue contract. Require an unchanged side-effect guarantee with acknowledgement after durable handoff. Review the diff and replay a repeated event locally.

A targeted suggestion keeps review small. Broader agent context can find related code but requires more permissions and increases the diff to verify.

The proposed change preserves dependency boundaries and passes two synthetic retry fixtures before human approval.

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| Suggestion assumes the wrong SDK method | Check package version, official method signature and returned error type. Run a fixture against the relevant adapter before accepting the change. | [Reference](https://docs.aws.amazon.com/amazonq/latest/qdeveloper-ug/) |

## Videos and training

Use public recordings as viewing material. Check the current official documentation for supported versions, behavior and interface details.

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Amazon Q Developer - Your generative AI-powered assistant for work \| Amazon Web Services](https://www.youtube.com/watch?v=_1HbJeoij6g) | Amazon Web Services | 2024-05 | Q Developer product overview. |
| [Refactor Code with Amazon Q Developer Agent for Software Development \| Amazon Web Services](https://www.youtube.com/watch?v=My66hGXJBVM) | Amazon Web Services | 2024-04 | Refactoring exercise and review checkpoints. |
| [AWS re:Invent 2024 - \[NEW LAUNCH\] What’s new with Amazon Q Developer agents (DOP223-NEW)](https://www.youtube.com/watch?v=9XcgkBkIumc) | AWS Events | 2024-12 | Agent capabilities at launch, with current documentation for availability. |
| [Devs Quickstart Guide to GenAI on AWS: Amazon Bedrock & Amazon Q Developer](https://www.youtube.com/watch?v=nSv9bj5r0Mg) | AWS Developers | 2024-08 | Developer workflow using Q alongside Bedrock. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| Configuration and change review | Record instructions in the reviewed repo and check generated files against developer policy and CI tests. Keep AWS-connected capabilities outside the account-free exercise. | [Getting started](https://docs.aws.amazon.com/amazonq/latest/qdeveloper-ug/getting-started-q-dev.html) |
| CI/CD or operational review | Use the worked example to define the expected result and the evidence required before approving a configuration change. Review the rollback or handoff where applicable. | [Getting started](https://docs.aws.amazon.com/amazonq/latest/qdeveloper-ug/getting-started-q-dev.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Security and operational ownership | Review feature-specific data settings and access. Use mock values, scope agent tools, and protect proprietary and credential material. [Q Developer data protection](https://docs.aws.amazon.com/amazonq/latest/qdeveloper-ug/data-protection.html) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Read and map the core concepts | Write a narrow prompt for the queue bug. |
| 2 | Work through the example | Identify the failure behavior that unit tests must prove. |
| 3 | Check operational evidence | Choose evidence needed before approving the diff. |

## Start-here bookmarks

- [Official guide](https://docs.aws.amazon.com/amazonq/latest/qdeveloper-ug/) for supported features and workflows.
- [Development surfaces](https://docs.aws.amazon.com/amazonq/latest/qdeveloper-ug/getting-started-q-dev.html) before tracing the worked design.
- [Suggestion assumes the wrong SDK method](https://docs.aws.amazon.com/amazonq/latest/qdeveloper-ug/) for the first diagnostic.
