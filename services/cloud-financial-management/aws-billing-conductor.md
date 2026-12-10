# AWS Billing Conductor

[Cloud Financial Management](README.md) · [AWS Billing and Cost Management](aws-billing-and-cost-management.md) · [AWS Organizations](../management-governance/aws-organizations.md)

AWS Billing Conductor models the rates and charges teams or customers see in pro forma billing data. Learn to translate a rate card into a billing group and reconcile internal allocations alongside the AWS payable amount.

References reviewed December 9, 2026.

## Official documentation and service essentials

| Resource |
| --- |
| [User Guide](https://docs.aws.amazon.com/billingconductor/latest/userguide/) · [FAQ](https://aws.amazon.com/aws-cost-management/aws-billing-conductor/faqs/) · [Pricing](https://aws.amazon.com/aws-cost-management/aws-billing-conductor/pricing/) |
| [Create billing groups](https://docs.aws.amazon.com/billingconductor/latest/userguide/create-billing-group.html) · [API reference](https://docs.aws.amazon.com/billingconductor/latest/APIReference/) · [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/billingconductor.html) · [Billing Conductor limits](https://docs.aws.amazon.com/billingconductor/latest/userguide/limits.html) |

## Topic-wise references

| Topic | What to learn | References |
| --- | --- | --- |
| Group and plan | A billing group has a primary account and applies a pricing plan to grouped accounts. Identify which group and billing period a rate card should affect. | [Billing groups](https://docs.aws.amazon.com/billingconductor/latest/userguide/create-billing-group.html) |
| Rates and adjustments | Pricing rules modify supported base prices. Compare the documented rule scopes and precedence. Use custom line items for separately attributable fees or credits and check whether the adjustment applies to one period or recurs. | [Pricing rules](https://docs.aws.amazon.com/billingconductor/latest/userguide/create-pricingrule-abc.html) · [Custom line items](https://docs.aws.amazon.com/billingconductor/latest/userguide/create-cli.html) |
| Separate accounting records | Reconcile payable charges with the AWS invoice. Use pro forma charges for customer presentation or internal showback. Compare the two under a consistent scope and period before calculating margin. Billing transfer has distinct configuration and pricing treatment. | [FAQ](https://aws.amazon.com/aws-cost-management/aws-billing-conductor/faqs/) · [Pricing](https://aws.amazon.com/aws-cost-management/aws-billing-conductor/pricing/) |

### Model a pro forma rate card

**Verification** Simulated.

- **Requirements.** Price $100.00 of modeled usage at a 10% markup. Add a $5.00 support fee and a $7.00 service credit. The payable charge is independently reconciled at $92.00.
- **Design.** Apply the markup to usage, add signed adjustments, and compare the result to the payable amount separately.
- **Trade-off.** The example supplies its rate basis. Actual rate precedence and eligible pricing dimensions come from the service documentation.
- **Expected result.** Pro forma is $108.00, a $16.00 difference from payable.

Save the example locally and run it with Python 3. It uses synthetic inputs and the standard library without network access.

```python
base_cents = 10000
markup_basis_points = 1000
usage = base_cents + base_cents * markup_basis_points // 10000
adjustments = {"support": 500, "service credit": -700}
pro_forma = usage + sum(adjustments.values())
payable = 9200
difference = pro_forma - payable

assert (usage, pro_forma, difference) == (11000, 10800, 1600)
print(f"Usage after rule: ${usage / 100:.2f}")
print(f"Pro forma total: ${pro_forma / 100:.2f}")
print(f"Payable comparison: ${payable / 100:.2f}")
print(f"Difference: ${difference / 100:.2f}")
```

```text
Usage after rule: $110.00
Pro forma total: $108.00
Payable comparison: $92.00
Difference: $16.00
```

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| An account sees the wrong pricing model | Check group membership, primary account association, plan and billing period. | [Billing groups](https://docs.aws.amazon.com/billingconductor/latest/userguide/create-billing-group.html) |
| A fee or credit is missing or duplicated | Compare the line item's group, billing period, fee or credit type and recurrence with the approved rate card. | [Custom line items](https://docs.aws.amazon.com/billingconductor/latest/userguide/create-cli.html) |
| Pro forma differs from the invoice | Identify each cost view before comparing matching scope and charge types. | [FAQ](https://aws.amazon.com/aws-cost-management/aws-billing-conductor/faqs/) |

## Videos and training

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS Billing Conductor \| The Keys to AWS Optimization \| S4 E5](https://www.youtube.com/watch?v=8CI0X_9vh4I) | The Keys to AWS Optimization | 2022-06 | Follow pro forma billing concepts and rate-card use cases. |
| [Streamline Multi-Organization Billing with AWS Billing Transfer (COP366)](https://www.youtube.com/watch?v=hAO6y7CwYIQ) | AWS Events | 2025-12 | Identify how billing transfer and pro forma views fit a multi-organization design. |
| [Which AWS Cost Allocation Tool is right for you?](https://www.youtube.com/watch?v=l2_YfGQL1Sg) | Amazon Web Services | 2025-01 | Compare attribution tools with a billing workflow that applies custom rates. |

Use the [pricing-rule guide](https://docs.aws.amazon.com/billingconductor/latest/userguide/create-pricingrule-abc.html) and [custom line item guide](https://docs.aws.amazon.com/billingconductor/latest/userguide/create-cli.html) for exact rule precedence and recurring adjustments.

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| AWS CloudFormation | Version billing group membership and pricing-plan associations. Review account changes as financial changes, including the primary account and effective period. | [CloudFormation BillingGroup](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-billingconductor-billinggroup.html) |
| Configuration and change review | Run synthetic fee and credit cases before a rate-card change. Preserve the rate inputs used to produce each monthly statement. | [Limits](https://docs.aws.amazon.com/billingconductor/latest/userguide/limits.html) |
| AWS CLI and SDK | Inspect the request and response for `list-billing-groups`. Compare service state and identifiers with those expected in the worked example. | [CLI list-billing-groups](https://docs.aws.amazon.com/cli/latest/reference/billingconductor/list-billing-groups.html) · [Boto3 billingconductor](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/billingconductor.html) |
| CI/CD or operational review | Use this expected result as the acceptance check. Pro forma is $108.00, a $16.00 difference from payable. | [CloudFormation BillingGroup](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-billingconductor-billinggroup.html) |

## Security and enterprise architecture

- Limit who can edit pricing plans or custom line items. Review what linked accounts see before sharing any pro forma export. [Billing Conductor User Guide](https://docs.aws.amazon.com/billingconductor/latest/userguide/)
- Treat negotiated rates and margin calculations as restricted commercial data. Review group membership and transfer relationships when onboarding or offboarding an organization. [FAQ](https://aws.amazon.com/aws-cost-management/aws-billing-conductor/faqs/)

## Study plan

| Step | Study or activity |
| --- | --- |
| 1 | Draw the account, billing group, plan and pricing rule relationships from the [billing group guide](https://docs.aws.amazon.com/billingconductor/latest/userguide/create-billing-group.html). |
| 2 | Run the [rate card example](#model-a-pro-forma-rate-card), then move the credit to the following month and predict the two views. |
| 3 | Explain how to validate margin without exposing the payable invoice to customers. |

## Start-here bookmarks

- [Billing Conductor FAQ](https://aws.amazon.com/aws-cost-management/aws-billing-conductor/faqs/) for pro forma and billing transfer questions.
- [Pricing rules](https://docs.aws.amazon.com/billingconductor/latest/userguide/create-pricingrule-abc.html) and [custom line items](https://docs.aws.amazon.com/billingconductor/latest/userguide/create-cli.html) for rate-card design.
