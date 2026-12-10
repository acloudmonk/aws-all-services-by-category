# AWS App2Container

[Containers](README.md) · [Amazon ECR](amazon-ecr.md) · [Amazon ECS](amazon-ecs.md) · [Amazon EKS](amazon-eks.md) · [AWS Fargate](../compute/aws-fargate.md)

AWS App2Container analyzes supported applications running on servers and helps generate container and deployment artifacts. Learn to assess a legacy application's dependencies, review generated output, and choose a migration path that preserves required behavior. References reviewed December 8, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [App2Container overview](https://aws.amazon.com/app2container/) · [User Guide](https://docs.aws.amazon.com/app2container/latest/UserGuide/what-is-a2c.html) · [FAQ](https://aws.amazon.com/app2container/faqs/) | Check support, deployment targets, and how the migration tool fits. |
| [Getting started](https://docs.aws.amazon.com/app2container/latest/UserGuide/start-intro.html) · [Command reference](https://docs.aws.amazon.com/app2container/latest/UserGuide/a2c-commands.html) | Read the inventory, analysis, containerization, and artifact generation workflow. Commands are reading references for this lesson. |
| [Product pricing information](https://aws.amazon.com/app2container/) · [ECR quotas](https://docs.aws.amazon.com/general/latest/gr/ecr.html) · [ECS quotas](https://docs.aws.amazon.com/general/latest/gr/ecs-service.html) · [EKS quotas](https://docs.aws.amazon.com/general/latest/gr/eks.html) | Consider build, storage and runtime charges for the selected services. The tool's output still needs a target platform and its supported capacity. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Supported applications](https://docs.aws.amazon.com/app2container/latest/UserGuide/supported-applications.html) | Verify the source platform, runtime, configuration and target support. Review service and licensing dependencies separately for the chosen migration. |
| [Analyze first](https://docs.aws.amazon.com/app2container/latest/UserGuide/cmd-analyze.html) · [Container configuration](https://docs.aws.amazon.com/app2container/latest/UserGuide/config-containers.html) | Review detected processes, ports, dependencies and relevant inputs in the analysis output. Identify what must be supplied through environment settings, runtime identity or external storage. |
| [Review generated deployment artifacts](https://docs.aws.amazon.com/app2container/latest/UserGuide/config-deployment.html) · [Artifact generation command](https://docs.aws.amazon.com/app2container/latest/UserGuide/cmd-generate-appdeploy.html) | Review the generated image and selected ECS or EKS configuration before publishing or deploying. Set explicit resource sizing, role permissions, health checks, network paths and rollback ownership. |
| [Java migration example](https://docs.aws.amazon.com/prescriptive-guidance/latest/containerize-java-a2c/introduction.html) | Follow an official migration workflow on paper and identify where it needs application-specific compatibility tests and data migration. |

### Assess a legacy checkout reconciliation web app

**Design exercise** using fictional inputs.

A synthetic Java reconciliation service runs as a local process. It accepts internal HTTP requests, reads a database, and writes reports to a host directory. A scheduler runs outside the process, and a local file currently holds an environment-specific setting.

| Discovery | Migration decision |
| --- | --- |
| HTTP listener and bundled application runtime | Confirm the runtime is supported and compare the analysis with the known listener. Review the generated image entry point and health behavior. |
| Database and network access | Keep the database external. Specify the destination and auth retrieval mechanism in the runtime design. Check that the target subnet can reach it and the task identity has appropriate permissions. |
| Reports and scheduler | Choose an external storage path or a publication step for reports and move scheduling to a separately owned workflow. Define how a duplicate run is reconciled. |
| Local configuration file | Classify values and move appropriate settings or credentials to approved runtime configuration. Review the image and build context for accidental inclusion of environment-specific material. |
| Cutover | Preserve a prior application revision and compare the migrated service against sample authentication, report content and restart recovery. Retain a reversible traffic switch until those checks pass. |

A generated package can speed discovery and artifact creation. Changes to storage, scheduling, auth and operational response still need an explicit migration plan. The expected review output identifies what runs inside the image, which services the runtime reaches, and how the team will validate behavior before approving a cutover. [Container configuration](https://docs.aws.amazon.com/app2container/latest/UserGuide/config-containers.html) · [Deployment configuration](https://docs.aws.amazon.com/app2container/latest/UserGuide/config-deployment.html)

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| Analysis inventory misses a dependency | Compare the supported application inventory with a known synthetic dependency list. Check whether the dependency belongs to a side process, scheduled job, remote endpoint, or conditionally loaded configuration. | [Analyze command reference](https://docs.aws.amazon.com/app2container/latest/UserGuide/cmd-analyze.html) |
| The generated container would run but reports disappear after restart | Inspect paths that were left in the container filesystem and the intended external storage. Check app error handling and whether the runtime identity can write to the chosen location. | [Container configuration](https://docs.aws.amazon.com/app2container/latest/UserGuide/config-containers.html) |
| Generated deployment does not fit the target design | Check resource sizing, port declarations, health probes, external dependencies, permissions and deployment target support before approving changes. | [Deployment configuration](https://docs.aws.amazon.com/app2container/latest/UserGuide/config-deployment.html) |

## Videos and training

Use public recordings as viewing material. Review current AWS, Kubernetes or Red Hat documentation for current defaults, feature support and interface details.

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS What’s Next ft AWS App2Container](https://www.youtube.com/watch?v=Wodiyv4HBFE) | Amazon Web Services | 2020-08 | AWS overview of analysis and packaging from App2Container. |
| [AWS Tutorials - Using AWS App2Container to modernize apps into containerized apps](https://www.youtube.com/watch?v=4eUtp54mGpI) | AWS Tutorials | 2020-09 | Walk the analysis, containerization, and artifact generation stages. |
| [How to containerize a .NET application into Amazon ECS using AWS App2Container (A2C)](https://www.youtube.com/watch?v=UH00bPngaVI) | Amazon Web Services | 2021-03 | Review a .NET migration to ECS and identify target-specific assumptions. |
| [AWS re:Invent 2021 - Learn how to modernize your Microsoft Windows workloads on AWS](https://www.youtube.com/watch?v=Zxs89pcDXLU) | AWS Events | 2021-12 | Understand App2Container in a historical Windows modernization discussion. Check supported applications and version details in the guide. |

Some recordings use earlier versions of the tool or walkthrough interfaces. Check the current supported application and target documentation before adapting an example.

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| Configuration and change review | Review App2Container analysis, containerization and deployment output at separate checkpoints. Keep an approved artifact digest, a reviewed ECS or EKS manifest, and an external dependency list. Use fictional examples for source paths and settings. The pipeline for the target service owns repeatable deployment and rollback. | [App2Container commands](https://docs.aws.amazon.com/app2container/latest/UserGuide/a2c-commands.html) · [Generate application deployment artifacts](https://docs.aws.amazon.com/app2container/latest/UserGuide/cmd-generate-appdeploy.html) |
| CI/CD or operational review | Use the worked example to define the expected result and the evidence required before approving a configuration change. Review the rollback or handoff where applicable. | [App2Container commands](https://docs.aws.amazon.com/app2container/latest/UserGuide/a2c-commands.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Security and operational ownership | Have the source owner approve inventory and access. Review artifacts for data, configuration and credentials before publishing. Separate migration tool permissions from the build and runtime roles, and confirm the target workload receives only necessary identities, network paths and storage access. Define responsibility for comparing application state during rollback. [App2Container security](https://docs.aws.amazon.com/app2container/latest/UserGuide/sec-a2c-chapter.html) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Read and map the core concepts | Compare the fictional source runtime with the support matrix and list the application dependencies to verify. |
| 2 | Work through the example | Classify which dependencies belong in the package, runtime configuration, external storage, and a scheduled workflow. |
| 3 | Check operational evidence | Write a paper cutover and reversibility test matrix for the legacy reconciliation service. |

## Start-here bookmarks

- [Supported applications](https://docs.aws.amazon.com/app2container/latest/UserGuide/supported-applications.html) for scope.
- [App2Container workflow](https://docs.aws.amazon.com/app2container/latest/UserGuide/start-intro.html) for analysis and packaging.
- [Deployment configuration](https://docs.aws.amazon.com/app2container/latest/UserGuide/config-deployment.html) for artifact review.
