# AWS Elastic Disaster Recovery

[Storage](README.md) · [Amazon EC2](../compute/amazon-ec2.md) · [Amazon EBS](amazon-ebs.md) · [AWS Backup](aws-backup.md)

AWS Elastic Disaster Recovery (DRS) replicates supported source servers into a staging area and launches recovery instances on demand. Learn to plan replication, drills, cutover and failback as distinct steps.

References reviewed December 9, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [DRS User Guide](https://docs.aws.amazon.com/drs/latest/userguide/what-is-drs.html) · [FAQ](https://aws.amazon.com/disaster-recovery/faqs/) · [Pricing](https://aws.amazon.com/disaster-recovery/pricing/) | Understand replication, recovery instances, eligibility and the cost of staging and recovery. |
| [Quick start](https://docs.aws.amazon.com/drs/latest/userguide/quick-start-guide-gs.html) · [API reference](https://docs.aws.amazon.com/drs/latest/APIReference/) · [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/drs.html) | Read the quick start and API contract. Check Region and service limits for the recovery design. |

## Topic-wise references

| Topic | What to learn | References |
| --- | --- | --- |
| Replication and staging | Trace the supported source and replication agent to the recovery staging area. Check full initial synchronization, ongoing lag, available bandwidth and storage health. A staging result does not establish an application's readiness. | [Quick start](https://docs.aws.amazon.com/drs/latest/userguide/quick-start-guide-gs.html) |
| Launch and drill | Build recovery launch settings and confirm subnet, security controls and instance prerequisites. Use isolated drills to validate boot, application state and dependencies. Measure RPO using available recovery data and RTO using the end-to-end application path. | [Preparing for recovery](https://docs.aws.amazon.com/drs/latest/userguide/preparing-failover.html) |
| Restore normal operations | Document cutover, DNS and data ownership, and rehearse the supported failback procedure. Prevent conflicting writers and confirm synchronization before moving traffic. | [DRS best practices](https://docs.aws.amazon.com/drs/latest/userguide/best_practices_drs.html) |

### Plan a fictional recovery drill and cutover

**Verification** Design exercise.

- **Requirements.** A two-tier service needs a recovery point within five minutes and verified customer access within 45 minutes.
- **Design.** Recover the data tier first, start application instances in the drill network, then verify dependencies and sanitized transactions before choosing a cutover.
- **Trade-off.** Isolated drills protect live traffic. The real cutover still needs separate evidence for DNS, external integrations and write ownership.
- **Expected result.** A four-minute-old recovery point, 18-minute launch, 12-minute verification and 10-minute traffic step meets the modeled targets. A ten-minute-old recovery point fails the RPO independently.

| Scenario | Recovery point age | End-to-end readiness | Result |
| --- | ---: | ---: | --- |
| Normal drill | 4 min | 40 min | Meets modeled objectives |
| Replication delayed | 10 min | 40 min | RPO failure |
| Dependency verification blocked | 4 min | Unknown | Hold cutover |

### Trace the drill through failback

| Stage | Evidence or action | Proceed when |
| --- | --- | --- |
| Select a recovery point | Compare replication health and available point in time against the five-minute objective | The recovery point is approved and its application consistency expectations are documented |
| Launch in the drill network | Verify instance and subnet placement and allow access only to the drill dependencies | Both tiers start and an approved test transaction succeeds |
| Recover production traffic | Verify the production network, old writer state and client routing. Record elapsed time through application readiness. | One environment owns writes and the recovery owner approves the traffic change |
| Prepare failback | Match the procedure to the destination type, verify replication toward the return environment, measure lag and validate the return network | The return target has the expected dataset, capacity and ownership |
| Return traffic and close | Stop writes at the approved point, finish the planned final synchronization, verify the return server and confirm service health | Client reads and writes reach the designated environment and the audit record is complete |

The 40-minute walkthrough above is the assumed recovery timeline. Measure the failback separately. Consult the applicable process before choosing either an on-premises or cross-Region return. [Recovery and failback guide](https://docs.aws.amazon.com/drs/latest/userguide/failback.html) · [On-premises failback](https://docs.aws.amazon.com/drs/latest/userguide/failback-performing.html) · [Cross-Region architecture guidance](https://docs.aws.amazon.com/guidance/latest/deploying-cross-region-disaster-recovery-with-aws-elastic-disaster-recovery/failback.html)

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| Replication lag remains high | Check source change rate, replication path, bandwidth and staging capacity. | [Best practices](https://docs.aws.amazon.com/drs/latest/userguide/best_practices_drs.html) |
| Drill cannot boot a server | Compare launch settings, instance and storage configuration, Region and permissions. | [Preparing for recovery](https://docs.aws.amazon.com/drs/latest/userguide/preparing-failover.html) |
| Instances launch and health checks still fail | Verify database recovery, secret access, routing, identity and start order separately. | [Preparing for recovery](https://docs.aws.amazon.com/drs/latest/userguide/preparing-failover.html) |

## Videos and training

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Get Started with AWS Elastic Disaster Recovery \| Amazon Web Services](https://www.youtube.com/watch?v=SVtq0Lk3sh8) | Amazon Web Services | 2022-07 | Follow AWS setup and the source-to-staging path. |
| [Manage Launch Settings with AWS Elastic Disaster Recovery \| Amazon Web Services](https://www.youtube.com/watch?v=BvnxuWCYtnw) | Amazon Web Services | 2023-08 | Trace the settings that control recovery instance launches. |
| [Back to Basics: How to Implement a Multi-Region Disaster Recovery Strategy Using AWS DRS](https://www.youtube.com/watch?v=XOcKko9h20M) | Amazon Web Services | 2023-11 | Review the application and network steps for multi-Region recovery. |
| [AWS re:Invent 2022: AWS On Air ft. AWS Failback for AWS Elastic Disaster Recovery \| AWS Events](https://www.youtube.com/watch?v=Ok-vpV8b1Hs) | AWS Events | 2023-01 | Follow failback as a separate operational step and use current docs for exact requirements. |

Use the [DRS recovery guide](https://docs.aws.amazon.com/drs/latest/userguide/preparing-failover.html) for current drill and recovery settings. The failback launch recording uses an older interface.

### Independent walkthrough and failback tooling

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS elastic disaster recovery complete tutorial with demo \| How to set up AWS DR service](https://www.youtube.com/watch?v=HCiUdil3xiU) | Concepts of Cloud | 2022-02 | Trace replication and recovery setup from an independent creator. |
| [How to Use the AWS DRS Mass Failback Automation Client (DRSFA) \| Amazon Web Services](https://www.youtube.com/watch?v=7sxL8Oy4EpE) | Amazon Web Services | 2022-05 | See how multiple return operations are coordinated. Verify the current supported target and prerequisites. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| AWS CloudFormation | Review how the EC2 launch settings express target subnet, instance profile and other recovery dependencies. Use DRS APIs for the source-server and job workflows. | [CloudFormation EC2 LaunchTemplate for recovery settings](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-ec2-launchtemplate.html) · [DRS EC2 launch template guidance](https://docs.aws.amazon.com/drs/latest/userguide/ec2-launch.html) |
| Terraform AWS provider | Review staging network and replication settings in the template. Compare the effective configuration of enrolled source servers before scheduling a recovery drill. | [Terraform drs_replication_configuration_template](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/drs_replication_configuration_template) |
| AWS CLI and SDK | Review replication state, lag and lifecycle information. Use recovery job evidence and application smoke-test results to decide whether to proceed. | [CLI describe-source-servers](https://docs.aws.amazon.com/cli/latest/reference/drs/describe-source-servers.html) · [Boto3 drs](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/drs.html) · [DRS APIs](https://docs.aws.amazon.com/drs/latest/APIReference/) |
| CI/CD or operational review | Review a fictional drill with replication lag, application start order, a health check and a separately approved failback. Preserve recovery evidence for review. | [AWS DRS recovery drills](https://docs.aws.amazon.com/drs/latest/userguide/preparing-failover.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Launch authority and recovery network | Restrict source, staging, drill and recovery ownership. Isolate drills and plan how recovered workloads obtain authorized access without unnecessary exposure. |
| Recovery objectives and staging costs | Include replication, snapshots, staged infrastructure and launched infrastructure when comparing continuous readiness and recovery cost. [Pricing](https://aws.amazon.com/disaster-recovery/pricing/) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Draw source replication, staging and recovery launch in the same diagram. | Show where replication status, staging capacity and target launch settings enter the design. |
| 2 | Review the [drill plan](#plan-a-fictional-recovery-drill-and-cutover). | Identify which time measurements are needed to prove outcomes. |
| 3 | Explain the difference between DRS and [AWS Backup](aws-backup.md) for the workload. | State which recovery objective point-in-time copies address and which requires a replication and orchestration plan. |

## Start-here bookmarks

- [Quick start](https://docs.aws.amazon.com/drs/latest/userguide/quick-start-guide-gs.html) for roles and workflow.
- [Preparing for recovery](https://docs.aws.amazon.com/drs/latest/userguide/preparing-failover.html) for launch and drill decisions.
