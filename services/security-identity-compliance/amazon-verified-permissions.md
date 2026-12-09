# Amazon Verified Permissions

[Security, Identity & Compliance](README.md) · [Amazon Cognito](amazon-cognito.md) · [AWS IAM](aws-iam.md)

Amazon Verified Permissions evaluates application authorization requests using Cedar policies. Learn to model principals, actions, resources and context and integrate decisions with application enforcement.

References reviewed December 9, 2026.

## Official documentation and service essentials

- [Verified Permissions guide](https://docs.aws.amazon.com/verifiedpermissions/latest/userguide/what-is-avp.html)
- [FAQ](https://aws.amazon.com/verified-permissions/faqs/)
- [Pricing](https://aws.amazon.com/verified-permissions/pricing/)
- [API reference](https://docs.aws.amazon.com/verifiedpermissions/latest/apireference/)
- [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/verifiedpermissions.html)

## Topic-wise references

- **Policy store and schema.** Define application namespaces, action types and entity relations in a schema. Schema validation helps identify unsupported expressions and input expectations. Choose per-tenant or shared stores based on isolation and lifecycle requirements.
- **Decision and enforcement.** The application supplies a validated identity and trusted resource and context attributes. Cedar evaluates matching permits and forbids, with an applicable forbid overriding a permit. The application owns enforcement, including a safe response to errors or unavailable decisions.
- **Identity sources and entity data.** Integrate supported token-based identity sources when applicable. Keep trusted relationships and resource attributes current. Obtain ownership from trusted application data. [Cognito identity sources](https://docs.aws.amazon.com/verifiedpermissions/latest/userguide/identity-sources-cognito.html)

### Decide access to fictional review records

**Verification** Simulated.

- **Requirements.** Reviewers may read assigned records in their tenant. Records under a hold are unavailable to ordinary reviewers.
- **Design.** Evaluate tenant, assignment and hold for three synthetic cases. Enforce the resulting decision at the application boundary.
- **Trade-off.** A central policy lets teams test authorization consistently. It adds policy, schema and request availability dependencies.
- **Expected result.** Exactly one case is allowed. Cross-tenant and held records are denied.

Run the following example locally with Python 3 and the standard library.

```python
def decision(same_tenant, assigned, hold):
    return same_tenant and assigned and not hold


cases = [(True, True, False), (False, True, False), (True, True, True)]
results = [decision(*case) for case in cases]
assert results == [True, False, False]
print("Decisions:", ", ".join("allow" if value else "deny" for value in results))
```

```text
Decisions: allow, deny, deny
```

## Development and troubleshooting tools

| Symptom | Evidence to inspect |
| --- | --- |
| Expected allow returns deny | Verify policy store, action namespace, trusted entity data and applicable forbid. |
| Schema validation fails | Match request and policy entity types and context to the current schema. |
| Decision is correct but API exposes data | Check that every applicable path enforces the result and uses the same resource identity. |

## Videos and training

### Foundations

- [Amazon Verified Permissions - Policy Model (Primer Series #1)](https://www.youtube.com/watch?v=xNpcpzq3XPM) · Amazon Web Services. Trace the policy model and the principal, action, resource and context inputs.
- [Amazon Verified Permissions: Attribute-Based Access Control with customized Access tokens](https://www.youtube.com/watch?v=DSqm1S8kso0) · Amazon Web Services. Review attribute-based application decisions.

### Topic walkthroughs and architecture

- [AWS re:Invent 2024 - Securing 50 million requests per month with AWS-based authorization (DEV318)](https://www.youtube.com/watch?v=QSwp6EJIR04) · AWS Events. Follow a customer architecture with centralized authorization decisions.
- [Security Exploration - AWS Verified Permissions](https://www.youtube.com/watch?v=VsZN7lcWFy8) · AppSecEngineer. Compare a third-party policy walkthrough with current Cedar and service docs.
- [AWS re:Invent 2024 - Customer insights on application authorization (SEC346)](https://www.youtube.com/watch?v=TOyHpLnLatk) · AWS Events. Compare authorization patterns across applications.

## DevOps and infrastructure as code

- Version schema, Cedar policies and positive and negative cases. Require tests for missing attributes, tenant boundaries and policy changes.
- Review latency and error behavior in calling services. The local Boolean fixture expresses an intended outcome without evaluating Cedar.

## Security and enterprise architecture

- Limit policy-store writers and reviewers separately. Treat identity tokens and entity attributes as sensitive.
- Define denial and error handling, dependency resilience and audit fields without storing raw tokens.

## Study plan

1. Sketch trusted principal, action, resource and context fields for a fictional API.
2. Work through [decide access to fictional review records](#decide-access-to-fictional-review-records). Add an assigned record with missing tenant information and decide how the caller should handle it.
3. Compare shared and tenant-scoped policy stores and identify which boundary matters most.

## Start-here bookmarks

- [Verified Permissions guide](https://docs.aws.amazon.com/verifiedpermissions/latest/userguide/what-is-avp.html) for the operating model.
- [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/verifiedpermissions.html) for service-specific constraints.
- [Decide access to fictional review records](#decide-access-to-fictional-review-records) for a worked example.
