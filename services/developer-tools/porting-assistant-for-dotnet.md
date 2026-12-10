# Porting Assistant for .NET

[Developer Tools](README.md) · [AWS Microservice Extractor for .NET](aws-microservice-extractor-for-dotnet.md) · [Toolkit for .NET Refactoring](toolkit-for-dotnet-refactoring.md)

Porting Assistant for .NET assesses .NET Framework applications and dependencies for migration to modern .NET. Use a .NET Framework compatibility assessment to choose an upgrade path and prioritize runtime behavior checks. References reviewed December 8, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [Official guide](https://docs.aws.amazon.com/portingassistant/latest/userguide/what-is-porting-assistant.html) | Review the current feature and setup model. |
| [Official product or workflow reference](https://aws.amazon.com/porting-assistant-dotnet/) | Check scope, prerequisites, and supported scenarios. |
| [Implementation reference](https://docs.aws.amazon.com/portingassistant/latest/userguide/) | Review supported operations, command options, and properties. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Compatibility assessment](https://docs.aws.amazon.com/portingassistant/latest/userguide/what-is-porting-assistant.html) | Identify packages and APIs requiring a replacement or upgrade. Treat the assessment as a candidate plan, with runtime and platform assumptions verified separately. |
| [Migration order](https://docs.aws.amazon.com/portingassistant/latest/userguide/) | Start with libraries that have stable interfaces and tests. Plan a series of small changes and preserve a known-good baseline. |

### Upgrade a fictional report library

**Design exercise** using fictional inputs.

A .NET Framework library serializes report metadata and uses one unsupported dependency on the target runtime.

List the dependency and available replacements. Choose compatible options and test serialized bytes and validation errors on synthetic reports before switching callers.

Changing runtime and behavior together makes failures harder to assign. A staged move isolates dependency and compatibility decisions.

The worksheet predicts which tests must pass and which dependency requires manual review.

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| Compatibility report is green but the app fails on startup | Check reflection, runtime bindings, configuration, native dependencies and environment-specific behavior with a controlled fixture. | [Reference](https://docs.aws.amazon.com/portingassistant/latest/userguide/) |

## Videos and training

Use public recordings as viewing material. Check the current official documentation for supported versions, behavior and interface details.

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Porting Assistant for .NET](https://www.youtube.com/watch?v=mMu7qahc9-0) | Amazon Web Services | 2020-08 | Compatibility assessment overview. |
| [AWS for the .NET Developer - Porting Assistant for .NET](https://www.youtube.com/watch?v=a3PI3klFtk8) | Isaac Levin | 2022-12 | Assessment and migration review in a .NET project. |
| [Modernize your Microsoft workloads on AWS \| Amazon Web Services](https://www.youtube.com/watch?v=5puNUpDclCI) | Amazon Web Services | 2024-08 | Related application modernization options and lifecycle. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| Configuration and change review | Pin package and target framework changes in small commits and retain parity tests and rollback capability. | [Porting Assistant user guide](https://docs.aws.amazon.com/portingassistant/latest/userguide/) |
| CI/CD or operational review | Use the worked example to define the expected result and the evidence required before approving a configuration change. Review the rollback or handoff where applicable. | [Porting Assistant user guide](https://docs.aws.amazon.com/portingassistant/latest/userguide/) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Security and operational ownership | Review what source or diagnostic material the tool accesses and use synthetic payloads. Plan dependency maintenance ownership. [Porting Assistant documentation](https://docs.aws.amazon.com/portingassistant/latest/userguide/) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Read and map the core concepts | Classify three package migration choices. |
| 2 | Work through the example | Choose runtime tests for the report fixture. |
| 3 | Check operational evidence | Explain what a compatibility score leaves for review. |

## Start-here bookmarks

- [Official guide](https://docs.aws.amazon.com/portingassistant/latest/userguide/what-is-porting-assistant.html) for supported features and workflows.
- [Compatibility assessment](https://docs.aws.amazon.com/portingassistant/latest/userguide/what-is-porting-assistant.html) before tracing the worked design.
- [Compatibility report is green but the app fails on startup](https://docs.aws.amazon.com/portingassistant/latest/userguide/) for the first diagnostic.
