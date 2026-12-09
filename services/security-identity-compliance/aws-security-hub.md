# AWS Security Hub

[Security, Identity & Compliance](README.md) · [Amazon GuardDuty](amazon-guardduty.md) · [Amazon Inspector](amazon-inspector.md) · [AWS Security Incident Response](aws-security-incident-response.md)

AWS Security Hub brings security signals together for prioritization. Security Hub CSPM evaluates supported posture controls. Learn to use exposure and posture workflows while tracking source and scope.

References reviewed December 9, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [Security Hub and Security Hub CSPM guide](https://docs.aws.amazon.com/securityhub/latest/userguide/) | Distinguish Security Hub exposure workflows from Security Hub CSPM controls. |
| [FAQ](https://aws.amazon.com/security-hub/faqs/) | Check product scope and integration with security services. |
| [Security Hub pricing](https://aws.amazon.com/security-hub/pricing/) | Estimate Security Hub charges for the selected deployment. |
| [CSPM pricing](https://aws.amazon.com/security-hub/cspm/pricing/) | Estimate Security Hub CSPM checks and finding-related charges separately. |
| [CLI](https://docs.aws.amazon.com/cli/latest/reference/securityhub/) | Find control, configuration and findings operations. |
| [CSPM controls](https://docs.aws.amazon.com/securityhub/latest/userguide/controls-view-manage.html) | Use the control reference when assessing standards and control evidence. |

## Topic-wise references

| Topic | What to learn | References |
| --- | --- | --- |
| Product scope | Review the current Security Hub experience for correlating and prioritizing security risk and Security Hub CSPM for standards and control assessments. Confirm coverage, prerequisites and pricing for enabled capabilities. | [Security Hub and CSPM](https://docs.aws.amazon.com/securityhub/latest/userguide/what-is-securityhub.html) |
| Findings and posture | Keep source finding, affected resource, workflow state and control status separate. One resource can appear in multiple findings. Validate the actual risk and change evidence before reporting a case as resolved.  · | [Exposure findings](https://docs.aws.amazon.com/securityhub/latest/userguide/exposure-findings.html) · [CSPM finding details](https://docs.aws.amazon.com/securityhub/latest/userguide/securityhub-findings-viewing.html) · [Security Hub CSPM findings](https://docs.aws.amazon.com/securityhub/latest/userguide/securityhub-findings.html) |
| Organization operations | Define delegated administration, member and Region coverage and the owner who resolves an issue. Review required integration and underlying service evidence before assuming the portfolio is complete. | [Internal providers](https://docs.aws.amazon.com/securityhub/latest/userguide/securityhub-internal-providers.html) · [Central configuration for CSPM](https://docs.aws.amazon.com/securityhub/latest/userguide/central-configuration-intro.html) |

### Prioritize a fictional correlated risk

**Verification** Design exercise.

- **Requirements.** A workload has a vulnerability finding and an internet-exposure observation. A separate control is failing in a nonproduction account.
- **Design.** Join by trusted resource and account metadata. Compare affected service, business criticality and source evidence before deciding priority.
- **Trade-off.** Correlation helps focus review. It needs consistent resource identity and should preserve each source record.
- **Expected result.** One production remediation case preserves both source findings. The nonproduction posture gap remains a separate task.

| Observation | First check or decision |
| --- | --- |
| Production workload and related exposure | Track one remediation task and preserve both findings |
| Unrelated nonproduction failed control | Create a separate posture task |
| Automation marks a case resolved but control still fails | Reopen after checking documented evaluation timing and resource scope |

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| A control remains failed after a change | Check control prerequisites, evaluation timing, account and Region, and direct source state. | [CLI describe-standards-controls](https://docs.aws.amazon.com/cli/latest/reference/securityhub/describe-standards-controls.html) |
| A provider finding fails to appear | Verify integration, source enablement, Region and supported finding type. | [Security Hub CSPM findings](https://docs.aws.amazon.com/securityhub/latest/userguide/securityhub-findings.html) |
| Two cases track the same resource | Review case identity and correlation while preserving useful provider findings. | [CLI get-findings](https://docs.aws.amazon.com/cli/latest/reference/securityhub/get-findings.html) |

## Videos and training

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Customizing security posture monitoring in AWS Security Hub \| Amazon Web Services](https://www.youtube.com/watch?v=3osVuhioDtw) | Amazon Web Services | 2024-06 | Follow posture monitoring and control customization. |
| [AWS Security Hub Network Scanning and Impact Analysis for Exposure Findings \| Amazon Web Services](https://www.youtube.com/watch?v=h1Hx8M9QmG0) | Amazon Web Services | 2026-08 | Review exposure evidence and decisions about affected resources. |
| [AWS Security Hub Extended - Overview and Demo \| Amazon Web Services](https://www.youtube.com/watch?v=ysrsXdi9cDY) | Amazon Web Services | 2026-03 | Identify extended capability boundaries and verify availability. |
| [Security Hub Consolidated Control Findings and Consolidated Controls View \| Amazon Web Services](https://www.youtube.com/watch?v=JfOpJo8H_4M) | Amazon Web Services | 2023-12 | Study consolidated control findings in the posture workflow. |

The Security Hub and Security Hub CSPM interfaces have evolved. Use the current guide to interpret the scope of each recording.

### Use-case walkthroughs

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS Security Hub CSPM: Getting Started & Practical Demo](https://www.youtube.com/watch?v=f17l2v5v9g4) | Cybr | Unknown | Follow a CSPM configuration demo. Compare the control and finding workflow with the current Security Hub CSPM interface. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| AWS CloudFormation | For Security Hub CSPM, inspect which standards or controls the central policy enables and which accounts or OUs it targets. Version standards and notification or automation rules with a named reviewer. Use synthetic findings to test routing, closure and exception handling. | [CloudFormation configurationpolicy](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-securityhub-configurationpolicy.html) |
| Terraform | Review centrally managed standards and policy associations as separate changes. | [AWS provider securityhub_configuration_policy](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/securityhub_configuration_policy) |
| AWS CLI and SDK | Review the request inputs and response fields for get findings. Use synthetic values for any local readback checks. | [CLI get-findings](https://docs.aws.amazon.com/cli/latest/reference/securityhub/get-findings.html) · [Boto3 securityhub](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/securityhub.html) |
| CI/CD or operational review | Validate an EventBridge or ticketing mapping against synthetic source and normalized finding histories. Check that updates preserve ownership and closure evidence. Keep source and normalized state traceable in dashboards and ticket integration. | [Security Hub CSPM findings in EventBridge](https://docs.aws.amazon.com/securityhub/latest/userguide/securityhub-cwe-all-findings.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Ownership and access | Limit administration, delegated scopes and finding visibility. Require approved ownership for remediation actions and exceptions. |
| Design and operational trade-offs | Model product and provider cost separately, and review coverage before making compliance claims. |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Distinguish a control result, provider finding and remediation case. | Explain which record represents a control state, a provider’s observation and a remediation decision. |
| 2 | Work through [prioritize a fictional correlated risk](#prioritize-a-fictional-correlated-risk). | Explain how to avoid losing a provider's evidence when correlating findings. |
| 3 | Design a report that makes unknown account or Region coverage visible. | The report distinguishes known healthy coverage from an account or Region that has no recorded coverage. |

## Start-here bookmarks

- [Security Hub and Security Hub CSPM guide](https://docs.aws.amazon.com/securityhub/latest/userguide/) for the operating model.
- [CSPM controls](https://docs.aws.amazon.com/securityhub/latest/userguide/controls-view-manage.html) for service-specific constraints.
- [Prioritize a fictional correlated risk](#prioritize-a-fictional-correlated-risk) for a worked example.
