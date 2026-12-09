# Amazon Cognito

[Security, Identity & Compliance](README.md) · [Amazon Verified Permissions](amazon-verified-permissions.md) · [AWS STS](aws-security-token-service.md) · [AWS IAM](aws-iam.md) · [Amazon API Gateway](../serverless/amazon-api-gateway.md)

Amazon Cognito provides application sign-in and identity federation. Trace where tokens originate, which component validates them, and when a client needs scoped AWS credentials. The worked example follows a browser customer from sign-in to an invoice authorization decision.

References reviewed December 9, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [Cognito Developer Guide](https://docs.aws.amazon.com/cognito/latest/developerguide/what-is-amazon-cognito.html) · [FAQ](https://aws.amazon.com/cognito/faqs/) | Compare user pools and identity pools and check service prerequisites. |
| [User-pool authentication](https://docs.aws.amazon.com/cognito/latest/developerguide/authentication.html) · [Managed login and endpoints](https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-userpools-server-contract-reference.html) | Trace the browser sign-in, callback and token exchange. |
| [Pricing](https://aws.amazon.com/cognito/pricing/) | Check feature plans and price the applicable user and machine-to-machine activity. |
| [User pool CLI](https://docs.aws.amazon.com/cli/latest/reference/cognito-idp/) · [Identity pool CLI](https://docs.aws.amazon.com/cli/latest/reference/cognito-identity/) | Find the operation for the correct pool type. |
| [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/cognito.html) · [Cognito quota categories](https://docs.aws.amazon.com/cognito/latest/developerguide/quotas.html) | Verify Regional availability and capacity before setting traffic assumptions. |

## Topic-wise references

### Identity, token and resource boundaries

| Topic | What to learn | References |
| --- | --- | --- |
| User pool and app client | A user pool authenticates users and issues tokens. Use an app client appropriate to the application. For a public browser client, keep client secrets out of the application and use the authorization code flow with PKCE when applicable. Review callback and logout URLs with session handling. | [User pool app clients](https://docs.aws.amazon.com/cognito/latest/developerguide/user-pool-settings-client-apps.html) · [PKCE](https://docs.aws.amazon.com/cognito/latest/developerguide/using-pkce-in-authorization-code.html) |
| API and token validation | Use a maintained JWT verifier or an authorizer suited to the API type. Check signature, issuer, expiration, token use and appropriate client or audience. Require the expected scope for the operation. | [Cognito JWT verification](https://docs.aws.amazon.com/cognito/latest/developerguide/amazon-cognito-user-pools-using-tokens-verifying-a-jwt.html) · [HTTP API JWT authorizers](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-jwt-authorizer.html) |
| Identity pool and temporary AWS credentials | An identity pool can exchange supported identity-provider evidence for temporary AWS credentials. Review the selected IAM role and resource policy when granting client access. The invoice application can call its API using an access token and keep AWS calls in the backend. | [Identity pool authentication flow](https://docs.aws.amazon.com/cognito/latest/developerguide/authentication-flow.html) |
| Ownership and tenant isolation | A valid token and required scope allow further authorization checks. Obtain the invoice owner and tenant from trusted application data. Apply this check in the API or through a policy decision service when appropriate. | [Cognito and Verified Permissions](https://docs.aws.amazon.com/cognito/latest/developerguide/amazon-cognito-authorization-with-avp.html) · [Multi-tenancy best practices](https://docs.aws.amazon.com/cognito/latest/developerguide/bp_user-pool-based-multi-tenancy.html) |
| Service-to-service access | Use a separate confidential client and appropriate custom scopes for a supported client-credentials flow. Review credentials, token caching, request volume and ownership for machine clients. | [Scopes, M2M and resource servers](https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-pools-define-resource-servers.html) |

### Trace a fictional customer sign-in

**Verification** Design exercise.

- **Requirements.** A browser app reads only the signed-in customer's invoices. Its user-facing client needs no AWS credentials.
- **Design.** Use a user pool with a public app client. The API validates the access token and required scope, then compares the authenticated subject with the invoice owner from trusted application data.
- **Trade-off.** An application API owns the access decision and needs consistent token and ownership checks on each invoice route.
- **Expected result.** A current token with the right scope and owner permits a read. Expired, underscoped and cross-customer requests fail their respective checks.

| Evidence | Earliest decision boundary | Expected outcome |
| --- | --- | --- |
| Redirect URI differs from registration | App client configuration | Sign-in flow fails before the API request |
| Access token expired | API authentication | Reject the request |
| Token current and missing the invoice read scope | API scope check | Deny the operation |
| Token current with read scope, invoice owned by another customer | Application ownership check | Deny the operation |
| Token current with read scope and matching owner | All applicable checks pass | Return the invoice |

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| Sign-in succeeds and the API returns unauthorized | Check the selected authorizer, issuer, token use, expiration and client or audience. Use sanitized observations and record the failure layer. | [Verify Cognito JWTs](https://docs.aws.amazon.com/cognito/latest/developerguide/amazon-cognito-user-pools-using-tokens-verifying-a-jwt.html) · [HTTP API JWT authorizers](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-jwt-authorizer.html) |
| Valid token cannot read an invoice | Compare route scope and trusted ownership data. Review application or policy decision evidence separately from sign-in. | [Access token claims](https://docs.aws.amazon.com/cognito/latest/developerguide/amazon-cognito-user-pools-using-the-access-token.html) · [Verified Permissions integration](https://docs.aws.amazon.com/cognito/latest/developerguide/amazon-cognito-authorization-with-avp.html) |
| An identity pool credential cannot read an object | Verify the selected IAM role and compare its permissions with the destination resource policy before investigating sign-in. | [Identity pool authentication flow](https://docs.aws.amazon.com/cognito/latest/developerguide/authentication-flow.html) |
| Redirect rejected | Check the scheme, exact redirect URI, flow and registered app client. | [Authorization endpoint](https://docs.aws.amazon.com/cognito/latest/developerguide/authorization-endpoint.html) · [App client settings](https://docs.aws.amazon.com/cognito/latest/developerguide/user-pool-settings-client-apps.html) |

## Videos and training

### Foundations and managed login

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Getting Started with Amazon Cognito and User Pools \| Amazon Cognito](https://www.youtube.com/watch?v=4elbue4tXu0) | Rahul Nath | 2025-07 | Trace an independent user pool and app client configuration walkthrough. |
| [AWS Cognito Course – Authentication and Authorization](https://www.youtube.com/watch?v=ajExOgOCJXY) | freeCodeCamp.org | 2025-03 | Follow a full application build and relate its authentication and authorization steps. |
| [Amazon Cognito Managed Login](https://www.youtube.com/watch?v=POj3duPTN68) | Amazon Web Services | 2025-07 | See the managed login experience and branding setup. |

### API integration, federation and authorization

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [How to Create an Amazon Cognito Identity Pool (New UI)](https://www.youtube.com/watch?v=su-LPbD66Kc) | Amazon Web Services | 2023-05 | Review identity pool role and credential boundaries. The console screens show the 2023 interface. |
| [Secure your Rest API in API Gateway with Amazon Cognito User Pools](https://www.youtube.com/watch?v=htD_fhH_fWo) | Cloud Guru | 2025-05 | Follow an independent REST API authorizer walkthrough and distinguish REST API configuration from HTTP API JWT authorizers. |
| [Pre Token Generator: Add Custom Claims to Tokens \| Amazon Cognito](https://www.youtube.com/watch?v=TPzJqrtm9q4) | Rahul Nath | 2025-09 | Follow an independent example of adding custom token claims. Check current trigger versions and applicable feature plans. |
| [AWS re:Invent 2020: Beyond authentication: Guide to secure Amazon Cognito applications](https://www.youtube.com/watch?v=QDR-pX7Ho8k) | AWS Events | 2021-02 | Review application token defenses. Use current flow and console guidance alongside this historical talk. |
| [AWS re:Invent 2024 - Customer insights on application authorization (SEC346)](https://www.youtube.com/watch?v=TOyHpLnLatk) | AWS Events | 2024-12 | Compare token authentication with application authorization and policy ownership. |
| [AWS re:Invent 2024 - Supporting federated identity in multi-tenant environments (SAS307)](https://www.youtube.com/watch?v=r-5sgMrm45c) | AWS Events | 2024-12 | Compare federation and user-pool choices for a multi-tenant SaaS architecture. |

Use the [current app client settings](https://docs.aws.amazon.com/cognito/latest/developerguide/user-pool-settings-client-apps.html) and [managed login reference](https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-userpools-server-contract-reference.html) to confirm settings shown in recordings. The publication month can differ from the event year in a title.

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| AWS CloudFormation and CDK | Inspect callback and logout URLs, allowed flows, and secret generation on the app client. Review the synthesized changes to pool and client identifiers before replacing a resource. Use assertions for security-relevant properties. | [CloudFormation UserPoolClient](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-cognito-userpoolclient.html) · [AWS CDK testing](https://docs.aws.amazon.com/cdk/v2/guide/testing.html) |
| Terraform | Review `callback_urls`, `logout_urls`, OAuth configuration and `generate_secret` for public and confidential clients. Review any proposed replacement and which apps depend on the client's identifier. | [Terraform Cognito user pool client](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/cognito_user_pool_client) · [Terraform validate](https://developer.hashicorp.com/terraform/cli/commands/validate) |
| SDK and CLI configuration | Use the documented app-client operation to inspect flow, redirect and provider fields. Trace configuration readback separately from authorizer or workload tests. Keep credential and token values out of fixtures and logs. | [DescribeUserPoolClient API](https://docs.aws.amazon.com/cognito-user-identity-pools/latest/APIReference/API_DescribeUserPoolClient.html) · [AWS SDK and CLI examples](https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-identity-provider_example_cognito-identity-provider_CreateUserPoolClient_section.html) |
| CI/CD validation | Check synthesized IaC for intended callback URLs and public client settings. Test mismatched issuer, expired token, missing scope and cross-customer access with local fixtures. Use a maintained verifier for production JWT checks and keep scoped test results in review. | [AWS CDK testing](https://docs.aws.amazon.com/cdk/v2/guide/testing.html) · [AWS Labs JWT verifier](https://github.com/awslabs/aws-jwt-verify) |
| Project walkthrough | Read the CDK REST API sample to compare user pool, API authorization and backend boundaries. Review the deployed pieces as architecture and use the local fixture below for practice. | [AWS sample REST API with Cognito and JWT](https://github.com/aws-samples/rest-api-gateway-jwt-cognito) |

### Run a local authorization fixture

**Verification** Simulated.

The fixture uses fictional outcomes from a hypothetical JWT verifier. It models the API's decision ordering with invoice data supplied by the application. Run it with Python 3 and the standard library.

```python
def invoice_result(verified, scopes, subject, invoice_owner):
    if not verified:
        return "authentication rejected"
    if "invoice:read" not in scopes:
        return "scope denied"
    if subject != invoice_owner:
        return "owner denied"
    return "invoice allowed"


cases = {
    "wrong issuer": (False, {"invoice:read"}, "demo-a", "demo-a"),
    "expired token": (False, {"invoice:read"}, "demo-a", "demo-a"),
    "missing scope": (True, set(), "demo-a", "demo-a"),
    "wrong customer": (True, {"invoice:read"}, "demo-b", "demo-a"),
    "approved read": (True, {"invoice:read"}, "demo-a", "demo-a"),
}
outcomes = {case: invoice_result(*inputs) for case, inputs in cases.items()}
assert list(outcomes.values()) == [
    "authentication rejected", "authentication rejected", "scope denied",
    "owner denied", "invoice allowed",
]
for case, outcome in outcomes.items():
    print(f"{case}: {outcome}")
```

```text
wrong issuer: authentication rejected
expired token: authentication rejected
missing scope: scope denied
wrong customer: owner denied
approved read: invoice allowed
```

## Security and enterprise architecture

| Responsibility | Design check |
| --- | --- |
| Application and identity owners | Separate customer identities from workforce roles. Review callback allowlists, tenant boundaries, recovery and token retention. |
| API owners | Enforce scopes and ownership on every relevant path. Keep user identifiers, credentials and raw tokens out of shared examples and logs. |
| Cloud IAM owners | Scope identity pool roles and backing resource policies to intended workloads and use cases. |
| Platform owners | Plan quotas, rate and cost for sign-in, refresh, recovery and machine clients. Review feature tiers and optional dependencies. |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Read [User pool authentication](https://docs.aws.amazon.com/cognito/latest/developerguide/authentication.html) and watch a foundations video above. | Draw hosted sign-in, token exchange and API authorization as separate steps. |
| 2 | Walk through [the fictional sign-in](#trace-a-fictional-customer-sign-in). | Identify who rejects an expired token, a missing scope, and the wrong invoice. |
| 3 | Compare the [identity pool flow](https://docs.aws.amazon.com/cognito/latest/developerguide/authentication-flow.html) with the API-only design. | Explain when the client needs temporary AWS credentials. |
| 4 | Run the [local fixture](#run-a-local-authorization-fixture) and inspect the DevOps references. | Write a CI acceptance check for app client settings and application authorization. |

## Start-here bookmarks

- [Cognito Developer Guide](https://docs.aws.amazon.com/cognito/latest/developerguide/what-is-amazon-cognito.html) for the operating model.
- [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/cognito.html) for service-specific constraints.
- [Trace a fictional customer sign-in](#trace-a-fictional-customer-sign-in) for a worked example.
