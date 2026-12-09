# Amazon Detective

[Security, Identity & Compliance](README.md) · [Amazon GuardDuty](amazon-guardduty.md) · [AWS Security Hub](aws-security-hub.md)

Amazon Detective organizes supported telemetry in a behavior graph so investigators can examine related findings and entities. Learn to scope an investigation and distinguish a correlation from corroborated evidence.

References reviewed December 9, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [User Guide](https://docs.aws.amazon.com/detective/latest/userguide/what-is-detective.html) | Understand the behavior graph and investigation workflow. |
| [FAQ](https://aws.amazon.com/detective/faqs/) | Check prerequisites for enabling Detective and which data sources contribute. |
| [Pricing](https://aws.amazon.com/detective/pricing/) | Estimate graph ingestion and retained data costs. |
| [CLI](https://docs.aws.amazon.com/cli/latest/reference/detective/) | Find graph membership and data source status operations. |
| [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/detective.html) | Check Regional endpoints and graph limits. |

## Topic-wise references

| Topic | What to learn | References |
| --- | --- | --- |
| Behavior graph | A Regional graph represents supported activity and relationships among entities such as accounts and roles. Check member coverage and data availability before comparing activity across accounts. | [Detective graph data sources](https://docs.aws.amazon.com/detective/latest/userguide/detective-source-data-about.html) |
| Investigation workflow | Start from a finding or entity, choose the relevant time range and compare observed activity with an appropriate baseline. Review which evidence came from source telemetry and which is an inference. | [Detective best practices](https://aws.github.io/aws-security-services-best-practices/guides/detective/) · [Behavior graph structure](https://docs.aws.amazon.com/detective/latest/userguide/graph-data-structure-overview.html) |
| Handoff | Record the timeline, alternative explanations and an independent check. Detective helps investigate findings, while containment and remediation have their own owners and audit paths. | [CLI list-members](https://docs.aws.amazon.com/cli/latest/reference/detective/list-members.html) |

### Correlate a fictional role activity timeline

**Verification** Design exercise.

- **Requirements.** A finding identifies unusual activity by a reporting role during a scheduled release.
- **Design.** Compare the graph's role activity with release and access records. Ask whether a second event has the same principal and time window.
- **Trade-off.** Correlation narrows the search, while unrelated activity can share timestamps.
- **Expected result.** The planned release explains one action, and a second action remains open until a source audit record links it to an approved change.

| Observation | First check or decision |
| --- | --- |
| Release timestamp and approved role match | Record the corroborated explanation |
| Second action only shares the timestamp | Keep open and confirm the actual session and source audit event |

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| A related entity is missing | Check graph Region, membership and ingestion history. | [CLI list-datasource-packages](https://docs.aws.amazon.com/cli/latest/reference/detective/list-datasource-packages.html) |
| An activity group appears misleading | Match timestamps, principal identity and source events before grouping or closing the case. | [CLI list-members](https://docs.aws.amazon.com/cli/latest/reference/detective/list-members.html) |

## Videos and training

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS re:Invent 2019: [NEW LAUNCH!]  Introducing Amazon Detective (SEC312)](https://www.youtube.com/watch?v=MPQe-4NvesM) | AWS Events | 2019-12 | Use this launch-era overview for behavior graph fundamentals. |
| [Getting started with investigations in Amazon Detective \| Amazon Web Services](https://www.youtube.com/watch?v=dPOG2GaJ1ME) | Amazon Web Services | 2024-07 | Trace a finding to related activity, scope and evidence. |
| [Demo: How to conduct security investigations with Amazon Detective (part 2) \| Amazon Web Services](https://www.youtube.com/watch?v=4hSaXsct4Ss) | Amazon Web Services | 2024-06 | Follow an investigation and record how conclusions are corroborated. |
| [Amazon Detective supports Amazon GuardDuty ECS Runtime Monitoring investigations](https://www.youtube.com/watch?v=RlCtFTK2Ngo) | Amazon Web Services | 2024-02 | Connect a GuardDuty runtime finding with supporting Detective evidence. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| AWS CloudFormation | Review which account owns the behavior graph and how membership is declared. Check graph ownership before replacing it. Keep a versioned triage checklist and synthetic event timeline. Use stable finding and entity identifiers in downstream case management. | [CloudFormation graph](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-detective-graph.html) |
| Terraform | Review graph tags and links to separately managed graph membership. | [AWS provider detective_graph](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/detective_graph) |
| AWS CLI and SDK | Review the request inputs and response fields for list datasource packages. Use synthetic values for any local readback checks. | [CLI list-datasource-packages](https://docs.aws.amazon.com/cli/latest/reference/detective/list-datasource-packages.html) · [Boto3 detective](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/detective.html) |
| CI/CD or operational review | Compare a synthetic finding’s entity ID and event window with the case record. Preserve the underlying evidence when a related finding is grouped into the same case. Review graph membership through the service's documented APIs or CLI and reconcile onboarding drift. | [Detective graph data sources](https://docs.aws.amazon.com/detective/latest/userguide/detective-source-data-about.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Ownership and access | Restrict graph access to investigators approved for the in-scope accounts. Minimize copied identifiers and sensitive event content. |
| Design and operational trade-offs | Plan owner handoff and data retention. Model graph ingest costs for the intended member scope. |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Explain how graph evidence differs from action authorization. | Explain what an observed event establishes and what still requires an independent record. |
| 2 | Work through [correlate a fictional role activity timeline](#correlate-a-fictional-role-activity-timeline). | Describe one independent record that confirms the release explanation. |
| 3 | Sketch a case handoff with timestamps, evidence and an explicit open question. | A case handoff names the entity, event window, corroborating evidence and open question. |

## Start-here bookmarks

- [User Guide](https://docs.aws.amazon.com/detective/latest/userguide/what-is-detective.html) for the operating model.
- [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/detective.html) for service-specific constraints.
- [Correlate a fictional role activity timeline](#correlate-a-fictional-role-activity-timeline) for a worked example.
