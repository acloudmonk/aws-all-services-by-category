# AWS SDK for C++

[Developer Tools](README.md) · [Amazon S3](../storage/amazon-s3.md) · [AWS CodeBuild](aws-codebuild.md)

AWS SDK for C++ provides native C++ clients for integrating AWS APIs into applications. Manage the SDK and request lifetime safely in native C++ and design stream ownership and cancellation for an adapter. References reviewed December 8, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [Official guide](https://docs.aws.amazon.com/sdk-for-cpp/v1/developer-guide/welcome.html) | Review the current feature and setup model. |
| [Official product or workflow reference](https://aws.amazon.com/sdk-for-cpp/) | Check scope, prerequisites, and supported scenarios. |
| [Implementation reference](https://docs.aws.amazon.com/sdk-for-cpp/latest/api/) | Review supported operations, command options, and properties. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [SDK lifecycle](https://docs.aws.amazon.com/sdk-for-cpp/v1/developer-guide/basic-use.html) | Initialize the SDK before constructing clients. Finish requests and release clients and their response streams before shutting the SDK down. Review who owns memory and result streams. |
| [Native dependencies](https://docs.aws.amazon.com/sdk-for-cpp/v1/developer-guide/setup-linux.html) | Check toolchain, target architecture, linking, and SDK module dependencies. Pin the build inputs used in the artifact. |

### Read a report in a native worker

**Design exercise** using fictional inputs.

A C++ utility loads a fictional report body for a downstream parser. It runs multiple tasks before exiting.

Wrap one read operation, preserve the response object's lifetime while copying or parsing the stream, and model shutdown after tasks complete. Use an in-memory fake stream.

Native control over lifetimes helps predictable execution and needs explicit cleanup and error handling.

The fixture returns the intended bytes while the response remains alive and records a clear error when the stream is truncated.

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| Image links but fails to load SDK libraries | Check architecture, compiler ABI, runtime dependencies and library search paths. Trace the build and deployed runtime separately. | [Reference](https://docs.aws.amazon.com/sdk-for-cpp/v1/developer-guide/setup-linux.html) |

## Videos and training

Use public recordings as viewing material. Check the current official documentation for supported versions, behavior and interface details.

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS re:Invent 2015 \| (DEV204) Building High-Performance Native Cloud Apps In C++](https://www.youtube.com/watch?v=fm4Aa3Whwos) | Amazon Web Services | 2015-10 | Historical native AWS client and performance patterns. |
| [CppCon 2017: Jonathan Henson “Naivety of Creating Cross-Platform, Modern C++ Libraries...”](https://www.youtube.com/watch?v=JPdohAomZD8) | CppCon | 2017-10 | Related discussion of cross-platform C++ library lifetime and build choices. |
| [✅ Solved - Download & install aws-sdk-cpp on Mac OS (Sonoma, Sequoia, Ventura) via Homebrew / brew](https://www.youtube.com/watch?v=Og6FyHoXXPY) | Appychip | 2025-01 | Independent macOS SDK installation and native toolchain troubleshooting. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| Configuration and change review | Review SDK options, service result types and build linkage for the selected modules. Test ownership and shutdown locally. | [SDK API reference](https://docs.aws.amazon.com/sdk-for-cpp/latest/api/) |
| CI/CD or operational review | Use the worked example to define the expected result and the evidence required before approving a configuration change. Review the rollback or handoff where applicable. | [SDK API reference](https://docs.aws.amazon.com/sdk-for-cpp/latest/api/) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Security and operational ownership | Keep identity external to native binaries and bound timeouts and memory limits. Scope error detail to what can be shared. [SDK developer guide](https://docs.aws.amazon.com/sdk-for-cpp/v1/developer-guide/welcome.html) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Read and map the core concepts | Draw client, request, result stream and shutdown lifetimes. |
| 2 | Work through the example | Choose a build check for a missing shared library. |
| 3 | Check operational evidence | Exercise a mock partial stream. |

## Start-here bookmarks

- [Official guide](https://docs.aws.amazon.com/sdk-for-cpp/v1/developer-guide/welcome.html) for supported features and workflows.
- [SDK lifecycle](https://docs.aws.amazon.com/sdk-for-cpp/v1/developer-guide/basic-use.html) before tracing the worked design.
- [Image links but fails to load SDK libraries](https://docs.aws.amazon.com/sdk-for-cpp/v1/developer-guide/setup-linux.html) for the first diagnostic.
