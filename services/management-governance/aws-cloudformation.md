# AWS CloudFormation

[Management & Governance](README.md) · [Amazon S3](../storage/amazon-s3.md) · [AWS Service Catalog](aws-service-catalog.md) · [AWS CloudTrail](aws-cloudtrail.md)

AWS CloudFormation creates and updates AWS resources as stacks defined in infrastructure templates. Preview what a stack update will change, protect stateful resources, and decide when to use StackSets. References reviewed December 9, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [User guide](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/Welcome.html) | Read the service model, supported workflows, and getting-started material. |
| [Official FAQ](https://aws.amazon.com/cloudformation/faqs/) | Check common questions, availability, and product scope. |
| [CloudFormation API](https://docs.aws.amazon.com/AWSCloudFormation/latest/APIReference/Welcome.html) | Check available operations, properties, or workflow prerequisites. |
| [Pricing](https://aws.amazon.com/cloudformation/pricing/) | Check billable use and costs of linked AWS resources. |
| [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/cfn.html) | Check the service limits, available endpoints, and related scope for the design. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Template and stack lifecycle](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/stacks.html) | A stack manages resources declared in a template. Check dependencies, resource-specific update behavior, and retained data before replacement. |
| [Change sets and drift](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/using-cfn-updating-stacks-changesets.html) | A change set previews proposed actions. Compare actual state with declared state using drift features where the resource and property are supported. |
| [StackSets](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/what-is-cfnstacksets.html) | Decide which account and Region combinations receive stack instances. Set concurrency and failure tolerance for the rollout. |

### Update a fictional report pipeline

**Design exercise** using fictional inputs.

A stack contains a versioned report bucket and a Lambda worker. The team plans to update the worker and change a bucket property.

Prepare a change set, inspect any replacement, and require separate approval for the bucket. Agree on retention behavior before execution.

A fast shared rollout saves time. Canary accounts and limited concurrency reduce the blast radius and lengthen the rollout.

Explain which resources update in place or are replaced. Trace what happens to the old data resource under UpdateReplacePolicy.

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| Stack is stuck during rollback | Find the first failing resource in stack events, check permission and dependency errors, then use the documented continuation path after fixing the cause. | [AWS guidance](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/using-cfn-updating-stacks-continueupdaterollback.html) |
| A change set proposes replacing a stateful resource | Compare the property change and replacement semantics against UpdateReplacePolicy and deletion policy. Confirm a recovery point outside the replacement operation. | [UpdateReplacePolicy](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-attribute-updatereplacepolicy.html) |

## Videos and training

Use public recordings as viewing material. Consult the linked AWS documentation for current service behavior and interface details.

### Foundations

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS CloudFormation Tutorial \| Beginner to Advanced](https://www.youtube.com/watch?v=KO0zl6deRfs) | Best Tutorial | Unknown | Template and stack foundations. |
| [Create and Delete an AWS CloudFormation Stack \| Step-by-Step Tutorial for Beginners](https://www.youtube.com/watch?v=fmDG-W5TFp4) | Tiny Technical Tutorials | 2023-09 | Stack lifecycle walkthrough. |

### Topic deep dives and walkthroughs

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [How To: Change Set In CloudFormation \| AWS \| Preview Stack Changes Before Deploying](https://www.youtube.com/watch?v=7ufLD7lIzI8) | Gokce DB | Unknown | Preview an update using a change set. |
| [Detecting and fixing drift - SCS-C03](https://www.youtube.com/watch?v=WUiyphsU-XQ) | Cybr | Unknown | Detect and assess drift. |
| [AWS CDK Crash Course for Beginners](https://www.youtube.com/watch?v=D4Asp5g4fp8) | Be A Better Dev | Unknown | Related CDK project and the template synthesis workflow. |
| [AWS re: Invent RMG 207: Introduction to AWS CloudFormation](https://www.youtube.com/watch?v=MFF4EDQHaPw) | Amazon Web Services | 2012-12 | CloudFormation introduction from re:Invent. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| AWS CloudFormation | Review UpdateReplacePolicy separately from DeletionPolicy. Pin or deliberately update stack parameters and read the change set for stateful resources. | [Implementation reference](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-attribute-updatereplacepolicy.html) |
| Terraform AWS provider | If Terraform owns the stack wrapper, review parameters, capabilities and the stack's lifecycle. Keep ownership of resources inside the stack with CloudFormation. | [Terraform cloudformation_stack](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/cloudformation_stack) |
| AWS CLI and SDK | Inspect action, logical resource and replacement indications in the proposed change set. Check stack events and physical state before deciding how to recover from a failed deployment. | [CLI describe-change-set](https://docs.aws.amazon.com/cli/latest/reference/cloudformation/describe-change-set.html) · [Boto3 cloudformation](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/cloudformation.html) |
| CI/CD or operational review | Review a fictional change set for replacement of a stateful resource. Pair replacement and deletion policies with a restore plan and named approval before deployment. | [CloudFormation change sets](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/using-cfn-updating-stacks-changesets.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Stack authority and recovery of state | Use scoped service roles. Restrict who can execute production changes and avoid putting secrets into templates, outputs, or stack events. [AWS architecture or security guidance](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/security-best-practices.html) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Read the service guide and compare the components in the topic table. | Read the user guide and explain the difference between template and stack lifecycle and change sets and drift in this service. |
| 2 | Work through [Update a fictional report pipeline](#update-a-fictional-report-pipeline). | Review a fictional change set and classify replacements, dependencies, rollback ownership, and data retention. |
| 3 | Review the troubleshooting evidence and the change decision. | Use the sample symptom, “Stack is stuck during rollback”, to choose the first check and explain how its result would change the next check. |

## Start-here bookmarks

- [User guide](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/Welcome.html) for the supported workflow and the prerequisites.
- [Template and stack lifecycle](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/stacks.html) before sketching the worked design.
- [Troubleshooting reference](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/using-cfn-updating-stacks-continueupdaterollback.html) when reviewing the fictional symptom.
