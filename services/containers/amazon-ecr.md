# Amazon Elastic Container Registry (ECR)

[Containers](README.md) · [Amazon ECS](amazon-ecs.md) · [Amazon EKS](amazon-eks.md) · [AWS IAM](../security-identity-compliance/aws-iam.md)

Amazon ECR stores and distributes container images and compatible artifacts. Learn to promote a tested image by digest, decide who can publish and pull it, and diagnose registry or network problems before they interrupt a deployment. References reviewed December 8, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [ECR overview](https://aws.amazon.com/ecr/) · [Private registry guide](https://docs.aws.amazon.com/AmazonECR/latest/userguide/what-is-ecr.html) · [ECR Public guide](https://docs.aws.amazon.com/AmazonECR/latest/public/what-is-ecr.html) · [FAQ](https://aws.amazon.com/ecr/faqs/) | Compare private and public distribution, authentication, and repository features. |
| [Getting started](https://docs.aws.amazon.com/AmazonECR/latest/userguide/getting-started-cli.html) · [ECR API reference](https://docs.aws.amazon.com/AmazonECR/latest/APIReference/Welcome.html) · [CLI command reference](https://docs.aws.amazon.com/cli/latest/reference/ecr/) | Read the repository and image workflows. Trace which operations need registry credentials and which manage resources. |
| [ECR pricing](https://aws.amazon.com/ecr/pricing/) · [Private ECR endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/ecr.html) · [ECR Public endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/ecr-public.html) | Review storage, applicable transfer, and request and repository limits for the selected registry. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Repositories, images and artifact formats](https://docs.aws.amazon.com/AmazonECR/latest/userguide/Repositories.html) · [Multi-architecture images](https://docs.aws.amazon.com/AmazonECR/latest/userguide/docker-push-multi-architecture-image.html) | Repositories group images and policies. An image tag is a human-readable reference and a digest identifies the manifest or image index by content. Check platform compatibility when publishing an index with several architecture variants. |
| [Tag mutability](https://docs.aws.amazon.com/AmazonECR/latest/userguide/image-tag-mutability.html) | Choose a stable release-tag policy. Use digest references in deployment manifests and record the tag for discovery. Review any configured tag mutability exclusions and which actors can delete images. |
| [Authorization token](https://docs.aws.amazon.com/AmazonECR/latest/userguide/registry_auth.html) · [Repository policies](https://docs.aws.amazon.com/AmazonECR/latest/userguide/repository-policies.html) | Derive short-lived registry access from an authorized IAM principal. Scope build and runtime roles separately and check account, Region, and repository resource policy. |
| [Image scanning](https://docs.aws.amazon.com/AmazonECR/latest/userguide/image-scanning.html) | Choose basic or Inspector-backed enhanced scanning according to package coverage and the expected finding lifecycle. Define what blocks promotion, how exceptions expire, and who acts on new findings for deployed images. |
| [Lifecycle policies](https://docs.aws.amazon.com/AmazonECR/latest/userguide/LifecyclePolicies.html) · [Replication](https://docs.aws.amazon.com/AmazonECR/latest/userguide/replication.html) · [Pull-through cache](https://docs.aws.amazon.com/AmazonECR/latest/userguide/pull-through-cache.html) | Preview deletion eligibility before expiring artifacts. Verify the required digest after replication. Treat a cached upstream base image and the approved application release as separate ownership decisions. |
| [Private endpoints](https://docs.aws.amazon.com/AmazonECR/latest/userguide/vpc-endpoints.html) | A private image pull can depend on ECR interface endpoints, an S3 path for layers, DNS, security groups, and execution-role permissions. Read the requirements for the runtime and platform version. |

### Promote the checkout worker image

**Design exercise** using fictional inputs.

The checkout fulfillment queue already defines the work contract. A pipeline prepares a container image for a worker that receives these orders and starts the existing fulfillment workflow. The pipeline has a private repository for the worker. It must promote the same tested artifact and keep one prior version available for rollback.

| Step | Expected result |
| --- | --- |
| Build release candidate | Assign a release tag such as `checkout-1.2.0` to approved build content and record its synthetic digest, called D1 in this exercise. Check that its manifest supports the target operating system and CPU architecture. |
| Validate and promote | Associate the scan and approval evidence with D1. In a separate deployment record, choose `<registry>/checkout-worker@sha256:<D1>`. Confirm the same digest exists at a secondary registry if regional replication is part of the design. |
| Release again | Build D2 under a new immutable release tag. Verify that workloads still pinned to D1 pick up D2 only via a reviewed change to the deployment reference. |
| Roll back | Restore the workload's D1 reference and allow its runtime to pull from the approved registry. Preview lifecycle retention to ensure D1 and associated rollback evidence remain available. |

Pinning by digest makes the artifact choice repeatable. Promotion and retention then become explicit controls that the release team owns. Budget for retained layers and replicas, and model what happens if the only approved digest is accidentally expired. [Tag immutability](https://docs.aws.amazon.com/AmazonECR/latest/userguide/image-tag-mutability.html) · [Lifecycle policy previews](https://docs.aws.amazon.com/AmazonECR/latest/userguide/lpp_creation.html)

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| A private worker fails to pull its image during startup | Check the image reference and Region, then inspect the runtime principal, repository policy and registry auth. Verify DNS and the ECR, S3 and log delivery paths for the selected networking design. | [ECR pull troubleshooting](https://docs.aws.amazon.com/AmazonECR/latest/userguide/common-errors-docker.html) · [ECR on ECS](https://docs.aws.amazon.com/AmazonECR/latest/userguide/ECR_on_ECS.html) |
| Production still runs the previous digest | Compare the release record, task or Pod image reference, and the intended registry. Check rollout progress and platform metadata. Verify the digest in the replica registry before starting new workers there. | [ECR replication](https://docs.aws.amazon.com/AmazonECR/latest/userguide/replication.html) |
| A pending lifecycle rule would expire a rollback candidate | Inspect the preview results and identify which rule selected the digest. Change the eligibility or retention design before applying it. | [Lifecycle rules](https://docs.aws.amazon.com/AmazonECR/latest/userguide/LifecyclePolicies.html) |

## Videos and training

Use public recordings as viewing material. Review current AWS, Kubernetes or Red Hat documentation for current defaults, feature support and interface details.

### Foundations

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS ECR Tutorial for Beginners: Build, Push and Pull a Docker Image](https://www.youtube.com/watch?v=RWuYB2ZRfjA) | Laxmi Kant \| KGP Talkie | 2026-12 | Independent build, push, and pull walkthrough. |
| [Amazon ECR: Managing Container Images and Security Scanning](https://www.youtube.com/watch?v=2JpCkOGQfpw) | Cloud Explainers | 2026-02 | Repository operations and container image scanning concepts. |

### Topic deep dives

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS re:Invent 2021 - Up-level your container image security with the latest from  Amazon ECR](https://www.youtube.com/watch?v=gvzyF0WxQao) | AWS Events | 2021-12 | AWS session on image security and registry practices. Compare the historical features with current settings. |
| [How can I allow a secondary account to push or pull images in my Amazon ECR image repository?](https://www.youtube.com/watch?v=YvqImD7pe9g) | Amazon Web Services | 2021-10 | Configure a secondary account to publish or pull and check the repository policy. |
| [✅ Solutions – Connecting ECR Endpoint Centrally Using AWS PrivateLink](https://www.youtube.com/watch?v=uVpoLkmIocE) | CloudConsultant | 2025-04 | Review a centralized private endpoint design and verify current runtime requirements. |
| [Kubernetes registry caching with ECR](https://www.youtube.com/watch?v=OihC0CS43AI) | Containers from the Couch | 2023-06 | Use an ECR pull-through cache for a Kubernetes workload and identify cache ownership. |
| [Store and Run Multi-Arch Docker Images from Amazon ECR - #ContainersFromTheCouch](https://www.youtube.com/watch?v=9SYX5H8ajtw) | Containers from the Couch | 2020-10 | Build, store and run a multi-architecture image through ECR. |
| [Enhanced vulnerability intelligence on Amazon Inspector \| Amazon Web Services](https://www.youtube.com/watch?v=O5MN4QAlSrA) | Amazon Web Services | 2023-09 | Review Inspector vulnerability intelligence as context for enhanced image scanning. |

### Architecture and project walkthroughs

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Verify Container Images with Kyverno on Amazon EKS ft. Jim Bugwadia](https://www.youtube.com/watch?v=36ORCUw8nic) | Containers from the Couch | 2023-10 | Review downstream image verification in EKS as a distinct control after image publication. |
| [How to Deploy a Docker App to AWS using Elastic Container Service (ECS)](https://www.youtube.com/watch?v=zs3tyVgiBQQ) | Be A Better Dev | 2020-09 | Independent project that follows a Docker image into an ECS deployment. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| AWS CloudFormation | Review repository scanning, tag mutability, encryption and lifecycle policy together. Give the build workflow only the permissions needed to publish to its repository and give each runtime read access to the intended repository. Treat approved digest and platform as release outputs consumed by the ECS task definition and EKS workload configuration. | [CloudFormation ECR Repository](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-ecr-repository.html) · [ECR IAM examples](https://docs.aws.amazon.com/AmazonECR/latest/userguide/security_iam_id-based-policy-examples.html) |
| Terraform AWS provider | Review image tag mutability, scanning, encryption and policy. Check registry access separately from workload identity. | [Terraform ecr_repository](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/ecr_repository) |
| AWS CLI and SDK | Inspect the request and response for `describe-repositories`. Compare service state and identifiers with those expected in the worked example. | [CLI describe-repositories](https://docs.aws.amazon.com/cli/latest/reference/ecr/describe-repositories.html) · [Boto3 ecr](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/ecr.html) |
| CI/CD or operational review | Use the worked example to define the expected result and the evidence required before approving a configuration change. Review the rollback or handoff where applicable. | [CloudFormation ECR Repository](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-ecr-repository.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Security and operational ownership | Assign ownership of base image updates, application builds, findings and release exceptions. Scope publishers and workload pull identities independently. In locked-down networks, document the registry and layer delivery paths. Treat a copied digest as a regional readiness check and retain artifacts for the agreed rollback window. [ECR security](https://docs.aws.amazon.com/AmazonECR/latest/userguide/security.html) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Read and map the core concepts | Distinguish a repository, image manifest, release tag, and digest. Decide how the worker references D1. |
| 2 | Work through the example | Compare publish, pull and cross-account policy requirements and explain how a scan finding changes promotion. |
| 3 | Check operational evidence | Trace a private pull and predict what happens if a lifecycle rule expires the previous digest. |

## Start-here bookmarks

- [Tag mutability](https://docs.aws.amazon.com/AmazonECR/latest/userguide/image-tag-mutability.html) for release protections.
- [Image scanning](https://docs.aws.amazon.com/AmazonECR/latest/userguide/image-scanning.html) for the promotion gate.
- [ECR VPC endpoints](https://docs.aws.amazon.com/AmazonECR/latest/userguide/vpc-endpoints.html) for private pull diagnostics.
