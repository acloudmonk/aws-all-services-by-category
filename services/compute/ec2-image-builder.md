# EC2 Image Builder

[Compute](README.md) · [Amazon Linux](amazon-linux.md) · [Amazon EC2](amazon-ec2.md)

EC2 Image Builder automates creating, testing, and distributing machine or container images. Use a fictional Linux fleet to learn how an approved base image becomes a deployable artifact. References reviewed December 8, 2026.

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

### Design example

A reporting fleet should start from patched, consistent Linux images. Choose a base image, define a package and hardening component, and add a test that checks the required service starts. Specify how a known-good output replaces the previous image and how rollout can be reversed.

## Development and troubleshooting tools

Separate build, test, and distribution failures. Inspect component logs for the failed step and check build network access, permissions, and destination encryption or sharing settings. [Image Builder troubleshooting](https://docs.aws.amazon.com/imagebuilder/latest/userguide/troubleshooting.html)

## Videos and training

| Video | Creator | Focus |
| --- | --- | --- |
| [Automate image creation with EC2 Image Builder](https://www.youtube.com/watch?v=K5d2VdByohs) | Amazon Web Services | Official overview of automating machine image creation. |

## DevOps and infrastructure as code

Trace the pipeline references to its recipe, infrastructure, and distribution settings. Pin inputs where reproducibility is required. [CloudFormation Image Builder pipeline](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-imagebuilder-imagepipeline.html)

## Security and enterprise architecture

Treat image publication as a privileged release step. Review the build instance role, source component provenance, encryption and sharing of outputs, and the process for retiring vulnerable image versions. [Image Builder security best practices](https://docs.aws.amazon.com/imagebuilder/latest/userguide/security-best-practices.html)

## Study plan

1. Map one base image and two components to a recipe.
2. Choose a test and trace the build-to-release path.
3. Explain how a failed image distribution differs from a failed test.

## Start-here bookmarks

- [User guide](https://docs.aws.amazon.com/imagebuilder/latest/userguide/what-is-image-builder.html) · [FAQ](https://aws.amazon.com/image-builder/faqs/)
- [Image Builder recipes](https://docs.aws.amazon.com/imagebuilder/latest/userguide/manage-recipes.html) · [Pricing and cost reference](https://aws.amazon.com/image-builder/faqs/)
