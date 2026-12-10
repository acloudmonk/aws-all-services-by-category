# AWS Cost Anomaly Detection

[Cloud Financial Management](README.md) · [AWS Budgets](aws-budgets.md) · [AWS Cost Explorer](aws-cost-explorer.md) · [Amazon SNS](../application-integration/amazon-sns.md)

AWS Cost Anomaly Detection finds unusual spend and identifies likely cost contributors. Learn to define monitor scope, configure notification thresholds and verify the cause of unexpected charges.

References reviewed December 9, 2026.

## Official documentation and service essentials

| Resource |
| --- |
| [User Guide](https://docs.aws.amazon.com/cost-management/latest/userguide/manage-ad.html) · [Getting started](https://docs.aws.amazon.com/cost-management/latest/userguide/getting-started-ad.html) · [FAQ and pricing](https://aws.amazon.com/aws-cost-management/aws-cost-anomaly-detection/faqs/) |
| [GetAnomalies](https://docs.aws.amazon.com/aws-cost-management/latest/APIReference/API_GetAnomalies.html) · [Cost Management limits](https://docs.aws.amazon.com/cost-management/latest/userguide/management-limits.html) · [Endpoints](https://docs.aws.amazon.com/general/latest/gr/billing.html) |

## Topic-wise references

| Topic | What to learn | References |
| --- | --- | --- |
| Monitor scope | A monitor defines the spend being evaluated. Start with a broad service-oriented view or pick a supported custom scope tied to a responding team. Compare coverage before adding overlapping monitors. | [Getting started](https://docs.aws.amazon.com/cost-management/latest/userguide/getting-started-ad.html) |
| Detection and notification | A model evaluates unusual spend. A subscription controls threshold, frequency and delivery. An observed anomaly can exist before or without a particular team's alert. Check billing latency and monitor learning time before treating an empty feed as evidence of normal spend. | [FAQ](https://aws.amazon.com/aws-cost-management/aws-cost-anomaly-detection/faqs/) |
| Cost investigation | Check impact, expected spend and reported service, account, Region and usage type. Compare with traffic or change records before attributing a cause. Use Budgets for a defined spending target and this service for deviations from learned patterns. | [Manage anomalies](https://docs.aws.amazon.com/cost-management/latest/userguide/manage-ad.html) · [AWS Budgets](aws-budgets.md) |

### Filter fictional anomalies for notification

**Verification** Simulated.

- **Requirements.** Alert when the observed impact is at least $30 and at least 40% above modeled spend.
- **Design.** Use preselected detections and apply both thresholds. Route zero baseline to review because the percentage is undefined.
- **Trade-off.** Combining thresholds reduces low-impact notifications. The model leaves near misses for periodic trend review and uses fictional predictions.
- **Expected result.** Notify once, suppress two candidates and send one for review.

Save the example locally and run it with Python 3. It uses synthetic inputs and the standard library without network access.

```python
candidates = {
    "compute": (100, 150),
    "storage": (10, 25),
    "database": (200, 250),
    "new-service": (0, 45),
}


def route(expected, observed):
    if expected == 0:
        return "review undefined percentage"
    impact = observed - expected
    meets_thresholds = impact >= 30 and impact * 100 >= expected * 40
    return "notify" if meets_thresholds else "suppress"


results = {name: route(*pair) for name, pair in candidates.items()}
assert list(results.values()).count("notify") == 1
assert route(75, 105) == "notify"
for name, outcome in results.items():
    print(f"{name}: {outcome}")
```

```text
compute: notify
storage: suppress
database: suppress
new-service: review undefined percentage
```

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| Console lists an anomaly but the team received no alert | Compare subscription scope, thresholds, update time and delivery destination. Check the SNS or email subscription state. | [Getting started](https://docs.aws.amazon.com/cost-management/latest/userguide/getting-started-ad.html) |
| A new monitor reports no anomalies | Verify scope, billing data arrival and detection prerequisites. | [FAQ](https://aws.amazon.com/aws-cost-management/aws-cost-anomaly-detection/faqs/) |
| A contributor has no known owner | Use the reported account, service and usage type to group data and check the ownership map. | [Manage anomalies](https://docs.aws.amazon.com/cost-management/latest/userguide/manage-ad.html) |

## Videos and training

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS Cost Anomaly Detection (AWS Black Belt)](https://www.youtube.com/watch?v=lrpdhXdfvnY) | Amazon Web Services Japan 公式 | 2024-09 | Use this Japanese-language session to review detection and configuration concepts. |
| [AWS Cost Anomaly Detection](https://www.youtube.com/watch?v=LjZkCuyHkqY) | Cloud Guru Amit | 2024-07 | Follow an independent introduction and align its screen examples with current documentation. |
| [How can I use Cost Explorer to analyze my spending and usage?](https://www.youtube.com/watch?v=8oF4yDWA3qA) | Amazon Web Services | 2023-10 | Use the related analysis workflow to verify dimensions reported in an anomaly. |

Use the [AWS subscription walkthrough](https://docs.aws.amazon.com/cost-management/latest/userguide/getting-started-ad.html) for current thresholds, supported scopes and delivery setup.

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| AWS CloudFormation | Version monitor scope, threshold expressions and subscriber lists together. | [CloudFormation AnomalyMonitor](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-ce-anomalymonitor.html) · [CloudFormation AnomalySubscription](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-ce-anomalysubscription.html) |
| Service API or SDK | In ticketing automation, key by anomaly ID and store the latest impact. Preserve annotation and ownership across repeated notifications. | [GetAnomalies](https://docs.aws.amazon.com/aws-cost-management/latest/APIReference/API_GetAnomalies.html) |
| Terraform AWS provider | Review monitor dimensions and scope separately from subscription thresholds and routing. | [Terraform ce_anomaly_monitor](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/ce_anomaly_monitor) |
| AWS CLI and SDK | Inspect the request and response for `get-anomaly-monitors`. Compare service state and identifiers with those expected in the worked example. | [CLI get-anomaly-monitors](https://docs.aws.amazon.com/cli/latest/reference/ce/get-anomaly-monitors.html) · [Boto3 ce](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/ce.html) |
| CI/CD or operational review | Use this expected result as the acceptance check. Notify once, suppress two candidates and send one for review. | [CloudFormation AnomalyMonitor](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-ce-anomalymonitor.html) |

## Security and enterprise architecture

- Separate monitor administrators from alert recipients. Scope SNS policy permissions and the cost metadata included in messages. [Getting started](https://docs.aws.amazon.com/cost-management/latest/userguide/getting-started-ad.html)
- Assign a triage owner and review thresholds after planned changes. Require separate approval for cost-remediation changes to workloads. [Manage anomalies](https://docs.aws.amazon.com/cost-management/latest/userguide/manage-ad.html)

## Study plan

| Step | Study or activity |
| --- | --- |
| 1 | Read [Getting started](https://docs.aws.amazon.com/cost-management/latest/userguide/getting-started-ad.html) and draw a monitor-to-notification path. |
| 2 | Run the [local filter](#filter-fictional-anomalies-for-notification) and predict what happens when a candidate is exactly at both thresholds. |
| 3 | Identify the account owner and specify the evidence that would confirm whether a fictional deployment explains the cost increase. |

## Start-here bookmarks

- [FAQ](https://aws.amazon.com/aws-cost-management/aws-cost-anomaly-detection/faqs/) for detection timing and scope.
- [Manage anomalies](https://docs.aws.amazon.com/cost-management/latest/userguide/manage-ad.html) for impact and contributors.
