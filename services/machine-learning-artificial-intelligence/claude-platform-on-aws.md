# Claude Platform on AWS

[Machine Learning & Artificial Intelligence](README.md) · [Amazon Bedrock](amazon-bedrock.md) · [Amazon Bedrock AgentCore](amazon-bedrock-agentcore.md)

Claude Platform on AWS gives AWS customers a route to Anthropic's native Claude platform and billing integration. Compare it with Bedrock by interface and operational ownership. Choose the Claude Platform on AWS integration or a Bedrock path based on API contract, ownership and billing needs. References reviewed December 8, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [User guide](https://docs.aws.amazon.com/claude-platform/latest/userguide/welcome.html) | Read the core service model and supported workflows. |
| [Claude Platform on AWS product overview](https://aws.amazon.com/claude-platform/) | Check features, scope, and access conditions. |
| [Billing](https://docs.aws.amazon.com/claude-platform/latest/userguide/billing.html) | Review AWS billing and usage with Claude Platform. |
| [How to make API requests](https://docs.aws.amazon.com/claude-platform/latest/userguide/making-requests.html) | Review the Claude request path and environment configuration. |
| [Claude Console](https://docs.aws.amazon.com/claude-platform/latest/userguide/console.html) | Review which operational tasks use the linked console. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Platform and Bedrock integration choices](https://docs.aws.amazon.com/claude-platform/latest/userguide/cpa-vs-bedrock.html) | Compare programming interfaces, console workflows, operational ownership and supported features. A model family name can be shared across services with different integration boundaries. |
| [Authentication and billing](https://docs.aws.amazon.com/claude-platform/latest/userguide/authentication.html) | Review the supported authentication options, AWS account association, service boundary and how charges are reported before adopting a production path. |
| [Feature support](https://docs.aws.amazon.com/claude-platform/latest/userguide/feature-support.html) | Review feature parity and availability explicitly before assuming the same functionality as another Claude API path. |

### Choose an integration for a fictional text assistant

**Design exercise** using fictional inputs.

An application currently expects the Claude API request shape. Finance wants AWS billing, and the engineering team wants to minimize interface changes while preserving review requirements.

Compare the documented Claude Platform on AWS interface with a Bedrock option. Map identity, test data, who supports each boundary and which logs and billing records would need review.

API compatibility can reduce migration work. An alternate AWS-native integration can better fit a different control model and requires testing request and feature compatibility.

The mock comparison should record the interface, authentication, billing owner, and feature availability for each option. Record which support channel handles each failure as part of the deployment decision.

The team chooses the path that matches its fictional request contract and records a fallback case for unsupported capabilities. No real request or account setup is needed.

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| Mock client returns an unexpected API error | Verify which interface, account context and authentication scheme the client expects. Compare the intended request shape with its approved configuration before changing access. | [AWS guidance](https://docs.aws.amazon.com/claude-platform/latest/userguide/making-requests.html) |

## Videos and training

Use public recordings as viewing material. Check documentation for current behavior, interface details, and supported options.

### Foundations

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Plataforma de Claude en AWS \| Anthropic ya está disponible en la nube!](https://www.youtube.com/watch?v=e2oFSNfOxZ4) | Joan Amengual | 2026-05 | Review the Claude Platform launch and its distinction from a model-only integration in this Spanish-language overview. |

### Topic deep dives

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Claude Platform on AWS Just Went GA — Here's What's Different from Bedrock](https://www.youtube.com/watch?v=SR-9x5jyi2s) | Prism Labs | 2026-05 | Compare the two AWS-facing options and verify the details against the official comparison. |

### Architecture and project walkthroughs

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AI with Claude on AWS: From code to orchestration](https://www.youtube.com/watch?v=5YHIrTYxM3w) | Claude | 2026-05 | Use the related Anthropic talk to understand application orchestration on AWS. Use the platform guide for its specific billing and authentication. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| Configuration and change review | Version an adapter contract with sample request and response shapes. Separate environment configuration and secrets and review timeouts, version changes and billing ownership. | [Claude Platform request guide](https://docs.aws.amazon.com/claude-platform/latest/userguide/making-requests.html) |
| CI/CD or operational review | Use the worked example to define the expected result and the evidence required before approving a configuration change. Review the rollback or handoff where applicable. | [Claude Platform request guide](https://docs.aws.amazon.com/claude-platform/latest/userguide/making-requests.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Security and operational ownership | Assign owners for identity, authorized usage, billing review and provider support. Limit what goes into prompts and shared diagnostic output. [Claude Platform authentication](https://docs.aws.amazon.com/claude-platform/latest/userguide/authentication.html) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Read and map the core concepts | Compare Claude Platform and Bedrock at the interface boundary. |
| 2 | Work through the example | Trace a mock request and its expected owner. |
| 3 | Check operational evidence | Audit one authentication and billing decision before rollout. |

## Start-here bookmarks

- [Overview](https://docs.aws.amazon.com/claude-platform/latest/userguide/welcome.html) for service boundaries and terminology.
- [Platform and Bedrock integration choices](https://docs.aws.amazon.com/claude-platform/latest/userguide/cpa-vs-bedrock.html) for the first design decision.
- [Feature support](https://docs.aws.amazon.com/claude-platform/latest/userguide/feature-support.html) for a workflow or operating concern to review next.
