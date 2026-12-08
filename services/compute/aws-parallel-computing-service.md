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

### Design example

Separate a flexible independent analysis queue from a tightly coupled simulation queue. State which job requirements drive the choice of compute, placement, and shared storage. Decide which failed jobs can be resubmitted safely.

## Development and troubleshooting tools

For a pending Slurm job, check its resource request, queue, and eligible node groups. Separate a placement or scaling block from a failed node bootstrap or inaccessible shared filesystem. [PCS User Guide](https://docs.aws.amazon.com/pcs/)

## Videos and training

| Video | Creator | Focus |
| --- | --- | --- |
| [AWS HPC portfolio and PCS](https://www.youtube.com/watch?v=0w6Yp8nURGA) | HPC Tech Shorts | How PCS fits within AWS HPC options. |
| [Configuring EFA with PCS](https://www.youtube.com/watch?v=5hkA-y4alB0) | HPC Tech Shorts | Topic-specific discussion of tightly coupled network configuration. |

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
