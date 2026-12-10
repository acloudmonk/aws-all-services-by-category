# AWS Step Functions

[Application Integration](README.md) · [Amazon EventBridge](amazon-eventbridge.md) · [Amazon SQS](amazon-sqs.md) · [Amazon SNS](amazon-sns.md) · [AWS Lambda](../compute/aws-lambda.md) · [Amazon RDS](../databases/amazon-rds.md)

AWS Step Functions executes application states and coordinates service calls. Learn to choose a workflow type, define data and failure transitions, and make retries safe when a task has an external side effect. References reviewed December 8, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [Step Functions overview](https://aws.amazon.com/step-functions/) · [Developer Guide](https://docs.aws.amazon.com/step-functions/latest/dg/welcome.html) · [FAQ](https://aws.amazon.com/step-functions/faqs/) | Review workflow types, task integration patterns, and operations. |
| [Getting started](https://docs.aws.amazon.com/step-functions/latest/dg/getting-started.html) · [Amazon States Language](https://docs.aws.amazon.com/step-functions/latest/dg/concepts-amazon-states-language.html) | Read state machine definitions, data paths, and workflow construction examples. |
| [Pricing](https://aws.amazon.com/step-functions/pricing/) · [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/step-functions.html) | Compare Standard state transitions with Express usage dimensions. Check duration, payload, concurrency and history limits for the selected type. |
| [API reference](https://docs.aws.amazon.com/step-functions/latest/apireference/Welcome.html) · [CLI reference](https://docs.aws.amazon.com/cli/latest/reference/stepfunctions/) | Review execution start, result, history, retry and redrive capabilities. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Standard versus Express](https://docs.aws.amazon.com/step-functions/latest/dg/choosing-workflow-type.html) | Standard supports long-running auditable workflows. Asynchronous Express has at-least-once execution, and Synchronous Express has at-most-once execution. Check wait patterns, duration, history and task idempotency before choosing. |
| [State data flow](https://docs.aws.amazon.com/step-functions/latest/dg/concepts-input-output-filtering.html) · [JSONata transformation](https://docs.aws.amazon.com/step-functions/latest/dg/transforming-data.html) | Project only necessary input and output into each state. Know which query language a state uses and pass references when payload contents are large or sensitive. |
| [Service integration patterns](https://docs.aws.amazon.com/step-functions/latest/dg/connect-to-resource.html) · [Map state](https://docs.aws.amazon.com/step-functions/latest/dg/state-map.html) | Choose request-response, job wait, or callback only where supported. A Map iterates work. Review mode, downstream concurrency, failure thresholds and idempotency when scaling it. |
| [Error handling](https://docs.aws.amazon.com/step-functions/latest/dg/concepts-error-handling.html) · [Redrive](https://docs.aws.amazon.com/step-functions/latest/dg/redrive-executions.html) | Retry known transient errors with limits and backoff. Catch a permanent error for review or compensation. An eligible Standard redrive can resume at an unsuccessful step. A timed-out task may already have changed an external system. |

### Orchestrate one checkout fulfillment

**Design exercise** using fictional inputs.

The SQS consumer hands off an accepted order from the checkout ledger. The payment authorization is already recorded. The workflow reserves inventory and requests shipping using operations named by `order-104` plus a stable action name. A later business event represents confirmed fulfillment and goes through EventBridge to SNS.

| State | Outcome and recovery |
| --- | --- |
| Validate order | Load only safe references and confirm the authorization and order state. A malformed or cancelled order goes to an explicit review path. |
| Reserve inventory | Retry a transient service error within a bounded policy. A business rejection such as no stock follows a different branch and may require releasing or voiding the previously recorded authorization under the order policy. |
| Request shipping | Send a stable shipment request ID. If a timeout leaves the result uncertain, look up the request before resending. Reusing the ID gives the downstream adapter a way to return the existing result. |
| Record fulfillment | After confirmation, durably record shipment status. Use a separate event relay or equivalent recovery path so a duplicate publish can be recognized by the stable business event ID. |
| Manual review | If the outcome of a side effect remains unknown, stop automatic progress and give the owner the order ID, failed state, and reconciliation record. |

Choose Standard for the execution history and the possibility of long waits. A caller that retries a start with the same name and input can reuse a currently running Standard execution. Check the separate behavior after completion and preserve the durable request record. A retried external payment or shipment operation needs its own idempotency and reconciliation safeguards. [StartExecution](https://docs.aws.amazon.com/step-functions/latest/apireference/API_StartExecution.html) · [Step Functions error handling](https://docs.aws.amazon.com/step-functions/latest/dg/concepts-error-handling.html)

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| Transition fails because a field is missing | Compare the prior state's output, the next state's query language and input transformation, and the shape of the fixture. Use the TestState API documentation as a reference. | [TestState](https://docs.aws.amazon.com/step-functions/latest/apireference/API_TestState.html) |
| Shipment task times out | Inspect the execution and task integration pattern. Reconcile the result with the downstream request ID, then decide whether retry or manual review is safe. | [Timeout and error handling](https://docs.aws.amazon.com/step-functions/latest/dg/concepts-error-handling.html) |
| A valid state machine cannot invoke a target | Check the execution role, resource policy, service integration ARN and supported action. Check applicable key policies if protected input or output must be accessed. | [IAM policy generation](https://docs.aws.amazon.com/step-functions/latest/dg/service-integration-iam-templates.html) |

## Videos and training

Use public recordings as viewing material. Check the current AWS documentation for supported options and interface details.

### Foundations

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [What are AWS Step Functions? (and why you should love them)](https://www.youtube.com/watch?v=zCIpWFYDJ8s) | Be A Better Dev | Unknown | Independent introduction to states and service orchestration. |
| [Standard vs Express AWS Step Functions - Whats The Difference?](https://www.youtube.com/watch?v=RrdvSoQNABg) | Be A Better Dev | 2021-04 | Standard and Express execution choices. |
| [AWS Step Functions Workflow Studio Demo](https://aws.amazon.com/video/watch/ef0b368e9a1/) | Amazon Web Services | 2024-11 | Workflow Studio walkthrough. Consult current documentation for interface details. |

### Topic deep dives

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Using JSONata In AWS Step Functions](https://www.youtube.com/watch?v=kVWxJoO_zc8) | AWS Developers | 2024-11 | Data transformation with JSONata. |
| [AWS Step Functions: Handling errors](https://www.youtube.com/watch?v=PyClhjMVGY8) | Serverless Land | 2020-05 | Retry and Catch design for errors. |
| [How To Resume a Step Function From a Failed State **NEW FEATURE**](https://www.youtube.com/watch?v=RlG0xaSlxpc) | Be A Better Dev | 2023-11 | Trace a Standard execution redrive after a failed state. |
| [AWS Step Functions: Activity Tasks vs Wait for Token \| Heartbeats & Async Workflows](https://www.youtube.com/watch?v=6aNZlPPsgf0) | CloudWolf AWS | 2025-12 | Activity tasks, callback tokens, and heartbeat choices. |
| [AWS Step Functions Distributed map \| Hands on Tutorial](https://www.youtube.com/watch?v=2odmnTlqVfk) | Cloud Guru | 2024-12 | Distributed Map setup, execution boundaries and scale. |

### Architecture and project walkthroughs

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Callback Pattern using AWS Step function + SQS queue + Lambda in Python](https://www.youtube.com/watch?v=x1LXrHosGyg) | Knowledge Amplifier | Unknown | Trace the callback pattern using a queue and Lambda worker. |
| [Data processing with AWS Step Functions \| Serverless Office Hours](https://www.youtube.com/watch?v=fVo4rJJuZlM) | AWS Events | 2025-03 | Service integration and scalable data-processing patterns. |
| [Advanced Serverless Workflow Patterns and Practices](https://aws.amazon.com/video/watch/d7b11678413/) | Amazon Web Services | 2024-11 | Advanced orchestration patterns and operational trade-offs. |
| [AWS Step Functions: Serverless Workflow Orchestration](https://aws.amazon.com/video/watch/d63526be5fe/) | Amazon Web Services | 2024-11 | Serverless workflow design and the role of orchestration. |

### Additional walkthroughs

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS Hands-On: Integrate AWS Step Functions with EventBridge](https://www.youtube.com/watch?v=f_uNbo2cunk) | Cumulus Cycles | 2023-06 | Trace an EventBridge rule into a workflow execution and check where event filtering, delivery and state-machine failures are observed. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| AWS CloudFormation | Review `Definition`, `RoleArn`, `StateMachineType`, and logging settings together. Keep the state machine and sample event contract under review. Compare the intended `Retry` and `Catch` behavior for transient errors, business rejection, and unknown side-effect state. Roll out breaking changes with a version or alias when appropriate, and document which version the consumer starts. | [CloudFormation Step Functions StateMachine](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-stepfunctions-statemachine.html) · [Versions and aliases](https://docs.aws.amazon.com/step-functions/latest/dg/concepts-state-machine-version.html) |
| Terraform AWS provider | Review the state-machine definition and execution role together. Check retry ownership and the input/output contract at each transition. | [Terraform sfn_state_machine](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/sfn_state_machine) |
| AWS CLI and SDK | Read the workflow revision, role and definition. Verify failed state input and retry or catch behavior against the execution evidence. | [CLI describe-state-machine](https://docs.aws.amazon.com/cli/latest/reference/stepfunctions/describe-state-machine.html) · [Boto3 stepfunctions](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/stepfunctions.html) |
| CI/CD or operational review | Use the worked example to define the expected result and the evidence required before approving a configuration change. Review the rollback or handoff where applicable. | [CloudFormation Step Functions StateMachine](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-stepfunctions-statemachine.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Security and operational ownership | Scope the execution role to its task resources and keep the orchestration payload free of credentials or payment details. Restrict who can inspect workflow history or execution logs, redrive a run, and approve compensation. Protect callback tokens in designs that use them. Assign ownership for state reconciliation and downstream capacity. [Step Functions security](https://docs.aws.amazon.com/step-functions/latest/dg/security.html) · [Callback service integration](https://docs.aws.amazon.com/step-functions/latest/dg/connect-to-resource.html) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Read and map the core concepts | Draw the fulfillment state machine and pick a workflow type using duration, execution history, and task needs. |
| 2 | Work through the example | Trace a transient error, a business rejection, and a timeout after an external action. |
| 3 | Check operational evidence | Explain when to redrive an execution and what evidence to reconcile first. |

## Start-here bookmarks

- [Workflow types](https://docs.aws.amazon.com/step-functions/latest/dg/choosing-workflow-type.html) for the Standard selection.
- [Integration patterns](https://docs.aws.amazon.com/step-functions/latest/dg/connect-to-resource.html) for task behavior.
- [Error handling and backoff](https://docs.aws.amazon.com/step-functions/latest/dg/concepts-error-handling.html) for the failure paths.
