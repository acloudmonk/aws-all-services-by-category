# AWS Billing and Cost Management

[Cloud Financial Management](README.md) · [AWS Organizations](../management-governance/aws-organizations.md) · [AWS Payments Manager](../management-governance/aws-payments-manager.md) · [AWS Cost Explorer](aws-cost-explorer.md)

AWS Billing and Cost Management provides tools for tracking bills and allocating costs. Learn to reconcile signed charges to an invoice, distinguish payer and usage accounts, and publish a team view with explicit treatment of shared costs.

References reviewed December 9, 2026.

## Official documentation and service essentials

| Resource |
| --- |
| [Billing User Guide](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/) · [Cost Management User Guide](https://docs.aws.amazon.com/cost-management/latest/userguide/) · [Billing and Cost Management FAQs](https://aws.amazon.com/aws-cost-management/aws-billing/faqs/) |
| [Understanding your bill](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/getting-viewing-bill.html) · [Consolidated billing](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/consolidated-billing.html) · [Cost allocation tags](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/cost-alloc-tags.html) |
| [API reference](https://docs.aws.amazon.com/aws-cost-management/latest/APIReference/) · [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/billing.html) · [Cost Explorer feature pricing](https://aws.amazon.com/aws-cost-management/aws-cost-explorer/pricing/) · [Calculator feature pricing](https://aws.amazon.com/aws-cost-management/aws-pricing-calculator/pricing/) |

## Topic-wise references

| Topic | What to learn | References |
| --- | --- | --- |
| Billing close | Compare the billing period, payer, service, invoice entity and currency before comparing totals. Open-month costs can change as more data arrives. Use matching finalized-period detail and retain signed credits and tax lines when reconciling payable charges. | [Understanding your bill](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/getting-viewing-bill.html) |
| Consolidated billing | The management account pays member account charges in an organization using consolidated billing. Usage accounts identify where usage occurred. Carry both identifiers in an allocation model and retain the invoice scope. | [Consolidated billing](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/consolidated-billing.html) |
| Business allocation | Use accounts, activated cost allocation tags and Cost Categories to map charges to business owners. Decide how to treat untagged charges, shared services, credits and tax. Report unallocated amounts explicitly. | [Cost allocation tags](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/cost-alloc-tags.html) · [Cost Categories](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/manage-cost-categories.html) |
| Decision surfaces | Bills answer payable questions. Cost Explorer groups trends and Data Exports provides line-item analysis. Match the data view and cost metric to the question. | [Cost Explorer](aws-cost-explorer.md) · [Data Exports](aws-data-exports.md) |

### Reconcile an invoice and allocate shared costs

**Verification** Simulated.

- **Requirements.** Allocate a fictional $145.00 invoice to Product, Platform and Finance, retaining an audit trail.
- **Design.** Assign the credit to the owner of the usage, split a shared charge 60/40, and leave tax with Finance. Work in cents and assign any rounding remainder to the second share.
- **Trade-off.** A fixed split is explainable. A production chargeback might derive the split from consumption and preserve the measurements.
- **Expected result.** Product receives $81.00, Platform $54.00 and Finance $10.00.

Save the example locally and run it with Python 3. It uses synthetic inputs and the standard library without network access.

```python
from collections import defaultdict

charges = [
    ("Product", "usage", 8000),
    ("Platform", "usage", 5000),
    ("Product", "credit", -500),
    ("Shared", "service", 1000),
    ("Finance", "tax", 1000),
]
allocated = defaultdict(int)
for owner, charge_type, cents in charges:
    if owner == "Shared":
        product_share = cents * 60 // 100
        allocated["Product"] += product_share
        allocated["Platform"] += cents - product_share
    else:
        allocated[owner] += cents

total = sum(allocated.values())
assert total == sum(row[2] for row in charges) == 14500
assert dict(allocated) == {"Product": 8100, "Platform": 5400, "Finance": 1000}
for owner, cents in allocated.items():
    print(f"{owner}: ${cents / 100:.2f}")
print(f"Invoice reconciled: ${total / 100:.2f}")
```

```text
Product: $81.00
Platform: $54.00
Finance: $10.00
Invoice reconciled: $145.00
```

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| A report differs from an invoice | Match finalization date, payer, invoice entity, currency, credits and charge types. | [Understanding your bill](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/getting-viewing-bill.html) |
| Tagged resources show unallocated charges | Verify tag spelling, activation, freshness and whether each charge type has a resource tag. | [Cost allocation tags](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/cost-alloc-tags.html) |
| A billing analyst cannot read data | Verify console access settings, role permissions and the intended scope. | [Billing access permissions](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/control-access-billing.html) |

## Videos and training

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Which AWS Cost Allocation Tool is right for you?](https://www.youtube.com/watch?v=l2_YfGQL1Sg) | Amazon Web Services | 2025-01 | Compare account, tag and category dimensions for allocation. |
| [AWS Cost Categories](https://www.youtube.com/watch?v=84GYnBBM0Cg) | Amazon Web Services | 2024-03 | Trace allocation rules and grouping. |
| [How can I tag my AWS resources to divide up my bill by cost center or project?](https://www.youtube.com/watch?v=HmXkLtSYHtk) | Amazon Web Services | 2024-12 | Connect resource tags to activated billing dimensions. |
| [AWS Billing Unifies Cost Visibility into a Single View](https://www.youtube.com/watch?v=mLCcEIQmVCY) | FinOps Weekly | 2025-10 | Review billing views from an independent practitioner perspective. |
| [Streamline Multi-Organization Billing with AWS Billing Transfer (COP366)](https://www.youtube.com/watch?v=hAO6y7CwYIQ) | AWS Events | 2025-12 | Trace billing responsibility across organizational boundaries. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| AWS CloudFormation | Version account ownership and cost category rules with effective periods. Test precedence and unmatched charges before changing a rule. | [CloudFormation CostCategory](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-ce-costcategory.html) |
| Configuration and change review | Reconcile export snapshots to invoice totals before publishing showback. Preserve finalized inputs and restate corrections in an auditable revision. | [Data Exports delivery](https://docs.aws.amazon.com/cur/latest/userguide/dataexports-export-delivery.html) |
| Terraform AWS provider | Review the resource arguments, state and documented update behavior alongside the guide’s design requirements. | [Terraform ce_cost_category](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/ce_cost_category) |
| AWS CLI and SDK | Inspect the request and response for `describe-cost-category-definition`. Compare service state and identifiers with those expected in the worked example. | [CLI describe-cost-category-definition](https://docs.aws.amazon.com/cli/latest/reference/ce/describe-cost-category-definition.html) · [Boto3 ce](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/ce.html) |
| CI/CD or operational review | Use this expected result as the acceptance check. Product receives $81.00, Platform $54.00 and Finance $10.00. | [CloudFormation CostCategory](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-ce-costcategory.html) |

## Security and enterprise architecture

- Separate permission to administer payments, view billing data and modify allocation rules. Limit the distribution of invoice exports containing commercial data. [Billing access permissions](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/control-access-billing.html)
- Assign a reviewer for tax, credits and unallocated spend. Document how account moves and currency differences affect the monthly close. [Consolidated billing](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/consolidated-billing.html)

## Study plan

| Step | Study or activity |
| --- | --- |
| 1 | Read [Understanding your bill](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/getting-viewing-bill.html) and identify which costs can change before close. |
| 2 | Run the [allocation exercise](#reconcile-an-invoice-and-allocate-shared-costs) and predict what happens if corporate tax moves to Product. |
| 3 | Design an allocation hierarchy and explain how the finance owner detects unallocated charges. |

## Start-here bookmarks

- [Understanding your bill](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/getting-viewing-bill.html) for month-close scope.
- [Cost allocation tags](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/cost-alloc-tags.html) for ownership metadata.
