# Amazon Managed Service for Prometheus

[Management & Governance](README.md) · [Amazon Managed Grafana](amazon-managed-grafana.md)

Amazon Managed Service for Prometheus stores and queries Prometheus metrics without requiring a self-managed Prometheus backend. Decide how Prometheus metrics reach a workspace, how they are queried, and how to control cardinality. References reviewed December 8, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [User guide](https://docs.aws.amazon.com/prometheus/latest/userguide/what-is-Amazon-Managed-Service-Prometheus.html) | Read the service model, supported workflows, and getting-started material. |
| [Official FAQ](https://aws.amazon.com/prometheus/faqs/) | Check common questions, availability, and product scope. |
| [Prometheus API](https://docs.aws.amazon.com/prometheus/latest/APIReference/Welcome.html) | Check available operations, properties, or workflow prerequisites. |
| [Pricing](https://aws.amazon.com/prometheus/pricing/) | Check billable use and costs of linked AWS resources. |
| [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/prometheus-service.html) | Check the service limits, available endpoints, and related scope for the design. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Ingestion](https://docs.aws.amazon.com/prometheus/latest/userguide/AMP-onboard-ingest-metrics.html) | Plan a supported scraper or remote-write path and separate write access from dashboard query access. |
| [Labels and queries](https://prometheus.io/docs/prometheus/latest/querying/basics/) | A different label set yields a different series. Use stable workload labels and aggregate counters with a rate over a window. |

### Kubernetes checkout telemetry

**Design exercise** using fictional inputs.

Three fictional workloads emit request counters with workload and status labels, and one team wants to add a request ID label.

Collect counters into a regional workspace and use stable labels for PromQL error-rate panels. Keep the request ID in logs.

Stable dimensions limit series growth and reduce query cost. Request-level detail belongs in a signal designed for individual events.

A dashboard can group failures by workload and status. An unexpected label rollout shows up as a change in series cardinality.

## Development and troubleshooting tools

| Symptom | First checks |
| --- | --- |
| A counter disappears from the dashboard | Check whether the source is scraping, remote-write requests have succeeded, the query uses the right time range, and workload labels survived relabeling. [AWS guidance](https://docs.aws.amazon.com/prometheus/latest/userguide/AMP-troubleshooting.html) |

## Videos and training

Use public recordings as viewing material. Consult the linked AWS documentation for current service behavior and interface details.

| Video | Creator | What to watch for |
| --- | --- | --- |
| [Introduction to Amazon Managed Service for Prometheus \| Amazon Web Services](https://www.youtube.com/watch?v=lcLZlQpISaw) | Amazon Web Services | Managed Prometheus overview. |
| [Demo Video - Amazon Managed Service for Prometheus (AMP) & Amazon Managed Service for Grafana (AMG)](https://www.youtube.com/watch?v=fW2LOqHDUNM) | Amazon Web Services | Managed metrics and dashboard demo. |
| [Integrating Amazon Managed Service for Prometheus with Amazon Managed Grafana \| Amazon Web Services](https://www.youtube.com/watch?v=mRVEu8wwfnY) | Amazon Web Services | Prometheus and Grafana integration. |

## DevOps and infrastructure as code

Treat workspace creation, scraper or writer credentials, and rule group ownership as separate configuration decisions. [Implementation reference](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-aps-workspace.html)

## Security and enterprise architecture

Isolate producers and consumers through IAM. Monitor ingestion failures and avoid high-cardinality labels that also carry sensitive data. [AWS architecture or security guidance](https://docs.aws.amazon.com/prometheus/latest/userguide/security.html)

## Study plan

| Session | Outcome |
| --- | --- |
| 1 | Read the user guide and explain the difference between ingestion and labels and queries in this service. |
| 2 | Sketch the metrics pipeline and calculate the number of series for sample status and workload labels. |
| 3 | Use the sample symptom, “A counter disappears from the dashboard”, to choose the first check and explain how its result would change the next check. |

## Start-here bookmarks

- [User guide](https://docs.aws.amazon.com/prometheus/latest/userguide/what-is-Amazon-Managed-Service-Prometheus.html) for the supported workflow and the prerequisites.
- [Ingestion](https://docs.aws.amazon.com/prometheus/latest/userguide/AMP-onboard-ingest-metrics.html) before sketching the worked design.
- [Troubleshooting reference](https://docs.aws.amazon.com/prometheus/latest/userguide/AMP-troubleshooting.html) when reviewing the fictional symptom.
