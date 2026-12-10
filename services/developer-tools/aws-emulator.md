# AWS Emulator

[Developer Tools](README.md) · [Amazon SQS](../application-integration/amazon-sqs.md) · [AWS SDK for Python (Boto3)](aws-sdk-for-python-boto3.md)

AWS Emulator emulates supported AWS APIs on a local machine so applications can be developed and tested locally. Choose which AWS client contracts can be checked offline and isolate simulated state from real service configuration. References reviewed December 8, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [Official guide](https://docs.aws.amazon.com/emulator/latest/userguide/what-is-service.html) | Review the current feature and setup model. |
| [Official product or workflow reference](https://docs.aws.amazon.com/emulator/latest/userguide/getting-started.html) | Check scope, prerequisites, and supported scenarios. |
| [Implementation reference](https://docs.aws.amazon.com/emulator/latest/userguide/cli-reference.html) | Review supported operations, command options, and properties. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Local coverage and configuration](https://docs.aws.amazon.com/emulator/latest/userguide/getting-started.html) | Check the supported operations and setup for the emulator version. Use an explicit local endpoint and nonsecret fixture values, and state which service behavior is outside the test. |
| [Test isolation](https://docs.aws.amazon.com/emulator/latest/userguide/setting-up.html) | Keep test resource state separate for each run and control network egress so a missing endpoint configuration cannot reach an AWS service. |

### Design a queue adapter test

**Design exercise** using fictional inputs.

The checkout worker should receive a synthetic message and acknowledge it only after a durable handoff. The team wants equivalent local failures in CI.

Model receive and acknowledge with a fake endpoint or process and record the observation when the handoff raises a timeout. Reset fixture state between tests.

A local emulator can verify request shape and selected behavior. Production concurrency, IAM and failure timing require separate evidence in an authorized environment.

The test can distinguish an early acknowledgement from the intended sequence. The account-free exercise explicitly tracks the simulated assumptions.

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| A test unexpectedly tries to use an AWS endpoint | Check explicit endpoint configuration, client creation and environment isolation. Fail the local test when the configured endpoint leaves the allowed local boundary. | [Reference](https://docs.aws.amazon.com/emulator/latest/userguide/getting-started.html) |

## Videos and training

Use public recordings as viewing material. Check the current official documentation for supported versions, behavior and interface details.

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Introducing AWS Emulator: Local AWS for You, Your Agent, and CI](https://www.youtube.com/watch?v=2Xu0116u9X0) | AWS Developers | 2026-11 | Official overview of local emulation and CI. |
| [AWS lanza su emulador local, gratis y oficial](https://www.youtube.com/watch?v=7k9isBiDbJA) | Fazt Code | 2026-11 | Independent Spanish-language overview of local emulation. |
| [AWS Just Made AWS Free (No Account Needed) #aws #devtools #devops](https://www.youtube.com/watch?v=mpSbrqX_4n4) | Better Stack | 2026-11 | Short orientation to the emulator, with service support checked against the written guide. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| Configuration and change review | Pin the supported version, reset local state, and preserve logs and assertions for supported operations. Keep a separate review for cloud-specific permissions and capacity. | [Emulator command documentation](https://docs.aws.amazon.com/emulator/latest/userguide/cli-reference.html) |
| CI/CD or operational review | Use the worked example to define the expected result and the evidence required before approving a configuration change. Review the rollback or handoff where applicable. | [Emulator command documentation](https://docs.aws.amazon.com/emulator/latest/userguide/cli-reference.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Security and operational ownership | Use synthetic identities and local test endpoints. Keep the credentials and network access needed by production out of local fixtures. [Emulator setup](https://docs.aws.amazon.com/emulator/latest/userguide/setting-up.html) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Read and map the core concepts | List what the local fixture exercises. |
| 2 | Work through the example | Trace the failed-handoff observation. |
| 3 | Check operational evidence | Write a check for an accidental endpoint override. |

## Start-here bookmarks

- [Official guide](https://docs.aws.amazon.com/emulator/latest/userguide/what-is-service.html) for supported features and workflows.
- [Local coverage and configuration](https://docs.aws.amazon.com/emulator/latest/userguide/getting-started.html) before tracing the worked design.
- [A test unexpectedly tries to use an AWS endpoint](https://docs.aws.amazon.com/emulator/latest/userguide/getting-started.html) for the first diagnostic.
