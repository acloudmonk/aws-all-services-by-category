# AWS Budgets

[Cloud Financial Management](README.md) · [AWS IAM prerequisite](../security-identity-compliance/aws-iam.md)

AWS Budgets helps teams track cloud costs and usage against a plan. Use it to decide what to measure, when to notify an owner, and whether a threshold should trigger an operational response. The examples use fictional spending and can be followed without an AWS account. References reviewed December 8, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [AWS Budgets overview](https://aws.amazon.com/aws-cost-management/aws-budgets/) · [Cost Management User Guide](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html) · [AWS Budgets FAQ](https://aws.amazon.com/aws-cost-management/aws-budgets/faqs/) | Understand budget types, notifications, billing delays, and supported actions. |
| [Creating a budget](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-create.html) · [Budgets best practices](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-best-practices.html) | Review how periods, filters, thresholds, and delivery channels fit together. |
| [AWS Budgets pricing](https://aws.amazon.com/aws-cost-management/aws-budgets/pricing/) | Monitoring budgets have no additional charge. Action-enabled budgets and delivered Budget Reports have separate pricing rules. |
| [Cost Management quotas](https://docs.aws.amazon.com/cost-management/latest/userguide/management-limits.html) · [Billing and Cost Management endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/billing.html) | Check limits on budgets, alerts, and actions and look up endpoint information. |
| [AWS Budgets API](https://docs.aws.amazon.com/aws-cost-management/latest/APIReference/API_Operations_AWS_Budgets.html) · [AWS CLI reference](https://docs.aws.amazon.com/cli/latest/reference/budgets/) | Read the request structures and operations for defining, inspecting, and managing budgets. |

## Topic-wise references

### Foundations

| Topic | What to know |
| --- | --- |
| Cost and usage budgets | A cost budget measures spending in currency. A usage budget measures quantities, such as instance-hours. Pick a metric that the workload owner can interpret and act on. |
| Commitment budgets | Reserved Instance and Savings Plans **utilization** measures how much of a commitment is used. **Coverage** measures how much eligible usage is covered by a commitment. Budget thresholds can surface low utilization or coverage. |
| Scope and period | Define the time period, amount, and scope before choosing alerts. Supported filters can narrow the budget to a linked account, service, Region, or cost allocation tag. Check which discounts, credits, and other charges the budget includes. |
| Actual and forecasted alerts | An actual alert uses costs or usage AWS has recorded. A forecast alert uses projected values for the budget period and needs sufficient historical data. AWS describes the forecast requirements in its best practices. |

[Budget types and monitoring](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html) · [Budget filters and limits](https://docs.aws.amazon.com/aws-cost-management/latest/APIReference/API_budgets_Budget.html) · [Forecast alert behavior](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-best-practices.html)

For a fictional **$200 monthly cost budget**, an **80% actual** threshold corresponds to **$160**. At **$150 actual spend** and a **$215 forecast**, the actual threshold has yet to be crossed and a **100% forecast** threshold has been crossed, assuming AWS has processed those values and a forecast is available. This gives the owner time to investigate before recorded spending reaches the budget amount.

### Intermediate

| Topic | What to know |
| --- | --- |
| Notification delivery | Choose email for a named owner or Amazon SNS for an existing team notification flow. Confirm recipients, topic permissions, and subscriptions. |
| Budget actions | Configure eligible actions to run automatically or after approval. Supported examples include applying an IAM policy or service control policy and targeting specific EC2 or RDS instances. Check the action's scope and execution role before relying on it. |
| Billing-data delay | Charges can accrue before AWS records them and evaluates a threshold. Plan for continued spending between usage, notification, and any response. A standard cost budget with alerts leaves workloads running. |
| AI cost budgets | AWS documents a separate option for supported AI services, including faster updates and certain Amazon Bedrock request-blocking capabilities. Review current service and scope limits for that specific budget type. |

[SNS topic requirements](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-sns-policy.html) · [Budget actions](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-controls.html) · [AI cost budget configuration](https://docs.aws.amazon.com/cost-management/latest/userguide/create-ai-cost-budget.html)

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| Why hasn't the alert arrived? | Check the budget period, filters, threshold type, recent usage, and notification destination. Forecast alerts need usage history. For SNS, review topic permissions and subscription status. | [Budget best practices](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-best-practices.html) |
| Which account or service drove the increase? | Use Cost Explorer to break down spending by dimensions. Use AWS Cost Anomaly Detection alongside budgets to look for spending patterns that deviate from expected behavior. | [AWS Cost Explorer](https://aws.amazon.com/aws-cost-management/aws-cost-explorer/) · [AWS Cost Anomaly Detection](https://aws.amazon.com/aws-cost-management/aws-cost-anomaly-detection/) |
| What happened after a threshold was crossed? | Review action history for execution or approval details. AWS documents how to inspect action history through CloudTrail and the API. | [Reviewing and approving budget actions](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-action-review.html) |

## Videos and training

The recordings are useful for following the workflow visually. Use current AWS documentation to confirm pricing, interface changes, and alert behavior.

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS Budgets tutorial](https://www.youtube.com/watch?v=O0sofGVT7uw) | Amazon Web Services | 2023-01 | A service walkthrough covering budget alerts and reports. |
| [How to set up AWS billing alerts](https://www.youtube.com/watch?v=FVwdlJ8lM0Q) | Be A Better Dev | 2020-06 | An independent walkthrough of budget thresholds and email alerts. It uses an older console layout. |
| [AWS billing alerts tutorial](https://www.youtube.com/watch?v=E_CqhkDM6c4) | AWS with Jaymit | 2026-03 | An independent demo of monthly budget creation and notification settings. |
| [Manage cloud costs with AWS Budgets](https://aws.amazon.com/video/watch/ec4e1c6660b/) | Amazon Web Services | 2024-11 | A closer look at forecasting and budget actions. |
| [Troubleshoot IAM permission issues for billing](https://www.youtube.com/watch?v=-CzTR7uG3cY) | Amazon Web Services | 2025-06 | Helps diagnose access to the Billing and Cost Management console. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| Implementation review | Review how the budget definition, notifications, and action execution role are represented. | [CloudFormation budget resource](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-budgets-budget.html) · [CloudFormation budget action resource](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-budgets-budgetsaction.html) |
| Implementation review | Review how the budget period, filters, and alert thresholds appear in a declarative configuration. | [Terraform AWS provider budget resource](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/budgets_budget) |
| Implementation review | Inspect read and write operations when designing budget reporting or configuration automation. | [Boto3 Budgets client](https://docs.aws.amazon.com/boto3/latest/reference/services/budgets.html) · [Budgets CLI](https://docs.aws.amazon.com/cli/latest/reference/budgets/) |
| CI/CD or operational review | Use the worked example to define the expected result and the evidence required before approving a configuration change. Review the rollback or handoff where applicable. | [CloudFormation budget resource](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-budgets-budget.html) |

## Security and enterprise architecture

- In a multi-account organization, define who owns each budget, who receives alerts, and who can approve actions. The management account can scope a budget to a member account. Visibility still depends on the budget's owning account and permissions. [AWS Budgets access model](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html) · [Billing access permissions](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/control-access-billing.html)
- Control permissions to edit budgets, approve actions, and pass the execution role. Review the effect of an action on production availability and have a rollback owner before using it as a guardrail. [Budgets IAM actions and resources](https://docs.aws.amazon.com/service-authorization/latest/reference/list_budgets.html) · [Budget action approval and reversal](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-action-review.html)
- Use budget thresholds for planned limits, Cost Explorer for analysis, and anomaly detection for unexpected changes. Assign a team to investigate alerts and document the expected response. [AWS Cloud Financial Management guidance](https://docs.aws.amazon.com/solutions/cloud-financial-management-on-aws/)

## Study plan

| Session | Focus | Suggested activity |
| --- | --- | --- |
| 1 | Budget types, period, and scope | Choose a metric and filters for a fictional development team's monthly budget. |
| 2 | Actual spend, forecast, and notification delivery | Explain the outcome of the $200 example and identify who should receive each alert. |
| 3 | Budget actions and governance | Design an approval path for a fictional production account and explain the operational trade-offs. |

## Start-here bookmarks

- [AWS Budgets FAQ](https://aws.amazon.com/aws-cost-management/aws-budgets/faqs/) · [Creating a budget](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-create.html)
- [AWS Budgets best practices](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-best-practices.html) · [Budget actions](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-controls.html)
- [Pricing](https://aws.amazon.com/aws-cost-management/aws-budgets/pricing/) · [Quotas and restrictions](https://docs.aws.amazon.com/cost-management/latest/userguide/management-limits.html)
