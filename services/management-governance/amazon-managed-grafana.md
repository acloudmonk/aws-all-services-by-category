# Amazon Managed Grafana

[Management & Governance](README.md) · [Amazon Managed Service for Prometheus](amazon-managed-service-for-prometheus.md) · [Amazon CloudWatch](amazon-cloudwatch.md)

Amazon Managed Grafana hosts Grafana workspaces for visualizing operational data from connected sources. Choose workspace access, data-source permissions, and dashboard conventions for multiple teams. References reviewed December 8, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [User guide](https://docs.aws.amazon.com/grafana/latest/userguide/what-is-Amazon-Managed-Service-Grafana.html) | Read the service model, supported workflows, and getting-started material. |
| [Official FAQ](https://aws.amazon.com/grafana/faqs/) | Check common questions, availability, and product scope. |
| [Grafana API](https://docs.aws.amazon.com/grafana/latest/APIReference/Welcome.html) | Check available operations, properties, or workflow prerequisites. |
| [Pricing](https://aws.amazon.com/grafana/pricing/) | Check billable use and costs of linked AWS resources. |
| [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/grafana-service.html) | Check the service limits, available endpoints, and related scope for the design. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Authentication and authorization](https://docs.aws.amazon.com/grafana/latest/userguide/authentication-in-AMG.html) | Workspace authentication and Grafana dashboard roles govern user access. Data-source permissions separately control backend reads. |
| [Data sources](https://docs.aws.amazon.com/grafana/latest/userguide/AMG-data-sources.html) | A panel queries a configured source. Keep query, time range, source identity, and selected account visible in dashboard design. |

### Shared operations workspace

**Design exercise** using fictional inputs.

Two teams need a common latency view with separate edit privileges.

Grant both teams viewer access and assign editors to the teams that own each dashboard. Configure least-privilege access to the needed Prometheus workspace.

A shared workspace is easier to navigate. Separate workspaces can make isolation and change ownership clearer.

A viewer sees the approved dashboard values but cannot edit the panels. Audit the source role to confirm it reads only the intended telemetry.

## Development and troubleshooting tools

| Symptom | First checks |
| --- | --- |
| Panel shows no data | Check the selected source, time range, query or label filters, and data-source permissions. Compare one known series returned by the backend. [AWS guidance](https://docs.aws.amazon.com/grafana/latest/userguide/AMG-data-sources.html) |

## Videos and training

Use public recordings as viewing material. Consult the linked AWS documentation for current service behavior and interface details.

| Video | Creator | What to watch for |
| --- | --- | --- |
| [Introduction to Amazon Managed Grafana \| Amazon Web Services](https://www.youtube.com/watch?v=ZdWm5CqOcm4) | Amazon Web Services | Managed workspace overview. |
| [📊 Office Hours: Grafana Setup on AWS \| Amazon Managed Grafana 🚀](https://www.youtube.com/watch?v=3lGMahpDYmA) | egain | Workspace configuration walkthrough. |
| [Integrating Amazon Managed Service for Prometheus with Amazon Managed Grafana \| Amazon Web Services](https://www.youtube.com/watch?v=mRVEu8wwfnY) | Amazon Web Services | Connect a Prometheus workspace as a data source. |

## DevOps and infrastructure as code

Review AuthenticationProviders, PermissionType, RoleArn, and allowable data sources. [Implementation reference](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-grafana-workspace.html)

## Security and enterprise architecture

Treat dashboards as shared operational configuration. Limit editors and avoid displaying customer identifiers in broadly shared panels. [AWS architecture or security guidance](https://docs.aws.amazon.com/grafana/latest/userguide/security.html)

## Study plan

| Session | Outcome |
| --- | --- |
| 1 | Read the user guide and explain the difference between authentication and authorization and data sources in this service. |
| 2 | Draw the user-to-workspace and workspace-to-data-source permission paths. |
| 3 | Use the sample symptom, “Panel shows no data”, to choose the first check and explain how its result would change the next check. |

## Start-here bookmarks

- [User guide](https://docs.aws.amazon.com/grafana/latest/userguide/what-is-Amazon-Managed-Service-Grafana.html) for the supported workflow and the prerequisites.
- [Authentication and authorization](https://docs.aws.amazon.com/grafana/latest/userguide/authentication-in-AMG.html) before sketching the worked design.
- [Troubleshooting reference](https://docs.aws.amazon.com/grafana/latest/userguide/AMG-data-sources.html) when reviewing the fictional symptom.
