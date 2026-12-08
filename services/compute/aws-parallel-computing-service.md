# AWS Parallel Computing Service

[Compute](README.md) · [AWS ParallelCluster](aws-parallelcluster.md) · [Amazon EC2](amazon-ec2.md)

AWS Parallel Computing Service (PCS) runs Slurm clusters with a managed scheduler. Use a fictional engineering simulation to learn how jobs move from a queue to compute nodes and how placement and storage affect performance. References reviewed December 8, 2026.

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

| Symptom | What to check | Reference |
| --- | --- | --- |
| Jobs are pending although compute nodes exist | Check that the requested resources and queue match an eligible node group. Then look for unregistered or unhealthy nodes and failed access to the shared filesystem. | [PCS User Guide](https://docs.aws.amazon.com/pcs/) |

## Videos and training

| Topic | Video | Creator | What to watch for |
| --- | --- | --- | --- |
| HPC service comparison | [AWS HPC portfolio and PCS](https://www.youtube.com/watch?v=0w6Yp8nURGA) | HPC Tech Shorts | How PCS fits within AWS HPC options. |
| EFA networking | [Configuring EFA with PCS](https://www.youtube.com/watch?v=5hkA-y4alB0) | HPC Tech Shorts | Topic-specific discussion of tightly coupled network configuration. |
| Compute node images | [Create and use a custom AMI for PCS](https://www.youtube.com/watch?v=3ysMkZrDlGI) | HPC Tech Shorts | Connect the worker image to the cluster and compute node group decisions. |
| Scheduler operating model | [ParallelCluster or PCS: how to choose](https://www.youtube.com/watch?v=vB9GNWA5fws) | HPC Tech Shorts | Compare what AWS manages with what the research team must operate. |

[AWS HPC Blog PCS getting-started kit](https://aws.amazon.com/blogs/hpc/jumpstart-your-hpc-journey-with-the-aws-parallel-computing-service-getting-started-kit/)

## DevOps and infrastructure as code

Review how the cluster exposes scheduler and network settings. Model compute node groups and queues as separate resources. [CloudFormation PCS cluster](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-pcs-cluster.html)

## Security and enterprise architecture

Plan authenticated access to login nodes, restrict scheduler and filesystem access to intended clients, and scope the permissions supplied to workers. Consider who can publish the compute image consumed by the cluster. [PCS User Guide](https://docs.aws.amazon.com/pcs/)

## Study plan

1. Draw the scheduler, queues, node groups, and storage.
2. Choose capacity and networking for two fictional job types.
3. Compare managed scheduler operations with ParallelCluster.

## Start-here bookmarks

- [User guide](https://docs.aws.amazon.com/pcs/latest/userguide/what-is-service.html) · [FAQ](https://aws.amazon.com/pcs/faqs/)
- [What is AWS PCS?](https://docs.aws.amazon.com/pcs/latest/userguide/what-is-service.html) · [Pricing and cost reference](https://aws.amazon.com/pcs/pricing/)
