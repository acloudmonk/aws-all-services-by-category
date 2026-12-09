# Service Quotas

[Management & Governance](README.md) · [Amazon EC2 Auto Scaling](amazon-ec2-auto-scaling.md) · [Amazon CloudWatch](amazon-cloudwatch.md)

Service Quotas shows service limits and supports requests to increase eligible quotas. Compare applied and default quotas, model demand, and decide when to request an increase. References reviewed December 9, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [User guide](https://docs.aws.amazon.com/servicequotas/latest/userguide/intro.html) | Read the service model, supported workflows, and getting-started material. |
| [Official product or reference page](https://docs.aws.amazon.com/servicequotas/latest/userguide/) | Check common questions, availability, and product scope. |
| [Service Quotas API](https://docs.aws.amazon.com/servicequotas/2019-06-24/apireference/Welcome.html) | Check available operations, properties, or workflow prerequisites. |
| [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/servicequotas.html) | Check the service limits, available endpoints, and related scope for the design. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Default versus applied quota](https://docs.aws.amazon.com/servicequotas/latest/userguide/gs-request-quota.html) | Check the applied value and whether the quota is adjustable. Confirm Region, account, and any service-specific scoping. |
| [Usage and alarms](https://docs.aws.amazon.com/wellarchitected/latest/framework/rel01-bp05.html) | Track usage with a service-provided metric when available or with a documented inventory. Leave headroom for recovery and release demand. |

### Prepare an EC2 release

**Design exercise** using fictional inputs.

A fictional Region has an applied vCPU quota of 100 and peak usage of 70. The release needs 40 more during overlap.

Estimate peak usage of 110 and add an agreed margin. Plan an increase or reduced deployment concurrency before release.

More headroom helps releases and failover but increases the maximum capacity that could be consumed. A request may need lead time.

The release gate checks the applied quota and available headroom before starting the rollout.

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| Request is blocked or limit unchanged | Check whether the quota is adjustable, the account and Region, and the request status. Confirm the applied value after approval. | [AWS guidance](https://docs.aws.amazon.com/servicequotas/latest/userguide/gs-request-quota.html) |

## Videos and training

Use public recordings as viewing material. Consult the linked AWS documentation for current service behavior and interface details.

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [How do I manage my service quotas for my AWS services?](https://www.youtube.com/watch?v=Ddf5WG5I0Qo) | Amazon Web Services | 2021-09 | Inspect and manage AWS quotas. |
| [AWS service quotas in 1 minute: limits every account has](https://www.youtube.com/watch?v=TZztT4Fjxyk) | Learn AWS in 1 Minute | 2026-11 | Short quota concept introduction. |
| [What to write in your Service Quotas request](https://www.youtube.com/watch?v=_85NDNoXMxs) | Amazon Web Services | 2026-09 | What to include in an increase request. |
| [Track quota usage with Amazon CloudWatch alarms](https://www.youtube.com/watch?v=eWYAArkanGw) | Amazon Web Services | 2026-10 | Use CloudWatch to track quota use. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| Configuration and scope review | Record quota code, service code, and Region in a deployment checklist. Interpret usage separately from the applied value. | [Implementation reference](https://docs.aws.amazon.com/servicequotas/2019-06-24/apireference/API_GetServiceQuota.html) |
| Terraform AWS provider | Review quota code, service code and the appropriate Region. Treat a proposed increase as pending until the applied value is confirmed. | [Terraform servicequotas_service_quota](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/servicequotas_service_quota) |
| AWS CLI and SDK | Check applied value, adjustability and region or global scope. Compare with the workload's observed use separately before declaring headroom. | [CLI get-service-quota](https://docs.aws.amazon.com/cli/latest/reference/service-quotas/get-service-quota.html) · [Boto3 service-quotas](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/service-quotas.html) |
| CI/CD or operational review | Calculate synthetic headroom for the next release, compare it with the applied quota, and define the capacity check that blocks rollout when the increase is pending. | [Service Quotas GetServiceQuota](https://docs.aws.amazon.com/servicequotas/2019-06-24/apireference/API_GetServiceQuota.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Increase authority and capacity ownership | Assign ownership and plan quotas for both steady state and failover. Distinguish service limits from an immediate capacity guarantee. [AWS architecture or security guidance](https://docs.aws.amazon.com/wellarchitected/latest/framework/rel01.html) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Read the service guide and compare the components in the topic table. | Read the user guide and explain the difference between default versus applied quota and usage and alarms in this service. |
| 2 | Work through [Prepare an EC2 release](#prepare-an-ec2-release). | Calculate headroom for the example and decide what would block the release. |
| 3 | Review the troubleshooting evidence and the change decision. | Use the sample symptom, “Request is blocked or limit unchanged”, to choose the first check and explain how its result would change the next check. |

## Start-here bookmarks

- [User guide](https://docs.aws.amazon.com/servicequotas/latest/userguide/intro.html) for the supported workflow and the prerequisites.
- [Default versus applied quota](https://docs.aws.amazon.com/servicequotas/latest/userguide/gs-request-quota.html) before sketching the worked design.
- [Troubleshooting reference](https://docs.aws.amazon.com/servicequotas/latest/userguide/gs-request-quota.html) when reviewing the fictional symptom.
