# AWS Flat-Rate Plans

[Cloud Financial Management](README.md) · [AWS Billing and Cost Management](aws-billing-and-cost-management.md) · [AWS Pricing Calculator](aws-pricing-calculator.md) · [Savings Plans](savings-plans.md)

AWS Flat-Rate Plans offers bundled pricing for supported capabilities. Use CloudFront flat-rate plans as the working example. Learn to review included features, usage allowances, operational constraints and lifecycle before choosing a paid bundle.

References reviewed December 9, 2026.

## Official documentation and service essentials

| Resource |
| --- |
| [Flat-Rate Plans overview](https://docs.aws.amazon.com/PricingPlanManager/latest/UserGuide/overview.html) · [Available plans and plan comparison](https://docs.aws.amazon.com/PricingPlanManager/latest/UserGuide/plans.html) |
| [CloudFront plan pricing, features, limits and common questions](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/flat-rate-pricing-plan.html) · [CloudFront pay-as-you-go pricing](https://aws.amazon.com/cloudfront/pricing/) |
| [Plan Management](https://docs.aws.amazon.com/PricingPlanManager/latest/UserGuide/plan-management.html) · [Pricing Plan Manager CLI](https://docs.aws.amazon.com/cli/latest/reference/pricing-plan-manager/) · [API setup and endpoint](https://docs.aws.amazon.com/PricingPlanManager/latest/UserGuide/getting-started-pricingplanmanager-api.html) |

## Topic-wise references

| Topic | What to learn | References |
| --- | --- | --- |
| Check eligibility and features before cost | Match the intended distribution, plan features, security configuration and supported integrations. Validate which bundled services apply and which related workloads still have separate charges. Compare the current documentation for availability and plan criteria. | [CloudFront flat-rate plans](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/flat-rate-pricing-plan.html) |
| Separate price exposure from delivery behavior | AWS documents no overage charges for the CloudFront flat-rate plan, but unusually high or sustained use beyond the allowance can lead to delivery adjustments. Review baseline, peak and sustained traffic against the documented plan allowances. | [CloudFront flat-rate plans](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/flat-rate-pricing-plan.html) |
| Manage effective dates | Record what is subscribed, the current plan, and when a change or cancellation becomes effective. Confirm downstream feature behavior and how independent AWS charges are treated. Flat-rate subscriptions and hourly Savings Plans commitments solve different cost problems. | [Plan Management](https://docs.aws.amazon.com/PricingPlanManager/latest/UserGuide/plan-management.html) · [Savings Plans](savings-plans.md) |

### Evaluate a fictional website bundle

**Verification** Design exercise.

- **Requirements.** A website team wants a predictable monthly bill and has a strict peak-delivery objective. Its current pay-as-you-go estimates are $100 in a normal month and $400 in a peak month. A fictional $180 fixed bundle meets the normal feature needs.
- **Design.** For a two-month normal-and-peak sample, total the usage-based and flat-rate approaches before separate origin costs. Track that the modeled peak exceeds the plan allowance and requires an operational review.
- **Trade-off.** The fixed option reduces variance. Delivery adjustments and unmet features can outweigh the modeled savings for a critical workload.
- **Expected result.** Usage-based totals $500, fixed totals $360 and the potential difference is $140. Hold the decision until peak delivery requirements are evaluated.

| Case | Pay-as-you-go estimate | Fictional fixed amount | Decision evidence |
| --- | ---: | ---: | --- |
| Normal month | $100 | $180 | Features and usage fit the scenario |
| Peak month | $400 | $180 | Review allowance and expected delivery behavior |
| Both months | $500 | $360 | Confirm feature fit and separately billed origin costs |

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| The expected plan is unavailable | Verify distribution eligibility, current configuration, management permissions and plan capabilities. | [Available plans](https://docs.aws.amazon.com/PricingPlanManager/latest/UserGuide/plans.html) |
| Charges exceed the predicted bundle | Confirm the effective period and distribution. Reconcile separate origin or unrelated usage and verify what the plan covers. | [CloudFront flat-rate plans](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/flat-rate-pricing-plan.html) |
| Peak delivery changes even though the bill stays flat | Review utilization, current allowances and plan behavior for sustained or unusually high usage. | [CloudFront flat-rate plans](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/flat-rate-pricing-plan.html) |

## Videos and training

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Amazon CloudFront Flat-Rate Pricing Plans](https://www.youtube.com/watch?v=MUlUUiAVzj0) | Amazon Web Services | 2026-06 | Compare plan positioning and bundled features. |
| [Amazon CloudFront Flat-Rate Pricing Plans Get Full API Support!](https://www.youtube.com/watch?v=Aj34To4Af4s) | AWS with Soumyadeep | 2026-09 | Use this third-party short as an introduction to the subscription API update. |
| [Making Sense of AWS Pricing](https://www.youtube.com/watch?v=Txny5HLCImY) | Amazon Web Services | 2025-08 | Use as pricing background before comparing a bundle with metered services. |

The introductory videos cover plan choice and API availability. Use the [plan management guide](https://docs.aws.amazon.com/PricingPlanManager/latest/UserGuide/plan-management.html) for exact subscription and migration behavior.

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| Configuration and change review | Track subscription identity and desired plan in deployment review. Use the current CLI or API reference to inspect subscription operations, regional endpoint and supported transitions. Recheck effective state before treating a request as applied. | [Pricing Plan Manager CLI](https://docs.aws.amazon.com/cli/latest/reference/pricing-plan-manager/) · [Plan Management](https://docs.aws.amazon.com/PricingPlanManager/latest/UserGuide/plan-management.html) |
| Configuration and change review | Track allowed and observed usage alongside price. Include a fallback for features relied on by the distribution before changing plans. |  |
| CI/CD or operational review | Use this expected result as the acceptance check. Usage-based totals $500, fixed totals $360 and the potential difference is $140. Hold the decision until peak delivery requirements are evaluated. | [Pricing Plan Manager CLI](https://docs.aws.amazon.com/cli/latest/reference/pricing-plan-manager/) |

## Security and enterprise architecture

- Separate distribution administration from authority to purchase or change a plan. Review IAM and who can see the plan's billing data. [Managing access](https://docs.aws.amazon.com/PricingPlanManager/latest/UserGuide/security-pricing-plan.html)
- Check WAF, origin access and logging coverage before any plan transition. Validate that reliability targets and cost comparisons use the same traffic model. [CloudFront flat-rate plans](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/flat-rate-pricing-plan.html)

## Study plan

| Step | Study or activity |
| --- | --- |
| 1 | Read the [plan comparison](https://docs.aws.amazon.com/PricingPlanManager/latest/UserGuide/plans.html). List the availability, feature and capacity criteria that would reject an option. |
| 2 | Walk through the [website comparison](#evaluate-a-fictional-website-bundle) and document separate origin costs. |
| 3 | Specify who can authorize the subscription and how to confirm both its billing and operational state. |

## Start-here bookmarks

- [Available Plans](https://docs.aws.amazon.com/PricingPlanManager/latest/UserGuide/plans.html) for plan choice.
- [CloudFront flat-rate plans](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/flat-rate-pricing-plan.html) for usage and delivery limits.
- [Plan Management](https://docs.aws.amazon.com/PricingPlanManager/latest/UserGuide/plan-management.html) for the subscription lifecycle.
