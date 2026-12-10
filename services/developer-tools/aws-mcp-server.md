# AWS MCP Server

[Developer Tools](README.md) · [Agent Toolkit for AWS](agent-toolkit-for-aws.md) · [AWS IAM](../security-identity-compliance/aws-iam.md)

AWS MCP Server connects MCP-compatible agents to AWS documentation and supported AWS tools. Choose between evidence retrieval and permissioned AWS operations, and review what identity and controls a tool request would use. References reviewed December 8, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [Official guide](https://docs.aws.amazon.com/agent-toolkit/latest/userguide/mcp-server.html) | Review the current feature and setup model. |
| [Official product or workflow reference](https://docs.aws.amazon.com/agent-toolkit/latest/userguide/getting-started-aws-mcp-server.html) | Check scope, prerequisites, and supported scenarios. |
| [Implementation reference](https://docs.aws.amazon.com/aws-mcp/latest/userguide/understanding-mcp-server-tools.html) | Review supported operations, command options, and properties. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Tool discovery and scope](https://docs.aws.amazon.com/aws-mcp/latest/userguide/understanding-mcp-server-tools.html) | Inspect the tool's operation, parameters and access path. Limit a documentation review to the capabilities needed to cite public sources. |
| [Caller and approvals](https://docs.aws.amazon.com/agent-toolkit/latest/userguide/getting-started-aws-mcp-server.html) | Determine which identity an AWS-connected client uses, which policy permits the action, and which changes need a human review. |

### Review a proposed access change offline

**Design exercise** using fictional inputs.

A fictional coding agent suggests modifying a worker's queue policy to fix a denial. The task is to inspect the proposal.

Give the agent the synthetic role, queue owner and error. Use official resource-policy documentation to compare the required actions. A human reviews the proposed policy through the repo workflow.

Connected tools can give current state and need explicit authorization. Reading fixtures is enough to review the effect of the proposed change here.

The exercise produces the intended permission diff, shows the principal and actions affected, and leaves the AWS account untouched.

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| A tool suggests a broader change than intended | Review the requested tool, arguments and identity before approving anything. Compare with the actual user task and official authorization reference. | [Reference](https://docs.aws.amazon.com/aws-mcp/latest/userguide/understanding-mcp-server-tools.html) |

## Videos and training

Use public recordings as viewing material. Check the current official documentation for supported versions, behavior and interface details.

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS MCP server \| Serverless Office Hours](https://www.youtube.com/watch?v=foYaB6_hd8w) | AWS Events | 2026-03 | Official AWS MCP Server overview and tool access. |
| [Introducing Agent Toolkit for AWS](https://www.youtube.com/watch?v=d1GHVtEFy2A) | AWS Developers | 2026-05 | Related Agent Toolkit introduction and where tools fit. |

Public video coverage for this workflow is limited. Use the [AWS MCP tools reference](https://docs.aws.amazon.com/aws-mcp/latest/userguide/understanding-mcp-server-tools.html) for tool-specific behavior and permission boundaries.

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| Configuration and change review | Review available tools and configuration permissions by client. Keep the scenario confined to synthetic inputs and separate review from execution. | [AWS MCP setup](https://docs.aws.amazon.com/agent-toolkit/latest/userguide/getting-started-aws-mcp-server.html) |
| CI/CD or operational review | Use the worked example to define the expected result and the evidence required before approving a configuration change. Review the rollback or handoff where applicable. | [AWS MCP setup](https://docs.aws.amazon.com/agent-toolkit/latest/userguide/getting-started-aws-mcp-server.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Security and operational ownership | Document which identities, data and operations the client may use. Keep authorization explicit and avoid putting secrets in requests, tool outputs or logs. [Agent Toolkit documentation](https://docs.aws.amazon.com/agent-toolkit/latest/userguide/) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Read and map the core concepts | Classify three possible tools by what they can access. |
| 2 | Work through the example | Trace a hypothetical tool identity to its allowed action. |
| 3 | Check operational evidence | Review a synthetic permission diff without any execution. |

## Start-here bookmarks

- [Official guide](https://docs.aws.amazon.com/agent-toolkit/latest/userguide/mcp-server.html) for supported features and workflows.
- [Tool discovery and scope](https://docs.aws.amazon.com/aws-mcp/latest/userguide/understanding-mcp-server-tools.html) before tracing the worked design.
- [A tool suggests a broader change than intended](https://docs.aws.amazon.com/aws-mcp/latest/userguide/understanding-mcp-server-tools.html) for the first diagnostic.
