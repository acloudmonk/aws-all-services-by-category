# AWS Data Exports

[Cloud Financial Management](README.md) · [AWS Cost Explorer](aws-cost-explorer.md) · [Amazon S3](../storage/amazon-s3.md) · [Amazon Athena](../analytics/amazon-athena.md)

AWS Data Exports delivers detailed billing datasets to Amazon S3. Learn to choose a dataset such as Cost and Usage Report (CUR) 2.0, interpret export deliveries and build repeatable downstream cost reports.

References reviewed December 9, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [Data Exports User Guide](https://docs.aws.amazon.com/cur/latest/userguide/what-is-data-exports.html) · [Data Exports FAQ and product details](https://aws.amazon.com/aws-cost-management/aws-data-exports/) · [Create a standard export](https://docs.aws.amazon.com/cur/latest/userguide/dataexports-create-standard.html) | Check the cost model and billing dimensions. |
| [Data Exports API](https://docs.aws.amazon.com/aws-cost-management/latest/APIReference/) · [Data Exports quotas](https://docs.aws.amazon.com/cur/latest/userguide/dataexports-quotas.html) · [Billing and Cost Management endpoints](https://docs.aws.amazon.com/general/latest/gr/billing.html) | Check the cost model and billing dimensions. |
| [S3 pricing](https://aws.amazon.com/s3/pricing/) · [Athena pricing](https://aws.amazon.com/athena/pricing/) | Review downstream  and  when sizing retention and query costs |

## Topic-wise references

| Topic | What to learn | References |
| --- | --- | --- |
| Choose a dataset and schema | CUR 2.0 is suited to detailed cost and usage analysis. Review data fields, time granularity, resource identifiers and tag structures. Use the export SQL selection and table settings to limit data to the reporting contract. Plan and validate schema differences before moving a legacy CUR pipeline. | [About Data Exports](https://docs.aws.amazon.com/cur/latest/userguide/what-is-data-exports.html) · [Data queries and table configuration](https://docs.aws.amazon.com/cur/latest/userguide/dataexports-data-query.html) |
| Use the manifest and delivery settings | Check the export period, delivery mode and the manifest listing the expected files. AWS delivers the manifest after its data files. In the consumer, publish only when the selected delivery is verified and ready to query. For refreshed data, replace or version the relevant analysis partition consistently. Avoid appending cumulative period deliveries as if they were incremental events. | [Export delivery](https://docs.aws.amazon.com/cur/latest/userguide/dataexports-export-delivery.html) |
| Build an analysis contract | Define which columns, currencies, line types and cost basis feed each report. Validate that totals can be reconciled separately from joins to account or resource metadata. Lower scan costs by selecting columns and partitions that serve the report. | [Data query](https://docs.aws.amazon.com/cur/latest/userguide/dataexports-data-query.html) · [Cloud Intelligence Dashboards](https://docs.aws.amazon.com/guidance/latest/cloud-intelligence-dashboards/cudos-cid-kpi.html) |

### Publish the latest complete export partition

**Verification** Simulated.

- **Requirements.** Reconcile three deliveries for a fictional bill period. Each complete delivery is a snapshot of the same period. A newer incomplete delivery must wait.
- **Design.** Treat each fixture's expected file set as a simplified manifest. Select the latest complete delivery and aggregate its signed line items. Repeat the selection with deliveries out of order.
- **Trade-off.** Snapshot replacement prevents double counting, while retained manifests make replay auditable. The example omits AWS manifest field names and uses integer cents.
- **Expected result.** Use delivery 2 for $35.00 after a $5.00 credit, while waiting for one missing file from delivery 3.

Save the example locally and run it with Python 3. It uses synthetic inputs and the standard library without network access.

```python
expected_files = {"usage", "adjustments"}
deliveries = {
    1: {"usage": [3200], "adjustments": [0]},
    2: {"usage": [2400, 1600], "adjustments": [-500]},
    3: {"usage": [7200]},
}


def current_partition(snapshots):
    complete = [version for version, files in snapshots.items() if files.keys() == expected_files]
    chosen = max(complete)
    total = sum(value for rows in snapshots[chosen].values() for value in rows)
    return chosen, total


selected, cents = current_partition(deliveries)
assert (selected, cents) == current_partition(dict(reversed(list(deliveries.items()))))
assert (selected, cents) == (2, 3500)
print(f"Published delivery {selected}: ${cents / 100:.2f}")
print("Latest delivery awaiting:", ", ".join(sorted(expected_files - deliveries[3].keys())))
```

```text
Published delivery 2: $35.00
Latest delivery awaiting: adjustments
```

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| Export files stopped arriving | Check export status, delivery prefix and destination bucket policy. Compare the latest manifest with expected objects. | [Manage exports](https://docs.aws.amazon.com/cur/latest/userguide/dataexports-manage.html) |
| Monthly totals double after a refresh | Check which delivery files are registered in the reporting partition and whether the same period was appended. | [Delivery behavior](https://docs.aws.amazon.com/cur/latest/userguide/dataexports-export-delivery.html) |
| A tag-based join reports missing costs | Inspect the dataset configuration and schema, tag activation, charges without tags and key normalization before widening the query. | [Data query](https://docs.aws.amazon.com/cur/latest/userguide/dataexports-data-query.html) |

## Videos and training

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [How do I use the AWS Cost and Usage Report?](https://www.youtube.com/watch?v=NfONXHkTefA) | Amazon Web Services | 2021-02 | Learn the line-item reporting model and use the current CUR 2.0 docs for schema and setup. |
| [How to deploy CUDOS, CID and KPI dashboards with CloudFormation (Advanced deployment)](https://www.youtube.com/watch?v=uAiYmJu99zU) | AWS Cloud Intelligence Dashboards | 2022-12 | Trace report delivery, replication and dashboard installation. Compare the older report setup with the current Data Exports guide. |
| [CUDOS Dashboard Deployment Step by Step \| AWS Cloud Intelligence Dashboard Tutorial \| FinOps](https://www.youtube.com/watch?v=8iVpYVaxRaU) | Abhay's Tech Lab | 2025-09 | Follow a third-party walkthrough of a cost dashboard that consumes exported billing data. |
| [AWS Billing & Cost Management Dashboards Powered by QuickSight](https://www.youtube.com/watch?v=Lvxv7O7cvwI) | AWS Events | 2023-12 | Review the launch-era managed dashboard and compare its scope with a custom line-item pipeline. |

Use the [CUR to CUR 2.0 migration guide](https://docs.aws.amazon.com/cur/latest/userguide/dataexports-migrate.html) and [manifest guide](https://docs.aws.amazon.com/cur/latest/userguide/dataexports-export-delivery.html) for current schema and delivery detail.

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| AWS CloudFormation | Version export SQL, table settings and destination. In CloudFormation, review the export query, S3 output configuration and refresh settings together. | [CloudFormation BCMDataExports Export](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-bcmdataexports-export.html) |
| Configuration and change review | In the ingestion job, record period, manifest identity and validated files before switching a report to a new revision. Use a fixed snapshot for financial close. | [Export delivery](https://docs.aws.amazon.com/cur/latest/userguide/dataexports-export-delivery.html) |
| Terraform AWS provider | Review selected columns, time granularity and destination bucket access before allowing downstream ingestion. | [Terraform bcmdataexports_export](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/bcmdataexports_export) |
| AWS CLI and SDK | Inspect the request and response for `get-export`. Compare service state and identifiers with those expected in the worked example. | [CLI get-export](https://docs.aws.amazon.com/cli/latest/reference/bcm-data-exports/get-export.html) · [Boto3 bcm-data-exports](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/bcm-data-exports.html) |
| CI/CD or operational review | Use this expected result as the acceptance check. Use delivery 2 for $35.00 after a $5.00 credit, while waiting for one missing file from delivery 3. | [CloudFormation BCMDataExports Export](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-bcmdataexports-export.html) |

## Security and enterprise architecture

- Restrict bucket prefixes and analytics permissions to billing roles and keep raw billing data separate from team reports. Review the service delivery policy when changing destination. [Create a standard export](https://docs.aws.amazon.com/cur/latest/userguide/dataexports-create-standard.html)
- Apply appropriate retention to close records and temporary revisions. Track S3 and query costs and verify what the approved datasets expose about other accounts. [S3 pricing](https://aws.amazon.com/s3/pricing/) · [Athena pricing](https://aws.amazon.com/athena/pricing/)

## Study plan

| Step | Study or activity |
| --- | --- |
| 1 | Read [What is AWS Data Exports?](https://docs.aws.amazon.com/cur/latest/userguide/what-is-data-exports.html). List the columns and freshness a cost allocation pipeline needs. |
| 2 | Run the [snapshot exercise](#publish-the-latest-complete-export-partition). Add the missing file and predict the next publication. |
| 3 | Compare your ingestion design with the [Cloud Intelligence Dashboards architecture](https://docs.aws.amazon.com/guidance/latest/cloud-intelligence-dashboards/cudos-cid-kpi.html). |

## Start-here bookmarks

- [Data query and table settings](https://docs.aws.amazon.com/cur/latest/userguide/dataexports-data-query.html) for the extract contract.
- [Delivery and manifests](https://docs.aws.amazon.com/cur/latest/userguide/dataexports-export-delivery.html) for ingestion and replay.
