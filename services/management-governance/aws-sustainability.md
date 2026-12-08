# AWS Sustainability

[Management & Governance](README.md) · [AWS Well-Architected Tool](aws-well-architected-tool.md) · [AWS Compute Optimizer](aws-compute-optimizer.md)

AWS Sustainability shows estimated environmental impacts associated with AWS usage, including carbon emissions. Interpret reported environmental estimates and compare workloads using an explicit boundary and consistent units. References reviewed December 8, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [User guide](https://docs.aws.amazon.com/sustainability/latest/userguide/) | Read the service model, supported workflows, and getting-started material. |
| [Official product or reference page](https://aws.amazon.com/about-aws/whats-new/2026/03/aws-launches-sustainability-console/) | Check common questions, availability, and product scope. |
| [Sustainability API](https://docs.aws.amazon.com/sustainability/latest/APIReference/Welcome.html) | Check available operations, properties, or workflow prerequisites. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Methodology and coverage](https://docs.aws.amazon.com/sustainability/latest/userguide/methodology.html) | Note reporting periods, scopes, units, and known coverage constraints. Treat estimates and methodology changes as context for comparisons. |
| [Visualization](https://docs.aws.amazon.com/sustainability/latest/userguide/console-visualizations.html) | Compare equivalent time periods and check which measures the visualization displays. Choose a reporting boundary the team can reproduce. |

### Compare two report pipelines

**Design exercise** using fictional inputs.

The team has fictional monthly totals of 12 and 15 units with different processing volumes and wants to identify improvements.

Compare both totals and an intensity measure per thousand reports. Document differences in Region, workload mix, and reporting coverage.

A lower absolute total may reflect less work. A normalized comparison can still be misleading if the inputs or accounting periods differ.

The report states the observed change, normalization assumptions, and what would need to be checked before claiming a design improvement.

## Development and troubleshooting tools

| Symptom | First checks |
| --- | --- |
| A dashboard total differs from a report | Check units, period boundaries, scope, and data availability. Review whether a methodology or aggregation difference explains the discrepancy. [AWS guidance](https://docs.aws.amazon.com/sustainability/latest/userguide/methodology.html) |

## Videos and training

Use public recordings as viewing material. Consult the linked AWS documentation for current service behavior and interface details. The written reference below covers topics with limited public video coverage.

| Video | Creator | What to watch for |
| --- | --- | --- |
| [AWS Sustainability Console Overview \| Amazon Web Services](https://www.youtube.com/watch?v=ljYi5STIDbw) | Amazon Web Services | Sustainability console and reporting views. |
| [AWS Customer Carbon Footprint Tool Overview \| Amazon Web Services](https://www.youtube.com/watch?v=ogNvS5iDqkg) | Amazon Web Services | Historical Customer Carbon Footprint Tool, with older reporting details. |

Use the [current calculation methodology](https://docs.aws.amazon.com/sustainability/latest/userguide/methodology.html) for coverage, scope, and interpretation questions.

## DevOps and infrastructure as code

Map the documented reporting fields and units into a fictional governance data pipeline with versioned definitions. [Implementation reference](https://docs.aws.amazon.com/sustainability/latest/APIReference/Welcome.html)

## Security and enterprise architecture

Assign a reporting owner and pair sustainability measures with performance and operational requirements. [AWS architecture or security guidance](https://docs.aws.amazon.com/wellarchitected/latest/sustainability-pillar/welcome.html)

## Study plan

| Session | Outcome |
| --- | --- |
| 1 | Read the user guide and explain the difference between methodology and coverage and visualization in this service. |
| 2 | Calculate two fictional intensity measures and identify what limits their comparability. |
| 3 | Use the sample symptom, “A dashboard total differs from a report”, to choose the first check and explain how its result would change the next check. |

## Start-here bookmarks

- [User guide](https://docs.aws.amazon.com/sustainability/latest/userguide/) for the supported workflow and the prerequisites.
- [Methodology and coverage](https://docs.aws.amazon.com/sustainability/latest/userguide/methodology.html) before sketching the worked design.
- [Troubleshooting reference](https://docs.aws.amazon.com/sustainability/latest/userguide/methodology.html) when reviewing the fictional symptom.
