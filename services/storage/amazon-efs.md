# Amazon Elastic File System (EFS)

[Storage](README.md) · [Amazon VPC](../networking-content-delivery/amazon-vpc.md) · [Amazon EC2](../compute/amazon-ec2.md) · [Amazon FSx](amazon-fsx.md)

Amazon EFS provides managed shared NFS storage. Learn to trace a mount, distinguish network and filesystem authorization, and choose resilience and throughput settings from workload needs.

References reviewed December 9, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [EFS User Guide](https://docs.aws.amazon.com/efs/latest/ug/whatisefs.html) · [FAQ](https://aws.amazon.com/efs/faq/) · [Pricing](https://aws.amazon.com/efs/pricing/) | Understand shared NFS, deployment choices and how EFS charges for storage and throughput. |
| [API reference](https://docs.aws.amazon.com/efs/latest/ug/api-reference.html) · [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/elasticfilesystem.html) · [Mount targets](https://docs.aws.amazon.com/efs/latest/ug/accessing-fs.html) | Look up filesystem and mount-target operations and check regional service limits and network prerequisites. |

## Topic-wise references

| Topic | What to learn | References |
| --- | --- | --- |
| Regional or One Zone | Pick the file system's availability scope before choosing client and mount-target placement. Confirm the mount path from every intended client AZ and understand a single-AZ dependency. | [EFS User Guide](https://docs.aws.amazon.com/efs/latest/ug/whatisefs.html) · [Mount targets](https://docs.aws.amazon.com/efs/latest/ug/accessing-fs.html) |
| Mount and authorization | A mount target provides a network path to EFS. An access point can enforce a root directory and POSIX identity. When using IAM authorization, evaluate filesystem policy and client identity alongside POSIX permissions. | [Access points](https://docs.aws.amazon.com/efs/latest/ug/efs-access-points.html) |
| Performance and cost | Workload behavior depends on concurrency, operation size, metadata activity and the selected throughput mode. Choose storage and lifecycle settings with access patterns and charges in mind. | [Performance](https://docs.aws.amazon.com/efs/latest/ug/performance.html) · [Pricing](https://aws.amazon.com/efs/pricing/) |

### Diagnose a mount and a file operation separately

For Worker B, assume an approved mount target and a security group that permits NFS from the client. Use the EFS mount helper with TLS and IAM authorization. Limit Worker B's filesystem permissions to its access point and confirm that the access point enforces the intended UID/GID and root directory. Evaluate IAM for the mount and write operations, then evaluate POSIX permission for the specific file or directory. [Mounting with IAM](https://docs.aws.amazon.com/efs/latest/ug/mounting-IAM-option.html) · [EFS client actions and condition keys](https://docs.aws.amazon.com/efs/latest/ug/iam-access-control-nfs-efs.html) · [POSIX permission model](https://docs.aws.amazon.com/efs/latest/ug/accessing-fs-nfs-permissions.html)

| Evidence for Worker B | Expected result | First check |
| --- | --- | --- |
| NFS traffic times out before authentication | No mount | DNS, mount target and the client-to-target security group path |
| Network healthy, effective permissions allow `ClientMount` and lack `ClientWrite` | Read access is possible where POSIX permits it. Writes fail. | Filesystem and identity policies for the selected access point |
| Mount and write actions authorized, directory is owned by UID 1001 with mode 0755, access point enforces UID 2002 | Reads may succeed, but UID 2002 cannot create a file there | Effective identity and directory ownership and mode |
| Mount and write actions authorized, directory is owned by access point UID 2002 with mode 0750 | Worker B can create files in the test directory | Confirm parent directory traversal and intended root |

`ClientRootAccess` is a separate EFS permission related to root identity. Leave it out of this non-root workload's access design. Compare the ECS example for how task roles, access points and network controls combine. [EFS IAM authorization](https://docs.aws.amazon.com/efs/latest/ug/iam-access-control-nfs-efs.html) · [EFS for ECS and Fargate project](https://aws.amazon.com/blogs/containers/developers-guide-to-using-amazon-efs-with-amazon-ecs-and-aws-fargate-part-2/)

### Trace shared storage access for two applications

**Verification** Design exercise.

- **Requirements.** Workers A and B each need a shared directory. Worker B must stay within its own directory and write only when permitted.
- **Design.** Choose a Regional file system with local mount targets for the intended AZs. Use two access points and separately review mount target network policy, client policy and directory ownership.
- **Trade-off.** Separate application paths ease management but share the file system's performance and administrative boundary.
- **Expected result.** Diagnose a mount timeout separately from a successful mount with a denied file operation.

| Observation | First evidence |
| --- | --- |
| Worker cannot mount | Confirm DNS, mount target and NFS network permissions |
| Worker mounts but cannot write | Check applicable IAM write authorization and enforced POSIX ownership |
| Both workers slow under metadata load | Inspect performance metrics and operation concurrency before changing throughput |

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| Mount only fails from one AZ | Review mount target state, subnet and client network path. | [Mount targets](https://docs.aws.amazon.com/efs/latest/ug/accessing-fs.html) |
| Client lands in the wrong directory | Verify access point configuration, root path and POSIX user. | [Access points](https://docs.aws.amazon.com/efs/latest/ug/efs-access-points.html) |
| Throughput fluctuates | Inspect the usage pattern, throughput mode and performance limits. | [Performance](https://docs.aws.amazon.com/efs/latest/ug/performance.html) |

## Videos and training

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [EP-16: Amazon Elastic File System (EFS) \| AWS Storage Explained](https://www.youtube.com/watch?v=EALnsrOwBDg) | Our Cloud School | 2026-03 | Review how shared NFS differs from block and object storage. |
| [Amazon EFS file system creation, mounting & settings](https://www.youtube.com/watch?v=Aux37Nwe5nc) | Amazon Web Services | 2021-05 | Follow the AWS setup and mount workflow. |
| [How to create and Mount an Amazon EFS Filesystem](https://www.youtube.com/watch?v=I9GO3mYeNAM) | Digital Cloud Training | 2019-08 | Cross-check the client mount path in an independent example. |
| [AWS re:Invent 2024 - Simple Elastic File Systems: A Deep Dive into Amazon EFS (STG344)](https://www.youtube.com/watch?v=m03ICK5ZsA0) | AWS Events | 2024-12 | Compare the performance and scaling decisions across workload types. |

### Identity, access points and container integration

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [What is aws access points EFS (Elastic File System) \| Aws Training Tutorial \| Aws Beginner Guide](https://www.youtube.com/watch?v=bnma8wKJDwE) | MyLearningSense | 2022-02 | Follow an independent explanation of the access point's role. |
| [AWS re:Invent 2020: Security best practices with Amazon EFS](https://www.youtube.com/watch?v=tIK6BBo_9n0) | AWS Events | 2021-02 | Connect filesystem policy and network controls. Use the current IAM guide for exact permissions. |
| [AWS re:Invent 2020: Modernize your applications with containers using Amazon EFS](https://www.youtube.com/watch?v=wO9CxU17ckE) | AWS Events | 2021-02 | Compare shared filesystem configuration and identity in a container deployment. |
| [IaC on AWS with Terraform: Provision an Amazon EFS and mount to EC2 Instances using Terraform](https://www.youtube.com/watch?v=EYiAq3oRqMQ) | Cumulus Cycles | 2024-01 | Follow a Terraform deployment with EC2 clients. Map each mount target, subnet and security group to the expected client mount path. |

Use the current EFS and ECS documentation alongside these walkthroughs for console steps and role settings.

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| AWS CloudFormation | Review the root directory, POSIX identity and application permissions. Review mount targets as a separate network dependency. | [CloudFormation AccessPoint](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-efs-accesspoint.html) |
| Terraform AWS provider | Compare the enforced user and directory settings with the filesystem policy and consuming workload configuration. | [Terraform efs_access_point](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/efs_access_point) |
| AWS CLI and SDK | Check mount targets by subnet and AZ and use access point readback to verify identity and root directory before investigating the mount client. | [CLI describe-mount-targets](https://docs.aws.amazon.com/cli/latest/reference/efs/describe-mount-targets.html) · [Boto3 efs](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/efs.html) · [CLI describe-access-points](https://docs.aws.amazon.com/cli/latest/reference/efs/describe-access-points.html) |
| CI/CD or operational review | Use fictional clients in two AZs and an application-specific file operation to check network reachability, directory ownership and backup recovery. | [EFS access points](https://docs.aws.amazon.com/efs/latest/ug/efs-access-points.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Access point identity and client ownership | Limit NFS access to approved clients, use encryption in transit where appropriate and review access-point and filesystem policy together. [Access points](https://docs.aws.amazon.com/efs/latest/ug/efs-access-points.html) |
| Availability, throughput and cost | Separate filesystem ownership and workload permissions. Model storage-class, throughput and other applicable charges for the design. [Pricing](https://aws.amazon.com/efs/pricing/) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Draw client, mount target, access point and root directory as separate components. | Explain why successful NFS connectivity and filesystem authorization are separate checks. |
| 2 | Walk through the [two-application design](#trace-shared-storage-access-for-two-applications). | Identify the owner of each failed layer. |
| 3 | Compare [throughput modes](https://docs.aws.amazon.com/efs/latest/ug/performance.html) for small-file and sequential workloads. | Identify the workload metrics that make an elastic or provisioned throughput setting appropriate. |

## Start-here bookmarks

- [Managing mount targets](https://docs.aws.amazon.com/efs/latest/ug/accessing-fs.html) for network placement.
- [EFS access points](https://docs.aws.amazon.com/efs/latest/ug/efs-access-points.html) for app-specific access.
- [Performance](https://docs.aws.amazon.com/efs/latest/ug/performance.html) for sizing.
