# AWS Deep Learning AMIs

[Machine Learning & Artificial Intelligence](README.md) · [AWS Deep Learning Containers](aws-deep-learning-containers.md) · [Amazon SageMaker AI](amazon-sagemaker-ai.md) · [Amazon EC2](../compute/amazon-ec2.md)

AWS Deep Learning AMIs package supported machine learning environments for EC2. Instance type, image version, and runtime dependencies determine compatibility. Choose and verify a deep learning machine image against framework, driver and compute requirements. References reviewed December 8, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [User guide](https://docs.aws.amazon.com/dlami/latest/devguide/what-is-dlami.html) | Read the core service model and supported workflows. |
| [Deep Learning AMI support policy](https://docs.aws.amazon.com/dlami/latest/devguide/dlami-support-policy-table.html) | Check release and software support dates. |
| [EC2 pricing](https://aws.amazon.com/ec2/pricing/) | Estimate the costs of the host instance and related infrastructure. |
| [EC2 endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/ec2-service.html) | Review compute limits and Region support. |
| [Instance selection](https://docs.aws.amazon.com/dlami/latest/devguide/instance-select.html) | Compare supported accelerator and instance types. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Image selection and update policy](https://docs.aws.amazon.com/dlami/latest/devguide/appendix-ami-release-notes.html) | Check architecture, operating system, framework and accelerator compatibility. Use release notes and support policy when promoting an image. |
| [Instances and reproducibility](https://docs.aws.amazon.com/dlami/latest/devguide/instance-select.html) | Identify host memory, storage, accelerator and capacity constraints. Keep the workload and driver versions in a compatibility manifest. |

### Review a workstation image update

**Design exercise** using fictional inputs.

A fictional team needs PyTorch on a Linux instance and wants to keep its previous accelerator workflow after patching. It has only an offline runtime manifest and synthetic expected outputs.

Compare the old and proposed image, instance architecture and driver compatibility. Plan a smoke test that detects the intended accelerator and runs one small deterministic inference.

A maintained image reduces initial dependency setup. It still owns a full instance lifecycle, updates and access. An explicit compatibility check makes patch promotion reviewable.

A manifest mismatch stops promotion. A reviewed image case proceeds to a planned smoke test with accelerator evidence and unchanged expected output.

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| Framework runs on CPU in a GPU design | Check whether the instance and image support the accelerator, then compare the driver, framework build and active environment versions. | [AWS guidance](https://docs.aws.amazon.com/dlami/latest/devguide/instance-select.html) |

## Videos and training

Use public recordings as viewing material. Check documentation for current behavior, interface details, and supported options.

The recordings cover historical setup workflows. Check current operating systems, drivers, and support dates before selecting an image.

### Foundations

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Getting started with the AWS Deep Learning AMI](https://www.youtube.com/watch?v=xgeZC0L6_MQ) | Julien Simon | 2017-06 | Follow the original selection and setup of a deep-learning image. |

### Topic deep dives

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS Deep Learning setup](https://www.youtube.com/watch?v=8rjRfW4JM2I) | Jeremy Howard | 2016-12 | See a historical training environment setup and verify all image and software assumptions in current documentation. |

### Architecture and project walkthroughs

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Recitation 1 \| Setting Up AWS Deep Learning AMI and Google Colab](https://www.youtube.com/watch?v=g9D2BfYnkmw) | Carnegie Mellon University Deep Learning | 2019-08 | Review the university setup example and compare it with current releases. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| Configuration and change review | Record approved regional image IDs and the source release. Review launch templates, disk encryption, patching cadence and a rollback image. | [Amazon EC2 AMI lifecycle](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ami-lifecycle.html) |
| CI/CD or operational review | Use the worked example to define the expected result and the evidence required before approving a configuration change. Review the rollback or handoff where applicable. | [Amazon EC2 AMI lifecycle](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ami-lifecycle.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Security and operational ownership | Restrict runtime identity and notebook access and use approved image sources. Assign owners for support dates, instance enforcement, patching and shutdown when work ends. [Deep Learning AMI support policy](https://docs.aws.amazon.com/dlami/latest/devguide/dlami-support-policy-table.html) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Read and map the core concepts | Choose one supported instance and image match. |
| 2 | Work through the example | Explain the failure when the GPU path is incompatible. |
| 3 | Check operational evidence | Define image promotion and rollback evidence for a synthetic workload. |

## Start-here bookmarks

- [Overview](https://docs.aws.amazon.com/dlami/latest/devguide/what-is-dlami.html) for service boundaries and terminology.
- [Image selection and update policy](https://docs.aws.amazon.com/dlami/latest/devguide/appendix-ami-release-notes.html) for the first design decision.
- [Instances and reproducibility](https://docs.aws.amazon.com/dlami/latest/devguide/instance-select.html) for a workflow or operating concern to review next.
