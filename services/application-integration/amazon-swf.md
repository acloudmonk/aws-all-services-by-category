# Amazon Simple Workflow Service (SWF)

[Application Integration](README.md) · [AWS Step Functions](aws-step-functions.md) · [AWS IAM](../security-identity-compliance/aws-iam.md)

Amazon SWF tracks distributed workflow execution and provides activity and decision tasks to worker applications. Read a workflow history, determine the next safe activity, and compare an existing decider-based workflow with a migration to a state machine. References reviewed December 8, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [Product overview](https://aws.amazon.com/swf/) | Check supported use cases and the service scope. |
| [Developer Guide](https://docs.aws.amazon.com/amazonswf/latest/developerguide/intro.html) · [Official FAQ](https://aws.amazon.com/swf/faqs/) | Read the core workflow and common configuration questions. |
| [Pricing](https://aws.amazon.com/swf/pricing/) · [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/swf-service.html) | Check billable usage dimensions and environment-specific limits. |
| [API reference](https://docs.aws.amazon.com/amazonswf/latest/apireference/Welcome.html) · [Getting-started reference](https://docs.aws.amazon.com/amazonswf/latest/developerguide/swf-dev-tasks.html) | Review the resource model and workflow using the fictional scenario. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Domain, types, and task lists](https://docs.aws.amazon.com/amazonswf/latest/developerguide/swf-dev-task-lists.html) | Registered workflow and activity types describe the work. Task lists control which polling worker can receive a decision or activity task. |
| [Decider and activity worker](https://docs.aws.amazon.com/amazonswf/latest/developerguide/swf-dg-dev-deciders.html) | The decider consults workflow history and issues decisions. Activity workers poll their task lists, perform work and report outcomes. |
| [Timeouts and worker state](https://docs.aws.amazon.com/amazonswf/latest/developerguide/swf-dev-tasks.html) | Separate waiting for a worker, time spent running, heartbeat behavior and total activity duration. Interpret timeouts and missing completion records before rescheduling a side effect. |

### Review an existing settlement workflow

**Design exercise** using fictional inputs.

A fictional operations team has a long-running SWF workflow that validates an invoice, issues a settlement request and then records a confirmation. The settlement worker can time out after sending its request.

Use the synthetic history to distinguish validation from settlement outcome. A decider sends an additional reconciliation activity when settlement completion is missing. That worker looks up a stable settlement reference before suggesting another send.

Replacing existing deciders with a state machine may simplify new integrations but requires mapping timeouts, timers, signals and in-flight runs. Keep ownership and coexistence explicit during any cutover.

A settlement timeout remains an unknown result until reconciled. A known completed settlement progresses to confirmation, and a missing record is investigated before another request.

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| Activities age without being picked up | Check the task list name and domain shared by scheduler and worker, the version and type, and whether a worker is polling with access. Compare scheduling delay with start-to-close time. | [AWS guidance](https://docs.aws.amazon.com/amazonswf/latest/developerguide/swf-dev-task-lists.html) |
| Workflow repeats a decision after an activity timeout | Replay the history in order, examine the activity's last status and heartbeat, and verify the external action reference before scheduling it again. | [AWS guidance](https://docs.aws.amazon.com/amazonswf/latest/developerguide/swf-dg-dev-deciders.html) |

## Videos and training

Use public recordings as viewing material. Check the current AWS documentation for supported options and interface details.

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Amazon Simple Workflow](https://www.youtube.com/watch?v=y7Mff1ceypo) | Amazon Web Services | 2012-10 | Historical overview of SWF workflow concepts. |
| [Webinar: Introduction to Amazon SWF](https://www.youtube.com/watch?v=lBUQiek8Jqk) | Amazon Web Services | 2012-03 | Introductory webinar on SWF components and task coordination. |
| [AWS re: Invent SVC 201: Amazon's Simple Workflow and the Flow Framework](https://www.youtube.com/watch?v=HR3XyvHFYEg) | Amazon Web Services | 2012-12 | Historical AWS session on the Flow Framework and decider-based workflow design. |
| [Simple Workflow Service in AWS \| AWS Beginners Tutorial](https://www.youtube.com/watch?v=7lFVAGR57Z8) | Rai Gurukul | 2020-09 | Independent introductory view of how SWF coordinates tasks. |

These introductions show historical frameworks and interfaces. Read the [current SWF Developer Guide](https://docs.aws.amazon.com/amazonswf/latest/developerguide/intro.html) when tracing worker permissions, tasks and history.

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| Service API or SDK | Version workflow and activity registrations with the worker contract. Review fixture histories and compatibility of old task list consumers before replacing a decider or migrating. | [SWF API reference](https://docs.aws.amazon.com/amazonswf/latest/apireference/Welcome.html) |
| Terraform AWS provider | Review the resource arguments, state and documented update behavior alongside the guide’s design requirements. | [Terraform swf_domain](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/swf_domain) |
| AWS CLI and SDK | Inspect the request and response for `describe-domain`. Compare service state and identifiers with those expected in the worked example. | [CLI describe-domain](https://docs.aws.amazon.com/cli/latest/reference/swf/describe-domain.html) · [Boto3 swf](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/swf.html) |
| CI/CD or operational review | Use the worked example to define the expected result and the evidence required before approving a configuration change. Review the rollback or handoff where applicable. | [SWF API reference](https://docs.aws.amazon.com/amazonswf/latest/apireference/Welcome.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Security and operational ownership | Separate who can start workflows from who can poll or make decisions. Retain only necessary history data and identify a recovery owner for long-running work. [SWF IAM access control](https://docs.aws.amazon.com/amazonswf/latest/developerguide/swf-dev-iam.html) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Read and map the core concepts | Identify who owns each event in a three-step settlement history. |
| 2 | Work through the example | Choose the next action after timeout in three synthetic outcomes. |
| 3 | Check operational evidence | Compare how an SWF activity, decider branch and timer map to a Step Functions design. |

## Start-here bookmarks

- [Developer Guide](https://docs.aws.amazon.com/amazonswf/latest/developerguide/intro.html) for supported configurations.
- [Domain, types, and task lists](https://docs.aws.amazon.com/amazonswf/latest/developerguide/swf-dev-task-lists.html) before reviewing the worked design.
- [Activities age without being picked up](https://docs.aws.amazon.com/amazonswf/latest/developerguide/swf-dev-task-lists.html) for the sample diagnostic.
