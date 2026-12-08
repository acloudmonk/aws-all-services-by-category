# AWS Resource Groups

[Management & Governance](README.md) · [Tag Editor](tag-editor.md) · [AWS Systems Manager](aws-systems-manager.md)

AWS Resource Groups organizes resources into logical groups for operational management and automation. Decide how a dynamic resource group is defined and whether membership is reliable enough for an operational workflow. References reviewed December 8, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [User guide](https://docs.aws.amazon.com/ARG/latest/userguide/) | Read the service model, supported workflows, and getting-started material. |
| [Official product or reference page](https://docs.aws.amazon.com/ARG/latest/userguide/resource-groups.html) | Check common questions, availability, and product scope. |
| [Resource Groups API](https://docs.aws.amazon.com/ARG/latest/APIReference/Welcome.html) | Check available operations, properties, or workflow prerequisites. |
| [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/arg.html) | Check the service limits, available endpoints, and related scope for the design. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Group queries](https://docs.aws.amazon.com/ARG/latest/userguide/gettingstarted-query.html) | Choose a tag-based or CloudFormation stack-based query for supported resource types. Group membership changes as matching resources change. |
| [Operational scope](https://docs.aws.amazon.com/ARG/latest/userguide/supported-resources.html) | Review supported types, Region, and permissions before treating the group as a maintenance target. |

### Inspect a batch worker group

**Design exercise** using fictional inputs.

Operations needs a view of fictional development worker resources before planning maintenance.

Use an environment and workload tag with a narrow resource-type filter. Compare group membership against the deployed stack inventory.

Tags allow groups to follow changing resources. Inconsistent tags can hide or misclassify resources.

Ambiguous or absent tags are surfaced as inventory gaps before any bulk action would run.

## Development and troubleshooting tools

| Symptom | First checks |
| --- | --- |
| A group omits an expected worker | Confirm Region, tag spelling and case, supported type, query mode, and visibility permissions. [AWS guidance](https://docs.aws.amazon.com/ARG/latest/userguide/updating-tag-based-resource-groups.html) |

## Videos and training

Use public recordings as viewing material. Consult the linked AWS documentation for current service behavior and interface details.

| Video | Creator | What to watch for |
| --- | --- | --- |
| [AWS Tagging, Tag Editor & Resource Groups Hands-On \| Organize, Manage Your AWS Resources Efficiently](https://www.youtube.com/watch?v=ummnoSdZiv4) | ImTechnos | Resource group and tagging walkthrough. |
| [Managing organization policies with AWS Organizations Tag Policies \| Amazon Web Services](https://www.youtube.com/watch?v=rRoYOeh2AXs) | Amazon Web Services | Related governance for consistent tag values. |
| [How to Tag AWS Resource Group Entities with the AWS SDK for .NET](https://www.youtube.com/watch?v=93qQn73ICJc) | Amazon Web Services | Tagging resources through the AWS SDK for .NET. |

Use the [AWS worked tag-query workflow](https://docs.aws.amazon.com/ARG/latest/userguide/gettingstarted-query-tag-based.html) for an example of selecting members.

## DevOps and infrastructure as code

Review ResourceQuery, group configuration, and whether tags on the group are distinct from the tags that select members. [Implementation reference](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-resourcegroups-group.html)

## Security and enterprise architecture

Authorize any action on group members separately and review current membership before delegated bulk operations. [AWS architecture or security guidance](https://docs.aws.amazon.com/ARG/latest/userguide/security.html)

## Study plan

| Session | Outcome |
| --- | --- |
| 1 | Read the user guide and explain the difference between group queries and operational scope in this service. |
| 2 | Compute group membership from a small fictional inventory and explain what a missing tag changes. |
| 3 | Use the sample symptom, “A group omits an expected worker”, to choose the first check and explain how its result would change the next check. |

## Start-here bookmarks

- [User guide](https://docs.aws.amazon.com/ARG/latest/userguide/) for the supported workflow and the prerequisites.
- [Group queries](https://docs.aws.amazon.com/ARG/latest/userguide/gettingstarted-query.html) before sketching the worked design.
- [Troubleshooting reference](https://docs.aws.amazon.com/ARG/latest/userguide/updating-tag-based-resource-groups.html) when reviewing the fictional symptom.
