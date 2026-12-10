# AWS Cloud9

[Developer Tools](README.md) · [AWS Toolkit for Visual Studio Code](aws-toolkit-for-visual-studio-code.md) · [AWS CodeBuild](aws-codebuild.md)

AWS Cloud9 provides browser-based development environments with an editor and terminal. Review an existing Cloud9 workspace and plan how to reproduce its source, tools, and local development workflow elsewhere. References reviewed December 8, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [Official guide](https://docs.aws.amazon.com/cloud9/latest/user-guide/welcome.html) | Review the current feature and setup model. |
| [Official FAQ](https://aws.amazon.com/cloud9/faqs/) | Check scope, prerequisites, and supported scenarios. |
| [Pricing](https://aws.amazon.com/cloud9/pricing/) | Check billable use for the intended configuration. |
| [Implementation reference](https://docs.aws.amazon.com/cloud9/latest/APIReference/Welcome.html) | Review supported operations, command options, and properties. |
| [Getting-started walkthrough](https://docs.aws.amazon.com/cloud9/latest/user-guide/tutorials-basic.html) | Read the setup or operation sequence using the fictional inputs. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Workspace versus source](https://docs.aws.amazon.com/cloud9/latest/user-guide/welcome.html) | An existing environment has editor and terminal state, source checkout and tooling. Keep the source and repeatable setup outside the instance lifecycle. |
| [Access and lifecycle](https://docs.aws.amazon.com/cloud9/latest/user-guide/security.html) | Review the existing environment's access, supported connectivity, and credential behavior. AWS limits onboarding to existing customers. |

### Move a fictional build workspace

**Design exercise** using fictional inputs.

The team maintains one existing workspace with untracked environment settings and a versioned checkout worker.

Inventory the editor runtime, test dependencies and untracked configuration. Recreate setup with a local toolchain and map expected test output before moving workflow ownership.

A managed workspace gives a consistent team entry point. A portable setup needs explicit version pinning, permissions and environment isolation.

The reviewer can rebuild the fictional environment from documented dependencies without transferring credentials or depending on the original instance.

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| Build works in Cloud9 only | Compare installed runtime, workspace environment entries, file permissions and working directory with the portable setup. | [Reference](https://docs.aws.amazon.com/cloud9/latest/user-guide/tutorials-basic.html) |

## Videos and training

Use public recordings as viewing material. Check the current official documentation for supported versions, behavior and interface details.

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Introduction to AWS Cloud9](https://www.youtube.com/watch?v=JDHZOGMMkj8) | Amazon Web Services | 2019-01 | Historical Cloud9 environment concepts. |
| [AWS Cloud9 Tutorial \| Introduction to Cloud9 IDE Environment & Setup \| Amazon Code Editor](https://www.youtube.com/watch?v=PsuxFbXGvrk) | Architecture Bytes - AI | 2023-01 | Historical editor and workspace setup. |
| [81. Remote VSCode with EC2 and Cloud9](https://www.youtube.com/watch?v=gRl-D0pBWrw) | AWS Bites | 2023-05 | Related editor migration considerations for an existing Cloud9 environment. |

The Cloud9 recordings are historical. Read the AWS user guide for current onboarding conditions and the available workspace features.

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| Configuration and change review | Capture repeatable build steps in versioned files and use synthetic local environment values. Make workspace retirement a separate migration decision. | [Cloud9 user guide](https://docs.aws.amazon.com/cloud9/latest/user-guide/welcome.html) |
| AWS CloudFormation | Review the resource properties and update behavior before applying a change. Compare them with the approved cloud9 design. | [CloudFormation resource](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-cloud9-environmentec2.html) |
| Terraform AWS provider | Review the resource arguments, state and documented update behavior alongside the guide’s design requirements. | [Terraform cloud9_environment_ec2](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/cloud9_environment_ec2) |
| AWS CLI and SDK | Inspect the request and response for `describe-environments`. Compare service state and identifiers with those expected in the worked example. | [CLI describe-environments](https://docs.aws.amazon.com/cli/latest/reference/cloud9/describe-environments.html) · [Boto3 cloud9](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/cloud9.html) |
| CI/CD or operational review | Use the worked example to define the expected result and the evidence required before approving a configuration change. Review the rollback or handoff where applicable. | [Cloud9 user guide](https://docs.aws.amazon.com/cloud9/latest/user-guide/welcome.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Security and operational ownership | Review sharing, SSH or managed access paths, and credentials. Assign owners for source history, retained artifacts, and old access removal. [Cloud9 security](https://docs.aws.amazon.com/cloud9/latest/user-guide/security.html) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Read and map the core concepts | Inventory three workspace dependencies. |
| 2 | Work through the example | Explain where source and secrets should live. |
| 3 | Check operational evidence | Compare a fixture result before and after migration. |

## Start-here bookmarks

- [Official guide](https://docs.aws.amazon.com/cloud9/latest/user-guide/welcome.html) for supported features and workflows.
- [Workspace versus source](https://docs.aws.amazon.com/cloud9/latest/user-guide/welcome.html) before tracing the worked design.
- [Build works in Cloud9 only](https://docs.aws.amazon.com/cloud9/latest/user-guide/tutorials-basic.html) for the first diagnostic.
