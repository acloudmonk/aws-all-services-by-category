# Amazon Verified Permissions

[Security, Identity & Compliance](README.md) · [Amazon Cognito](amazon-cognito.md) · [AWS IAM](aws-iam.md)

Amazon Verified Permissions evaluates application authorization requests using Cedar policies. Learn to model principals, actions, resources and context and integrate decisions with application enforcement.

References reviewed December 9, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [Verified Permissions guide](https://docs.aws.amazon.com/verifiedpermissions/latest/userguide/what-is-avp.html) | Trace a request from an application to a policy decision. |
| [FAQ](https://aws.amazon.com/verified-permissions/faqs/) | Review Cedar, identity source integration and supported use cases. |
| [Pricing](https://aws.amazon.com/verified-permissions/pricing/) | Check how authorization requests and other billable operations are charged. |
| [API reference](https://docs.aws.amazon.com/verifiedpermissions/latest/apireference/) | Distinguish runtime authorization from policy store administration. |
| [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/verifiedpermissions.html) | Check store limits, request quotas and Regional endpoints. |

## Topic-wise references

| Topic | What to learn | References |
| --- | --- | --- |
| Policy store and schema | Define application namespaces, action types and entity relations in a schema. Schema validation helps identify unsupported expressions and input expectations. Choose per-tenant or shared stores based on isolation and lifecycle requirements. | [Policy stores](https://docs.aws.amazon.com/verifiedpermissions/latest/userguide/policy-stores.html) |
| Decision and enforcement | The application supplies a validated identity and trusted resource and context attributes. Cedar evaluates matching permits and forbids, with an applicable forbid overriding a permit. The application owns enforcement, including a safe response to errors or unavailable decisions. | [Cedar authorization terminology](https://docs.aws.amazon.com/verifiedpermissions/latest/userguide/terminology.html) |
| Identity sources and entity data | Integrate supported token-based identity sources when applicable. Keep trusted relationships and resource attributes current. Obtain ownership from trusted application data. | [Cognito identity sources](https://docs.aws.amazon.com/verifiedpermissions/latest/userguide/identity-sources-cognito.html) · [Identity sources and tokens](https://docs.aws.amazon.com/verifiedpermissions/latest/userguide/identity-sources.html) |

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

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| Expected allow returns deny | Verify policy store, action namespace, trusted entity data and applicable forbid. | [CLI is-authorized](https://docs.aws.amazon.com/cli/latest/reference/verifiedpermissions/is-authorized.html) |
| Schema validation fails | Match request and policy entity types and context to the current schema. | [CLI put-schema](https://docs.aws.amazon.com/cli/latest/reference/verifiedpermissions/put-schema.html) |
| Decision is correct but API exposes data | Check that every applicable path enforces the result and uses the same resource identity. | [CLI get-policy-store](https://docs.aws.amazon.com/cli/latest/reference/verifiedpermissions/get-policy-store.html) |

## Videos and training

### Foundations

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Amazon Verified Permissions - Policy Model (Primer Series #1) \| Amazon Web Services](https://www.youtube.com/watch?v=xNpcpzq3XPM) | Amazon Web Services | 2024-03 | Trace the policy model and the principal, action, resource and context inputs. |
| [Amazon Verified Permissions: Attribute-Based Access Control with customized Access tokens](https://www.youtube.com/watch?v=DSqm1S8kso0) | Amazon Web Services | 2025-04 | Review attribute-based application decisions. |

### Topic walkthroughs and architecture

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS re:Invent 2024 - Securing 50 million requests per month with AWS-based authorization (DEV318)](https://www.youtube.com/watch?v=QSwp6EJIR04) | AWS Events | 2024-12 | Follow a customer architecture with centralized authorization decisions. |
| [Security Exploration - AWS Verified Permissions](https://www.youtube.com/watch?v=VsZN7lcWFy8) | AppSecEngineer | 2024-01 | Compare a third-party policy walkthrough with current Cedar and service docs. |
| [AWS re:Invent 2024 - Customer insights on application authorization (SEC346)](https://www.youtube.com/watch?v=TOyHpLnLatk) | AWS Events | 2024-12 | Compare authorization patterns across applications. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| AWS CloudFormation | Review schema and validation settings. Treat changing the store used by a caller as a coordinated application change. Version schema, Cedar policies and positive and negative cases. Require tests for missing attributes, tenant boundaries and policy changes. | [CloudFormation policystore](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-verifiedpermissions-policystore.html) |
| Terraform | Check schema ownership and validation mode separately from policy and identity source resources. | [AWS provider verifiedpermissions_policy_store](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/verifiedpermissions_policy_store) |
| AWS CLI and SDK | Review the request inputs and response fields for is authorized. Use synthetic values for any local readback checks. | [CLI is-authorized](https://docs.aws.amazon.com/cli/latest/reference/verifiedpermissions/is-authorized.html) · [Boto3 verifiedpermissions](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/verifiedpermissions.html) |
| CI/CD or operational review | Run Cedar policy checks for an allowed operation, a denied cross-tenant request and a missing attribute. Test response filtering separately in the application. Review latency and error behavior in calling services. The local Boolean fixture expresses an intended outcome without evaluating Cedar. | [Cedar language and tooling](https://docs.cedarpolicy.com/) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Ownership and access | Limit policy-store writers and reviewers separately. Treat identity tokens and entity attributes as sensitive. |
| Design and operational trade-offs | Define denial and error handling, dependency resilience and audit fields without storing raw tokens. |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Sketch trusted principal, action, resource and context fields for a fictional API. | Name the caller, requested operation and authoritative attributes passed to authorization. |
| 2 | Work through [decide access to fictional review records](#decide-access-to-fictional-review-records). | Add an assigned record with missing tenant information and decide how the caller should handle it. |
| 3 | Compare shared and tenant-scoped policy stores and identify which boundary matters most. | State when shared policy administration is acceptable and when a separate policy store would reduce scope. |

## Start-here bookmarks

- [Verified Permissions guide](https://docs.aws.amazon.com/verifiedpermissions/latest/userguide/what-is-avp.html) for the operating model.
- [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/verifiedpermissions.html) for service-specific constraints.
- [Decide access to fictional review records](#decide-access-to-fictional-review-records) for a worked example.
