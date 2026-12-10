# AWS SDK for Ruby

[Developer Tools](README.md) · [Amazon DynamoDB](../databases/amazon-dynamodb.md) · [AWS CodeArtifact](aws-codeartifact.md)

AWS SDK for Ruby provides Ruby libraries for interacting with AWS services. Build a Ruby v3 service adapter with scoped configuration, response stubs and predictable error handling. References reviewed December 8, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [Official guide](https://docs.aws.amazon.com/sdk-for-ruby/v3/developer-guide/welcome.html) | Review the current feature and setup model. |
| [Official product or workflow reference](https://aws.amazon.com/sdk-for-ruby/) | Check scope, prerequisites, and supported scenarios. |
| [Implementation reference](https://docs.aws.amazon.com/sdk-for-ruby/v3/api/) | Review supported operations, command options, and properties. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Service gems and clients](https://docs.aws.amazon.com/sdk-for-ruby/v3/developer-guide/setup-install.html) | Choose service gems and a documented client. Separate process configuration from application behavior and lock dependencies. |
| [Response stubbing](https://docs.aws.amazon.com/sdk-for-ruby/v3/developer-guide/stubbing.html) | Use SDK stubs to model the response or service error the adapter should surface. Keep request inputs and assertions explicit. |

### Render a fictional analytics warning

**Design exercise** using fictional inputs.

A Ruby job reads a status record and receives either an expected document or a synthetic not-found exception.

Use two local stubs. Map the result to the job's warning and success paths and keep unexpected exceptions observable.

Stubbing provides repeatable checks, while integration with a real endpoint has separate retry and access evidence.

The paper and stub design show that a missing record is handled and denied access is escalated separately.

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| A stubbed test succeeds while a worker fails on serialization | Check service gem version, typed result shape, request names and fixture coverage. Add the failing shape as synthetic data. | [Reference](https://docs.aws.amazon.com/sdk-for-ruby/v3/developer-guide/stubbing.html) |

## Videos and training

Use public recordings as viewing material. Check the current official documentation for supported versions, behavior and interface details.

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS re: Invent TLS 304: Getting Productive with the AWS SDK for Ruby](https://www.youtube.com/watch?v=BxrDvBSPdzs) | Amazon Web Services | 2012-12 | Historical Ruby SDK patterns and development workflow. |
| [Diving Into the New AWS SDK for Ruby (TLS305) \| AWS re:Invent 2013](https://www.youtube.com/watch?v=7oyx7dRBwGs) | Amazon Web Services | 2013-11 | Historical introduction to Ruby client design, with current v3 docs for stubbing. |

The historical recordings illustrate client design concepts.

Public video coverage for this workflow is limited. Use the [current Ruby stubbing guide](https://docs.aws.amazon.com/sdk-for-ruby/v3/developer-guide/stubbing.html) for the missing v3 testing walkthrough.

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| Configuration and change review | Review gem selection and service mapping together. Keep environment configuration and fake endpoints explicit. | [Ruby v3 API docs](https://docs.aws.amazon.com/sdk-for-ruby/v3/api/) |
| CI/CD or operational review | Use the worked example to define the expected result and the evidence required before approving a configuration change. Review the rollback or handoff where applicable. | [Ruby v3 API docs](https://docs.aws.amazon.com/sdk-for-ruby/v3/api/) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Security and operational ownership | Use a scoped role and keep data or credentials out of exception logs. Test recovery and observation separately from authorization. [Ruby SDK guide](https://docs.aws.amazon.com/sdk-for-ruby/v3/developer-guide/) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Read and map the core concepts | Write two stub outcomes. |
| 2 | Work through the example | Identify the SDK API shape in the adapter. |
| 3 | Check operational evidence | Explain how denied access differs from a missing record. |

## Start-here bookmarks

- [Official guide](https://docs.aws.amazon.com/sdk-for-ruby/v3/developer-guide/welcome.html) for supported features and workflows.
- [Service gems and clients](https://docs.aws.amazon.com/sdk-for-ruby/v3/developer-guide/setup-install.html) before tracing the worked design.
- [A stubbed test succeeds while a worker fails on serialization](https://docs.aws.amazon.com/sdk-for-ruby/v3/developer-guide/stubbing.html) for the first diagnostic.
