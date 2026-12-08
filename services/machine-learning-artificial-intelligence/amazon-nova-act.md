# Amazon Nova Act

[Machine Learning & Artificial Intelligence](README.md) · [Amazon Nova](amazon-nova.md) · [Amazon Bedrock AgentCore](amazon-bedrock-agentcore.md) · [AWS Greenlight](aws-greenlight.md)

Nova Act supports agents that perform bounded workflows in browser interfaces. Scope the operation and make failure states visible during design. Plan a bounded browser workflow with explicit completion checks and human handling of exceptions. References reviewed December 8, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [User guide](https://docs.aws.amazon.com/nova-act/latest/userguide/what-is-nova-act.html) | Read the core service model and supported workflows. |
| [AWS Nova Act SDK FAQ](https://github.com/aws/nova-act/blob/main/FAQ.md) | Check SDK workflows and troubleshooting questions. |
| [Nova Act pricing](https://aws.amazon.com/nova/pricing/) | Review agent-hour billing and the effect of parallel workflows. |
| [API reference](https://docs.aws.amazon.com/nova-act/latest/APIReference/Welcome.html) | Review request shapes, operations, and configuration settings. |
| [Nova Act quotas](https://docs.aws.amazon.com/nova-act/latest/userguide/load-balancer-limits.html) | Check workflow limits and API quotas. |
| [Supported interfaces](https://docs.aws.amazon.com/nova-act/latest/userguide/interfaces.html) | Choose which interface may fit the workflow. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Structured steps and interfaces](https://docs.aws.amazon.com/nova-act/latest/userguide/interfaces.html) | Choose an interface for a supported browser workflow. Use clear task boundaries and predictable expected outcomes when reviewing automation reliability. |
| [Local development and testing design](https://docs.aws.amazon.com/nova-act/latest/userguide/step-2-develop-locally.html) | Model supported task steps, check expected browser state, and set a path for changes to a page or missing data. |

### Check a mock catalog status page

**Design exercise** using fictional inputs.

A training-only website shows fake product records. A coordinator needs a read-only export of whether SKU-481 has a visible inventory flag. Use static HTML fixtures.

Limit navigation to the mock page and read one expected field. Check that the returned product ID matches the requested SKU. Escalate changed markup or unexpected navigation for review.

Narrow tasks are easier to test and maintain, but several related requests may require different workflows. Keep the service-level expectation and support owner explicit.

Fixtures should include the normal page, a result for `SKU-482`, and an empty table. Preserve the requested ID and observed ID in a decision record. Only the fixture that matches `SKU-481` and has one expected flag passes the read contract.

The normal page yields a single synthetic inventory flag. A page with a different SKU or missing table yields an exception and no result.

## Development and troubleshooting tools

| Symptom | First checks |
| --- | --- |
| Browser sequence ends on the wrong item | Compare the requested SKU, deterministic page fixture and last observed state. Check whether assumptions about the page or login state changed. [AWS guidance](https://docs.aws.amazon.com/nova-act/latest/userguide/step-2-develop-locally.html) |

## Videos and training

Use public recordings as viewing material. Check documentation for current behavior, interface details, and supported options.

### Foundations

| Video | Creator | What to watch for |
| --- | --- | --- |
| [Introducing Amazon Nova Act - Generally Available in AWS \| Amazon Web Services](https://www.youtube.com/watch?v=xVtjlBuWXOY) | Amazon Web Services | Review Nova Act's supported browser workflow model at launch. |

### Topic deep dives

| Video | Creator | What to watch for |
| --- | --- | --- |
| [Amazon Nova Act \| A New AWS Service](https://www.youtube.com/watch?v=OBNvaksQgec) | Amazon Science | Compare the browser interaction loop with the application contract. |

### Architecture and project walkthroughs

| Video | Creator | What to watch for |
| --- | --- | --- |
| [Building Intelligent Agents with Amazon Nova Act](https://www.youtube.com/watch?v=Drvqv7Wezh0) | AWS Events | Follow a Nova Act workflow build and locate the application checks for the browser steps. |

## DevOps and infrastructure as code

Version the allowed mock destinations, read-only intent, output schema and alternate page fixtures. Capture the failure state before considering retries. [AWS Nova Act SDK](https://github.com/aws/nova-act)

## Security and enterprise architecture

Use approved sites and interaction scopes. Keep identity, human approvals and access decisions in reviewed controls and avoid exposing browser data beyond the intended task. [Nova Act AI Service Card](https://docs.aws.amazon.com/ai/responsible-ai/nova-act/overview.html)

## Study plan

| Session | Outcome |
| --- | --- |
| 1 | Write the page and output assumptions. |
| 2 | Walk the normal page and two failure fixtures. |
| 3 | Review who owns changes to the page or workflow. |

## Start-here bookmarks

- [Overview](https://docs.aws.amazon.com/nova-act/latest/userguide/what-is-nova-act.html) for service boundaries and terminology.
- [Structured steps and interfaces](https://docs.aws.amazon.com/nova-act/latest/userguide/interfaces.html) for the first design decision.
- [Local development and testing design](https://docs.aws.amazon.com/nova-act/latest/userguide/step-2-develop-locally.html) for a workflow or operating concern to review next.
