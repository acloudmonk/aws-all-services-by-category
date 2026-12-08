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

### Design example

A research team runs simulations with steady shared data and a bursty worker fleet. Sketch the head node and scheduler, a Slurm queue, elastic compute capacity, and a persistent shared data path. Specify what can be rebuilt from configuration.

## Development and troubleshooting tools

When compute nodes fail to scale, distinguish insufficient capacity, queue constraints, and failed bootstrap. Check cluster and scheduler diagnostics against the declared configuration. [ParallelCluster scaling troubleshooting](https://docs.aws.amazon.com/parallelcluster/latest/ug/troubleshooting-v3-scaling-issues.html)

## Videos and training

| Video | Creator | Focus |
| --- | --- | --- |
| [What is AWS ParallelCluster?](https://www.youtube.com/watch?v=gmw7A3kOh60) | HPC Tech Shorts | An overview of cluster components and workload fit. |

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
