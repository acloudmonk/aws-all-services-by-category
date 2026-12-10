# Amazon Corretto

[Developer Tools](README.md) · [AWS CodeBuild](aws-codebuild.md) · [Amazon ECR](../containers/amazon-ecr.md)

Amazon Corretto provides an AWS-maintained distribution of OpenJDK for running and developing Java applications. Select a supported Java runtime line, compare build and runtime compatibility, and validate an upgrade against checkout worker behavior. References reviewed December 8, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [Official guide](https://docs.aws.amazon.com/corretto/) | Review the current feature and setup model. |
| [Official FAQ](https://aws.amazon.com/corretto/faqs/) | Check scope, prerequisites, and supported scenarios. |
| [Implementation reference](https://docs.aws.amazon.com/corretto/latest/corretto-21-ug/what-is-corretto-21.html) | Review supported operations, command options, and properties. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Runtime selection](https://aws.amazon.com/corretto/faqs/) | Check Java version, long-term support and supported operating systems and architectures. The app's compiler, libraries and runtime need a compatible target. |
| [Container and build alignment](https://docs.aws.amazon.com/corretto/latest/corretto-21-ug/docker-install.html) | Review the base image and pin its approved identity. Compare the Java runtime in the build image with the runtime in the released container. |

### Update a checkout worker runtime

**Design exercise** using fictional inputs.

The fictional Java worker builds on one JDK version and runs in a container. A security update requires a new base image without changing its message contract.

Check compilation target and dependency support, run representative fixture tests, and rebuild from a reviewed Corretto base digest. Record both the runtime version and resulting release digest.

Pinned inputs make releases reproducible. Platform teams must schedule patch reviews and rehearse runtime and image rollback.

Smoke fixtures for parsing, queue acknowledgement and connection handling behave consistently for the tested runtime.

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| Container reports UnsupportedClassVersionError | Compare compiler target, dependency bytecode and actual Java runtime in the image. Check how the pipeline chose the runtime for each phase. | [Reference](https://docs.aws.amazon.com/corretto/) |

## Videos and training

Use public recordings as viewing material. Check the current official documentation for supported versions, behavior and interface details.

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Java on Graviton - How to Use Corretto](https://www.youtube.com/watch?v=zANOBN4jZfI) | AWS Developers | 2023-03 | Corretto and Graviton architecture considerations. |
| [Amazon Corretto, A Journey into Latency Reduction](https://www.youtube.com/watch?v=S4IrAZ5wT3c) | SeaJUG | 2021-04 | Corretto runtime performance investigation. |
| [Learnings from migrating a production service from JDK 8 to JDK 11  by Yishai Galatzer](https://www.youtube.com/watch?v=moWxm8wvjpc) | Devoxx | 2019-11 | Related JDK upgrade case and compatibility evidence. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| Configuration and change review | Version and review the base image with the build definition. Keep application tests independent of credentials and check patch updates in the release record. | [Container installation guide](https://docs.aws.amazon.com/corretto/latest/corretto-21-ug/docker-install.html) |
| CI/CD or operational review | Use the worked example to define the expected result and the evidence required before approving a configuration change. Review the rollback or handoff where applicable. | [Container installation guide](https://docs.aws.amazon.com/corretto/latest/corretto-21-ug/docker-install.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Security and operational ownership | Assign runtime patch and compatibility ownership and reserve a previously approved image for recovery. Check architecture before promoting artifacts. [Corretto FAQ](https://aws.amazon.com/corretto/faqs/) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Read and map the core concepts | Compare the fictional compile and runtime versions. |
| 2 | Work through the example | Explain why patching the runtime changes the release digest. |
| 3 | Check operational evidence | Choose the minimum compatibility evidence for a rollback. |

## Start-here bookmarks

- [Official guide](https://docs.aws.amazon.com/corretto/) for supported features and workflows.
- [Runtime selection](https://aws.amazon.com/corretto/faqs/) before tracing the worked design.
- [Container reports UnsupportedClassVersionError](https://docs.aws.amazon.com/corretto/) for the first diagnostic.
