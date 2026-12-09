# AWS Security Hub

[Security, Identity & Compliance](README.md) · [Amazon GuardDuty](amazon-guardduty.md) · [Amazon Inspector](amazon-inspector.md) · [AWS Security Incident Response](aws-security-incident-response.md)

AWS Security Hub brings security signals together for prioritization. Security Hub CSPM evaluates supported posture controls. Learn to use exposure and posture workflows while tracking source and scope.

References reviewed December 9, 2026.

## Official documentation and service essentials

- [Security Hub and Security Hub CSPM guide](https://docs.aws.amazon.com/securityhub/latest/userguide/)
- [FAQ](https://aws.amazon.com/security-hub/faqs/)
- [Security Hub pricing](https://aws.amazon.com/security-hub/pricing/)
- [CSPM pricing](https://aws.amazon.com/security-hub/cspm/pricing/)
- [CLI](https://docs.aws.amazon.com/cli/latest/reference/securityhub/)
- [CSPM controls](https://docs.aws.amazon.com/securityhub/latest/userguide/controls-view-manage.html)

## Topic-wise references

- **Product scope.** Review the current Security Hub experience for correlating and prioritizing security risk and Security Hub CSPM for standards and control assessments. Confirm coverage, prerequisites and pricing for enabled capabilities.
- **Findings and posture.** Keep source finding, affected resource, workflow state and control status separate. One resource can appear in multiple findings. Validate the actual risk and change evidence before reporting a case as resolved. [Exposure findings](https://docs.aws.amazon.com/securityhub/latest/userguide/exposure-findings.html) · [CSPM finding details](https://docs.aws.amazon.com/securityhub/latest/userguide/securityhub-findings-viewing.html)
- **Organization operations.** Define delegated administration, member and Region coverage and the owner who resolves an issue. Review required integration and underlying service evidence before assuming the portfolio is complete. [Internal providers](https://docs.aws.amazon.com/securityhub/latest/userguide/securityhub-internal-providers.html)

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

| Symptom | Evidence to inspect |
| --- | --- |
| A control remains failed after a change | Check control prerequisites, evaluation timing, account and Region, and direct source state. |
| A provider finding fails to appear | Verify integration, source enablement, Region and supported finding type. |
| Two cases track the same resource | Review case identity and correlation while preserving useful provider findings. |

## Videos and training

- [Customizing security posture monitoring in AWS Security Hub](https://www.youtube.com/watch?v=3osVuhioDtw) · Amazon Web Services. Follow posture monitoring and control customization.
- [AWS Security Hub Network Scanning and Impact Analysis for Exposure Findings](https://www.youtube.com/watch?v=h1Hx8M9QmG0) · Amazon Web Services. Review exposure evidence and decisions about affected resources.
- [AWS Security Hub Extended - Overview and Demo](https://www.youtube.com/watch?v=ysrsXdi9cDY) · Amazon Web Services. Identify extended capability boundaries and verify availability.
- [Security Hub Consolidated Control Findings and Consolidated Controls View](https://www.youtube.com/watch?v=JfOpJo8H_4M) · Amazon Web Services. Study consolidated control findings in the posture workflow.

The Security Hub and Security Hub CSPM interfaces have evolved. Use the current guide to interpret the scope of each recording.

## DevOps and infrastructure as code

- Version standards and notification or automation rules with a named reviewer. Use synthetic findings to test routing, closure and exception handling.
- Keep source and normalized state traceable in dashboards and ticket integration.

## Security and enterprise architecture

- Limit administration, delegated scopes and finding visibility. Require approved ownership for remediation actions and exceptions.
- Model product and provider cost separately, and review coverage before making compliance claims.

## Study plan

1. Distinguish a control result, provider finding and remediation case.
2. Work through [prioritize a fictional correlated risk](#prioritize-a-fictional-correlated-risk). Explain how to avoid losing a provider's evidence when correlating findings.
3. Design a report that makes unknown account or Region coverage visible.

## Start-here bookmarks

- [Security Hub and Security Hub CSPM guide](https://docs.aws.amazon.com/securityhub/latest/userguide/) for the operating model.
- [CSPM controls](https://docs.aws.amazon.com/securityhub/latest/userguide/controls-view-manage.html) for service-specific constraints.
- [Prioritize a fictional correlated risk](#prioritize-a-fictional-correlated-risk) for a worked example.
