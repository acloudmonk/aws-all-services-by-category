# AWS Toolkit for Visual Studio Code

[Developer Tools](README.md) · [AWS Infrastructure Composer](aws-infrastructure-composer.md) · [AWS Lambda](../compute/aws-lambda.md)

AWS Toolkit for Visual Studio Code adds AWS development and deployment workflows to Visual Studio Code. Use Visual Studio Code for local AWS development and template review while verifying which actions require a cloud connection. References reviewed December 8, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [Official guide](https://docs.aws.amazon.com/toolkit-for-vscode/latest/userguide/welcome.html) | Review the current feature and setup model. |
| [Official product or workflow reference](https://aws.amazon.com/visualstudiocode/) | Check scope, prerequisites, and supported scenarios. |
| [Implementation reference](https://docs.aws.amazon.com/toolkit-for-vscode/latest/userguide/setup-toolkit.html) | Review supported operations, command options, and properties. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Editor capabilities](https://docs.aws.amazon.com/toolkit-for-vscode/latest/userguide/setup-toolkit.html) | Identify the installed toolkit, editor workspace and feature-specific requirements. Select a local debugging path before authorizing connected views. |
| [Template review](https://docs.aws.amazon.com/infrastructure-composer/latest/dg/using-composer.html) | Inspect the diagram and generated template together. Keep run configuration and deployment approval separate from editor state. |

### Review an edited queue and function diagram

**Design exercise** using fictional inputs.

A fictional developer adds a DLQ and changes visibility time in a SAM template while using the editor.

Review the generated diff in source control and check the DLQ reference and event-source mapping. Run local tests with fixture messages before considering any deploy operation.

The visual view helps navigate relationships. The template, tests and peer review record the exact intent.

The reviewer can see which source and dead-letter queues are connected and which setting governs the retry window.

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| Editor is connected to an unexpected account | Check toolkit connection status, identity and Region against the approved context. Review the selected workspace and intended target before proceeding. | [Reference](https://docs.aws.amazon.com/toolkit-for-vscode/latest/userguide/welcome.html) |

## Videos and training

Use public recordings as viewing material. Check the current official documentation for supported versions, behavior and interface details.

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Getting Started with the AWS Toolkit for VS Code](https://www.youtube.com/watch?v=hYtYaFVWcCU) | Amazon Web Services | 2019-04 | Toolkit setup in VS Code. |
| [*New* AWS Lambda Local IDE Experience!](https://www.youtube.com/watch?v=rhBOuJqzABY) | AWS Developers | 2025-01 | Local Lambda IDE workflow and debug boundaries. |
| [Getting Started with the AWS Toolkit](https://www.youtube.com/watch?v=HxONHs-LmGg) | AWS Developers | 2024-02 | General toolkit orientation, with the VS Code documentation for current behavior. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| Configuration and change review | Keep authoring local where possible, commit the configuration needed by CI, and verify workflow behavior with mock events. | [Toolkit setup](https://docs.aws.amazon.com/toolkit-for-vscode/latest/userguide/setup-toolkit.html) |
| CI/CD or operational review | Use the worked example to define the expected result and the evidence required before approving a configuration change. Review the rollback or handoff where applicable. | [Toolkit setup](https://docs.aws.amazon.com/toolkit-for-vscode/latest/userguide/setup-toolkit.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Security and operational ownership | Limit connected roles and keep credentials and request capture out of workspace settings and shared examples. [Toolkit documentation](https://docs.aws.amazon.com/toolkit-for-vscode/latest/userguide/welcome.html) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Read and map the core concepts | Trace the configuration diff. |
| 2 | Work through the example | Explain the safe local test boundary. |
| 3 | Check operational evidence | Identify which approval belongs to a cloud deployment. |

## Start-here bookmarks

- [Official guide](https://docs.aws.amazon.com/toolkit-for-vscode/latest/userguide/welcome.html) for supported features and workflows.
- [Editor capabilities](https://docs.aws.amazon.com/toolkit-for-vscode/latest/userguide/setup-toolkit.html) before tracing the worked design.
- [Editor is connected to an unexpected account](https://docs.aws.amazon.com/toolkit-for-vscode/latest/userguide/welcome.html) for the first diagnostic.
