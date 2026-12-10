# AWS IoT Device Defender

[Internet of Things (IoT)](README.md) · [AWS IoT Core](aws-iot-core.md) · [AWS IoT Device Management](aws-iot-device-management.md) · [Amazon CloudWatch](../management-governance/amazon-cloudwatch.md)

AWS IoT Device Defender helps teams review IoT security settings and operational evidence. Understand Audit findings, learn how Detect applies to eligible existing users, and plan controlled remediation.

Use Audit as the starting point for new designs. The Detect lesson describes the eligibility change and paths for monitoring fleet behavior.

References reviewed December 9, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [Service guide](https://docs.aws.amazon.com/iot-device-defender/latest/devguide/what-is-device-defender.html) | Read the service model and prerequisites. |
| [Service FAQ](https://aws.amazon.com/iot-device-defender/faq/) | Review common use cases and operating constraints. |
| [Pricing](https://aws.amazon.com/iot-device-defender/pricing/) | Check the cost model and billing dimensions. |
| [API reference](https://docs.aws.amazon.com/iot/latest/apireference/Welcome.html) | Review the supported operations and the permissions they require. |
| [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/iot-core.html) | Confirm limits, endpoint scope and Regional availability. |
| [Getting started](https://docs.aws.amazon.com/iot-device-defender/latest/devguide/audit-tutorial.html) | Read the service model and prerequisites. |
| [Detect availability and replacement options](https://docs.aws.amazon.com/iot-device-defender/latest/devguide/dd-detect-availability-change.html) | Detect is in maintenance mode for existing customers. Audit remains available |

## Topic-wise references

| Topic | What to learn | References |
| --- | --- | --- |
| Configuration audits | Review enabled checks, account scope and audit frequency. Trace the reported resource to its owner before making changes. Confirm configuration evidence and exception history separately from runtime behavior. | [Configuration audits](https://docs.aws.amazon.com/iot-device-defender/latest/devguide/device-defender-audit.html) |
| Audit checks and triage | Read the reason and referenced policy or identity. Decide whether it indicates a fleet-wide issue or one deployment, and compare the required production workflow with the permissions it needs. | [Audit checks and triage](https://docs.aws.amazon.com/iot-device-defender/latest/devguide/device-defender-audit-checks.html) |
| Detect and its feature lifecycle | AWS limits Detect onboarding to existing customers. Review the availability notice and verify current monitoring alternatives. For an existing Detect profile, compare behavioral metrics and configured thresholds with a known fleet baseline. | [Detect and its feature lifecycle](https://docs.aws.amazon.com/iot-device-defender/latest/devguide/dd-detect-availability-change.html) |
| Mitigation and exceptions | Give findings a remediation owner and confirm impact before mitigation. Record justified suppressions, approval, expiry and a recheck plan. Scope the roles that can change certificates or device policies. | [Mitigation and exceptions](https://docs.aws.amazon.com/iot-device-defender/latest/devguide/dd-mitigation-actions.html) |

### Review an overbroad policy in a fictional fleet

**Verification** Design exercise.

- **Requirements.** An audit fixture flags a shared device policy with a misplaced MQTT wildcard in a deny statement. Use the finding's [reason code and policy semantics](https://docs.aws.amazon.com/iot-device-defender/latest/devguide/audit-chk-iot-misconfigured-policies.html) to review the pilot's telemetry and maintenance paths on paper.
- **Design.** Identify the attached policy and owners, review all legitimate topics, and design a least-privilege replacement. Use the approved test matrix to confirm normal publishing and rejection of the unrelated path before extending the change.
- **Trade-off.** A broad remediation can disconnect legitimate devices. A scoped canary adds a review step and helps identify required paths. Record the prior approved configuration for recovery.
- **Expected result.** The sample accepts the sensor's own telemetry path, rejects its peer's path, and closes the audit item only after a follow-up review.

| Finding evidence | Pilot check | Decision |
| --- | --- | --- |
| Shared policy contains an MQTT wildcard in an IoT policy deny | Own path publishes and peer path is denied with the candidate policy | Expand to the second group after its normal paths pass the same checks. |
| A legitimate subscription is missing | Device can publish but cannot receive the approved maintenance message | Pause the change and review subscription and receive permissions. |

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| An audit finding still appears after a policy update | Confirm the finding timestamp and policy version attached to the device. Run the documented follow-up review on the affected resource and retain the before-and-after evidence. | [Reference](https://docs.aws.amazon.com/iot-device-defender/latest/devguide/device-defender-troubleshoot.html) |
| Mitigation or suppression lacks a clear owner | Review role permissions, scope, who approved the change and which devices are affected. Keep an explicit recheck date for any suppression. | [Reference](https://docs.aws.amazon.com/iot-device-defender/latest/devguide/audit-finding-suppressions.html) |

## Videos and training

### Foundations

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [How to Get Started with Audit for AWS IoT Device Defender](https://www.youtube.com/watch?v=ydS9Z55ylcU) | Amazon Web Services | 2020-10 | Find the audit checks and see how results are displayed. |

### Topic deep dives

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS re:Invent 2017 - Announcing AWS IoT Device Defender](https://www.youtube.com/watch?v=CO2Tv1jwVd4) | Amazon Web Services | 2017-12 | Use this launch-era session for security concepts. Check current Detect onboarding and Audit documentation before using the demo steps. |

### Architecture and project walkthroughs

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Managing AWS IoT Device Fleets](https://aws.amazon.com/video/watch/d06026b1648/) | Amazon Web Services | 2024-11 | Place security reviews in the broader fleet operations workflow. |

For hands-on concepts around choosing and verifying mitigation, use the [written Audit tutorial](https://docs.aws.amazon.com/iot-device-defender/latest/devguide/audit-tutorial.html) as a reference and apply the steps to the fictional findings above. For current Detect alternatives, use the [availability and migration guide](https://docs.aws.amazon.com/iot-device-defender/latest/devguide/dd-detect-availability-change.html).

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| CloudFormation account audit configuration | Review which checks are enabled in `AuditCheckConfigurations` and what the audit role in `RoleArn` can read. Give mitigation its own approval and permissions. | [AccountAuditConfiguration](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-iot-accountauditconfiguration.html) |
| Device Defender audit commands | Version enabled checks, audit scope and validation rules. Keep change approval and remediation effects reviewable and separate from routine reporting. | [Device Defender audit commands](https://docs.aws.amazon.com/iot-device-defender/latest/devguide/AuditCommands.html) |
| AWS CLI and SDK | Inspect the request and response for `describe-security-profile`. Compare service state and identifiers with those expected in the worked example. | [CLI describe-security-profile](https://docs.aws.amazon.com/cli/latest/reference/iot/describe-security-profile.html) · [Boto3 iot](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/iot.html) |
| CI/CD or operational review | Use this expected result as the acceptance check. The sample accepts the sensor's own telemetry path, rejects its peer's path, and closes the audit item only after a follow-up review. | [AccountAuditConfiguration](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-iot-accountauditconfiguration.html) |

## Security and enterprise architecture

- **AWS IoT Device Defender integration.** Separate read-only findings, action approval and policy changes. Protect device metadata and audit output and assign owners for escalation and rollback. [AWS IoT Device Defender integration](https://docs.aws.amazon.com/iot-device-defender/latest/devguide/dd-integration.html)
- Treat a suppression as an owned exception with a reason and an expiry or review date. Keep evidence that distinguishes a known exception from an untriaged finding. [Audit finding suppressions](https://docs.aws.amazon.com/iot-device-defender/latest/devguide/audit-finding-suppressions.html)

## Study plan

| Step | Study or activity |
| --- | --- |
| 1 | Read the [Audit checks](https://docs.aws.amazon.com/iot-device-defender/latest/devguide/device-defender-audit-checks.html) and watch the [Audit walkthrough](https://www.youtube.com/watch?v=ydS9Z55ylcU). Pick one check and name the configuration evidence it needs. |
| 2 | Work through the [overbroad policy example](#review-an-overbroad-policy-in-a-fictional-fleet). Predict the effect on the pilot's own telemetry path, peer path and maintenance subscription. |
| 3 | Read the [mitigation actions guide](https://docs.aws.amazon.com/iot-device-defender/latest/devguide/dd-mitigation-actions.html). Decide who approves a policy change, how to recover from a device disconnect and what evidence closes the finding. |

## Start-here bookmarks

- [Start with the service guide](https://docs.aws.amazon.com/iot-device-defender/latest/devguide/what-is-device-defender.html) to map the main components.
- [Audit checks and triage](https://docs.aws.amazon.com/iot-device-defender/latest/devguide/device-defender-audit-checks.html) for the first design decisions.
- [Review an overbroad policy in a fictional fleet](#review-an-overbroad-policy-in-a-fictional-fleet) to apply the design to a fixed example.
