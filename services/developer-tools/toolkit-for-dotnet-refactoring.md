# Toolkit for .NET Refactoring

[Developer Tools](README.md) · [Porting Assistant for .NET](porting-assistant-for-dotnet.md) · [Toolkit for Visual Studio](toolkit-for-visual-studio.md)

Toolkit for .NET Refactoring helps assess and refactor .NET applications for modernization. Evaluate a Visual Studio modernization assessment and plan narrow, verifiable refactoring steps. References reviewed December 8, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [Official guide](https://docs.aws.amazon.com/tk-dotnet-refactoring/latest/userguide/) | Review the current feature and setup model. |
| [Official product or workflow reference](https://docs.aws.amazon.com/tk-dotnet-refactoring/latest/userguide/dotnet-refactoring-installation.html) | Check scope, prerequisites, and supported scenarios. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Assessment and scope](https://docs.aws.amazon.com/tk-dotnet-refactoring/latest/userguide/) | Check supported projects, desired runtime, modernized dependencies and how the tool generates changes. |
| [Refactor review](https://docs.aws.amazon.com/tk-dotnet-refactoring/latest/userguide/) | Review generated source and project changes by behavior. Keep compatibility and runtime tests alongside the migration. |

### Refactor configuration for a fictional web service

**Design exercise** using fictional inputs.

A .NET app initializes a report service from host configuration. The team wants dependency injection and compatible behavior after modernization.

Change the configuration adapter first and retain stable output fixtures. Compare host startup and request handling before expanding the refactor.

Tool support accelerates mechanical changes, while deployment assumptions and old config must be reviewed by maintainers.

The generated change has explicit prerequisites, small testable scope and a clear way to restore the previous release.

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| Generated project builds but configuration is missing at runtime | Compare configuration sources, dependencies, host startup and output. Capture a sanitized local fixture of the difference. | [Reference](https://docs.aws.amazon.com/tk-dotnet-refactoring/latest/userguide/) |

## Videos and training

Use public recordings as viewing material. Check the current official documentation for supported versions, behavior and interface details.

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Expedite your Modernization Journey with AWS Toolkit for .NET Refactoring \| Amazon Web Services](https://www.youtube.com/watch?v=bDLdacUWNbo) | Amazon Web Services | 2023-08 | Toolkit and modernization workflow overview. |
| [AWS On Air ft. Toolkit for .NET Refactoring](https://www.youtube.com/watch?v=Om9tG1x0N2s) | AWS Events | 2023-03 | Tooling demo and refactoring assessment. |
| [AWS Toolkit for Visual Studio Tutorial](https://aws.amazon.com/video/watch/962722ff987/) | Amazon Web Services | 2024-11 | Related Visual Studio Toolkit setup context. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| Configuration and change review | Pin supported IDE and framework versions and keep generated diffs small. Verify build and runtime changes independently. | [Toolkit installation guide](https://docs.aws.amazon.com/tk-dotnet-refactoring/latest/userguide/dotnet-refactoring-installation.html) |
| CI/CD or operational review | Use the worked example to define the expected result and the evidence required before approving a configuration change. Review the rollback or handoff where applicable. | [Toolkit installation guide](https://docs.aws.amazon.com/tk-dotnet-refactoring/latest/userguide/dotnet-refactoring-installation.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Security and operational ownership | Scope access to the approved codebase and protect local configuration. Assign owners for framework support, runtime smoke testing and rollback. [Toolkit guidance](https://docs.aws.amazon.com/tk-dotnet-refactoring/latest/userguide/) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Read and map the core concepts | Identify the smallest safe refactor. |
| 2 | Work through the example | Explain which fixture proves startup behavior. |
| 3 | Check operational evidence | Compare assessment and deployment evidence. |

## Start-here bookmarks

- [Official guide](https://docs.aws.amazon.com/tk-dotnet-refactoring/latest/userguide/) for supported features and workflows.
- [Assessment and scope](https://docs.aws.amazon.com/tk-dotnet-refactoring/latest/userguide/) before tracing the worked design.
- [Generated project builds but configuration is missing at runtime](https://docs.aws.amazon.com/tk-dotnet-refactoring/latest/userguide/) for the first diagnostic.
