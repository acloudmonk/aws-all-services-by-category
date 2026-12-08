# Amazon Linux

[Compute](README.md) · [Amazon EC2](amazon-ec2.md) · [EC2 Image Builder](ec2-image-builder.md)

Amazon Linux is a family of AWS-maintained operating systems. This lesson focuses on Amazon Linux 2023 (AL2023) as the base image for a fictional EC2 fleet, with emphasis on repeatable package updates and image maintenance. References reviewed December 8, 2026.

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

### Design example

For the reporting fleet, define which AL2023 AMI and repository version an image pipeline should consume. Propose a staged image replacement after a package security update and a rollback to a known-good AMI.

## Development and troubleshooting tools

If a package update does not appear, check the distribution release and pinned repository first. If a binary will not run, compare its architecture with that of the instance or image. [AL2023 release notes](https://docs.aws.amazon.com/linux/al2023/release-notes/)

## Videos and training

| Video | Creator | Focus |
| --- | --- | --- |
| [What is Amazon Linux 2023?](https://www.youtube.com/watch?v=sxPqBT19bfA) | Amazon Web Services | Overview of AL2023 and the release model. |

## DevOps and infrastructure as code

Version the Linux base image and package sources. Use declared image build components to make the intended fleet configuration reviewable. [EC2 Image Builder workflow](https://docs.aws.amazon.com/imagebuilder/latest/userguide/what-is-image-builder.html)

## Security and enterprise architecture

Review the OS support window, package advisories, and update cadence. Validate workload compatibility before rollout and record which system packages the workload actually needs. [AL2023 FAQs](https://aws.amazon.com/linux/amazon-linux-2023/faqs/)

## Study plan

1. Differentiate an EC2 AMI and a Linux container image.
2. Explain how the same package manifest can resolve differently across repository versions.
3. Sketch a patch rollout and rollback across a fleet.

## Start-here bookmarks

- [User guide](https://docs.aws.amazon.com/linux/al2023/ug/what-is-amazon-linux.html) · [FAQ](https://aws.amazon.com/linux/amazon-linux-2023/faqs/)
- [AL2023 User Guide](https://docs.aws.amazon.com/linux/al2023/ug/what-is-amazon-linux.html) · [Pricing and cost reference](https://aws.amazon.com/ec2/pricing/)
