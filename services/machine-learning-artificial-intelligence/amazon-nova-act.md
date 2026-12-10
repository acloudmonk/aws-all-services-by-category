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
| [Workflow runs and evidence](https://docs.aws.amazon.com/nova-act/latest/userguide/step-4-review-workflow-runs.html) | Review the run and its steps to locate the last known page state, observed values, and reason for failure. Track whether a workflow reached the intended acceptance step. |
| [Human intervention](https://docs.aws.amazon.com/nova-act/latest/userguide/hitl.html) | Plan a bounded handoff for a state that requires human judgment. Review who may decide, what context they need, and how an expired request is recorded. |

### Check a mock catalog status page

**Design exercise** using fictional inputs.

A training-only website shows fake product records. A coordinator needs a read-only export of whether SKU-481 has a visible inventory flag. Use static HTML fixtures.

Limit navigation to the mock page and read one expected field. Check that the returned product ID matches the requested SKU. Escalate changed markup or unexpected navigation for review.

Narrow tasks are easier to test and maintain, but several related requests may require different workflows. Keep the service-level expectation and support owner explicit.

Fixtures should include the normal page, a result for `SKU-482`, and an empty table. Preserve the requested ID and observed ID in a decision record. Only the fixture that matches `SKU-481` and has one expected flag passes the read contract.

The normal page yields a single synthetic inventory flag. A page with a different SKU or missing table yields an exception and no result.

Record results with an explicit status such as `completed`, `needs_review` or `failed`. For the wrong-SKU page, return `needs_review` with the observed ID and avoid guessing the stock flag. In the empty-table case, preserve the diagnostic step and replay only from a known read-only state after the fixture has been corrected.

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| Browser sequence ends on the wrong item | Compare the requested SKU, deterministic page fixture and last observed state. Check whether assumptions about the page or login state changed. | [AWS guidance](https://docs.aws.amazon.com/nova-act/latest/userguide/step-2-develop-locally.html) |
| Run is marked successful but output is unusable | Compare the output against the required SKU and flag schema, and inspect the final recorded step. Count technical completion separately from correct business output. | [AWS guidance](https://docs.aws.amazon.com/nova-act/latest/userguide/step-4-review-workflow-runs.html) |

## Videos and training

Use public recordings as viewing material. Check documentation for current behavior, interface details, and supported options.

### Foundations

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Introducing Amazon Nova Act - Generally Available in AWS \| Amazon Web Services](https://www.youtube.com/watch?v=xVtjlBuWXOY) | Amazon Web Services | 2025-12 | Review Nova Act's supported browser workflow model at launch. |

### Topic deep dives

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Amazon Nova Act \| A New AWS Service](https://www.youtube.com/watch?v=OBNvaksQgec) | Amazon Science | 2025-12 | Compare the browser interaction loop with the application contract. |
| [Why 80% Reliability Isn't Good Enough — Felipe Blanes, Amazon AGI Lab](https://www.youtube.com/watch?v=Emo5FGGY-wM) | AI Engineer | 2026-10 | Compare browser-agent reliability with end-to-end task completion in a talk by a member of the Nova Act team. |

### Architecture and project walkthroughs

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Building Intelligent Agents with Amazon Nova Act](https://www.youtube.com/watch?v=Drvqv7Wezh0) | AWS Events | 2026-01 | Follow a Nova Act workflow build and locate the application checks for the browser steps. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| Configuration and change review | Version the allowed mock destinations, read-only intent, output schema and alternate page fixtures. Capture the failure state before considering retries. | [AWS Nova Act SDK](https://github.com/aws/nova-act) |
| CI/CD or operational review | Use the worked example to define the expected result and the evidence required before approving a configuration change. Review the rollback or handoff where applicable. | [AWS Nova Act SDK](https://github.com/aws/nova-act) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Security and operational ownership | Use approved sites and interaction scopes. Keep identity, human approvals and access decisions in reviewed controls and avoid exposing browser data beyond the intended task. [Nova Act AI Service Card](https://docs.aws.amazon.com/ai/responsible-ai/nova-act/overview.html) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Read and map the core concepts | Write the page and output assumptions. |
| 2 | Work through the example | Walk the normal page and two failure fixtures. |
| 3 | Check operational evidence | Review who owns changes to the page or workflow. |

## Start-here bookmarks

- [Overview](https://docs.aws.amazon.com/nova-act/latest/userguide/what-is-nova-act.html) for service boundaries and terminology.
- [Structured steps and interfaces](https://docs.aws.amazon.com/nova-act/latest/userguide/interfaces.html) for the first design decision.
- [Local development and testing design](https://docs.aws.amazon.com/nova-act/latest/userguide/step-2-develop-locally.html) for a workflow or operating concern to review next.
