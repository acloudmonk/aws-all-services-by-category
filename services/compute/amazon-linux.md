# Amazon Linux

[Compute](README.md) · [Amazon EC2](amazon-ec2.md) · [EC2 Image Builder](ec2-image-builder.md)

Amazon Linux is a family of AWS-maintained operating systems. This lesson focuses on Amazon Linux 2023 (AL2023) as the base image for a fictional EC2 fleet, with emphasis on repeatable package updates and image maintenance. References reviewed December 9, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [Product overview](https://aws.amazon.com/linux/amazon-linux-2023/) · [User guide](https://docs.aws.amazon.com/linux/al2023/ug/what-is-amazon-linux.html) · [FAQ](https://aws.amazon.com/linux/amazon-linux-2023/faqs/) | Start with the service model and current capabilities. |
| [Pricing and cost reference](https://aws.amazon.com/ec2/pricing/) | Use EC2 or the chosen hosting platform's pricing. The OS does not have its own AWS service endpoint or independent usage quota. |
| [Underlying AWS quotas](https://docs.aws.amazon.com/general/latest/gr/ec2-service.html) | Check the limits of the infrastructure that runs the workload. |
| [Technical reference](https://docs.aws.amazon.com/linux/al2023/ug/deterministic-upgrades.html) | Review the configuration and operations relevant to the tool. |

## Topic-wise references

| Topic | What to know | Reference |
| --- | --- | --- |
| Image and architecture | Match the AL2023 image architecture to the selected compute. EC2 AMIs and container base images have different operational purposes and package sets. | [AL2023 User Guide](https://docs.aws.amazon.com/linux/al2023/ug/what-is-amazon-linux.html) |
| Versioned package repositories | AL2023 AMIs are tied to a specific repository release by default. Track the base image and repository version so image rebuilds and patch rollouts are reproducible. | [Deterministic upgrades](https://docs.aws.amazon.com/linux/al2023/ug/deterministic-upgrades.html) |
| Support windows | Consult the release and support policy for the OS version and packages in use before planning a migration from older Amazon Linux releases. | [Release cadence](https://docs.aws.amazon.com/linux/al2023/ug/release-cadence.html) |
| Default boot and package behavior | Choose the AMI variant that fits the workload. AL2023 uses DNF and versioned repositories. Validate package availability and scripts copied from older releases before treating them as equivalent. | [AWS documentation](https://docs.aws.amazon.com/linux/al2023/ug/deterministic-upgrades.html) |

### Design example

**Verification** Design exercise.

The reporting fleet has a package security update to roll out. A deterministic image build records the AL2023 AMI, CPU architecture, repository release, and application dependencies. Use this sequence to keep rebuilds and rollout decisions auditable.

| Stage | What the team records |
| --- | --- |
| Inspect | Identify the affected package and the Amazon Linux security advisory. Confirm which repository release contains the update. |
| Build and verify | Produce a new image from explicit inputs. Verify that the application starts, its dependencies resolve, and its logs contain no errors. Use the same architecture as the deployment target. |
| Roll out | Replace a small portion of the fleet with the new image and compare health checks before expanding. Preserve the previous launch template and image as a rollback path. |
| Recover | Roll back to the previous image for a failed application rollout and track any security exposure until a corrected image is ready. Report data remains in its external store. |

For an interactive troubleshooting session, distinguish the OS release from the package repository release. A package can be unavailable because of a pinned repository, architecture, or dependency constraint.

[Amazon Linux Security Center](https://alas.aws.amazon.com/) · [Deterministic upgrades](https://docs.aws.amazon.com/linux/al2023/ug/deterministic-upgrades.html)

## Development and troubleshooting tools

If a package update does not appear, check the distribution release and pinned repository first. If a binary will not run, compare its architecture with that of the instance or image. [AL2023 release notes](https://docs.aws.amazon.com/linux/al2023/release-notes/)

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| New build and an older instance show different package versions | Compare the AMI and repository releases before assuming the package update failed. Also check the architecture and package name. | [Deterministic upgrades](https://docs.aws.amazon.com/linux/al2023/ug/deterministic-upgrades.html) |
| A patch is missing after a new image is built | Check the repository release, selected package version and AMI build manifest. Identify whether the package resolution was pinned to an older release. | [Deterministic upgrades](https://docs.aws.amazon.com/linux/al2023/ug/deterministic-upgrades.html) |

## Videos and training

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [What is Amazon Linux 2023 \| Amazon Web Services](https://www.youtube.com/watch?v=sxPqBT19bfA) | Amazon Web Services | 2023-03 | **Service overview.** Overview of AL2023 and the release model. |
| [AWS re:Invent 2023 - Amazon Linux 2023 and beyond (CMP336)](https://www.youtube.com/watch?v=VRqazCsTbZk) | AWS Events | 2023-12 | **OS release model.** Review the design and lifecycle of AL2023. Check the current release policy for dates. |
| [Introduction to Amazon Linux 2023 - Tutorial](https://www.youtube.com/watch?v=nQ0kNOw68MI) | Fahd Mirza | 2023-03 | **Getting started.** See how the Linux distribution appears in an EC2 workflow before studying fleet maintenance. |
| [How do I keep my Amazon EC2 Linux instance updated with the latest patches and security updates?](https://www.youtube.com/watch?v=9OPIU5ox5VU) | Amazon Web Services | 2026-08 | **Security updates.** Learn the general patching workflow. Cross-check AL2023 repository behavior in its own guide. |
| [Automate Image Creation in AWS with EC2 Image Builder](https://www.youtube.com/watch?v=K5d2VdByohs) | Amazon Web Services | 2020-07 | Follow an image build and identify where to pin the Amazon Linux base and validate package changes before publishing an AMI. This covers the image pipeline used by the fleet. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| AWS CloudFormation | Version the Linux base image and package sources. Use declared image build components to make the intended fleet configuration reviewable. | [EC2 Image Builder workflow](https://docs.aws.amazon.com/imagebuilder/latest/userguide/what-is-image-builder.html) · [CloudFormation Image Builder Component](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-imagebuilder-component.html) |
| Terraform AWS provider | Version the build instructions for an AL2023 image and review the pinned operating system and repository inputs before rebuilding. | [Terraform imagebuilder_component](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/imagebuilder_component) |
| AWS CLI and SDK | Compare AMI ID, owner and architecture with the fleet manifest. Check the AMI repository release and installed packages using the AL2023 package tools. | [CLI describe-images](https://docs.aws.amazon.com/cli/latest/reference/ec2/describe-images.html) · [Boto3 ec2](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/ec2.html) |
| CI/CD or operational review | Review a synthetic package manifest and repository release before promoting an image. Keep the earlier image ID and require a boot and application check on the replacement. | [AL2023 deterministic upgrades](https://docs.aws.amazon.com/linux/al2023/ug/deterministic-upgrades.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| OS lifecycle and patch ownership | Review the OS support window, package advisories, and update cadence. Validate workload compatibility before rollout and record which system packages the workload actually needs. [AL2023 FAQs](https://aws.amazon.com/linux/amazon-linux-2023/faqs/) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Differentiate an EC2 AMI and a Linux container image. | Identify which fleet artifact boots an EC2 guest and which artifact runs as a container. |
| 2 | Explain how the same package manifest can resolve differently across repository versions. | Show how a pinned repository release can affect package selection. |
| 3 | Sketch a patch rollout and rollback across a fleet. | Record the checks to promote a patched image and the image ID to restore. |

## Start-here bookmarks

- [User guide](https://docs.aws.amazon.com/linux/al2023/ug/what-is-amazon-linux.html) · [FAQ](https://aws.amazon.com/linux/amazon-linux-2023/faqs/)
- [AL2023 User Guide](https://docs.aws.amazon.com/linux/al2023/ug/what-is-amazon-linux.html) · [Pricing and cost reference](https://aws.amazon.com/ec2/pricing/)
