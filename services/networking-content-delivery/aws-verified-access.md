# AWS Verified Access

[Networking & Content Delivery](README.md) · [Amazon VPC](amazon-vpc.md) · [AWS VPN](aws-vpn.md) · [AWS IAM](../security-identity-compliance/aws-iam.md)

AWS Verified Access evaluates user identity and device context before allowing access to protected applications. Learn to trace the trust provider, group and endpoint policy, and validate the backend network path separately.

References reviewed December 9, 2026.

## Official documentation and service essentials

- [User Guide](https://docs.aws.amazon.com/verified-access/latest/ug/what-is-verified-access.html) · [Product overview and use cases](https://aws.amazon.com/verified-access/) · [Pricing](https://aws.amazon.com/verified-access/pricing/)
- [How Verified Access works](https://docs.aws.amazon.com/verified-access/latest/ug/how-it-works.html) · [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/verified-access-service.html) · [EC2 Verified Access actions](https://docs.aws.amazon.com/AWSEC2/latest/APIReference/API_CreateVerifiedAccessEndpoint.html)
- [Verified Access policies](https://docs.aws.amazon.com/verified-access/latest/ug/auth-policies.html)

## Topic-wise references

- **Trust and policy evaluation.** A trust provider supplies identity or device attributes. A Verified Access instance connects trust sources to groups and application endpoints. Group and endpoint policies control access for their scope. Confirm claim names, issuer and available trust context before changing authorization. [How it works](https://docs.aws.amazon.com/verified-access/latest/ug/how-it-works.html) · [Policies](https://docs.aws.amazon.com/verified-access/latest/ug/auth-policies.html)
- **Endpoint types and protocols.** Choose the supported endpoint and client path for the actual application. Check requirements separately for HTTP and supported non-HTTP connectivity. Review DNS, certificate and client requirements before migration. [Verified Access User Guide](https://docs.aws.amazon.com/verified-access/latest/ug/what-is-verified-access.html)
- **Health remains separate from identity.** A rejected policy, missing session context and unavailable backend have different evidence. Keep access-policy decisions, endpoint access logs and load balancer or application health separate. [How Verified Access works](https://docs.aws.amazon.com/verified-access/latest/ug/how-it-works.html)

### Explain a fictional application access decision

**Verification** Simulated.

- **Requirements.** Allow only Finance group members using managed devices to reach a payroll reporting application. Track cases where the backend is unavailable after authorization.
- **Design.** Model the normalized identity and device claims and check application health separately. The script evaluates invented booleans and is not a Cedar interpreter.
- **Trade-off.** A strict posture requirement protects the application. Teams need an explicit workflow for device enrollment, missing context and backend outages.
- **Expected result.** One healthy and authorized case proceeds. A missing device claim and incorrect group fail the simulated policy. A backend error is surfaced independently.

Save the example locally and run it with Python 3. It uses synthetic inputs and the standard library without network access.

```python
cases = {
    "finance-managed": (True, True, True),
    "finance-unknown": (True, None, True),
    "other-managed": (False, True, True),
    "finance-backend-down": (True, True, False),
}


def decide(finance_member, managed_device, backend_healthy):
    if not (finance_member and managed_device is True):
        return "policy denies"
    if not backend_healthy:
        return "authorized, backend unavailable"
    return "access proceeds"


outcomes = {case: decide(*facts) for case, facts in cases.items()}
assert list(outcomes.values()) == [
    "access proceeds", "policy denies", "policy denies", "authorized, backend unavailable",
]
for case, outcome in outcomes.items():
    print(f"{case}: {outcome}")
```

```text
finance-managed: access proceeds
finance-unknown: policy denies
other-managed: policy denies
finance-backend-down: authorized, backend unavailable
```

## Development and troubleshooting tools

| Symptom | Evidence to inspect |
| --- | --- |
| A legitimate user is denied after sign-in | Inspect available identity and device context and review group and endpoint policy conditions. [Policies](https://docs.aws.amazon.com/verified-access/latest/ug/auth-policies.html) |
| Authorization succeeds yet the app fails to load | Confirm backend health, listener or port, subnet and security group path. [How it works](https://docs.aws.amazon.com/verified-access/latest/ug/how-it-works.html) |
| One device class fails | Confirm device trust provider setup and expected client path for the protocol. [User Guide](https://docs.aws.amazon.com/verified-access/latest/ug/what-is-verified-access.html) |

## Videos and training

- [AWS re:Inforce 2023 - Setting up AWS Verified Access (NIS223)](https://www.youtube.com/watch?v=GaDqIZ5bQBc) · AWS Events. Trace initial setup and the application endpoint request path.
- [AWS Verified Access - How To Use Policy Assistant To Write Access Policies](https://www.youtube.com/watch?v=WhW3o170IEA) · Amazon Web Services. Inspect how policy conditions relate to trust context.
- [Scaling AWS Verified Access With AWS Resource Access Manager](https://www.youtube.com/watch?v=7XRinQLaKDY) · Amazon Web Services. Review a shared deployment and operational ownership.
- [AWS Verified Access now Supports connectivity over Non-HTTP(S) Protocols: Overview & Demo](https://www.youtube.com/watch?v=oxxFoZtFp_k) · Amazon Web Services. Compare non-HTTP and browser access flows.
- [Secure access to apps with Zero Trust and AWS WAF using AWS Verified Access](https://www.youtube.com/watch?v=cPoNAG8bCmA) · Amazon Web Services. Trace which controls Verified Access and AWS WAF each apply.

Use [current policies](https://docs.aws.amazon.com/verified-access/latest/ug/auth-policies.html) for exact trust context and policy examples. Video interfaces can change.

## DevOps and infrastructure as code

- Version policy text, trust provider references and endpoint configuration. Review expected denial cases and missing claims with fixtures before enabling a policy. [CloudFormation VerifiedAccessGroup](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-ec2-verifiedaccessgroup.html)
- Test access and backend health separately. Keep a change record for trust provider updates and a restore plan for policy regressions.

## Security and enterprise architecture

- Limit operator access to trust providers and policies. Minimize identity claims retained in logs and ensure log reviewers can distinguish policy denials from downstream failures.
- Maintain an approved recovery path for critical applications, and review current endpoint and data processing pricing. [Verified Access pricing](https://aws.amazon.com/verified-access/pricing/)

## Study plan

1. Map a trusted identity to an application endpoint using [How Verified Access works](https://docs.aws.amazon.com/verified-access/latest/ug/how-it-works.html).
2. Run the [access decision model](#explain-a-fictional-application-access-decision) and explain why missing posture and backend failures need different owners.
3. Compare per-application access requirements with a [Client VPN access design](aws-vpn.md).

## Start-here bookmarks

- [How Verified Access works](https://docs.aws.amazon.com/verified-access/latest/ug/how-it-works.html) for components.
- [Authorization policies](https://docs.aws.amazon.com/verified-access/latest/ug/auth-policies.html) for trust context.
- [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/verified-access-service.html) for constraints.
