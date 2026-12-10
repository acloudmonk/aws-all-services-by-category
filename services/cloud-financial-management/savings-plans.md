# AWS Savings Plans

[Cloud Financial Management](README.md) · [AWS Cost Explorer](aws-cost-explorer.md) · [AWS Pricing Calculator](aws-pricing-calculator.md) · [AWS Budgets](aws-budgets.md)

Savings Plans exchange a recurring hourly spending commitment for discounts on eligible use. Learn to compare plan types, model unused commitment and uncovered usage, and review coverage, utilization and cost together.

References reviewed December 9, 2026.

## Official documentation and service essentials

| Resource |
| --- |
| [Savings Plans User Guide](https://docs.aws.amazon.com/savingsplans/latest/userguide/what-is-savings-plans.html) · [Plan types](https://docs.aws.amazon.com/savingsplans/latest/userguide/plan-types.html) · [FAQ](https://aws.amazon.com/savingsplans/faqs/) |
| [Compute pricing](https://aws.amazon.com/savingsplans/compute-pricing/) · [Database pricing](https://aws.amazon.com/savingsplans/database-pricing/) · [Eligible services](https://docs.aws.amazon.com/savingsplans/latest/userguide/sp-services.html) · [API reference](https://docs.aws.amazon.com/savingsplans/latest/APIReference/) · [Savings Plans service endpoints and Cost Management quotas](https://docs.aws.amazon.com/general/latest/gr/billing.html) |

## Topic-wise references

| Topic | What to learn | References |
| --- | --- | --- |
| Match eligibility to workload flexibility | Compare Compute, EC2 Instance, SageMaker and Database Savings Plans by eligible usage, term, payment options and restrictions. An eligible discount is a pricing mechanism. Plan separately for any required EC2 capacity reservations. | [Plan types](https://docs.aws.amazon.com/savingsplans/latest/userguide/plan-types.html) · [Compute Savings Plans and RIs](https://docs.aws.amazon.com/savingsplans/latest/userguide/sp-ris.html) |
| Model each hour | Commitment is consumed at applicable Savings Plans rates. Unused hourly commitment does not carry forward. Eligible use after available benefits are consumed can still incur an On-Demand charge. Review applicable benefit ordering and discount sharing when modeling multiple accounts or existing reservations. | [How plans apply](https://docs.aws.amazon.com/savingsplans/latest/userguide/sp-applying.html) |
| Measure utilization and coverage together | Utilization shows how much of the commitment was applied. Coverage shows the share of eligible spend covered under the report's dimensions and definition. A highly utilized small plan can still leave substantial On-Demand spend. Review expiry, anticipated migrations and demand variability before using a recommendation. | [Utilization report](https://docs.aws.amazon.com/savingsplans/latest/userguide/ce-sp-usingPR.html) · [Coverage metrics](https://docs.aws.amazon.com/savingsplans/latest/userguide/ce-sp-cr-metrics.html) |

### Model hourly commitment and uncovered usage

**Verification** Simulated.

- **Requirements.** Compare three fictional hours at an On-Demand price of $4/unit and a discounted rate of $3/unit. Commit $24 each hour. Eligible demand is 10, 4 and 8 units.
- **Design.** Apply up to eight discounted units in each hour. Pay $24 each hour plus any uncovered On-Demand units. Compute utilization on the discounted-dollar basis and coverage on the On-Demand-equivalent basis.
- **Trade-off.** Uniform rates let the exercise isolate commitment mechanics. Real recommendations need eligible services, per-usage rates, sharing and benefit-order rules.
- **Expected result.** Pay $80 versus $88 On-Demand. Use $60 of $72 committed, with 20 out of 22 uniform-price units covered.

Save the example locally and run it with Python 3. It uses synthetic inputs and the standard library without network access.

```python
units_by_hour = [10, 4, 8]
on_demand_rate = 4
discounted_rate = 3
commitment = 24
used_commitment = covered_units = total_cost = 0

for hour, demand in enumerate(units_by_hour, start=1):
    covered = min(demand, commitment // discounted_rate)
    uncovered = demand - covered
    cost = commitment + uncovered * on_demand_rate
    covered_units += covered
    used_commitment += covered * discounted_rate
    total_cost += cost
    print(f"Hour {hour}: {covered} covered, {uncovered} uncovered, ${cost}")

available_commitment = commitment * len(units_by_hour)
on_demand_total = sum(units_by_hour) * on_demand_rate
assert (total_cost, on_demand_total, used_commitment, covered_units) == (80, 88, 60, 20)
print(f"Pay ${total_cost} vs ${on_demand_total} On-Demand")
print(f"Utilization: {used_commitment / available_commitment:.1%}")
print(f"Coverage: {covered_units / sum(units_by_hour):.1%}")
```

```text
Hour 1: 8 covered, 2 uncovered, $32
Hour 2: 4 covered, 0 uncovered, $24
Hour 3: 8 covered, 0 uncovered, $24
Pay $80 vs $88 On-Demand
Utilization: 83.3%
Coverage: 90.9%
```

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| Utilization falls after a workload change | Check eligible hourly spend, matching plan types, existing reservations and any changes to account sharing. | [How plans apply](https://docs.aws.amazon.com/savingsplans/latest/userguide/sp-applying.html) |
| Utilization stays high while coverage drops | Compare uncovered eligible On-Demand costs and hourly peaks. Confirm the same account and service scope in both reports. | [Coverage report](https://docs.aws.amazon.com/savingsplans/latest/userguide/ce-sp-usingCR.html) |
| A plan is absent from a forecast | Check purchase and start dates, term, expiry, filters and reporting lag. | [Monitoring](https://docs.aws.amazon.com/savingsplans/latest/userguide/sp-monitoring.html) |

## Videos and training

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS Savings Plans Explained: Cost Optimization for EC2 and Compute Workloads](https://www.youtube.com/watch?v=9BZVvZcyc1k) | Harness | 2024-10 | Learn the spend-commitment model and relate it to workload variability. |
| [AWS Savings Plans Explained](https://www.youtube.com/watch?v=DedTPkCwV1s) | ICloudXL | 2026-07 | Use this independent introductory overview to review plan types. Check present-day eligibility and rates in official docs. |
| [AWS re:Invent FinOps Releases: Savings Plans Purchase Analyzer](https://www.youtube.com/watch?v=a_1RUfwIoR8) | FinOps Foundation | 2024-12 | Identify the input assumptions that affect a purchase scenario. |
| [How to track Savings Plans allocation in AWS Cost Explorer](https://www.youtube.com/watch?v=ayEICqKa5wU) | Amazon Web Services | 2025-09 | Trace allocation and reporting after a purchase. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| Service API or SDK | Version the purchase analysis with lookback dates, planned usage changes, discounts, payment terms and sensitivity estimates. Use data and identifiers from the read APIs to reconcile active plans. | [Purchase analysis calculations](https://docs.aws.amazon.com/savingsplans/latest/userguide/sp-purchase-analysis-calculations.html) · [Savings Plans API](https://docs.aws.amazon.com/savingsplans/latest/APIReference/) |
| Configuration and change review | Use utilization and coverage alerts with named owners and review windows. Route commitment purchases through a distinct approval step. | [Savings Plans budgets](https://docs.aws.amazon.com/savingsplans/latest/userguide/sp-create-savingsplans-budget.html) |
| AWS CLI and SDK | Inspect the request and response for `describe-savings-plans`. Compare service state and identifiers with those expected in the worked example. | [CLI describe-savings-plans](https://docs.aws.amazon.com/cli/latest/reference/savingsplans/describe-savings-plans.html) · [Boto3 savingsplans](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/savingsplans.html) |
| CI/CD or operational review | Use this expected result as the acceptance check. Pay $80 versus $88 On-Demand. Use $60 of $72 committed, with 20 out of 22 uniform-price units covered. | [Purchase analysis calculations](https://docs.aws.amazon.com/savingsplans/latest/userguide/sp-purchase-analysis-calculations.html) |

## Security and enterprise architecture

- Limit purchase permission to designated approvers and separate it from read-only utilization reporting. Review organizational sharing and allocation of fees in chargeback. [Service authorization](https://docs.aws.amazon.com/service-authorization/latest/reference/list_savingsplans.html)
- Track expiry and workload migrations as financial events. Compare projected total cost, unused commitment and reversibility before adding commitment. [Savings Plans FAQ](https://aws.amazon.com/savingsplans/faqs/)

## Study plan

| Step | Study or activity |
| --- | --- |
| 1 | Read the [plan type comparison](https://docs.aws.amazon.com/savingsplans/latest/userguide/plan-types.html) and choose plans to evaluate for two different workload patterns. |
| 2 | Run the [hourly model](#model-hourly-commitment-and-uncovered-usage). Explain how an idle hour and a burst affect utilization and coverage separately. |
| 3 | Define a report covering expiration, residual On-Demand spend and unused commitment for a finance review. |

## Start-here bookmarks

- [How plans apply](https://docs.aws.amazon.com/savingsplans/latest/userguide/sp-applying.html) for allocation and hourly treatment.
- [Coverage metrics](https://docs.aws.amazon.com/savingsplans/latest/userguide/ce-sp-cr-metrics.html) and [utilization report](https://docs.aws.amazon.com/savingsplans/latest/userguide/ce-sp-usingPR.html) for monitoring.
- [Plan types](https://docs.aws.amazon.com/savingsplans/latest/userguide/plan-types.html) for workload eligibility.
