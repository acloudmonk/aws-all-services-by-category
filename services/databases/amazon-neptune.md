# Amazon Neptune

[Databases](README.md) · [Amazon DocumentDB (with MongoDB compatibility)](amazon-documentdb.md) · [Amazon VPC](../networking-content-delivery/amazon-vpc.md)

Amazon Neptune provides graph database and graph analytics capabilities. Choose a graph model and language for traversals, then decide whether the workload belongs in Neptune Database or Neptune Analytics. References reviewed December 10, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [Neptune Database user guide](https://docs.aws.amazon.com/neptune/latest/userguide/intro.html) | Read the service model and supported configurations. |
| [FAQ](https://aws.amazon.com/neptune/faqs/) | Check common questions and product scope. |
| [Pricing](https://aws.amazon.com/neptune/pricing/) | Identify the billable dimensions relevant to the worked design. |
| [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/neptune.html) | Check Region, account, and service limits for the design. |
| [API reference](https://docs.aws.amazon.com/neptune/latest/data-api/Welcome.html) | Review the available resource and management operations. |
| [Product overview](https://aws.amazon.com/neptune/) | Confirm availability and understand how the service fits the workload. |
| [Getting started](https://docs.aws.amazon.com/neptune/latest/userguide/graph-get-started.html) | Read the setup and connection steps using the design assumptions. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Graph model and query language](https://docs.aws.amazon.com/neptune/latest/userguide/feature-overview-data-model.html) | Use labeled property graphs with Gremlin or openCypher, or RDF with SPARQL. Compare vocabulary, traversals, and tooling before choosing a model. |
| [Query direction and range](https://docs.aws.amazon.com/neptune/latest/userguide/best-practices.html) | Anchor a traversal at a selective vertex. Limit traversal depth and filters according to the question and test expected result cardinality. |
| [Neptune Analytics](https://docs.aws.amazon.com/neptune-analytics/latest/userguide/what-is-neptune-analytics.html) | Treat graph algorithms and bulk analytical workflows as a separate design decision from transactional graph queries. Review how data is loaded and how freshness is maintained. |

### Checkout dependency map

**Design exercise** using fictional inputs.

The operations team needs to find upstream dependencies affected by a checkout service incident, including dependencies reachable in two hops.

Create Service vertices and DEPENDS_ON edges from dependent to dependency. In the fixture Checkout → Inventory → StockStore and Checkout → Payments, a traversal from Checkout finds Inventory, Payments, and StockStore in up to two hops.

A bounded query is easy to reason about, but longer traversals can explode on high-degree vertices. Use an analytics workflow for cross-graph ranking or community detection if needed.

The bounded result includes StockStore, which a direct-neighbor query misses. Validate edge direction and freshness before interpreting the result as an impact list.

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| Traversal returns unrelated services | Check edge labels, direction, and maximum depth, then inspect a tiny fixture to confirm the expected path. Use the query explain or profile tools for unexpected work on large graphs. | [AWS guidance](https://docs.aws.amazon.com/neptune/latest/userguide/access-graph-opencypher-explain.html) |
| Client sees stale edges after a write | Check which endpoint serves the read, which source updated the graph, and when ingestion completed. Decide whether a correctness-critical read should go to the writer. | [AWS guidance](https://docs.aws.amazon.com/neptune/latest/userguide/feature-overview-endpoints.html) |

## Videos and training

Use console and CLI recordings as viewing material. Check current AWS documentation for supported features and interface differences.

### Foundations

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Introduction to Amazon Neptune–Graph Database](https://www.youtube.com/watch?v=YmR2_zlQO5w) | Amazon Web Services | 2021-02 | Graph database and Neptune fundamentals. |

### Topic deep dives

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS Neptune Graph Database Tutorial \| Day 16: Graph Databases Explained + Gremlin Queries](https://www.youtube.com/watch?v=1ybsso57tSo) | Coding Analytics | 2026-03 | Independent Gremlin traversal walkthrough. |
| [Graph Queries on Amazon Neptune Tutorial](https://aws.amazon.com/video/watch/bf4e7142537/) | Amazon Web Services | 2024-11 | Graph query construction and evaluation. |
| [Neptune Serverless: Scalable Graph Database](https://aws.amazon.com/video/watch/7a4bc62b07f/) | Amazon Web Services | 2024-11 | Serverless capacity choice within Neptune Database. |

### Architecture and project walkthroughs

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Knowledge Graphs in Amazon Neptune](https://aws.amazon.com/video/watch/6af2e3091e5/) | Amazon Web Services | 2024-11 | Knowledge graphs and their application design. |
| [Neptune and LangChain: Simplifying Graph Queries](https://aws.amazon.com/video/watch/60e32128ac5/) | Amazon Web Services | 2024-11 | Graph query integration with a LangChain application. |
| [Hands-on Demo: Generate & Load Graph Data into Amazon Neptune](https://www.youtube.com/watch?v=kCmmgt2f278) | AWS Developers | 2024-06 | Trace data preparation and the bulk-loader path. Identify how edge labels and direction affect the resulting graph. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| AWS CloudFormation | Review the cluster’s IAM DB authentication, encryption, subnet group, and backup retention. Version loading manifests and query fixtures alongside the graph model. | [CloudFormation Neptune DBCluster](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-neptune-dbcluster.html) |
| Terraform AWS provider | Review database cluster encryption, IAM DB authentication and backup settings. Keep Analytics graph provisioning separate where that service is used. | [Terraform neptune_cluster](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/neptune_cluster) |
| AWS CLI and SDK | Read cluster role and endpoints. Check desired freshness using representative graph queries and inspect traversal plans separately. | [CLI describe-db-clusters](https://docs.aws.amazon.com/cli/latest/reference/neptune/describe-db-clusters.html) · [Boto3 neptune](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/neptune.html) |
| CI/CD or operational review | Review a fictional loader manifest and verify edge direction, labels and bounded traversal results before promoting a graph model. Compare data age for Analytics copies. | [Neptune bulk loader](https://docs.aws.amazon.com/neptune/latest/userguide/bulk-load.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Graph access, recovery and dataset ownership | Scope graph access by environment and approved role. Graph relationships can reveal sensitive business or customer relationships even if individual attributes are masked. [Neptune security](https://docs.aws.amazon.com/neptune/latest/userguide/security.html) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Enumerate graph neighbors | Draw the checkout graph and manually enumerate one-hop and two-hop results. |
| 2 | Bound a checkout traversal | Translate the question into a bounded traversal and identify where a high-degree node could amplify the work. |
| 3 | Plan an Analytics copy | Explain when to copy data into Neptune Analytics and how stale that copy could be. |

## Start-here bookmarks

- [Neptune Database user guide](https://docs.aws.amazon.com/neptune/latest/userguide/intro.html) for the service model and setup requirements.
- [Graph model and query language](https://docs.aws.amazon.com/neptune/latest/userguide/feature-overview-data-model.html) before reviewing the worked design.
- [Traversal returns unrelated services](https://docs.aws.amazon.com/neptune/latest/userguide/access-graph-opencypher-explain.html) for the first troubleshooting scenario.
