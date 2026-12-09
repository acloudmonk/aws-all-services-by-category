# AWS Parallel Computing Service

[Compute](README.md) · [AWS ParallelCluster](aws-parallelcluster.md) · [Amazon EC2](amazon-ec2.md)

AWS Parallel Computing Service (PCS) runs Slurm clusters with a managed scheduler. Use a fictional engineering simulation to learn how jobs move from a queue to compute nodes and how placement and storage affect performance. References reviewed December 9, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [Product overview](https://aws.amazon.com/pcs/) · [User guide](https://docs.aws.amazon.com/pcs/latest/userguide/what-is-service.html) · [FAQ](https://aws.amazon.com/pcs/faqs/) | Start with the service model and current capabilities. |
| [Pricing and cost reference](https://aws.amazon.com/pcs/pricing/) | Estimate cluster charges according to the pricing page as well as EC2 compute, shared storage, networking, and other supporting resources. |
| [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/pcs.html) | Check availability and relevant resource constraints before designing a workload. |
| [AWS CLI reference](https://docs.aws.amazon.com/cli/latest/reference/pcs/) | Read parameter names and the API concepts behind common operations. |

## Topic-wise references

| Topic | What to know | Reference |
| --- | --- | --- |
| Managed Slurm cluster | AWS manages Slurm controller components. Choose the scheduler configuration and define how users reach and submit jobs to the cluster. | [What is AWS PCS?](https://docs.aws.amazon.com/pcs/latest/userguide/what-is-service.html) |
| Queues and node groups | Queues represent scheduling destinations. Compute node groups describe capacity such as instance families, scaling limits, and launch configuration. | [AWS PCS User Guide](https://docs.aws.amazon.com/pcs/) |
| Storage and interconnect | Match the workload's shared filesystem and inter-node network to its communication pattern. Review Elastic Fabric Adapter when supported jobs require tightly coupled networking. | [PCS FAQs](https://aws.amazon.com/pcs/faqs/) |
| Compute group configuration | Review instance choices, capacity range, launch template, permissions, and scheduler-facing settings for the compute node group. A job queue must map to eligible capacity before jobs can run. | [AWS documentation](https://docs.aws.amazon.com/pcs/latest/userguide/working-with_cng_create.html) |

### Design example

**Verification** Design exercise.

A simulation team runs two job classes. Independent reports can tolerate interruptions and use commodity capacity. A tightly coupled simulation needs a supported high-bandwidth interconnect and a shared dataset.

| Workload | Queue and node-group design |
| --- | --- |
| Independent reports | Map a general-purpose queue to a flexible node group. Use checkpointing or deterministic shard outputs when considering interruptible capacity. |
| Tightly coupled simulation | Select a compatible node configuration and placement strategy. Evaluate whether EFA is required and match the shared filesystem throughput to the expected concurrent reads. |
| Both queues | Trace the login or submission path to the managed Slurm controller and then to workers. Record which volumes are durable and what role the workers use to access data. |

A PENDING job for a large simulation can have a different cause from a node that booted but failed to register. Inspect the scheduler's reason and node provisioning evidence before changing the queue.

[Create a PCS cluster](https://docs.aws.amazon.com/pcs/latest/userguide/working-with_clusters_create.html) · [Create a compute node group](https://docs.aws.amazon.com/pcs/latest/userguide/working-with_cng_create.html)

## Development and troubleshooting tools

For a pending Slurm job, check its resource request, queue, and eligible node groups. Separate a placement or scaling block from a failed node bootstrap or inaccessible shared filesystem. [PCS User Guide](https://docs.aws.amazon.com/pcs/)

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| Jobs are pending although compute nodes exist | Check that the requested resources and queue match an eligible node group. Then look for unregistered or unhealthy nodes and failed access to the shared filesystem. | [PCS User Guide](https://docs.aws.amazon.com/pcs/) |
| A job starts but cannot see its input dataset | Check filesystem mounts, network reachability and the identity used on login and worker nodes. Review which AMI and node group launched the worker. | [Managing compute node groups](https://docs.aws.amazon.com/pcs/latest/userguide/working-with_cng.html) |

## Videos and training

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [The HPC portfolio from AWS (including PCS, which is new)](https://www.youtube.com/watch?v=0w6Yp8nURGA) | HPC Tech Shorts | 2024-11 | **HPC service comparison.** How PCS fits within AWS HPC options. |
| [[PCS-011] Configuring EFA and multi-NIC instances for use in AWS PCS](https://www.youtube.com/watch?v=5hkA-y4alB0) | HPC Tech Shorts | 2024-08 | **EFA networking.** Topic-specific discussion of tightly coupled network configuration. |
| [[PCS-004] Create and use a custom AMI for AWS Parallel Computing Service](https://www.youtube.com/watch?v=3ysMkZrDlGI) | HPC Tech Shorts | 2024-08 | **Compute node images.** Connect the worker image to the cluster and compute node group decisions. |
| [ParallelCluster or Parallel Computing Service - how to choose](https://www.youtube.com/watch?v=vB9GNWA5fws) | HPC Tech Shorts | 2025-10 | **Scheduler operating model.** Compare what AWS manages with what the research team must operate. |

[AWS HPC Blog PCS getting-started kit](https://aws.amazon.com/blogs/hpc/jumpstart-your-hpc-journey-with-the-aws-parallel-computing-service-getting-started-kit/)

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| AWS CloudFormation | Review how the cluster exposes scheduler and network settings. Model compute node groups and queues as separate resources. | [CloudFormation PCS cluster](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-pcs-cluster.html) · [CloudFormation PCS ComputeNodeGroup](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-pcs-computenodegroup.html) |
| Terraform AWS Cloud Control provider | Review Slurm scheduling inputs, node capacity, AMI and subnet settings. Keep queue membership explicit. | [Terraform pcs_compute_node_group](https://registry.terraform.io/providers/hashicorp/awscc/latest/docs/resources/pcs_compute_node_group) |
| AWS CLI and SDK | Inspect compute node group state and capacity configuration. Compare it with queue associations and separate Slurm job evidence. | [CLI get-compute-node-group](https://docs.aws.amazon.com/cli/latest/reference/pcs/get-compute-node-group.html) · [Boto3 pcs](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/pcs.html) |
| CI/CD or operational review | Review a fictional batch queue and a tightly coupled workload. Validate AMI, filesystem, instance and EFA requirements before assigning the new compute group. | [Managing PCS compute node groups](https://docs.aws.amazon.com/pcs/latest/userguide/working-with_cng.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Scheduler, image and filesystem ownership | Plan authenticated access to login nodes, restrict scheduler and filesystem access to intended clients, and scope the permissions supplied to workers. Consider who can publish the compute image consumed by the cluster. [PCS User Guide](https://docs.aws.amazon.com/pcs/) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Draw the scheduler, queues, node groups, and storage. | Trace the job from submission to eligible compute and shared storage. |
| 2 | Choose capacity and networking for two fictional job types. | Select placement and networking separately for independent jobs and tightly coupled jobs. |
| 3 | Compare managed scheduler operations with ParallelCluster. | Explain which scheduler responsibilities stay with the team in each model. |

## Start-here bookmarks

- [User guide](https://docs.aws.amazon.com/pcs/latest/userguide/what-is-service.html) · [FAQ](https://aws.amazon.com/pcs/faqs/)
- [What is AWS PCS?](https://docs.aws.amazon.com/pcs/latest/userguide/what-is-service.html) · [Pricing and cost reference](https://aws.amazon.com/pcs/pricing/)
