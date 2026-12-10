# Amazon Elastic Kubernetes Service (EKS)

[Containers](README.md) · [Amazon ECR](amazon-ecr.md) · [Amazon ECS](amazon-ecs.md) · [AWS Fargate](../compute/aws-fargate.md) · [Amazon VPC](../networking-content-delivery/amazon-vpc.md) · [AWS IAM](../security-identity-compliance/aws-iam.md) · [Amazon SQS](../application-integration/amazon-sqs.md)

Amazon EKS provides a managed Kubernetes control plane with several ways to run workloads. Learn to choose a compute model, deploy and scale a Kubernetes workload, and separate cluster access, Pod identity, and network failures when troubleshooting. References reviewed December 8, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [EKS overview](https://aws.amazon.com/eks/) · [User Guide](https://docs.aws.amazon.com/eks/latest/userguide/what-is-eks.html) · [FAQ](https://aws.amazon.com/eks/faqs/) | Compare supported EKS modes, Kubernetes version support, and operating responsibility. |
| [Getting started](https://docs.aws.amazon.com/eks/latest/userguide/getting-started.html) · [Best Practices Guide](https://docs.aws.amazon.com/eks/latest/best-practices/introduction.html) | Read cluster and workload workflows and check scaling, networking, identity and upgrade guidance. |
| [EKS pricing](https://aws.amazon.com/eks/pricing/) · [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/eks.html) | Check cluster version support cost, the compute model, add-on or feature charges, and regional limits. |
| [EKS API reference](https://docs.aws.amazon.com/eks/latest/APIReference/Welcome.html) · [EKS CLI reference](https://docs.aws.amazon.com/cli/latest/reference/eks/) · [Kubernetes API concepts](https://kubernetes.io/docs/reference/using-api/api-concepts/) | Distinguish AWS cluster and node operations from Kubernetes API objects and their configuration. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Managed node groups](https://docs.aws.amazon.com/eks/latest/userguide/managed-node-groups.html) · [EKS Auto Mode](https://docs.aws.amazon.com/eks/latest/userguide/automode.html) · [EKS Fargate](https://docs.aws.amazon.com/eks/latest/userguide/fargate.html) | Managed node groups place Pods on EC2 nodes with managed node-group lifecycle operations. Auto Mode manages additional cluster infrastructure and uses its supported scheduling, networking, and node model. Fargate selects eligible Pods through profiles. Check workload, storage, and add-on requirements for each model. |
| [Deployments](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/) · [Resources and limits](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/) | A Deployment maintains the desired Pod replicas through ReplicaSets. CPU and memory requests affect placement. Deployment rollout settings, probes, and an available image digest determine readiness and recovery. |
| [VPC CNI](https://docs.aws.amazon.com/eks/latest/userguide/managing-vpc-cni.html) · [EKS cluster endpoint access](https://docs.aws.amazon.com/eks/latest/userguide/cluster-endpoint.html) | Plan Pod address capacity and routes with the VPC. Choose how operators reach the Kubernetes API and how nodes and Pods reach AWS dependencies. Runbook checks need to distinguish these paths. |
| [Cluster access](https://docs.aws.amazon.com/eks/latest/userguide/cluster-auth.html) · [Access entries](https://docs.aws.amazon.com/eks/latest/userguide/access-entries.html) | Use IAM for authentication and the chosen EKS access policy or Kubernetes RBAC mapping to authorize operators. Check the cluster's authentication mode and network access. |
| [EKS Pod Identity](https://docs.aws.amazon.com/eks/latest/userguide/pod-identities.html) · [IAM roles for service accounts](https://docs.aws.amazon.com/eks/latest/userguide/iam-roles-for-service-accounts.html) | Workload AWS permissions are a separate contract. Use Pod Identity on supported Linux EC2 compute. For eligible Fargate workloads, review the IRSA path. Check supported SDKs and the runtime prerequisites for the choice. Avoid sharing broad node credentials with application Pods. |
| [Add-ons](https://docs.aws.amazon.com/eks/latest/userguide/eks-add-ons.html) · [Upgrade a cluster](https://docs.aws.amazon.com/eks/latest/userguide/update-cluster.html) · [Cluster rollback](https://docs.aws.amazon.com/eks/latest/userguide/rollback-cluster.html) | Track control plane, node, add-on, and workload compatibility. Learn the eligibility and limitations of version rollback separately from rolling a Deployment back to an earlier image. |

### Run the checkout worker on Kubernetes

**Design exercise** using fictional inputs.

The workload uses the approved D1 image from ECR, reads SQS work and starts the same fulfillment workflow defined in the ECS lesson. Assume the platform already operates Kubernetes and chooses a managed node group for this workload. Place Pods across available capacity, then make the identity and queue contracts explicit.

| Requirement | Configuration and expected result |
| --- | --- |
| Repeatable release | Pin D1 in a Deployment and choose resource requests and rollover settings. Keep the ServiceAccount and release digest in the reviewed configuration. |
| Limit operator and application access | Give the deployer access to the target namespace using the approved cluster identity and authorization. Associate the worker's ServiceAccount with a scoped workload role for the SQS queue and Step Functions. Configure the runtime's separate permission to pull D1. |
| Scale workers and nodes | Scale Pod replicas from an appropriate queue signal using an approved controller or metrics integration. Check available nodes and Pod IP addresses. More desired replicas still need schedulable capacity. |
| Handle D2 startup failure | Observe the Deployment conditions and Pod events. If D2 cannot initialize before the rollout deadline, use the release procedure to restore D1 and verify healthy replicas and queue recovery. |
| Protect in-flight messages | A Service readiness check controls routing to Pod endpoints. A worker that polls SQS implements its own intake and shutdown behavior. It reconciles any repeated message using the stable order event ID. |

Use a managed node group when the team needs that EC2-based operating model and can own add-on and node responsibilities. Auto Mode can reduce infrastructure maintenance if its supported controllers and settings meet the workload. A profiled, compatible Fargate Pod has another capacity and responsibility model. [EKS compute options](https://docs.aws.amazon.com/eks/latest/userguide/eks-compute.html) · [Kubernetes Pod termination](https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/)

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| New Pods stay Pending | Read Pod events. Check requests, placement constraints, node readiness and available IPs, then distinguish a scheduling gap from an image or application failure after scheduling. | [Kubernetes debugging Pods](https://kubernetes.io/docs/tasks/debug/debug-application/debug-pods/) |
| Pods show ImagePullBackOff | Verify the digest and architecture, node or Fargate execution identity, ECR permission and private network path. Compare Pod events with the expected image and policy. | [ECR on EKS](https://docs.aws.amazon.com/AmazonECR/latest/userguide/ECR_on_EKS.html) |
| A deployer can authenticate but cannot modify a Deployment | Check the current context, namespace, access entry or group mapping, and RBAC verb and resource. If the Kubernetes API is unreachable, inspect endpoint access separately. | [EKS cluster access](https://docs.aws.amazon.com/eks/latest/userguide/cluster-auth.html) |
| Worker Pods get AccessDenied from SQS | Check the Deployment's ServiceAccount and chosen AWS credential mechanism. Verify the role and resource permissions, then check the network path for timeout symptoms. | [EKS Pod Identity Agent setup](https://docs.aws.amazon.com/eks/latest/userguide/pod-id-agent-setup.html) |

## Videos and training

Use public recordings as viewing material. Review current AWS, Kubernetes or Red Hat documentation for current defaults, feature support and interface details.

### Foundations

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Amazon EKS Explained: Introduction to Managed Kubernetes on AWS](https://www.youtube.com/watch?v=aGI_yUbmTFU) | CodeLucky | 2025-10 | Introduction to Kubernetes and the managed EKS control plane. |
| [Creating an EKS Cluster Using AWS Console \| Fargate vs Node Groups](https://www.youtube.com/watch?v=ziJxFW-iL6o) | DevOps Avenue | 2024-12 | Independent console walkthrough comparing Fargate and managed node groups. |

### Topic deep dives

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS re:Invent 2024 - Automate your entire Kubernetes cluster with Amazon EKS Auto Mode (KUB204-NEW)](https://www.youtube.com/watch?v=a_aDPo9oTMo) | AWS Events | 2024-12 | Explore EKS Auto Mode responsibility boundaries, workloads, and managed infrastructure. |
| [AWS EKS Access Patterns using Access Entries: IAM Users vs. IAM Roles \| EKS Tutorial for Beginners-9](https://www.youtube.com/watch?v=dJljyWT38wU) | DevOps4Solutions | 2025-02 | Follow an access entry and distinguish IAM principal from Kubernetes authorization. |
| [Back to Basics: Patterns for Securing Amazon EKS Clusters](https://www.youtube.com/watch?v=cgOPYzoX0Ig) | Amazon Web Services | 2024-04 | AWS patterns for cluster security and authorization. |
| [EKS Pod Identity vs IRSA \| Securely Connect Kubernetes Pods to AWS Services](https://www.youtube.com/watch?v=aUjJSorBE70) | Containers from the Couch | 2024-07 | Compare EKS Pod Identity and IRSA workload permissions. |
| [Amazon EKS Pod Identity Tutorial \| Architecture & Hands-On Demo #TheDevopsBucket #aws](https://www.youtube.com/watch?v=mAGAeL91Qas) | The Devops Bucket | Unknown | Independent Pod Identity architecture and association walkthrough. |
| [Choosing the right CNI for EKS: Navigating IP exhaustion and network challenges](https://www.youtube.com/watch?v=MpJZMsZik28) | DoiT | 2024-08 | Diagnose CNI address exhaustion and compare network design options. |
| [How do I securely access the Amazon EKS cluster API server endpoint from within a VPC or peered VPC?](https://www.youtube.com/watch?v=rNDILlKxrzg) | Amazon Web Services | 2026-11 | Review private cluster endpoint access from a connected VPC. |
| [How do I turn on Container Insights metrics on an Amazon EKS cluster?](https://www.youtube.com/watch?v=kTSoQA3-fHo) | Amazon Web Services | 2025-12 | Use Container Insights to observe cluster and workload activity. |
| [How to Roll Back an AWS EKS Cluster After Upgrade](https://www.youtube.com/watch?v=O1bPfmSKWLk) | Tech Apricate | 2026-08 | Review an eligible control-plane rollback. Check current AWS limitations separately from an application rollout. |

### Architecture and project walkthroughs

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Verify Container Images with Kyverno on Amazon EKS ft. Jim Bugwadia](https://www.youtube.com/watch?v=36ORCUw8nic) | Containers from the Couch | 2023-10 | Example of a Kubernetes admission control for image provenance and promotion. |
| [Deploy An App with Kubernetes and Amazon EKS \| Step by Step Project Demo](https://www.youtube.com/watch?v=Mkz16k7x83Q) | NextWork | 2024-11 | Independent Kubernetes application deployment project on EKS. |
| [CI/CD Pipeline LIVE 🚀 Jenkins → EKS → ECR (Full AWS Deployment Demo)](https://www.youtube.com/watch?v=cs6VX0RpwUw) | Cloud Guru | Unknown | Trace image publishing and Kubernetes deployment in a CI/CD project. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| AWS CloudFormation | Version EKS infrastructure and Kubernetes manifests with their own review boundaries. Plan cluster endpoint and authentication settings and managed node or Auto Mode configuration using AWS resources. Pin worker image, resources, rollout parameters, and ServiceAccount in the workload manifest. Maintain a separate change plan for Kubernetes minor-version upgrades, supported rollbacks, add-ons and workload compatibility. | [CloudFormation EKS Cluster](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-eks-cluster.html) · [Kubernetes Deployment rollout](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/) |
| Terraform AWS provider | Review endpoint access, version and IAM settings. Separate control-plane and node-group changes. | [Terraform eks_cluster](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/eks_cluster) |
| AWS CLI and SDK | Check control-plane status and access settings. Inspect node and Kubernetes workload evidence separately for readiness issues. | [CLI describe-cluster](https://docs.aws.amazon.com/cli/latest/reference/eks/describe-cluster.html) · [Boto3 eks](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/eks.html) |
| CI/CD or operational review | Use the worked example to define the expected result and the evidence required before approving a configuration change. Review the rollback or handoff where applicable. | [CloudFormation EKS Cluster](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-eks-cluster.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Security and operational ownership | The platform owns cluster identity and network policy, node and add-on lifecycle, and shared monitoring. Workload owners maintain image provenance, Pod IAM, resources, data effects and queue acknowledgements. Scope operator access separate from Pod access, plan subnet and address headroom, and review application restoration separately from cluster version recovery. [EKS security best practices](https://docs.aws.amazon.com/eks/latest/best-practices/security.html) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Read and map the core concepts | Choose a compute model for the fictional worker and name the infrastructure responsibilities that remain with the team. |
| 2 | Work through the example | Trace the operator, image-pull and application IAM paths independently. |
| 3 | Check operational evidence | Explain how desired Pods, available nodes and Pod IP capacity interact during a burst. |
| 4 | Compare trade-offs and recovery | Diagnose a failed D2 rollout and explain which recovery changes only the workload and which affect the Kubernetes cluster. |

## Start-here bookmarks

- [EKS compute options](https://docs.aws.amazon.com/eks/latest/userguide/eks-compute.html) for choosing the worker runtime.
- [Cluster access](https://docs.aws.amazon.com/eks/latest/userguide/cluster-auth.html) and [Pod Identity](https://docs.aws.amazon.com/eks/latest/userguide/pod-identities.html) for the two identity paths.
- [Kubernetes Deployments](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/) for rollout behavior and recovery.
