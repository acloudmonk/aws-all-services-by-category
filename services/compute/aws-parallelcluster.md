# AWS ParallelCluster

[Compute](README.md) · [AWS Parallel Computing Service](aws-parallel-computing-service.md) · [Amazon VPC](../networking-content-delivery/amazon-vpc.md)

AWS ParallelCluster is an open-source tool for deploying and managing HPC clusters in an AWS account. Use a fictional research team to study cluster configuration, scheduler operations, and cost. References reviewed December 8, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [Product overview](https://aws.amazon.com/hpc/parallelcluster/) · [User guide](https://docs.aws.amazon.com/parallelcluster/latest/ug/what-is-aws-parallelcluster.html) · [FAQ](https://aws.amazon.com/hpc/faqs/) | Start with the service model and current capabilities. |
| [Pricing and cost reference](https://aws.amazon.com/hpc/parallelcluster/) | The tool has no separate charge. Review the underlying EC2 head and compute nodes, persistent and shared storage, and networking. |
| [Underlying AWS quotas](https://docs.aws.amazon.com/general/latest/gr/ec2-service.html) | Check the limits of the infrastructure that runs the workload. |
| [Technical reference](https://docs.aws.amazon.com/parallelcluster/latest/ug/commands-v3.html) | Review the configuration and operations relevant to the tool. |

## Topic-wise references

| Topic | What to know | Reference |
| --- | --- | --- |
| Cluster configuration | Version 3 uses a declarative configuration. Review the head node, scheduler, queues, compute resources, shared storage, and networking together. | [ParallelCluster configuration](https://docs.aws.amazon.com/parallelcluster/latest/ug/cluster-configuration-file-v3.html) |
| Scaling and queue design | Choose queue resources and scaling limits based on the workload and available capacity. Consider how your head node and shared filesystem behave if compute nodes are replaced. | [ParallelCluster User Guide](https://docs.aws.amazon.com/parallelcluster/) |
| Ownership trade-off | ParallelCluster deploys AWS resources that the customer manages through the tool. Compare that operational responsibility with the managed Slurm controller in PCS. | [AWS HPC FAQs](https://aws.amazon.com/hpc/faqs/) |
| Versioned cluster configuration | Keep the configuration and the tool version together. Confirm which fields can be updated on an existing cluster and which changes require replacement or a controlled migration. | [AWS documentation](https://docs.aws.amazon.com/parallelcluster/latest/ug/cluster-configuration-file-v3.html) |

### Design example

A research lab runs analyses at the start of each week with almost no worker usage between runs. The lab owns the Slurm cluster and wants a reproducible way to replace it.

| Component | Design choice |
| --- | --- |
| Head node | Size it for control and submission work, and document how researchers authenticate. Track the scheduler configuration and what state is tied to the head node. |
| Compute queue | Use a queue with elastic workers for bursty jobs. Define acceptable instance types and a scaling limit that is consistent with available account capacity and expected throughput. |
| Shared data | Store durable inputs, checkpoints, and results outside temporary node storage. Document ownership, backups, and how a replacement cluster would mount the existing data. |

Compare costs when no jobs are running. Elastic compute nodes may scale down, while a head node and shared storage can still incur charges. Distinguish those steady costs from the per-job resources of a burst.

[ParallelCluster v3 configuration](https://docs.aws.amazon.com/parallelcluster/latest/ug/cluster-configuration-file-v3.html) · [Scaling troubleshooting](https://docs.aws.amazon.com/parallelcluster/latest/ug/troubleshooting-v3-scaling-issues.html)

## Development and troubleshooting tools

When compute nodes fail to scale, distinguish insufficient capacity, queue constraints, and failed bootstrap. Check cluster and scheduler diagnostics against the declared configuration. [ParallelCluster scaling troubleshooting](https://docs.aws.amazon.com/parallelcluster/latest/ug/troubleshooting-v3-scaling-issues.html)

| Symptom | What to check | Reference |
| --- | --- | --- |
| A queued job does not cause worker capacity to grow | Inspect the scheduler reason, queue requests, blocked scaling actions, provisioning failures, and bootstrap status. Compare the live configuration with the versioned YAML. | [ParallelCluster scaling troubleshooting](https://docs.aws.amazon.com/parallelcluster/latest/ug/troubleshooting-v3-scaling-issues.html) |

## Videos and training

| Topic | Video | Creator | What to watch for |
| --- | --- | --- | --- |
| Cluster overview | [What is AWS ParallelCluster?](https://www.youtube.com/watch?v=gmw7A3kOh60) | HPC Tech Shorts | An overview of cluster components and workload fit. |
| Queues and capacity | [Configure multiple queues and instance types](https://www.youtube.com/watch?v=C4iSNjcW5O4) | HPC Tech Shorts | Review how different submission requirements map to queue and compute settings. |
| Shared storage project | [CryoEM analysis with ParallelCluster and FSx for Lustre](https://www.youtube.com/watch?v=24QVburwONo) | HPC Tech Shorts | Trace how the example makes shared datasets available to a compute fleet. |
| Tool selection | [ParallelCluster or PCS: how to choose](https://www.youtube.com/watch?v=vB9GNWA5fws) | HPC Tech Shorts | Compare cluster and scheduler ownership before selecting a deployment model. |

[AWS ParallelCluster documentation](https://docs.aws.amazon.com/parallelcluster/)

## DevOps and infrastructure as code

Read the YAML structure for head node, networking, scheduling, and shared storage, then identify configuration changes that might need a controlled update. [ParallelCluster v3 configuration file](https://docs.aws.amazon.com/parallelcluster/latest/ug/cluster-configuration-file-v3.html)

## Security and enterprise architecture

Control login access and job permissions independently. Review scheduler and file-system traffic, the authority of bootstrap scripts, and how to back up data before replacing the cluster. [ParallelCluster v3 documentation](https://docs.aws.amazon.com/parallelcluster/latest/ug/what-is-aws-parallelcluster.html)

## Study plan

1. Map the cluster configuration to the deployed resources.
2. Design a scaling and storage approach for a fictional submission.
3. Explain when managed PCS would simplify the operating model.

## Start-here bookmarks

- [User guide](https://docs.aws.amazon.com/parallelcluster/latest/ug/what-is-aws-parallelcluster.html) · [FAQ](https://aws.amazon.com/hpc/faqs/)
- [ParallelCluster configuration](https://docs.aws.amazon.com/parallelcluster/latest/ug/cluster-configuration-file-v3.html) · [Pricing and cost reference](https://aws.amazon.com/hpc/parallelcluster/)
