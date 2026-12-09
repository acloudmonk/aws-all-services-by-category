# AWS Security Token Service (STS)

[Security, Identity & Compliance](README.md) · [AWS IAM](aws-iam.md) · [AWS IAM Identity Center](aws-iam-identity-center.md) · [AWS Sign-In](../aws-management-console/aws-sign-in.md)

AWS STS issues temporary security credentials for supported roles and federated sessions. Learn what trust allows the session to exist, what permissions it receives and how to recognize credential or authorization failures.

References reviewed December 9, 2026.

## Official documentation and service essentials

- [Temporary credentials guide](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_temp.html)
- [IAM and STS FAQ](https://aws.amazon.com/iam/faqs/)
- [API AssumeRole](https://docs.aws.amazon.com/STS/latest/APIReference/API_AssumeRole.html)
- [STS endpoints](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_temp_region-endpoints.html)
- [IAM and STS quotas](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_iam-quotas.html)

## Topic-wise references

- **Trust and caller authorization.** A role trust policy specifies eligible principals and conditions. Review the caller's applicable authorization and the trust policy together, especially across account boundaries. A completed session still needs authorization for the requested resource.
- **Temporary credential lifecycle.** An issued session includes an access key, secret and session token with expiration. Prefer SDK credential providers that refresh and scope sessions. Compare duration, role chaining and endpoint behavior against the API and Regional guidance. [STS Regional guidance](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_temp_region-endpoints.html)
- **Session limits.** Session policies restrict the role's identity permissions. Maintain role permissions, any session restrictions and external policy boundaries as separate inputs. For a downstream error, confirm the caller identity and then check the actual action and resource.

### Reason about an approved role session

**Verification** Simulated.

- **Requirements.** A fictional reporting role can read and list. Its session policy allows read only. Trust permits the designated source.
- **Design.** Treat the role and session permission sets as an intersection for this simplified identity-policy case.
- **Trade-off.** This model omits explicit denies, resource policies and other boundaries. Use IAM evaluation documentation for real policy reasoning.
- **Expected result.** Read survives the intersection and list does not. No session is created for an untrusted source.

Run the following example locally with Python 3 and the standard library.

```python
def allowed_actions(trusted, role_actions, session_actions):
    if not trusted:
        return set()
    return role_actions & session_actions

role = {"read", "list"}
session = {"read"}
trusted = allowed_actions(True, role, session)
untrusted = allowed_actions(False, role, session)
assert trusted == {"read"} and not untrusted
print("Trusted source session:", ", ".join(sorted(trusted)))
print("Untrusted source:", "no session")
```

```text
Trusted source session: read
Untrusted source: no session
```

## Development and troubleshooting tools

| Symptom | Evidence to inspect |
| --- | --- |
| AssumeRole is denied | Check caller identity, role trust, applicable source authorization and conditions. |
| AWS request fails after successful assumption | Confirm credential expiration and session token handling, then check resource-level permissions. |
| Session duration differs from request | Review operation limits, configured maximum duration and role chaining. |

## Videos and training

- [How to assume a role with AWS Security Token Service (STS)](https://www.youtube.com/watch?v=dqF4VJCska4) · cloudopian. Trace the AWS role-assumption workflow.
- [How can I use the AWS CLI to make AssumeRole calls and store temporary user credentials?](https://www.youtube.com/watch?v=-MA1N_IV0AQ) · Amazon Web Services. Inspect the request and session lifecycle without saving credentials in learning artifacts.
- [How do I access resources in another AWS account using AWS IAM?](https://www.youtube.com/watch?v=0Wo5pH5zibk) · Amazon Web Services. Trace a cross-account role and resource path.
- [AWS STS Deep Dive: AssumeRole and Cross-Account Patterns](https://www.youtube.com/watch?v=b-R40XGKrF4) · Cloud Explainers. Compare independent cross-account and trust diagrams.

## DevOps and infrastructure as code

- Use credential providers and role configuration instead of embedding credentials. Version the expected principal, session lifetime and role scope.
- Use a synthetic identity and permission fixture in policy review. Record role and session identifiers in sanitized operational evidence.

## Security and enterprise architecture

- Limit trusted principals and require applicable conditions. Scope session duration and restrict creation to the intended context.
- Audit role assumption and downstream actions separately. Check request quotas and Regional endpoint behavior when designing high-availability credential refresh.
- Temporary credentials and endpoint behavior are tracked through IAM's public documentation. Model charges for the services the session uses.

## Study plan

1. Draw caller, trust, role session and downstream resource.
2. Work through [reason about an approved role session](#reason-about-an-approved-role-session). Explain which permission boundary each failure belongs to.
3. Review endpoint and quota documents for the chosen operating region.

## Start-here bookmarks

- [Temporary credentials guide](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_temp.html) for the operating model.
- [IAM and STS quotas](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_iam-quotas.html) for service-specific constraints.
- [Reason about an approved role session](#reason-about-an-approved-role-session) for a worked example.
