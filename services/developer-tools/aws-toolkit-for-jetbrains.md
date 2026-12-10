# AWS Toolkit for JetBrains

[Developer Tools](README.md) · [Amazon Corretto](amazon-corretto.md) · [AWS Lambda](../compute/aws-lambda.md)

AWS Toolkit for JetBrains adds AWS development, deployment, and resource tooling to supported JetBrains IDEs. Choose a JetBrains Toolkit workflow and distinguish local run configuration from AWS Explorer and cloud-connected features. References reviewed December 8, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [Official guide](https://docs.aws.amazon.com/toolkit-for-jetbrains/latest/userguide/welcome.html) | Review the current feature and setup model. |
| [Official product or workflow reference](https://aws.amazon.com/intellij/) | Check scope, prerequisites, and supported scenarios. |
| [Implementation reference](https://docs.aws.amazon.com/toolkit-for-jetbrains/latest/userguide/getting-started.html) | Review supported operations, command options, and properties. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Project and environment](https://docs.aws.amazon.com/toolkit-for-jetbrains/latest/userguide/getting-started.html) | Check IDE and plugin versions, the project SDK and local run configuration. Identify which views depend on AWS identity and Region. |
| [Debugging boundary](https://docs.aws.amazon.com/toolkit-for-jetbrains/latest/userguide/welcome.html) | Use fixtures for handler behavior and inspect which commands call cloud resources. Keep IDE settings and deploy policy separate. |

### Review a fictional JVM Lambda handler

**Design exercise** using fictional inputs.

A Java developer wants to reproduce a parsing failure in the editor before proposing a release.

Set a normal local test configuration and feed a synthetic event. Review the documented AWS Explorer context for a later authorized inspection. Keep cloud profiles and real payloads out of the exercise.

An IDE makes breakpoints convenient. Tests and build definitions need to reproduce the same result in CI.

The fixture reaches the failing branch locally and passes after a reviewed patch.

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| Toolkit view shows the wrong resources | Check selected Region, authenticated identity, active project and plugin state. | [Reference](https://docs.aws.amazon.com/toolkit-for-jetbrains/latest/userguide/getting-started.html) |

## Videos and training

Use public recordings as viewing material. Check the current official documentation for supported versions, behavior and interface details.

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Getting Started with the AWS toolkit for Jetbrains](https://www.youtube.com/watch?v=oHge7MytYv4) | Amazon Web Services | 2018-11 | JetBrains setup and AWS Toolkit workflow. |
| [AWS Toolkit for IntelliJ - Setup Demo and Deploy a Lambda Function to AWS](https://www.youtube.com/watch?v=31Wih42FqTM) | Be A Better Dev | 2022-02 | IntelliJ integration walkthrough, with cloud actions for viewing. |
| [AWS in IntelliJ IDEA (2022)](https://www.youtube.com/watch?v=KvBFFDYaqSM) | IntelliJ IDEA, a JetBrains IDE | 2022-01 | Compare IDE configuration in an older IntelliJ walkthrough. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| Configuration and change review | Keep runtime and tests in source control. Document optional editor settings and review deployments through the pipeline. | [Toolkit user guide](https://docs.aws.amazon.com/toolkit-for-jetbrains/latest/userguide/welcome.html) |
| CI/CD or operational review | Use the worked example to define the expected result and the evidence required before approving a configuration change. Review the rollback or handoff where applicable. | [Toolkit user guide](https://docs.aws.amazon.com/toolkit-for-jetbrains/latest/userguide/welcome.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Security and operational ownership | Separate local debugging from AWS access, protect logs and set ownership for any IDE-enabled deployment permissions. [Toolkit documentation](https://docs.aws.amazon.com/toolkit-for-jetbrains/latest/userguide/welcome.html) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Read and map the core concepts | Reproduce the fictional handler failure. |
| 2 | Work through the example | Explain how to identify an IDE context mismatch. |
| 3 | Check operational evidence | Map the local test to CI. |

## Start-here bookmarks

- [Official guide](https://docs.aws.amazon.com/toolkit-for-jetbrains/latest/userguide/welcome.html) for supported features and workflows.
- [Project and environment](https://docs.aws.amazon.com/toolkit-for-jetbrains/latest/userguide/getting-started.html) before tracing the worked design.
- [Toolkit view shows the wrong resources](https://docs.aws.amazon.com/toolkit-for-jetbrains/latest/userguide/getting-started.html) for the first diagnostic.
