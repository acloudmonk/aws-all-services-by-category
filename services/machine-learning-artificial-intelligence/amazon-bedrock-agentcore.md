# Amazon Bedrock AgentCore

[Machine Learning & Artificial Intelligence](README.md) · [Amazon Bedrock](amazon-bedrock.md) · [Amazon Nova Act](amazon-nova-act.md) · [AWS Greenlight](aws-greenlight.md) · [AWS Step Functions](../application-integration/aws-step-functions.md)

AgentCore supports running and operating an agent that can call tools, maintain context and produce traces. Start by reviewing where identities, permissions, and tool inputs travel. Design an agent runtime with constrained tools, isolated sessions, and observable decision points. References reviewed December 8, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [User guide](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/what-is-bedrock-agentcore.html) | Read the core service model and supported workflows. |
| [Official FAQ](https://aws.amazon.com/bedrock/agentcore/faqs/) | Check common questions and service scope. |
| [Pricing](https://aws.amazon.com/bedrock/agentcore/pricing/) | Review billing units and related charges. |
| [API reference](https://docs.aws.amazon.com/bedrock-agentcore/latest/APIReference/Welcome.html) | Review request shapes, operations, and configuration settings. |
| [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/bedrock_agentcore.html) | Check regional connectivity and service limits. |
| [Getting started](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/agentcore-get-started-cli.html) | Walk through the first supported workflow. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Runtime and session boundaries](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/runtime-getting-started.html) | Separate request handling, agent invocation and external tool effects. Define session identifiers, deadlines and recovery boundaries before adding live tools. |
| [Gateway and tool contracts](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/gateway.html) | Expose narrow actions with explicit inputs, authentication, response schemas and an owner. Keep authorization checks on the underlying action as well as the gateway. |
| [Memory](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/memory.html) | Choose what session events or reusable facts the agent needs. Scope retrieval to the appropriate identity and document retention and deletion decisions. |
| [Policy and authorization](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/policy.html) | Evaluate which tool invocations a gateway may permit. Verify the identity and request context used in a decision and keep a defined fallback for denied operations. |
| [Observability and evaluations](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/observability.html) | Use traces to separate time spent in runtime, models and tools. Review whether the chosen tool and returned result meet the case expectation. |

### Review a read-only checkout support agent

**Design exercise** using fictional inputs.

A synthetic support agent may look up an order for the currently authenticated team. Updates need a human approval outside the agent workflow. Test two tenants and a timed-out tool.

Give the runtime one typed read tool. Authorize on both tenant and order scope in the backing service. Use a mock runtime trace to record tool selection, authorization outcome, timeout and user-visible result.

A broad tool contract is flexible and harder to review. A narrow schema improves authorization review and can require separate tools for related tasks. Keep the escalation route clear for requests outside the contract.

| Mock request | Expected authorization | Expected user outcome |
| --- | --- | --- |
| Team A reads its own `order-104`. | Allow one read. | Show the fixture status. |
| Team B reads Team A's `order-104`. | Deny at the resource boundary. | Return a generic access message. |
| Team A requests a delivery address update. | No update tool is exposed. | Route to support. |
| Team A reads an allowed order and the backing service times out. | The read passed authorization but did not return. | Show a retriable status without inventing an answer. |

For the mock trace, retain a request ID, tenant alias, tool name, decision, and completion state. Traces contain enough detail to find the failing boundary without storing the order record.

A same-tenant read returns a synthetic status. Cross-tenant reads and updates never retrieve the order. A timeout displays a retryable support message without claiming success.

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| Tool returns a denial | Compare the authenticated principal, gateway policy decision and target permission for the same request. Use the trace to find which boundary denied access. | [AWS guidance](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/gateway.html) |
| Results leak between sessions | Compare tenant and session keys used for runtime invocation and memory lookup. Verify what was written and ensure logs capture identifiers without exposing tool payloads. | [AWS guidance](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/memory.html) |

## Videos and training

Use public recordings as viewing material. Check documentation for current behavior, interface details, and supported options.

Recordings show several releases of AgentCore. Consult the developer guide for supported methods and current integration requirements.

### Foundations

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS re:Invent 2025 - Bridging from POC to production: An intro to Amazon Bedrock AgentCore (AIM2204)](https://www.youtube.com/watch?v=oDjESsByBmM) | AWS Events | 2025-12 | Map proof-of-concept components to operational services. |
| [AWS Bedrock Agentcore - The Complete Beginners Guide \[Full Tutorial\]](https://www.youtube.com/watch?v=y1slHK9R_Vg) | Johnny Chivers | 2026-03 | Review the runtime and gateway concepts from an independent creator. |

### Tools, policy, and memory

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Amazon Bedrock AgentCore Deep dive series: Gateway \| AWS Show and Tell](https://www.youtube.com/watch?v=atWXM5lziY8) | AWS Events | 2025-09 | Trace a tool through the gateway and identify the integration boundary. |
| [Control Agent-to-Tool Interactions with Policy in Amazon Bedrock AgentCore \| AWS Show and Tell](https://www.youtube.com/watch?v=q_9htaugcgI) | AWS Events | 2026-02 | Review where a policy governs agent-to-tool requests. |
| [Amazon Bedrock AgentCore Deep dive series: Memory \| AWS Show and Tell](https://www.youtube.com/watch?v=-N4v6-kJgwA) | AWS Events | 2025-10 | Compare memory types and the operational boundary for stored context. |
| [AgentCore Memory: Episodic Memory & Patterns for Production Agents \| AWS Show and Tell](https://www.youtube.com/watch?v=1EEIGsKIjGA) | AWS Events | 2026-03 | Study episodic memory patterns and what evidence should be retained. |

### Evaluation and observability

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AgentCore Observability: Monitor and Debug AI Agents with OpenTelemetry \| AWS Show and Tell](https://www.youtube.com/watch?v=wWQgawUPr1k) | AWS Events | 2026-02 | Follow an agent trace through OpenTelemetry and review the debugging path. |
| [Amazon Bedrock AgentCore Deep dive series: AgentCore Evaluations \| AWS Show and Tell](https://www.youtube.com/watch?v=i0h7xA8cqYs) | AWS Events | 2026-02 | Define what an evaluation should measure in an agent workflow. |
| [Build Agents That Self-Improve: Evaluations, Insights, and Optimization with Bedrock AgentCore](https://www.youtube.com/watch?v=y0TOKLY-dK4) | AWS Events | 2026-06 | Review how teams use evaluations and trace insights to prioritize changes. |

### Architecture and project walkthroughs

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Building your first production-ready AI agent with Amazon Bedrock AgentCore \| AWS Show & Tell](https://www.youtube.com/watch?v=wzIQDPFQx30) | AWS Events | 2025-08 | Follow an AWS walkthrough that assembles a production-oriented agent. |
| [Build AI Agents on AWS in Under 10 Minutes (Bedrock, Strands, AgentCore)](https://www.youtube.com/watch?v=igsklrIO3fo) | AWS Developers | 2026-07 | Trace a compact path from Strands code to a deployed runtime in the recording. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| AWS CloudFormation | Review the runtime image or code artifact, execution role, gateway and environment configuration as a unit. Add a mocked authorization trace to the release review. | [AgentCore CloudFormation resources](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/AWS_BedrockAgentCore.html) |
| AWS CLI and SDK | Inspect the request and response for `get-agent-runtime`. Compare service state and identifiers with those expected in the worked example. | [CLI get-agent-runtime](https://docs.aws.amazon.com/cli/latest/reference/bedrock-agentcore-control/get-agent-runtime.html) · [Boto3 bedrock-agentcore-control](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/bedrock-agentcore-control.html) |
| CI/CD or operational review | Use the worked example to define the expected result and the evidence required before approving a configuration change. Review the rollback or handoff where applicable. | [AgentCore CloudFormation resources](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/AWS_BedrockAgentCore.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Security and operational ownership | Keep tool identities scoped to one approved operation and apply tenant checks in the system of record. Review permissions, memory retention and failures before adding write-enabled workflows. [AgentCore security](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/security.html) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Read and map the core concepts | Draw the runtime to model to gateway request path. |
| 2 | Work through the example | Write one allowed and two denied tool requests for the fixture. |
| 3 | Check operational evidence | Use a simulated trace to tell a policy denial from a downstream timeout. |

## Start-here bookmarks

- [Overview](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/what-is-bedrock-agentcore.html) for service boundaries and terminology.
- [Runtime and session boundaries](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/runtime-getting-started.html) for the first design decision.
- [Observability and evaluations](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/observability.html) for a workflow or operating concern to review next.
