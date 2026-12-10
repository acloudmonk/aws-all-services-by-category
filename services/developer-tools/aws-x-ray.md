# AWS X-Ray

[Developer Tools](README.md) · [Amazon CloudWatch](../management-governance/amazon-cloudwatch.md) · [Amazon API Gateway](../serverless/amazon-api-gateway.md)

AWS X-Ray traces requests through distributed applications to help identify errors and latency. Read a trace to find the failing dependency and plan how to move legacy instrumentation to OpenTelemetry. References reviewed December 8, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [Official guide](https://docs.aws.amazon.com/xray/latest/devguide/aws-xray.html) | Review the current feature and setup model. |
| [Official FAQ](https://aws.amazon.com/xray/faqs/) | Check scope, prerequisites, and supported scenarios. |
| [Pricing](https://aws.amazon.com/xray/pricing/) | Check billable use for the intended configuration. |
| [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/xray.html) | Review service limits and availability. |
| [Implementation reference](https://docs.aws.amazon.com/xray/latest/api/Welcome.html) | Review supported operations, command options, and properties. |
| [Getting-started walkthrough](https://docs.aws.amazon.com/xray/latest/devguide/xray-gettingstarted.html) | Read the setup or operation sequence using the fictional inputs. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Trace structure and correlation](https://docs.aws.amazon.com/xray/latest/devguide/xray-concepts.html) | Segments and subsegments describe work and downstream calls in a trace. Compare latency and error evidence without assuming that sampling observes every request. |
| [Instrumentation lifecycle](https://docs.aws.amazon.com/xray/latest/devguide/xray-sdk-daemon-timeline.html) | The X-Ray SDKs and daemon entered maintenance mode on February 25, 2026. Review OpenTelemetry instrumentation and the trace destination as separate choices. |

### Trace a slow fictional checkout

**Design exercise** using fictional inputs.

The browser reports a slow checkout and telemetry includes an API span, worker span, and database dependency span.

Compare timestamps and parent-child relationships and correlate the sample trace with the application logs. Review matching attributes before and after a planned instrumentation change.

Tracing samples illustrate one request path and can omit other traffic. High-cardinality or sensitive payload fields introduce cost and exposure.

The synthetic trace shows the database call consumes most of the request. The learner identifies the next measurement rather than assuming the trace supplies the root cause.

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| A downstream segment is missing | Check trace propagation, instrumented dependencies, sampling and exporter configuration. Compare expected IDs and timestamps with a fictional fixture. | [Reference](https://docs.aws.amazon.com/xray/latest/devguide/xray-concepts.html) |

## Videos and training

Use public recordings as viewing material. Check the current official documentation for supported versions, behavior and interface details.

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS X-Ray Tutorial: Distributed Tracing for Beginners \| AWS Monitoring Series](https://www.youtube.com/watch?v=Ueh7vyXNtog) | CodeLucky | 2025-10 | Distributed tracing and path interpretation. |
| [AWS X-Ray Hands-On Tutorial \| Distributed Tracing \| Deploying a demo app using CloudFormation](https://www.youtube.com/watch?v=kGnp9_xH2Hs) | KnoDAX | 2025-04 | Historical X-Ray walkthrough, with current instrumentation guidance. |
| [.NET Observability: Traces with OpenTelemetry and AWS X-Ray \| Amazon Web Services](https://www.youtube.com/watch?v=hQh12OQQoCQ) | Amazon Web Services | 2024-10 | OpenTelemetry traces flowing to X-Ray. |
| [Sending Traces to AWS X-Ray Using Amazon Q Developer](https://www.youtube.com/watch?v=VqIT4Qabr4o) | AWS Developers | 2024-05 | Related workflow for inspecting a trace configuration. |

Older demos use the X-Ray SDK or daemon. AWS moved those components into maintenance mode in February 2026. Review the [OpenTelemetry migration guide](https://docs.aws.amazon.com/xray/latest/devguide/xray-sdk-migration.html) for current instrumentation.

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| Configuration and change review | Review context propagation, sampling, exporter permissions and field mappings. Compare trace fixtures before moving an instrumentation dependency. | [OpenTelemetry migration](https://docs.aws.amazon.com/xray/latest/devguide/xray-sdk-migration.html) |
| AWS CloudFormation | Review the resource properties and update behavior before applying a change. Compare them with the approved x ray design. | [CloudFormation resource](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-xray-samplingrule.html) |
| Terraform AWS provider | Review sampling rule priority, matching attributes and the expected trace selection for representative requests. | [Terraform xray_sampling_rule](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/xray_sampling_rule) |
| AWS CLI and SDK | Inspect the request and response for `get-sampling-rules`. Compare service state and identifiers with those expected in the worked example. | [CLI get-sampling-rules](https://docs.aws.amazon.com/cli/latest/reference/xray/get-sampling-rules.html) · [Boto3 xray](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/xray.html) |
| CI/CD or operational review | Use the worked example to define the expected result and the evidence required before approving a configuration change. Review the rollback or handoff where applicable. | [OpenTelemetry migration](https://docs.aws.amazon.com/xray/latest/devguide/xray-sdk-migration.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Security and operational ownership | Restrict who can read trace data, minimize request metadata and set retention and sampling ownership. [X-Ray security](https://docs.aws.amazon.com/xray/latest/devguide/security.html) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Read and map the core concepts | Draw the synthetic trace timing. |
| 2 | Work through the example | Separate correlation from proof of the failing component. |
| 3 | Check operational evidence | Identify success criteria for OpenTelemetry migration. |

## Start-here bookmarks

- [Official guide](https://docs.aws.amazon.com/xray/latest/devguide/aws-xray.html) for supported features and workflows.
- [Trace structure and correlation](https://docs.aws.amazon.com/xray/latest/devguide/xray-concepts.html) before tracing the worked design.
- [A downstream segment is missing](https://docs.aws.amazon.com/xray/latest/devguide/xray-concepts.html) for the first diagnostic.
