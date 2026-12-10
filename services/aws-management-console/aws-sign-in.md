# AWS Sign-In

[AWS Management Console category](README.md) · [AWS IAM](../security-identity-compliance/aws-iam.md) · [AWS Management Console](../management-governance/aws-management-console.md) · [AWS CloudTrail](../management-governance/aws-cloudtrail.md)

AWS Sign-In covers how people authenticate to AWS through the applicable browser or developer workflow. Learn to choose the right entry point and distinguish a failed sign-in, missing account assignment, expired session and denied service action. The worked example uses synthetic support cases and local Python.

References reviewed December 9, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [AWS Sign-In User Guide](https://docs.aws.amazon.com/signin/latest/userguide/what-is-sign-in.html) · [User types](https://docs.aws.amazon.com/signin/latest/userguide/user-types-list.html) · [Sign-in URLs](https://docs.aws.amazon.com/signin/latest/userguide/sign-in-urls-defined.html) | Read the service model and prerequisites. |
| [Official sign-in help and common questions](https://docs.aws.amazon.com/signin/latest/userguide/sign-in-general-troubleshooting.html) · [Account sign-in troubleshooting](https://docs.aws.amazon.com/signin/latest/userguide/troubleshooting-sign-in-issues.html) · [AWS Builder Center FAQ](https://builder.aws.com/faq) | Review common use cases and operating constraints. |
| [Sign-In API](https://docs.aws.amazon.com/signin/latest/APIReference/) · [OAuth 2.0 overview](https://docs.aws.amazon.com/signin/latest/userguide/oauth-sign-in-overview.html) · [Regional endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/signin-service.html) | The General Reference lists no increasable AWS Sign-In quotas |
| [AWS pricing](https://aws.amazon.com/pricing/) | For services accessed after authentication. Treat sign-in and the cost of the workloads or services the identity uses as separate questions |

## Topic-wise references

### Match the identity to the entry point

| Identity | Starting point and decision |
| --- | --- |
| AWS account root user | Select root sign-in and use the account email. Protect this identity and reserve it for tasks that require root credentials. [Root sign-in](https://docs.aws.amazon.com/signin/latest/userguide/introduction-to-root-user-sign-in-tutorial.html) · [Root user best practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/root-user-best-practices.html) |
| IAM user | Use the IAM user option and the intended AWS account ID or alias with the assigned username. Confirm the account-specific sign-in URL when provided. [IAM user sign-in](https://docs.aws.amazon.com/signin/latest/userguide/introduction-to-iam-user-sign-in-tutorial.html) |
| IAM Identity Center user | Start from the organization's AWS access portal. After authentication, choose an assigned AWS account and role. An empty account list sends the check to assignments and permission-set provisioning. [AWS access portal](https://docs.aws.amazon.com/signin/latest/userguide/iam-id-center-sign-in-tutorial.html) · [Confirm access portal sign-in](https://docs.aws.amazon.com/singlesignon/latest/userguide/howtosigninprocedure.html) |
| Other federated workforce identity | Start from the organization's identity-provider workflow. Review identity-provider status and role mapping when authentication succeeds but the expected console role is missing. [AWS sign-in user types](https://docs.aws.amazon.com/signin/latest/userguide/user-types-list.html) · [SAML federation](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_providers_saml.html) |
| AWS Builder ID | Use the Builder ID entry point for supported tools or communities. AWS account and workload access require the applicable AWS account or workforce identity. [AWS Builder ID sign-in](https://docs.aws.amazon.com/signin/latest/userguide/sign-in-builder-id.html) |

### Follow the session and the permission decision

- **Authentication and assignment.** Authentication establishes the identity. A workforce user still needs the intended account and permission-set assignment before launching an AWS session. With multiple accounts or roles open, confirm the active account and role before evaluating an access failure. [AWS access portal](https://docs.aws.amazon.com/singlesignon/latest/userguide/howtosignin.html) · [Multiple console sessions](https://docs.aws.amazon.com/awsconsolehelpdocs/latest/gsg/multisession.html)
- **Temporary credentials and expiration.** Browser sessions and CLI profiles each have an identity and a lifecycle. For IAM Identity Center, review the CLI's SSO profile and selected account role. For supported local console-credential workflows, the AWS CLI documents `aws login` and the SDK login credentials provider. Use dedicated workload identities for unattended processes. [CLI SSO setup](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-sso.html) · [CLI login](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-sign-in.html) · [SDK login provider](https://docs.aws.amazon.com/sdkref/latest/guide/feature-login-credentials.html)
- **Authorization.** A successful sign-in can be followed by `AccessDenied` on an AWS service action. Trace the current principal, action and resource, then review the applicable permissions and explicit denies. Changing an MFA device or password will leave that authorization decision unchanged. [IAM policy evaluation](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic.html)
- **Audit evidence.** Use the event source appropriate to the identity and workflow. CloudTrail documents `ConsoleLogin` examples and sign-in event Region behavior. IAM Identity Center has its own sign-in event fields and examples. Correlate by time, account and approved event identifiers. [Console sign-in events](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-event-reference-aws-console-sign-in-events.html) · [IAM Identity Center sign-in events](https://docs.aws.amazon.com/singlesignon/latest/userguide/understanding-sign-in-events.html)

### Triage six fictional access reports

**Verification** Simulated.

- **Requirements.** A support team must send each report to the owner who can verify the earliest observed failure.
- **Design.** Use synthetic facts about the selected entry point, authentication, assignment, session and service response. Evaluate those facts in that order so stale downstream evidence cannot override an earlier failure. When evidence is incomplete, route the case back for more information.
- **Trade-off.** A fixed review order makes triage reproducible. Real workflows may have multiple contributing failures, and the source events can arrive from different systems.
- **Expected result.** Six support reports produce six distinct routes. An unrecognized report receives an evidence-collection route. These invented fields are a support-ticket schema. Consult the audit documentation for the actual event formats.

Save this script locally and run it with Python 3.10 or later. It uses no credentials, external packages or network connection.

```python
from dataclasses import dataclass


@dataclass(frozen=True)
class AccessReport:
    entry_point_matches: bool | None = None
    authentication: str | None = None
    has_account_assignment: bool | None = None
    session: str | None = None
    service_result: str | None = None


def next_check(report):
    if report.entry_point_matches is False:
        return "confirm identity type and sign-in entry point"
    if report.authentication == "mfa_failed":
        return "route to the authorized identity recovery owner"
    if report.authentication == "passed":
        if report.has_account_assignment is False:
            return "check account and permission-set assignment"
        if report.has_account_assignment is True and report.session == "expired":
            return "verify selected profile and renew approved session"
        if (
            report.has_account_assignment is True
            and report.session == "active"
            and report.service_result == "denied"
        ):
            return "inspect the principal, action, resource and policies"
    return "collect sanitized identity, time and event evidence"


reports = {
    "case-01": AccessReport(entry_point_matches=False),
    "case-02": AccessReport(True, "mfa_failed"),
    "case-03": AccessReport(True, "passed", False),
    "case-04": AccessReport(True, "passed", True, "expired", "denied"),
    "case-05": AccessReport(True, "passed", True, "active", "denied"),
    "case-06": AccessReport(True, service_result="denied"),
}
decisions = {case_id: next_check(report) for case_id, report in reports.items()}
assert len(set(decisions.values())) == 6
for case_id, decision in decisions.items():
    print(f"{case_id}: {decision}")
```

```text
case-01: confirm identity type and sign-in entry point
case-02: route to the authorized identity recovery owner
case-03: check account and permission-set assignment
case-04: verify selected profile and renew approved session
case-05: inspect the principal, action, resource and policies
case-06: collect sanitized identity, time and event evidence
```

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| An IAM username is rejected at the sign-in page | Confirm the user selected IAM sign-in and is using the intended account alias or ID. Follow the appropriate support workflow if the entry point is correct. | [Sign-in URL guide](https://docs.aws.amazon.com/signin/latest/userguide/sign-in-urls-defined.html) · [Sign-in troubleshooting](https://docs.aws.amazon.com/signin/latest/userguide/troubleshooting-sign-in-issues.html) |
| The access portal shows no expected account | Check the logged-in identity and assigned account and permission set. Verify permission-set provisioning with the Identity Center administrator. | [Confirm portal access](https://docs.aws.amazon.com/singlesignon/latest/userguide/howtosigninprocedure.html) |
| A CLI command begins failing after initial success | Compare the selected profile, credential provider and session lifetime before investigating service policies. Capture only sanitized diagnostic metadata. | [CLI credential methods](https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-authentication.html) |
| An expected sign-in event is missing | Check the event source, time window and Region for the identity type. For workforce federation, compare the identity provider and IAM Identity Center evidence as applicable. | [Console events](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-event-reference-aws-console-sign-in-events.html) · [Identity Center sign-in event examples](https://docs.aws.amazon.com/singlesignon/latest/userguide/sign-in-events-examples.html) |

## Videos and training

### Sign-in foundations and account recovery

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [How do I sign in to the AWS Management Console?](https://www.youtube.com/watch?v=vv8tWpoB1-M) | Amazon Web Services | 2022-03 | Identify the root, IAM user and workforce entry points. |
| [What do I do if I can’t sign in to my AWS account because my credentials don’t work?](https://www.youtube.com/watch?v=Kng_YHdVO3M) | Amazon Web Services | 2024-01 | Learn which owner handles the different account access cases. Follow current written recovery steps. |
| [How do I reset my AWS root user account MFA device?](https://www.youtube.com/watch?v=FH34fT-2Gh8) | Amazon Web Services | 2024-09 | Identify the official root-account recovery flow and who may use it. Treat console screens as illustrative. |

### Workforce and multi-account sign-in

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS IAM Identity Center Implementation Demonstration [AWS Black Belt]](https://www.youtube.com/watch?v=WuSLTxlAqIw) | Amazon Web Services Japan 公式 | 2026-04 | This Japanese-language demonstration shows how Identity Center configuration relates to the access portal. |
| [AWS IAM Identity Center Explained \| SSO, Permission Sets & Multi-Account Access](https://www.youtube.com/watch?v=_22Exwuw_yQ) | Amitabh Soni | 2026-03 | Follow an independent explanation of permission sets, account assignments and the role a workforce user selects. |

Read the [CLI credential guide](https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-authentication.html) and [Identity Center event examples](https://docs.aws.amazon.com/singlesignon/latest/userguide/sign-in-events-examples.html) for request and audit details beyond the videos.

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| Version account and permission-set assignments through the existing identity pipeline | Review the account target, principal and permission set before generating changes. Use [CloudFormation's AWS::SSO::Assignment resource](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-sso-assignment.html) to locate these relationships in code. Use workload roles for automation and store no login credentials in that pipeline. | [IAM best practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html) |
| Keep local troubleshooting repeatable | Define safe input fields for a support ticket and version synthetic sign-in fixtures. Test how the team distinguishes expired sessions and authorization failures. Document which evidence belongs in the identity provider, CloudTrail or the application log. | [Identity Center CloudTrail logging](https://docs.aws.amazon.com/singlesignon/latest/userguide/logging-using-cloudtrail.html) |
| CI/CD or operational review | Use this expected result as the acceptance check. Six support reports produce six distinct routes. An unrecognized report receives an evidence-collection route. These invented fields are a support-ticket schema. Consult the audit documentation for the actual event formats. | [CloudFormation's AWS::SSO::Assignment resource](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-sso-assignment.html) |

## Security and enterprise architecture

- Use federated workforce access and temporary credentials where appropriate. Reserve root access for a small set of account tasks. Protect recovery channels, use MFA and keep account recovery ownership with authorized account administrators. [IAM best practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html) · [Root user best practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/root-user-best-practices.html)
- Establish a sign-in runbook that records the identity type, account, Region, time and sanitized outcome before escalation. Keep passwords, one-time codes, tokens and browser session material out of screenshots and support records. Review sign-in alerts alongside current assignments so investigators can distinguish an authentication incident from a permission change. [Sign-in troubleshooting](https://docs.aws.amazon.com/signin/latest/userguide/troubleshooting-sign-in-issues.html) · [Console sign-in audit](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-event-reference-aws-console-sign-in-events.html)
- If a security team restricts console access to expected networks, review how Sign-In resource policies and AWS Organizations resource control policies apply to the sign-in flow. Document coverage and how authorized staff recover access before enforcing a restriction. [Console access control](https://docs.aws.amazon.com/signin/latest/userguide/console-access-control.html)

## Study plan

| Step | Study or activity |
| --- | --- |
| 1 | Read [Determine your user type](https://docs.aws.amazon.com/signin/latest/userguide/user-types-list.html). Map each identity to its correct sign-in entry point and expected account context. |
| 2 | Compare [workforce CLI configuration](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-sso.html) with the [CLI console-credential flow](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-sign-in.html). Explain which prompt, profile and session belong to each. |
| 3 | Run the [six-case triage](#triage-six-fictional-access-reports). For each case, identify the first piece of evidence and the owner who can verify it. |

## Start-here bookmarks

- [AWS Sign-In guide](https://docs.aws.amazon.com/signin/latest/userguide/what-is-sign-in.html) for identities and workflows.
- [Sign-in troubleshooting](https://docs.aws.amazon.com/signin/latest/userguide/troubleshooting-sign-in-issues.html) for recovery and escalation.
- [Console sign-in events](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-event-reference-aws-console-sign-in-events.html) for audit examples.
- [Triage six fictional access reports](#triage-six-fictional-access-reports) for the local exercise.
