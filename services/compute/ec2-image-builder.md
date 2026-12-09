# EC2 Image Builder

[Compute](README.md) · [Amazon Linux](amazon-linux.md) · [Amazon EC2](amazon-ec2.md)

EC2 Image Builder automates creating, testing, and distributing machine or container images. Use a fictional Linux fleet to learn how an approved base image becomes a deployable artifact. References reviewed December 9, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [Product overview](https://aws.amazon.com/image-builder/) · [User guide](https://docs.aws.amazon.com/imagebuilder/latest/userguide/what-is-image-builder.html) · [FAQ](https://aws.amazon.com/image-builder/faqs/) | Start with the service model and current capabilities. |
| [Pricing and cost reference](https://aws.amazon.com/image-builder/faqs/) | Image Builder has no additional service charge for its basic image build functionality. Review the charges for supporting build and test instances, image storage, scanning or logging where enabled, and distribution. |
| [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/imagebuilder.html) | Check availability and relevant resource constraints before designing a workload. |
| [AWS CLI reference](https://docs.aws.amazon.com/cli/latest/reference/imagebuilder/) | Read parameter names and the API concepts behind common operations. |

## Topic-wise references

| Topic | What to know | Reference |
| --- | --- | --- |
| Components and recipes | A component defines steps to customize or test an image. A recipe ties a base image to selected component versions. | [Image Builder recipes](https://docs.aws.amazon.com/imagebuilder/latest/userguide/manage-recipes.html) |
| Build and test infrastructure | An infrastructure configuration defines resources and settings for the build and test environment. A pipeline orchestrates the stages that turn a recipe into an image. | [Infrastructure configuration](https://docs.aws.amazon.com/imagebuilder/latest/userguide/manage-infra-config.html) |
| Distribution | Distribution settings control how outputs are made available in target Regions or accounts as supported. Plan promotion from a tested output to the image a deployment consumes. | [Distribution settings](https://docs.aws.amazon.com/imagebuilder/latest/userguide/manage-distribution-settings.html) |
| Image retention | Image Builder lifecycle policies can manage eligible image resources. Keep rollback versions available for the required window and account for copied AMIs and their underlying snapshots. | [AWS documentation](https://docs.aws.amazon.com/imagebuilder/latest/userguide/lifecycle-policy-execution.html) |

### Design example

**Verification** Design exercise.

A fleet team needs an AL2023 image with a tested application build and a way to withdraw a bad release. Use Image Builder to produce a versioned artifact before telling EC2 to use it.

| Stage | Decision |
| --- | --- |
| Build | Pin the base image and component versions. Apply approved packages and hardening in the build stage and record the recipe used for the release. |
| Test | Verify the service starts from a clean boot and can read its configuration without embedding secrets. Block promotion when the test fails. |
| Distribute and promote | Define the Region and account targets. Verify sharing and encryption at the destination, then update the EC2 launch template to the approved image. Image creation and fleet deployment are separate steps. |
| Roll back and retire | Keep at least the required prior known-good release under the team's rollback policy. Check which launch configurations still refer to each image before lifecycle cleanup. |

An image pipeline can finish successfully while a consumer still points to the previous AMI. Explicitly record which output was promoted and which launch template version uses it.

[Image Builder workflow stages](https://docs.aws.amazon.com/imagebuilder/latest/userguide/manage-image-workflows.html) · [Lifecycle policies](https://docs.aws.amazon.com/imagebuilder/latest/userguide/lifecycle-policy-execution.html)

## Development and troubleshooting tools

Separate build, test, and distribution failures. Inspect component logs for the failed step and check build network access, permissions, and destination encryption or sharing settings. [Image Builder troubleshooting](https://docs.aws.amazon.com/imagebuilder/latest/userguide/troubleshooting.html)

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| Image build passes, but a target account cannot use the output | Inspect distribution settings, AMI launch permissions, and the destination encryption configuration. Confirm the correct artifact and Region before debugging the instance launch. | [Image Builder distribution settings](https://docs.aws.amazon.com/imagebuilder/latest/userguide/manage-distribution-settings.html) |
| A new build uses an unexpected base image | Compare the recipe's parent image selector with the resolved image and recipe version. Pin the tested input before repeating the build. | [Image Builder pipeline configuration](https://docs.aws.amazon.com/imagebuilder/latest/userguide/start-build-image-pipeline.html) |

## Videos and training

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Automate Image Creation in AWS with EC2 Image Builder](https://www.youtube.com/watch?v=K5d2VdByohs) | Amazon Web Services | 2020-07 | **Service overview.** Official overview of automating machine image creation. |
| [Back to Basics: Automating Virtual Machine Image Creation](https://www.youtube.com/watch?v=SdldcfRV8Gc) | Amazon Web Services | 2024-03 | **Image automation workflow.** Review the build, validation, and release stages as separate decisions. |
| [AWS EC2 Image Builder Tutorial: How to Build and Test Images](https://www.youtube.com/watch?v=iw8TFEJp0fc) | Infra with Serge | 2024-11 | **Build and test project.** Follow the pipeline, image recipe, and test choices in a worked example. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| AWS CloudFormation | Trace the pipeline references to its recipe, infrastructure, and distribution settings. Pin inputs where reproducibility is required. | [CloudFormation Image Builder pipeline](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-imagebuilder-imagepipeline.html) |
| Terraform AWS provider | Review recipe, test configuration, infrastructure, distribution and schedule as separately versioned inputs. | [Terraform imagebuilder_image_pipeline](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/imagebuilder_image_pipeline) |
| AWS CLI and SDK | Compare pipeline-produced image versions and outcomes. Verify destination distribution separately from the image's build and test stages. | [CLI list-image-pipeline-images](https://docs.aws.amazon.com/cli/latest/reference/imagebuilder/list-image-pipeline-images.html) · [Boto3 imagebuilder](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/imagebuilder.html) |
| CI/CD or operational review | Review a fictional patch build against a pinned base image and test results. Publish only approved artifacts and retain a known-good image for rollback. | [EC2 Image Builder pipeline configuration](https://docs.aws.amazon.com/imagebuilder/latest/userguide/start-build-image-pipeline.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Build provenance and release authority | Treat image publication as a privileged release step. Review the build instance role, source component provenance, encryption and sharing of outputs, and the process for retiring vulnerable image versions. [Image Builder security best practices](https://docs.aws.amazon.com/imagebuilder/latest/userguide/security-best-practices.html) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Map one base image and two components to a recipe. | Identify which inputs pin the base image and build or test components. |
| 2 | Choose a test and trace the build-to-release path. | State what must pass before publishing a new AMI. |
| 3 | Explain how a failed image distribution differs from a failed test. | Isolate a test failure from a sharing, encryption or distribution failure. |

## Start-here bookmarks

- [User guide](https://docs.aws.amazon.com/imagebuilder/latest/userguide/what-is-image-builder.html) · [FAQ](https://aws.amazon.com/image-builder/faqs/)
- [Image Builder recipes](https://docs.aws.amazon.com/imagebuilder/latest/userguide/manage-recipes.html) · [Pricing and cost reference](https://aws.amazon.com/image-builder/faqs/)
