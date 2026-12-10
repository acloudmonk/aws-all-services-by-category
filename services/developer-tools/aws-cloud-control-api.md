# AWS Cloud Control API

[Developer Tools](README.md) · [AWS CloudFormation](../management-governance/aws-cloudformation.md) · [AWS Cloud Development Kit (AWS CDK)](aws-cdk.md)

AWS Cloud Control API exposes a common API for creating, reading, updating, deleting, and listing supported cloud resources. Identify support for a resource type and follow an asynchronous generic resource operation to completion. References reviewed December 8, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [Official guide](https://docs.aws.amazon.com/cloudcontrolapi/latest/userguide/what-is-cloudcontrolapi.html) | Review the current feature and setup model. |
| [Official product or workflow reference](https://docs.aws.amazon.com/cloudcontrolapi/latest/userguide/getting-started.html) | Check scope, prerequisites, and supported scenarios. |
| [Implementation reference](https://docs.aws.amazon.com/cloudcontrolapi/latest/APIReference/Welcome.html) | Review supported operations, command options, and properties. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Resource type and schema](https://docs.aws.amazon.com/cloudcontrolapi/latest/userguide/supported-resources.html) | A supported type has a schema, identifiers and handlers. Check the operation and Region before expecting generic create or update to work. |
| [Progress events](https://docs.aws.amazon.com/cloudcontrolapi/latest/userguide/resource-operations-manage-requests.html) | A request can return before the resource change finishes. Track the request token and inspect terminal status and handler errors. |

### Track a synthetic queue configuration change

**Design exercise** using fictional inputs.

A platform tool requests an update to a fictional queue and receives an in-progress result.

Compare proposed fields with the type schema, preserve the stable request context, and poll only conceptually with the sample response. Treat completion and dependent operations as separate states.

A generic API simplifies common workflows. Resources still have type-specific behavior and service IAM requirements that the tool must respect.

The fixture progresses from IN_PROGRESS to SUCCESS or FAILED. A failed operation yields a handler reason for a reviewer.

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| Generic update does not reach SUCCESS | Check type support, request validation, request token and handler error. Compare underlying service permissions with the tool's execution policy. | [Reference](https://docs.aws.amazon.com/cloudcontrolapi/latest/userguide/resource-operations-manage-requests.html) |

## Videos and training

Use public recordings as viewing material. Check the current official documentation for supported versions, behavior and interface details.

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Introducing AWS Cloud Control API \| Amazon Web Services](https://www.youtube.com/watch?v=oLnaOKZEd5E) | Amazon Web Services | 2021-09 | Official resource model introduction. |
| [AWS Cloud Control API MCP Server: Natural Language Infrastructure Management on AWS](https://www.youtube.com/watch?v=BR1VCntXJAY) | Kevon Mayers | 2025-08 | Related Cloud Control tool integration and resource-operation scope. |
| [Terraform AWS Cloud Control Provider – Under the Hood](https://www.youtube.com/watch?v=he42ugIL0PM) | HashiCorp, an IBM Company | 2022-10 | Related Cloud Control provider internals and resource type behavior. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| Service API or SDK | Review intended patch operations and record the before and after state. Model idempotency and ownership across resource systems before retrying an update. | [UpdateResource reference](https://docs.aws.amazon.com/cloudcontrolapi/latest/APIReference/API_UpdateResource.html) |
| AWS CLI and SDK | Inspect the request and response for `list-resources`. Compare service state and identifiers with those expected in the worked example. | [CLI list-resources](https://docs.aws.amazon.com/cli/latest/reference/cloudcontrol/list-resources.html) · [Boto3 cloudcontrol](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/cloudcontrol.html) |
| CI/CD or operational review | Use the worked example to define the expected result and the evidence required before approving a configuration change. Review the rollback or handoff where applicable. | [UpdateResource reference](https://docs.aws.amazon.com/cloudcontrolapi/latest/APIReference/API_UpdateResource.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Security and operational ownership | Scope callers and any delegated role by resource and action. Keep progress details useful while removing sensitive properties from logs. [Cloud Control API documentation](https://docs.aws.amazon.com/cloudcontrolapi/latest/userguide/) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Read and map the core concepts | Identify the applicable resource type and permissions. |
| 2 | Work through the example | Trace two synthetic progress results. |
| 3 | Check operational evidence | Explain where generic support leaves a service-specific validation step. |

## Start-here bookmarks

- [Official guide](https://docs.aws.amazon.com/cloudcontrolapi/latest/userguide/what-is-cloudcontrolapi.html) for supported features and workflows.
- [Resource type and schema](https://docs.aws.amazon.com/cloudcontrolapi/latest/userguide/supported-resources.html) before tracing the worked design.
- [Generic update does not reach SUCCESS](https://docs.aws.amazon.com/cloudcontrolapi/latest/userguide/resource-operations-manage-requests.html) for the first diagnostic.
