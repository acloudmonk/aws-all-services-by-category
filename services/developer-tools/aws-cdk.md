# AWS Cloud Development Kit (AWS CDK)

[Developer Tools](README.md) · [AWS CloudFormation](../management-governance/aws-cloudformation.md) · [Amazon ECS](../containers/amazon-ecs.md) · [AWS CodePipeline](aws-codepipeline.md)

AWS Cloud Development Kit (AWS CDK) defines cloud infrastructure in programming languages and produces AWS CloudFormation templates. Choose a construct level, review synthesized CloudFormation, and protect stable resource identity across a refactor. References reviewed December 8, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [Official guide](https://docs.aws.amazon.com/cdk/v2/guide/home.html) | Review the current feature and setup model. |
| [Official FAQ](https://aws.amazon.com/cdk/faqs/) | Check scope, prerequisites, and supported scenarios. |
| [Implementation reference](https://docs.aws.amazon.com/cdk/api/v2/) | Review supported operations, command options, and properties. |
| [Getting-started walkthrough](https://docs.aws.amazon.com/cdk/v2/guide/getting_started.html) | Read the setup or operation sequence using the fictional inputs. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Constructs and composition](https://docs.aws.amazon.com/cdk/v2/guide/constructs.html) | L1 constructs map to CloudFormation resources, L2 constructs model AWS resources with defaults and helpers, and L3 constructs express patterns. Inspect the synthesized settings and permissions at every level. |
| [Synthesis and context](https://docs.aws.amazon.com/cdk/v2/guide/context.html) | Synthesis emits an assembly and templates. Context lookups can require AWS access and can alter generated output. Supply fictional inputs and avoid account-dependent lookups in this exercise. |
| [Testing and change review](https://docs.aws.amazon.com/cdk/v2/guide/testing.html) | Use assertions on specific generated resources and properties. Check stateful logical IDs and replacement implications before reviewing infrastructure changes. |
| [Bootstrap and deployment boundaries](https://docs.aws.amazon.com/cdk/v2/guide/bootstrapping.html) | Review asset storage, deployment roles, and trust boundaries in the documented bootstrap model. Model a separate deployment approval and use local template review for the exercise. |

### Review the checkout worker stack

**Design exercise** using fictional inputs.

A fictional worker runs on ECS with a queue and a processing DLQ. The platform team wants to refactor its construct hierarchy and keep the queue and its messages.

Compare two pre-synthesized fictional templates. Match logical IDs and inspect queue encryption, redrive relationship, and task and execution roles. Keep old resource identity or use a supported reviewed refactor method before allowing a change that would replace the queue.

Reusable constructs shorten application code. Their defaults, logical ID paths, and permissions still affect stateful resources. Focus assertions on reviewed behavior and preserve evidence for operations that require an AWS account.

The review rejects a queue whose logical ID changed without a preservation plan, accepts a harmless code refactor with equivalent resources, and keeps the existing ECS digest and queue acknowledgement contract.

| Synthetic template comparison | Review outcome |
| --- | --- |
| `WorkerQueueA1` keeps its logical ID, encryption and DLQ target | Continue to the remaining property and permission checks. |
| `WorkerQueueA1` disappears and `CheckoutQueueB2` is introduced | Treat it as a possible replacement. Check the state-preserving change options before approving. |

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| A synth comparison shows a new queue and deletion of the original | Check construct ID and path, resource type, and logical ID. Reconcile deployment dependencies and removal policy before treating the change as a refactor. | [Reference](https://docs.aws.amazon.com/cdk/v2/guide/identifiers.html) |
| An offline synth attempts a lookup | Review environment-bound constructs and missing context. For the design exercise, replace the lookup with an explicitly defined fixture or inspect previously synthesized templates. | [Reference](https://docs.aws.amazon.com/cdk/v2/guide/context.html) |

## Videos and training

Use public recordings as viewing material. Check the current official documentation for supported versions, behavior and interface details.

### Foundations

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Infrastructure as Code for Beginners (AWS CDK)](https://www.youtube.com/watch?v=TXQpWbH56q8) | AWS Developers | 2026-05 | Infrastructure as code foundations. |
| [AWS CDK Crash Course for Beginners](https://www.youtube.com/watch?v=D4Asp5g4fp8) | Be A Better Dev | 2024-03 | Stack composition and a worked example. |

### Topic deep dives

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS CDK L1, L2 and L3 constructs explained](https://www.youtube.com/watch?v=-bNco76qdvA) | Master AWS with Yan | 2023-12 | Construct levels and their properties. |
| [Advanced AWS CDK Best Practices](https://aws.amazon.com/video/watch/5cdb2fc28df/) | Amazon Web Services | 2024-11 | Advanced CDK design practices. |
| [TypeScript CDK Workshop - Updated Feb 2024!](https://www.youtube.com/watch?v=mUUrOgwOCEw) | Complete Coding - Master AWS Serverless  | 2024-02 | TypeScript workshop and synthesis workflow. |

### Architecture and project walkthroughs

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [How to Develop CDK Applications in Python \| Crash Course](https://www.youtube.com/watch?v=rEw8ZNF2gc8) | Print and Make | 2024-01 | Build CDK applications with Python. |
| [AWS CodePipeline (CI / CD) Tutorial with CDK](https://www.youtube.com/watch?v=EVDw0sdxaec) | Be A Better Dev | 2022-02 | Model a release pipeline in CDK. |
| [AWS CDK CICD with GitHub actions - full course - Python/TypeScript](https://www.youtube.com/watch?v=VvfeL9tqobs) | Concise Developer | 2023-10 | GitHub Actions integration and infrastructure review. |
| [Simplifying Cross Account Deployments with the AWS CDK](https://www.youtube.com/watch?v=V9oPcUneWbc) | CDK Live! | 2024-01 | Cross-account deployment boundaries. |
| [AWS re:Invent 2021 - Automating cross-account CI/CD pipelines \[REPEAT\]](https://www.youtube.com/watch?v=AF-pSRSGNks) | AWS Events | 2021-12 | Cross-account CI/CD architecture and approvals. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| Configuration and change review | Review generated Queue and ECS properties. Assert encryption, the intended redrive target, and task-role separation. Treat bootstrap and asset publication as separately reviewed operations. | [CDK assertions](https://docs.aws.amazon.com/cdk/v2/guide/testing.html) |
| CI/CD or operational review | Use the worked example to define the expected result and the evidence required before approving a configuration change. Review the rollback or handoff where applicable. | [CDK assertions](https://docs.aws.amazon.com/cdk/v2/guide/testing.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Security and operational ownership | Restrict bootstrap trust and deployment privileges. Review dependencies and generated IAM, and assign owners for asset retention, resource replacement, and rollback. [CDK security](https://docs.aws.amazon.com/cdk/v2/guide/security.html) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Read and map the core concepts | Compare the two fictional queue templates and identify the resource change that could cause replacement. |
| 2 | Work through the example | Explain which inputs make synthesis repeatable and which constructs require AWS context. |
| 3 | Check operational evidence | Name the assertions and manual approvals for the worker stack. |

## Start-here bookmarks

- [Official guide](https://docs.aws.amazon.com/cdk/v2/guide/home.html) for supported features and workflows.
- [Constructs and composition](https://docs.aws.amazon.com/cdk/v2/guide/constructs.html) before tracing the worked design.
- [A synth comparison shows a new queue and deletion of the original](https://docs.aws.amazon.com/cdk/v2/guide/identifiers.html) for the first diagnostic.
