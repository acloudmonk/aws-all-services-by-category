# AWS Cost Explorer

[Cloud Financial Management](README.md) · [AWS Billing and Cost Management](aws-billing-and-cost-management.md) · [AWS Data Exports](aws-data-exports.md) · [Savings Plans](savings-plans.md)

AWS Cost Explorer groups and filters historical AWS spending, and supports forecasting. Learn to choose a cost metric, explain the drivers of a change and produce reproducible query definitions.

References reviewed December 9, 2026.

## Official documentation and service essentials

| Resource |
| --- |
| [Cost Explorer User Guide](https://docs.aws.amazon.com/cost-management/latest/userguide/ce-what-is.html) · [FAQ](https://aws.amazon.com/aws-cost-management/aws-cost-explorer/faqs/) · [Pricing](https://aws.amazon.com/aws-cost-management/aws-cost-explorer/pricing/) |
| [GetCostAndUsage reference](https://docs.aws.amazon.com/aws-cost-management/latest/APIReference/API_GetCostAndUsage.html) · [Cost Management limits](https://docs.aws.amazon.com/cost-management/latest/userguide/management-limits.html) · [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/billing.html) |

## Topic-wise references

| Topic | What to learn | References |
| --- | --- | --- |
| Define the comparison | Record the interval, granularity, billing view, filters, units and cost metric. When using the API, the start date is inclusive and the end date exclusive. Check the `Estimated` flag and compare full periods with comparable usage. | [GetCostAndUsage](https://docs.aws.amazon.com/aws-cost-management/latest/APIReference/API_GetCostAndUsage.html) |
| Select the cost basis | Use unblended cost for direct charge analysis and amortized cost to reflect commitment economics over time. When using a net metric, document the treatment of discounts or adjustments and keep the same metric on both sides of a comparison. | [Cost Explorer guide](https://docs.aws.amazon.com/cost-management/latest/userguide/ce-what-is.html) · [Savings Plans reporting](https://docs.aws.amazon.com/savingsplans/latest/userguide/sp-monitoring.html) |
| Drill down before forecasting | Start with service or account, then narrow to Region and usage type. Filter UsageQuantity to compatible units before aggregating values such as hours or bytes. With a forecast, check historical scope and assumptions after a migration, new launch or contract change. | [GetCostAndUsage](https://docs.aws.amazon.com/aws-cost-management/latest/APIReference/API_GetCostAndUsage.html) · [Cost Explorer FAQ](https://aws.amazon.com/aws-cost-management/aws-cost-explorer/faqs/) |

### Explain the monthly service delta

**Verification** Simulated.

- **Requirements.** Explain a $25.00 increase across two fictional months using one cost basis and the same currency.
- **Design.** Join the two grouped reports by service, using zero for a service missing in one period. Rank signed changes and reconcile them to the total delta.
- **Trade-off.** Service grouping locates the main driver. Investigating causation requires a second query scoped to usage type and resource or change evidence.
- **Expected result.** Compute rises $30.00, Data rises $5.00 and Storage falls $10.00.

Save the example locally and run it with Python 3. It uses synthetic inputs and the standard library without network access.

```python
previous = {"Compute": 9000, "Storage": 4000}
current = {"Compute": 12000, "Storage": 3000, "Data": 500}
deltas = {
    service: current.get(service, 0) - previous.get(service, 0)
    for service in sorted(previous.keys() | current.keys())
}
total = sum(deltas.values())
assert total == sum(current.values()) - sum(previous.values()) == 2500
for service, cents in sorted(deltas.items(), key=lambda row: -row[1]):
    print(f"{service}: {cents / 100:+.2f} USD")
print(f"Total change: {total / 100:+.2f} USD")
```

```text
Compute: +30.00 USD
Data: +5.00 USD
Storage: -10.00 USD
Total change: +25.00 USD
```

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| The spend trend changes when you change a report | Compare date boundaries, cost metric, filters, charge types and report freshness. | [Cost Explorer FAQ](https://aws.amazon.com/aws-cost-management/aws-cost-explorer/faqs/) |
| The API total is lower than the console | Check matching time periods and metrics. Consume every page using `NextPageToken` with the original request parameters. | [GetCostAndUsage](https://docs.aws.amazon.com/aws-cost-management/latest/APIReference/API_GetCostAndUsage.html) |
| Usage quantity is unexpectedly large | Group or filter by usage type and confirm that summed results share a unit. | [GetCostAndUsage](https://docs.aws.amazon.com/aws-cost-management/latest/APIReference/API_GetCostAndUsage.html) |

## Videos and training

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [How can I use Cost Explorer to analyze my spending and usage?](https://www.youtube.com/watch?v=8oF4yDWA3qA) | Amazon Web Services | 2023-10 | Follow filtering and grouping for a cost investigation. |
| [How to track Savings Plans allocation in AWS Cost Explorer](https://www.youtube.com/watch?v=ayEICqKa5wU) | Amazon Web Services | 2025-09 | See how purchase benefits appear in cost analysis. |
| [AWS Cost Optimization Hands-on Tutorial \| FinOps Tips Every DevOps Engineer Needs](https://www.youtube.com/watch?v=4gSnZIojPKo) | Red9SysTech | 2026-07 | Compare an independent hands-on cost investigation with the current service guide. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| Service API or SDK | Keep report parameters in source control and include the service's estimated marker, retrieval timestamp and cost metric in derived output. Test pagination and end-date exclusivity against local fixtures. | [GetCostAndUsage](https://docs.aws.amazon.com/aws-cost-management/latest/APIReference/API_GetCostAndUsage.html) |
| Configuration and change review | Cache recurring reports and budget for API request and granular data charges where applicable. Use Data Exports when you need reproducible line-level analysis. | [Pricing](https://aws.amazon.com/aws-cost-management/aws-cost-explorer/pricing/) · [Data Exports](aws-data-exports.md) |
| AWS CLI and SDK | Inspect the request and response for `get-cost-and-usage`. Compare service state and identifiers with those expected in the worked example. | [CLI get-cost-and-usage](https://docs.aws.amazon.com/cli/latest/reference/ce/get-cost-and-usage.html) · [Boto3 ce](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/ce.html) |
| CI/CD or operational review | Use this expected result as the acceptance check. Compute rises $30.00, Data rises $5.00 and Storage falls $10.00. | [GetCostAndUsage](https://docs.aws.amazon.com/aws-cost-management/latest/APIReference/API_GetCostAndUsage.html) |

## Security and enterprise architecture

- Scope cost queries to approved account or billing views. Avoid sharing unfiltered data that identifies other teams or linked accounts. [Billing IAM access](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/control-access-billing.html)
- Review user expectations for billing-data delay and estimated costs. Add cost-basis and coverage labels when sharing a chart outside the finance team. [Cost Explorer guide](https://docs.aws.amazon.com/cost-management/latest/userguide/ce-what-is.html)

## Study plan

| Step | Study or activity |
| --- | --- |
| 1 | Read [GetCostAndUsage](https://docs.aws.amazon.com/aws-cost-management/latest/APIReference/API_GetCostAndUsage.html). Write the request assumptions for two complete months. |
| 2 | Run the [delta exercise](#explain-the-monthly-service-delta) and describe the usage-type query you would run next. |
| 3 | Estimate the request count for a paginated reporting schedule and compare it with an export-based approach. |

## Start-here bookmarks

- [Cost Explorer guide](https://docs.aws.amazon.com/cost-management/latest/userguide/ce-what-is.html) for reports and cost views.
- [API reference](https://docs.aws.amazon.com/aws-cost-management/latest/APIReference/API_GetCostAndUsage.html) for dates, metrics and pagination.
- [Pricing](https://aws.amazon.com/aws-cost-management/aws-cost-explorer/pricing/) before planning automation.
