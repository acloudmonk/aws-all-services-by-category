# Amazon CloudWatch

[Management & Governance](README.md) · [AWS CloudTrail](aws-cloudtrail.md) · [AWS Lambda](../compute/aws-lambda.md) · [Amazon EC2](../compute/amazon-ec2.md)

Amazon CloudWatch collects metrics and logs, displays dashboards, and triggers alarms for AWS workloads. Choose a metric and alarm that represent user impact, then trace an alert to the logs that can explain it. References reviewed December 9, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [User guide](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html) | Read the service model, supported workflows, and getting-started material. |
| [Official FAQ](https://aws.amazon.com/cloudwatch/faqs/) | Check common questions, availability, and product scope. |
| [API reference](https://docs.aws.amazon.com/AmazonCloudWatch/latest/APIReference/Welcome.html) | Check available operations, properties, or workflow prerequisites. |
| [Pricing](https://aws.amazon.com/cloudwatch/pricing/) | Check billable use and costs of linked AWS resources. |
| [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/cw_region.html) | Check supported Regions, endpoints, and applicable limits for the design. |
| [CloudWatch dashboard walkthrough](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/GettingStarted.html) | Compare the default dashboard with the metrics required by the lesson. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Metrics and dimensions](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/cloudwatch_concepts.html) | Namespace, metric name, and the complete dimension set identify a time series. Statistic and period determine how its samples roll up. Compare one function and environment at a time before using an aggregate. |
| [Logs and queries](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/AnalyzingLogData.html) | Set log-group retention and query a bounded interval. Filter structured records by release, severity, and request ID to turn a rate change into a concrete symptom. |
| [Metric math and alarms](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/using-metric-math.html) | Calculate a ratio from error and request counts over the same interval. Choose a minimum traffic threshold, an evaluation window, and a treatment for missing data that reflect the signal. |
| [Cross-account observability](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch-Unified-Cross-Account.html) | Use a monitoring account and explicitly selected source accounts to centralize access. Decide who owns dashboards, alarms, and the incident handoff. |

### Investigate the fictional checkout release

**Design exercise** using fictional inputs.

Checkout usually receives 1,000 requests per five minutes with 5 failures. After release v42 it receives 800 requests and reports 48 failures. A second, quiet environment has no traffic.

Compare 5/1,000 = 0.5% with 48/800 = 6%. Design a rate alarm that evaluates sustained breaches above the team's fictional 2% target when at least 100 requests arrive in the period. Keep a separate signal for a quiet or broken producer.

An absolute error count is simple and can understate the impact of a low-volume outage. A ratio needs a denominator check. Requiring two consecutive periods filters a short spike and adds time to detection.

Filter the failing window to release v42 and group by error code and endpoint. Sample records show most failures are inventory timeouts. Compare against v41, check dependency telemetry, and inspect the related API event in the CloudTrail lesson before assigning a cause.

| Five-minute window (UTC) | Release | Requests | Failures | Error rate | Decision |
| --- | --- | ---: | ---: | ---: | --- |
| 13:55–14:00 | v41 | 1,000 | 5 | 0.5% | Baseline |
| 14:05–14:10 | v42 | 800 | 48 | 6.0% | First breach |
| 14:10–14:15 | v42 | 750 | 36 | 4.8% | Second breach |
| 14:05–14:10 | Quiet environment | 0 | 0 | No sample | Review the independent traffic signal |

With two consecutive breaching periods, the expected result for the synthetic production series is an alarm after the second period is evaluated. Set a bounded query window and compare error counts by dependency using a small sample of fictional records.

```text
14:06:12Z  v42  /checkout  inventory  TIMEOUT
14:06:18Z  v42  /checkout  inventory  TIMEOUT
14:06:33Z  v42  /checkout  payment    DECLINED
```

These three lines give two inventory timeouts and one payment decline. Check the larger distribution and baseline before choosing a remediation. [CloudWatch alarm evaluation](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/AlarmThatSendsEmail.html) · [Logs Insights query syntax](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/CWL_QuerySyntax.html)

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| Alarm stuck in INSUFFICIENT_DATA | Check the exact metric dimensions, Region, period, producer cadence, and missing-data configuration before changing the threshold. | [AWS guidance](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/AlarmThatSendsEmail.html) |
| Logs query returns too many records | Verify the log group and time range, then filter to the release and endpoint. Inspect a few records for consistent structured fields before aggregating. | [AWS guidance](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/CWL_QuerySyntax.html) |
| Telemetry spend rises | Compare log ingestion, retained bytes, query scan volume, and the number of custom time series. Check whether a per-request identifier was added as a metric dimension. | [AWS guidance](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/cloudwatch_billing.html) |
| Composite alarm stays OK during a failing canary | Check each child alarm state, the alarm rule and any suppression period. Confirm a real breach reaches the child alarm before changing the composite rule. | [Composite alarms](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/Create_Composite_Alarm.html) |

## Videos and training

Use public recordings as viewing material. Consult the linked AWS documentation for current service behavior and interface details.

### Foundations

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS CloudWatch Tutorial for Beginners \| Metrics, Alarms, Dashboards & Logs Explained](https://www.youtube.com/watch?v=dQPXBohP0hw) | DheerajTechInsight | Unknown | Foundations and the connection between metrics, alarms, dashboards, and logs. |
| [Basics of Amazon CloudWatch and CloudWatch Metrics \| AWS Tutorials for Beginners](https://www.youtube.com/watch?v=Yxl7e88cTAQ) | Tiny Technical Tutorials | 2023-12 | Metric namespace and dimension basics. |
| [AWS Cloudwatch Alarm Setup Tutorial \| Step by Step](https://www.youtube.com/watch?v=lHWrAAzoxJA) | Be A Better Dev | 2021-10 | Threshold and evaluation settings in a step-by-step alarm walkthrough. |

### Topic deep dives

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [CloudWatch Logs Insights and Analytics](https://aws.amazon.com/video/watch/e1ea85e9be3/) | Amazon Web Services | 2024-11 | Logs Insights query and analysis workflow. |
| [Analyze Log Data with CloudWatch Logs Insights](https://www.youtube.com/watch?v=2s2xcwm8QrM) | Amazon Web Services | 2019-10 | Hands-on log investigation with Logs Insights. |
| [CloudWatch Log Analysis with Machine Learning](https://aws.amazon.com/video/watch/d8f00ee6772/) | Amazon Web Services | 2024-11 | Log analysis and machine learning features. |
| [Why is my CloudWatch alarm in INSUFFICIENT_DATA state?](https://www.youtube.com/watch?v=brVXFYbl9Lc) | Amazon Web Services | 2022-10 | Troubleshoot an INSUFFICIENT_DATA alarm by checking the metric, period and reported datapoints. Compare missing telemetry with a genuinely healthy metric. |

### Architecture walkthroughs

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Implementing Application Observability with CloudWatch](https://aws.amazon.com/video/watch/c145d75ed20/) | Amazon Web Services | 2024-11 | Application observability design and telemetry choices. |
| [AWS Application Monitoring with CloudWatch](https://aws.amazon.com/video/watch/0bb7b33cc9e/) | Amazon Web Services | 2024-11 | Application monitoring workflow. |
| [Enable Cross-Account Observability in Amazon CloudWatch \| Amazon Web Services](https://www.youtube.com/watch?v=lUaDO9dqISc) | Amazon Web Services | 2023-01 | Cross-account source and monitoring account setup. |
| [Cross Account Observability with AWS \| AWS Events](https://www.youtube.com/watch?v=IFRPo4qqpcY) | AWS Events | 2024-06 | Cross-account operations architecture and trade-offs. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| AWS CloudFormation | Review Metrics, EvaluationPeriods, DatapointsToAlarm, TreatMissingData, and the notification target together. Pair log group retention with the application's data classification. | [CloudFormation metric alarm](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-cloudwatch-alarm.html) |
| Terraform AWS provider | Compare threshold, evaluation periods, datapoints to alarm and missing-data treatment. Review log retention as a separate setting. | [Terraform cloudwatch_metric_alarm](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/cloudwatch_metric_alarm) |
| AWS CLI and SDK | Read metric dimensions, evaluation criteria and alarm state. Compare the selected statistic and period with the dashboard metric before interpreting an alarm. | [CLI describe-alarms](https://docs.aws.amazon.com/cli/latest/reference/cloudwatch/describe-alarms.html) · [Boto3 cloudwatch](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/cloudwatch.html) |
| CI/CD or operational review | Replay fictional metric periods with healthy, breaching and missing datapoints. Verify the expected alarm state and notification owner before promoting the change. | [Alarm configuration and missing data](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/AlarmThatSendsEmail.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Telemetry access, retention and alert ownership | Keep request identifiers in logs when they are needed for correlation. Use bounded metric dimensions, mask sensitive fields where appropriate, and give incident responders read access to approved groups. The application team owns signal quality and the operations team owns the escalation route. [AWS architecture or security guidance](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/mask-sensitive-log-data.html) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Read the service guide and compare the components in the topic table. | Calculate the two fictional error rates and decide how to handle an empty period. |
| 2 | Work through [Investigate the fictional checkout release](#investigate-the-fictional-checkout-release). | Write a query outline that isolates one failing release and dependency. |
| 3 | Review the troubleshooting evidence and the change decision. | Explain when to page, when to investigate the telemetry pipeline, and which event to look up in CloudTrail. |

## Start-here bookmarks

- [User guide](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html) for the supported workflow and the prerequisites.
- [Metrics and dimensions](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/cloudwatch_concepts.html) before sketching the worked design.
- [Troubleshooting reference](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/AlarmThatSendsEmail.html) when reviewing the fictional symptom.
