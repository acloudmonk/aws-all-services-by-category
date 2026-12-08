# AWS Service Management Connector

[Management & Governance](README.md) · [AWS Service Catalog](aws-service-catalog.md) · [AWS Systems Manager](aws-systems-manager.md)

AWS Service Management Connector integrates AWS operations and catalog workflows with supported IT service management platforms. **Availability** support ends March 31, 2027. AWS has announced end of support for March 31, 2027. Review an existing ITSM integration and design a transition before end of support. References reviewed December 8, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [User guide](https://docs.aws.amazon.com/smc/latest/ag/) | Read the service model, supported workflows, and getting-started material. |
| [Official product or reference page](https://aws.amazon.com/service-management-connector/) | Check common questions, availability, and product scope. |
| [Lifecycle and migration guidance](https://docs.aws.amazon.com/smc/latest/ag/smc-end-of-support.html) | Check available operations, properties, or workflow prerequisites. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Supported workflows](https://docs.aws.amazon.com/smc/latest/ag/sn-what-is.html) | Document ticket, inventory, or provisioning behavior actually used by the existing ServiceNow integration. Map credentials, Region, and workflow owners. |
| [Lifecycle](https://docs.aws.amazon.com/smc/latest/ag/smc-end-of-support.html) | AWS closed onboarding to new customers on March 31, 2026, and existing customers can use the connector until March 31, 2027. Review the documented transition options for the existing workflows. |

### Transition a request workflow

**Design exercise** using fictional inputs.

A fictional IT team uses a connector to route approved AWS requests and wants continuity after the published support end.

Inventory active workflows and event mappings. Select a replacement for each requirement and model a parallel test with synthetic tickets.

Parallel validation adds effort. A direct cutover risks losing routing, audit evidence, or the ability to roll back.

Each workflow has a replacement owner, test fixture, handoff procedure, and retirement condition.

## Development and troubleshooting tools

| Symptom | First checks |
| --- | --- |
| ITSM receives stale or duplicate records | Check event mapping, queue and retry behavior, integration permissions, and whether a newer event superseded the record. [AWS guidance](https://docs.aws.amazon.com/smc/latest/ag/aws-prereqs.html) |

## Videos and training

Use public recordings as viewing material. Consult the linked AWS documentation for current service behavior and interface details.

| Video | Creator | What to watch for |
| --- | --- | --- |
| [AWS On Air ft: AWS Service Management Connector](https://www.youtube.com/watch?v=c_wHklQQlPc) | AWS Events | Historical Service Management Connector demonstration. |
| [How to configure the AWS Service Graph Connector](https://www.youtube.com/watch?v=8FgQ2B98nNE) | ServiceNow Community | Related ServiceNow inventory integration to assess against migration requirements. |
| [Provision and Manage AWS resources with Jira Service Management Cloud \| Amazon Web Services](https://www.youtube.com/watch?v=c5kTLRzOTZA) | Amazon Web Services | Historical Jira Service Management provisioning workflow. |
| [Integrate AWS Products into Your Jira Service Management Portal](https://www.youtube.com/watch?v=1AODGjhqufo) | Amazon Web Services | Historical Jira portal integration and migration context. |

For replacement planning, use the [official end-of-support guide](https://docs.aws.amazon.com/smc/latest/ag/smc-end-of-support.html) alongside the historical demo.

## DevOps and infrastructure as code

Maintain a transition matrix from current triggers to replacement routes, with deduplication and rollback requirements. [Implementation reference](https://docs.aws.amazon.com/smc/latest/ag/smc-end-of-support.html)

## Security and enterprise architecture

Review external integration permissions and retire obsolete credentials after confirming the replacement and evidence retention. [AWS architecture or security guidance](https://docs.aws.amazon.com/smc/latest/ag/aws-prereqs.html)

## Study plan

| Session | Outcome |
| --- | --- |
| 1 | Read the user guide and explain the difference between supported workflows and lifecycle in this service. |
| 2 | Draft an account-free cutover and rollback plan for two fictional workflows. |
| 3 | Use the sample symptom, “ITSM receives stale or duplicate records”, to choose the first check and explain how its result would change the next check. |

## Start-here bookmarks

- [User guide](https://docs.aws.amazon.com/smc/latest/ag/) for the supported workflow and the prerequisites.
- [Supported workflows](https://docs.aws.amazon.com/smc/latest/ag/sn-what-is.html) before sketching the worked design.
- [Troubleshooting reference](https://docs.aws.amazon.com/smc/latest/ag/aws-prereqs.html) when reviewing the fictional symptom.
