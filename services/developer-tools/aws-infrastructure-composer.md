# AWS Infrastructure Composer

[Developer Tools](README.md) · [AWS Toolkit for Visual Studio Code](aws-toolkit-for-visual-studio-code.md) · [AWS CloudFormation](../management-governance/aws-cloudformation.md)

AWS Infrastructure Composer provides a visual editor for assembling application infrastructure and generating templates. Turn a small visual infrastructure design into a reviewable SAM or CloudFormation template and check resource ownership. References reviewed December 8, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [Official guide](https://docs.aws.amazon.com/infrastructure-composer/latest/dg/) | Review the current feature and setup model. |
| [Official product or workflow reference](https://docs.aws.amazon.com/infrastructure-composer/latest/dg/infrastructure-composer-end-of-support.html) | Check scope, prerequisites, and supported scenarios. |
| [Implementation reference](https://docs.aws.amazon.com/infrastructure-composer/latest/dg/using-composer.html) | Review supported operations, command options, and properties. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Canvas and template](https://docs.aws.amazon.com/infrastructure-composer/latest/dg/using-composer-basics.html) | Connect resources and inspect how each choice affects generated template properties and permissions. |
| [Current workflow](https://docs.aws.amazon.com/infrastructure-composer/latest/dg/infrastructure-composer-end-of-support.html) | AWS closed standalone console onboarding on October 29, 2026 and announced end of support on December 21, 2026. Visual authoring continues in the AWS Toolkit for Visual Studio Code. |

### Review a queued serverless design

**Design exercise** using fictional inputs.

A fictional canvas relates a queue, a Lambda processor and a DLQ. The operator needs proof the queue references the intended DLQ and the function handles batches.

Compare the template with the intended directions and properties. Confirm visibility, redrive and event source mapping choices against the SQS and Lambda guides.

A canvas makes relationships easy to inspect. Template defaults and permission scope still require a diff and review.

The sample template names the intended resource references and accepts a correction for any missing batch-failure setting.

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| Diagram appears correct but the template is unsafe | Review generated roles, event source mapping, redrive identifiers and resource types. Confirm a template property applies to the specific service. | [Reference](https://docs.aws.amazon.com/infrastructure-composer/latest/dg/using-composer-basics.html) |

## Videos and training

Use public recordings as viewing material. Check the current official documentation for supported versions, behavior and interface details.

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Introduction to AWS CloudFormation - Infrastructure Composer \| Amazon Web Services](https://www.youtube.com/watch?v=tAlIe8qQjqI) | Amazon Web Services | 2025-01 | CloudFormation authoring and Composer concepts. |
| [Building a simple architecture in AWS CloudFormation - Infrastructure Composer \| Amazon Web Services](https://www.youtube.com/watch?v=yXa-cG79jkw) | Amazon Web Services | 2025-03 | How a visual design maps to a template. |
| [Getting Started with the AWS Toolkit for VS Code](https://www.youtube.com/watch?v=hYtYaFVWcCU) | Amazon Web Services | 2019-04 | Related VS Code Toolkit orientation for the supported authoring path. |

The console recordings illustrate template and canvas concepts. Follow the AWS Toolkit for Visual Studio Code workflow for current visual authoring.

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| Configuration and change review | Keep the template in version control, review the generated diff, and validate syntax and resource relationships with local examples. | [Composer workflow](https://docs.aws.amazon.com/infrastructure-composer/latest/dg/using-composer.html) |
| CI/CD or operational review | Use the worked example to define the expected result and the evidence required before approving a configuration change. Review the rollback or handoff where applicable. | [Composer workflow](https://docs.aws.amazon.com/infrastructure-composer/latest/dg/using-composer.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Security and operational ownership | Plan authoring-tool transitions and keep authority over template edits and deployment separate. Avoid literal credentials in diagrams or properties. [Composer lifecycle notice](https://docs.aws.amazon.com/infrastructure-composer/latest/dg/infrastructure-composer-end-of-support.html) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Read and map the core concepts | Map three canvas nodes to template resources. |
| 2 | Work through the example | Find an overbroad or missing permission in a mock change. |
| 3 | Check operational evidence | Explain how a console-based lesson maps to the current Toolkit workflow. |

## Start-here bookmarks

- [Official guide](https://docs.aws.amazon.com/infrastructure-composer/latest/dg/) for supported features and workflows.
- [Canvas and template](https://docs.aws.amazon.com/infrastructure-composer/latest/dg/using-composer-basics.html) before tracing the worked design.
- [Diagram appears correct but the template is unsafe](https://docs.aws.amazon.com/infrastructure-composer/latest/dg/using-composer-basics.html) for the first diagnostic.
