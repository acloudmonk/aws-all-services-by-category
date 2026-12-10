# AWS Toolkit for Microsoft Azure DevOps

[Developer Tools](README.md) · [AWS CodePipeline](aws-codepipeline.md) · [Amazon ECR](../containers/amazon-ecr.md)

AWS Toolkit for Microsoft Azure DevOps adds AWS build and deployment tasks to Azure DevOps pipelines. Trace an Azure DevOps pipeline task to an AWS execution identity and versioned artifact in a controlled delivery workflow. References reviewed December 8, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [Official guide](https://docs.aws.amazon.com/vsts/latest/userguide/welcome.html) | Review the current feature and setup model. |
| [Official product or workflow reference](https://aws.amazon.com/vsts/) | Check scope, prerequisites, and supported scenarios. |
| [Implementation reference](https://docs.aws.amazon.com/vsts/latest/userguide/task-reference.html) | Review supported operations, command options, and properties. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Pipeline task and service connection](https://docs.aws.amazon.com/vsts/latest/userguide/getting-started.html) | Review the task's command, service connection, environment and Region. Check which execution agent and identity supply the request. |
| [Artifact handoff](https://docs.aws.amazon.com/vsts/latest/userguide/task-reference.html) | Pin source and artifacts and specify deployment inputs explicitly. Treat the pipeline host and AWS's authorization checks as separate parts of the path. |

### Compare build and deploy approvals

**Design exercise** using fictional inputs.

A fictional team uses Azure DevOps to build a container and deliver it to an approved worker environment.

Map build, publish and deployment stages to distinct identities. Keep the candidate digest and source revision in handoff evidence, and require approval before the deploy stage.

A cross-platform pipeline can reuse team conventions and needs a deliberate trust and visibility model across systems.

The fixture shows the proposed digest, authorizing identity and target, and blocks a deployment with missing approval.

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| Task runs in an unintended Region | Check the task Region settings, resolved configuration variable and service connection, then confirm artifact scope. | [Reference](https://docs.aws.amazon.com/vsts/latest/userguide/task-reference.html) |

## Videos and training

Use public recordings as viewing material. Check the current official documentation for supported versions, behavior and interface details.

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [How to integrate Azure DevOps with AWS? AWS Toolkit for Azure DevOps tutorial \| Amazon Web Services](https://www.youtube.com/watch?v=DHiUX2WqyWM) | Ramesh Gupta | 2024-08 | Official Azure DevOps and AWS Toolkit integration example. |
| [AWS Secure CICD Pipeline: Azure DevOps Pipeline with OpenID Connect (OIDC)](https://www.youtube.com/watch?v=zhXqFQG_w8s) | Cloud Quick Labs | 2025-12 | Independent approach to OIDC and permission boundaries. |

Public video coverage for this workflow is limited. Use the [Azure DevOps task reference](https://docs.aws.amazon.com/vsts/latest/userguide/task-reference.html) for task-specific behavior and supported options.

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| Configuration and change review | Review the pipeline task version, environment inputs and approved AWS service connection and protect deploy tasks with review gates. | [Toolkit task reference](https://docs.aws.amazon.com/vsts/latest/userguide/task-reference.html) |
| CI/CD or operational review | Use the worked example to define the expected result and the evidence required before approving a configuration change. Review the rollback or handoff where applicable. | [Toolkit task reference](https://docs.aws.amazon.com/vsts/latest/userguide/task-reference.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Security and operational ownership | Limit pipeline edit and connection administration access separately and keep credential information out of variables committed with the workflow. [Toolkit getting started](https://docs.aws.amazon.com/vsts/latest/userguide/getting-started.html) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Read and map the core concepts | Draw identities and artifacts for both systems. |
| 2 | Work through the example | Explain a Region mismatch. |
| 3 | Check operational evidence | Design the deployment gate for one immutable digest. |

## Start-here bookmarks

- [Official guide](https://docs.aws.amazon.com/vsts/latest/userguide/welcome.html) for supported features and workflows.
- [Pipeline task and service connection](https://docs.aws.amazon.com/vsts/latest/userguide/getting-started.html) before tracing the worked design.
- [Task runs in an unintended Region](https://docs.aws.amazon.com/vsts/latest/userguide/task-reference.html) for the first diagnostic.
