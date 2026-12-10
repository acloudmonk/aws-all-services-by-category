# AWS CodePipeline

[Developer Tools](README.md) · [AWS CodeBuild](aws-codebuild.md) · [AWS CodeDeploy](aws-codedeploy.md) · [Amazon ECS](../containers/amazon-ecs.md) · [Amazon ECR](../containers/amazon-ecr.md)

AWS CodePipeline coordinates build, test, approval, and deployment stages in software release pipelines. Trace the exact artifact through build, approval, and deploy stages, and choose how concurrent executions and releases should behave. References reviewed December 8, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [Official guide](https://docs.aws.amazon.com/codepipeline/latest/userguide/welcome.html) | Review the current feature and setup model. |
| [Official FAQ](https://aws.amazon.com/codepipeline/faqs/) | Check scope, prerequisites, and supported scenarios. |
| [Pricing](https://aws.amazon.com/codepipeline/pricing/) | Check billable use for the intended configuration. |
| [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/codepipeline.html) | Review service limits and availability. |
| [Implementation reference](https://docs.aws.amazon.com/codepipeline/latest/APIReference/Welcome.html) | Review supported operations, command options, and properties. |
| [Getting-started walkthrough](https://docs.aws.amazon.com/codepipeline/latest/userguide/ecs-cd-pipeline.html) | Read the setup or operation sequence using the fictional inputs. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Stages, actions and artifacts](https://docs.aws.amazon.com/codepipeline/latest/userguide/concepts.html) | A pipeline execution links source revisions and action inputs and outputs. Map artifact names, action order and deployment identity before choosing a release gate. |
| [Pipeline types and execution modes](https://docs.aws.amazon.com/codepipeline/latest/userguide/pipeline-types-planning.html) | Review V1 and V2 feature and pricing differences. Select an execution mode that reflects whether revisions should queue, supersede or run in parallel. |
| [Manual approval and artifact identity](https://docs.aws.amazon.com/codepipeline/latest/userguide/approvals.html) | The reviewer needs the source revision, test evidence and approved image digest. Define the decision for an older execution that reaches approval after a newer candidate. |
| [ECS standard deploy action](https://docs.aws.amazon.com/codepipeline/latest/userguide/action-reference-ECS.html) | The action consumes an image definitions file and updates the service using a task definition revision. Review which running service task definition is the basis for the update. Treat a CodeDeploy-managed blue/green action as its own design. |

### Approve and release the checkout worker

**Design exercise** using fictional inputs.

The last approved worker uses D1. A release must update the existing queue-processing ECS service only after a reviewed build candidate passes tests. The team wants sequential release to that environment.

Model source C42, a CodeBuild artifact containing image definitions and candidate digest D2, then a manual gate and an ECS standard deployment action. Use an eligible execution mode that supports the intended sequencing. Record the approved execution ID and match the ECS image URI to the approved digest.

A manual gate provides a review point and adds potential delay. An older execution needs an explicit approval or superseding decision. A separate dependency and schema review protects the rollback path even after the ECS revision changes.

C42 and D2 pass together to the intended ECS service. If CodeBuild fails there is no deploy. If the candidate is rejected, D1 continues running. After a failed deployment, use the documented release or ECS rollback path and verify backlog recovery.

The approved standard ECS action uses a fictional `imagedefinitions.json` entry. D2 is represented by a synthetic digest and the registry domain is reserved for examples.

```json
[
  {
    "name": "checkout-worker",
    "imageUri": "registry.example.invalid/checkout-worker@sha256:2222222222222222222222222222222222222222222222222222222222222222"
  }
]
```

The reviewer checks the container name against the task definition, the digest against the C42 build record, and the execution mode for older pending candidates. [Image definitions file](https://docs.aws.amazon.com/codepipeline/latest/userguide/file-reference.html) · [Execution modes](https://docs.aws.amazon.com/codepipeline/latest/userguide/execution-modes.html)

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| The deployment uses an unexpected image or task revision | Check the execution's source ID, artifact name, image definitions content, and target service's current task definition. Compare the manual approval evidence with what the action consumed. | [Reference](https://docs.aws.amazon.com/codepipeline/latest/userguide/action-reference-ECS.html) |
| One commit appears to run twice | Inspect source triggers, connections, webhooks, polling and manual starts. Compare execution IDs and source revision before changing approval rules. | [Reference](https://docs.aws.amazon.com/codepipeline/latest/userguide/troubleshooting.html) |

## Videos and training

Use public recordings as viewing material. Check the current official documentation for supported versions, behavior and interface details.

### Foundations

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS CodePipeline Tutorial \| Build Your First CI/CD Pipeline](https://www.youtube.com/watch?v=DHe2-Ovi6VQ) | The Journey of DevOps | 2025-10 | Define a basic pipeline and trace its stages. |
| [AWS Devops CodePipeline Deep Dive \| Stages, Manual Approval,Artifact Flow & Full CI/CD Pipeline Demo](https://www.youtube.com/watch?v=GWAWfu-R-PU) | DheerajTechInsight | 2026-03 | Stage ordering, manual approval and artifacts. |

### Topic deep dives

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [How can I fix AWS CodePipeline when it runs twice?](https://www.youtube.com/watch?v=yS0PJ7pXaXk) | Amazon Web Services | 2021-08 | Investigate duplicate pipeline runs. |
| [Exploring CodePipeline V2: Real-World Deployment Challenges and New Features 2024 #devops #cicd](https://www.youtube.com/watch?v=U1CNA8zKWno) | Build. Automate. Ship Smarter in the Cloud. | 2024-11 | V2 pipeline capabilities and considerations. |
| [AWS re:Invent 2021 - Automating cross-account CI/CD pipelines \[REPEAT\]](https://www.youtube.com/watch?v=AF-pSRSGNks) | AWS Events | 2021-12 | Cross-account workflow and artifact boundaries. |
| [AWS CodePipeline (CI / CD) Tutorial with CDK](https://www.youtube.com/watch?v=EVDw0sdxaec) | Be A Better Dev | 2022-02 | Model the pipeline and its resources with CDK. |

### Architecture and project walkthroughs

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS re:Invent 2025 - Continuous integration and continuous delivery (CI/CD) for AWS (DVT202)](https://www.youtube.com/watch?v=rm9gPOlUxNY) | AWS Events | 2025-12 | Recent AWS delivery patterns. |
| [Back to Basics: Deploying Code to ECS](https://www.youtube.com/watch?v=lC_fxY9uBrw) | Amazon Web Services | 2024-05 | ECS deployment walkthrough and promotion. |
| [Project 18 of 100: Build a Prod CI/CD Pipeline on AWS \| ECS Blue/Green Deployment with CodePipeline](https://www.youtube.com/watch?v=gifdzDwpL6E) | CloudGuard Portfolio | 2026-05 | Blue/green deployment with pipeline gates. |
| [AWS CodePipeline  and Elastic  Beanstalk Full Deployment Guide \| Dev to Prod with Approval](https://www.youtube.com/watch?v=YDohAdEJe3Q) | No buddyaja | 2025-12 | Independent example of a manual gate from development to production. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| AWS CloudFormation | Review ExecutionMode, RoleArn, ArtifactStore and Stages together. Keep source revision, test report and image digest visible at the point of approval. | [CloudFormation CodePipeline Pipeline](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-codepipeline-pipeline.html) |
| Terraform AWS provider | Review stage transitions, artifact stores, action roles and manual approval placement. | [Terraform codepipeline](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/codepipeline) |
| AWS CLI and SDK | Read stage order, artifact paths and action configuration. Use the execution history to find the first failed or waiting action. | [CLI get-pipeline](https://docs.aws.amazon.com/cli/latest/reference/codepipeline/get-pipeline.html) · [Boto3 codepipeline](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/codepipeline.html) |
| CI/CD or operational review | Use the worked example to define the expected result and the evidence required before approving a configuration change. Review the rollback or handoff where applicable. | [CloudFormation CodePipeline Pipeline](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-codepipeline-pipeline.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Security and operational ownership | Separate permissions to change a pipeline, execute it, approve it, and deploy. Encrypt and scope artifact access and give production approval and rollback explicit owners. [CodePipeline security](https://docs.aws.amazon.com/codepipeline/latest/userguide/security.html) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Read and map the core concepts | Draw C42 and D2 through each action and identify the approved artifact. |
| 2 | Work through the example | Compare two candidate arrivals under queued and superseding execution models. |
| 3 | Check operational evidence | Decide which evidence is needed to stop a deployment or restore D1. |

## Start-here bookmarks

- [Official guide](https://docs.aws.amazon.com/codepipeline/latest/userguide/welcome.html) for supported features and workflows.
- [Stages, actions and artifacts](https://docs.aws.amazon.com/codepipeline/latest/userguide/concepts.html) before tracing the worked design.
- [The deployment uses an unexpected image or task revision](https://docs.aws.amazon.com/codepipeline/latest/userguide/action-reference-ECS.html) for the first diagnostic.
