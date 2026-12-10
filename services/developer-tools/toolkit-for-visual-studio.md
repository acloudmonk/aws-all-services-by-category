# Toolkit for Visual Studio

[Developer Tools](README.md) · [AWS SDK for .NET](aws-sdk-for-dotnet.md) · [AWS CodeBuild](aws-codebuild.md)

Toolkit for Visual Studio adds AWS development and deployment capabilities to Microsoft Visual Studio. Use the AWS Toolkit with Visual Studio for .NET authoring and separate local build evidence from cloud publish actions. References reviewed December 8, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [Official guide](https://docs.aws.amazon.com/toolkit-for-visual-studio/latest/user-guide/) | Review the current feature and setup model. |
| [Official product or workflow reference](https://aws.amazon.com/visualstudio/) | Check scope, prerequisites, and supported scenarios. |
| [Implementation reference](https://docs.aws.amazon.com/toolkit-for-visual-studio/latest/user-guide/setup.html) | Review supported operations, command options, and properties. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Project and toolkit setup](https://docs.aws.amazon.com/toolkit-for-visual-studio/latest/user-guide/setup.html) | Verify supported Visual Studio and toolkit versions and the local project target. Check the active role and Region before using AWS features. |
| [Publishing boundary](https://docs.aws.amazon.com/toolkit-for-visual-studio/latest/user-guide/) | Review generated deployment settings and responsibilities. Production approval and artifact identity belong in the reviewed release workflow. |

### Review a fictional .NET package

**Design exercise** using fictional inputs.

A team wants to check whether a developer's Visual Studio publish output matches the release pipeline's build for a .NET service.

Use a local test and compare project settings, runtime and produced file list. Record the source revision and documented approval for any later deployment.

IDE workflow accelerates development. Reproducible publishing needs versioned configuration and environment controls.

The worksheet flags a differing runtime or missing asset before anyone approves release.

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| SDK or toolkit recognizes the wrong target profile | Check plugin, project, supported runtime and configured identity. Compare local output and documented environment selection. | [Reference](https://docs.aws.amazon.com/toolkit-for-visual-studio/latest/user-guide/setup.html) |

## Videos and training

Use public recordings as viewing material. Check the current official documentation for supported versions, behavior and interface details.

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS Toolkit for Visual Studio Tutorial](https://aws.amazon.com/video/watch/962722ff987/) | Amazon Web Services | 2024-11 | AWS Visual Studio Toolkit tutorial. |
| [Publishing Code Directly to AWS using Visual Studio](https://www.youtube.com/watch?v=PDE6SDNhr6Y) | AWS Developers | 2024-02 | Publishing workflow as viewing material. |
| [Getting Started with the AWS Toolkit](https://www.youtube.com/watch?v=HxONHs-LmGg) | AWS Developers | 2024-02 | Toolkit orientation and project configuration. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| Configuration and change review | Keep build dependencies and artifact settings versioned and run the same fixture in CI. Treat publish credentials as outside source control. | [Toolkit setup](https://docs.aws.amazon.com/toolkit-for-visual-studio/latest/user-guide/setup.html) |
| CI/CD or operational review | Use the worked example to define the expected result and the evidence required before approving a configuration change. Review the rollback or handoff where applicable. | [Toolkit setup](https://docs.aws.amazon.com/toolkit-for-visual-studio/latest/user-guide/setup.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Security and operational ownership | Use narrow roles and separate editor access from deployment authority. Avoid sharing actual profiles and logs. [Toolkit guide](https://docs.aws.amazon.com/toolkit-for-visual-studio/latest/user-guide/) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Read and map the core concepts | Compare package contents and target runtimes. |
| 2 | Work through the example | Find one variable that changes behavior outside the IDE. |
| 3 | Check operational evidence | Specify the release gate for the package. |

## Start-here bookmarks

- [Official guide](https://docs.aws.amazon.com/toolkit-for-visual-studio/latest/user-guide/) for supported features and workflows.
- [Project and toolkit setup](https://docs.aws.amazon.com/toolkit-for-visual-studio/latest/user-guide/setup.html) before tracing the worked design.
- [SDK or toolkit recognizes the wrong target profile](https://docs.aws.amazon.com/toolkit-for-visual-studio/latest/user-guide/setup.html) for the first diagnostic.
