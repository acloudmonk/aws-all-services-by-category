# AWS Deep Learning Containers

[Machine Learning & Artificial Intelligence](README.md) · [AWS Deep Learning AMIs](aws-deep-learning-amis.md) · [Amazon SageMaker AI](amazon-sagemaker-ai.md) · [Amazon ECR](../containers/amazon-ecr.md)

AWS Deep Learning Containers provide AWS-maintained framework container images. Image compatibility also depends on training or serving mode and the target platform. Choose a maintained framework image and validate container compatibility with a target training or inference platform. References reviewed December 8, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [User guide](https://aws.github.io/deep-learning-containers/) | Read the core service model and supported workflows. |
| [Official FAQ](https://aws.amazon.com/ai/machine-learning/containers/faqs/) | Check common questions and service scope. |
| [SageMaker AI pricing](https://aws.amazon.com/sagemaker/ai/pricing/) | Review one managed runtime cost model. Consider ECR, ECS, EKS, or EC2 pricing if the container runs there. |
| [Available AWS images](https://aws.github.io/deep-learning-containers/reference/available_images/) | Review frameworks and training or inference image identifiers. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Image variants and framework roles](https://aws.github.io/deep-learning-containers/reference/available_images/) | Compare training and inference images, framework versions, architectures and CPU or GPU variants. Pin the reviewed image digest for repeatability. |
| [Target platform integration](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/deep-learning-containers.html) | Separate what the framework image includes from what the host or managed platform provides, including accelerator support, identity and the network path to dependencies. |

### Compare two fictional model-serving images

**Design exercise** using fictional inputs.

A small CPU-serving workload needs an inference image for a specified runtime. One candidate is a training image with the right framework version, and one is a compatible inference image.

Choose the serving image and document its entry point, image digest, runtime expectations and model location. Use fixture responses to detect a dependency change.

An AWS-maintained image reduces build work and may contain a broader footprint than a custom image. A custom image needs stronger ownership of update and testing cadence.

The compatible candidate satisfies the offline manifest check. The training image fails the container-role check even though its framework version matches.

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| Container starts and then fails to load the model | Compare platform manifest, CPU or GPU variant, framework and serving entry point. Inspect model artifact accessibility and input shape. | [AWS guidance](https://aws.github.io/deep-learning-containers/reference/available_images/) |

## Videos and training

Use public recordings as viewing material. Check documentation for current behavior, interface details, and supported options.

### Foundations

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS Deep Learning Containers \| Amazon Web Services](https://www.youtube.com/watch?v=qAFUQwTFnkY) | Amazon Web Services | 2021-11 | Identify the purpose of AWS-maintained framework images. |

### Topic deep dives

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Deep Learning on AWS made simple - AWS Online Tech Talks](https://www.youtube.com/watch?v=1zn7UIHrVw0) | AWS Developers | 2022-05 | Compare deep learning environment choices in an AWS technical session. |

### Architecture and project walkthroughs

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Containers Office Hours \| S1 E3 – Build Your First Image and Store It in ECR](https://www.youtube.com/watch?v=29WbHPDyRIs) | Amazon Web Services | 2019-05 | Use this related ECR workflow to learn image identity and publishing when a project builds its own derivative image. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| Configuration and change review | Review the base image, target platform, registry identity and digest. Pair image promotion with dependency and model loading checks. | [AWS Deep Learning Containers source](https://github.com/aws/deep-learning-containers) |
| CI/CD or operational review | Use the worked example to define the expected result and the evidence required before approving a configuration change. Review the rollback or handoff where applicable. | [AWS Deep Learning Containers source](https://github.com/aws/deep-learning-containers) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Security and operational ownership | Restrict registry and deployment roles, review supply chain and runtime findings, and assign an owner for image replacement and rollback. [Amazon ECR image scanning](https://docs.aws.amazon.com/AmazonECR/latest/userguide/image-scanning.html) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Read and map the core concepts | Compare training and serving variants. |
| 2 | Work through the example | Explain the manifest mismatch in the fixture. |
| 3 | Check operational evidence | Design one model-load acceptance check for an approved image. |

## Start-here bookmarks

- [Overview](https://aws.github.io/deep-learning-containers/) for service boundaries and terminology.
- [Image variants and framework roles](https://aws.github.io/deep-learning-containers/reference/available_images/) for the first design decision.
- [Target platform integration](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/deep-learning-containers.html) for a workflow or operating concern to review next.
