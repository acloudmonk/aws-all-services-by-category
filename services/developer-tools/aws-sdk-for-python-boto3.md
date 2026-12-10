# AWS SDK for Python (Boto3)

[Developer Tools](README.md) · [Amazon SQS](../application-integration/amazon-sqs.md) · [AWS Emulator](aws-emulator.md)

AWS SDK for Python (Boto3) provides Python clients and resource interfaces for calling AWS APIs. Choose Boto3 client interfaces and write account-free tests that verify request parameters and error behavior. References reviewed December 8, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [Official guide](https://docs.aws.amazon.com/boto3/latest/guide/quickstart.html) | Review the current feature and setup model. |
| [Official product or workflow reference](https://aws.amazon.com/sdk-for-python/) | Check scope, prerequisites, and supported scenarios. |
| [Implementation reference](https://docs.aws.amazon.com/boto3/latest/reference/services/) | Review supported operations, command options, and properties. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Clients, pagination and waiters](https://docs.aws.amazon.com/boto3/latest/guide/clients.html) | Use the low-level client where explicit request and response shape is important. Check support for paginators and waiters per operation. |
| [Stubbed responses](https://botocore.amazonaws.com/v1/documentation/api/latest/reference/stubber.html) | Use a stubbed queue of expected request and response pairs to test an adapter locally. Control client initialization to avoid external discovery or calls. |

### Test the order worker's queue acknowledgement

**Design exercise** using fictional inputs.

A fictional worker receives one event. In a fixture, the first durable handoff fails and the second succeeds.

Use a fake or preconfigured stubbed client to assert the request parameters and ordering. Check that the failed handoff leaves the receipt available for a future retry.

Stub tests make the API contract inspectable. Real service ordering and IAM still depend on deployment settings and are outside the fixture's scope.

The test records one expected delete after success and no delete during the failed attempt.

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| A fixture has an unexpected call order | Compare the stub queue, request parameters and application retry path. Check whether a missing region or credential fixture triggered client discovery. | [Reference](https://botocore.amazonaws.com/v1/documentation/api/latest/reference/stubber.html) |

## Videos and training

Use public recordings as viewing material. Check the current official documentation for supported versions, behavior and interface details.

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [How to use Python with the AWS Boto3 SDK - Hands-On Introduction](https://www.youtube.com/watch?v=QSDIKakB8qs) | Digital Cloud Training | 2023-08 | Client setup and request and response basics. |
| [Boto3 Tutorial for Beginners \| Introduction \| Installation and Configuration \| Hands-On Examples](https://www.youtube.com/watch?v=qYeujAx1wBI) | AWS Made Easy | 2024-07 | Independent Boto3 workflow walkthrough. |
| [How to Test Your Cloud Code Confidently \[PyOhio 2023\]](https://www.youtube.com/watch?v=DyzAb4ra4DM) | PyOhio | 2023-12 | Independent cloud code testing and fixture design. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| Configuration and change review | Review client configuration, exception handling and service adapters in code review. Add deterministic stub responses for boundary cases. | [Boto3 client reference](https://docs.aws.amazon.com/boto3/latest/reference/services/) |
| CI/CD or operational review | Use the worked example to define the expected result and the evidence required before approving a configuration change. Review the rollback or handoff where applicable. | [Boto3 client reference](https://docs.aws.amazon.com/boto3/latest/reference/services/) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Security and operational ownership | Use runtime identity for real applications and explicit synthetic inputs offline. Keep IDs and logging details scoped to the task. [Boto3 credential configuration](https://docs.aws.amazon.com/boto3/latest/guide/credentials.html) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Read and map the core concepts | Trace receive, durable handoff and delete. |
| 2 | Work through the example | Predict a stub mismatch for an extra call. |
| 3 | Check operational evidence | Map one retryable result to application behavior. |

## Start-here bookmarks

- [Official guide](https://docs.aws.amazon.com/boto3/latest/guide/quickstart.html) for supported features and workflows.
- [Clients, pagination and waiters](https://docs.aws.amazon.com/boto3/latest/guide/clients.html) before tracing the worked design.
- [A fixture has an unexpected call order](https://botocore.amazonaws.com/v1/documentation/api/latest/reference/stubber.html) for the first diagnostic.
