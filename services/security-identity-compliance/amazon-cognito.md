# Amazon Cognito

[Security, Identity & Compliance](README.md) · [Amazon Verified Permissions](amazon-verified-permissions.md) · [AWS STS](aws-security-token-service.md) · [AWS IAM](aws-iam.md)

Amazon Cognito provides application sign-in and identity federation. Learn where tokens originate, which service validates them and how identity pools fit applications that require scoped AWS credentials.

References reviewed December 9, 2026.

## Official documentation and service essentials

- [Cognito Developer Guide](https://docs.aws.amazon.com/cognito/latest/developerguide/what-is-amazon-cognito.html)
- [FAQ](https://aws.amazon.com/cognito/faqs/)
- [Pricing](https://aws.amazon.com/cognito/pricing/)
- [CLI](https://docs.aws.amazon.com/cli/latest/reference/cognito-idp/)
- [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/cognito.html)

## Topic-wise references

- **User pools.** A user pool is an application identity directory and token issuer. Trace the client type, login flow, configured redirects and token use. Use authorization code with PKCE for an applicable public client. Validate issuer, expiration, token type, appropriate client or audience, and scopes in a maintained JWT verifier. [Cognito JWT verification](https://docs.aws.amazon.com/cognito/latest/developerguide/amazon-cognito-user-pools-using-tokens-verifying-a-jwt.html)
- **Identity pools.** An identity pool can exchange accepted identity-provider evidence for temporary AWS credentials through IAM roles. Keep role and resource policies scoped by application need. An application API can validate user-pool access tokens without issuing AWS credentials to the client.
- **Authorization.** Distinguish a token that proves the caller's identity from permission to view a specific tenant's resource. Review app-side checks or Verified Permissions where centralized policies help. [Integrating with Verified Permissions](https://docs.aws.amazon.com/cognito/latest/developerguide/amazon-cognito-authorization-with-avp.html)
- **Development and support ownership.** Keep an explicit matrix of frontend session types and backend authorization. A public browser client uses no embedded client secret. Set logout and callback handling alongside cookie and token retention policies. [User pool app clients](https://docs.aws.amazon.com/cognito/latest/developerguide/user-pool-settings-client-apps.html)

### Trace a fictional customer sign-in

**Verification** Design exercise.

- **Requirements.** A browser app reads its signed-in customer's own invoices. It does not require direct AWS data access.
- **Design.** Use a user pool with a public app client. The API validates a token and checks the customer's relationship to the requested invoice.
- **Trade-off.** Putting access in the API centralizes authorization but requires consistent token and ownership checks at each relevant route.
- **Expected result.** A current token and matching owner allow a read. An expired token fails authentication, and a valid token for another customer fails authorization.

| Evidence | Earliest failing boundary |
| --- | --- |
| Redirect URI differs from registration | Client configuration |
| Token expired | API authentication |
| Token current, invoice owned by someone else | Application authorization |

## Development and troubleshooting tools

| Symptom | Evidence to inspect |
| --- | --- |
| Valid sign-in but API reports unauthorized | Check issuer, token use, client or audience, expiration and scopes using sanitized evidence. |
| An identity pool credential cannot read an object | Check the assigned role and resource policies independently of sign-in. |
| Redirect rejected | Check scheme, exact redirect URI, flow and app client configuration. |

## Videos and training

### Foundations

- [Getting Started with Amazon Cognito and User Pools | Amazon Cognito](https://www.youtube.com/watch?v=4elbue4tXu0) · Rahul Nath. Trace user pool and app client configuration.
- [AWS Cognito Course – Authentication and Authorization](https://www.youtube.com/watch?v=ajExOgOCJXY) · freeCodeCamp.org. Follow an independent end-to-end application walkthrough.

### Topic walkthroughs and architecture

- [How to Create an Amazon Cognito Identity Pool (New UI)](https://www.youtube.com/watch?v=su-LPbD66Kc) · Amazon Web Services. Trace identity pool role and credential boundaries.
- [AWS re:Invent 2020: Beyond authentication: Guide to secure Amazon Cognito applications](https://www.youtube.com/watch?v=QDR-pX7Ho8k) · AWS Events. Review application token defenses and check current console and flow names.
- [AWS re:Invent 2024 - Customer insights on application authorization (SEC346)](https://www.youtube.com/watch?v=TOyHpLnLatk) · AWS Events. Compare token authentication with application authorization.

## DevOps and infrastructure as code

- Version client flows, callback URLs and provider settings with the application. Test token validation and tenant ownership separately.
- Keep client credentials and token contents out of repository fixtures. Use the Cognito API and infrastructure definitions only as references here.

## Security and enterprise architecture

- Separate customer identities from workforce roles, and use least privilege for identity pool roles and application resources.
- Plan rate and usage limits for sign-in, refresh and recovery flows. Review pricing tiers and feature-dependent quotas.

## Study plan

1. Draw hosted sign-in, token exchange and API authorization as separate steps.
2. Work through [trace a fictional customer sign-in](#trace-a-fictional-customer-sign-in). Predict which component rejects an expired token and which rejects the wrong invoice.
3. Compare a direct-to-AWS client with a client that only calls an application API.

## Start-here bookmarks

- [Cognito Developer Guide](https://docs.aws.amazon.com/cognito/latest/developerguide/what-is-amazon-cognito.html) for the operating model.
- [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/cognito.html) for service-specific constraints.
- [Trace a fictional customer sign-in](#trace-a-fictional-customer-sign-in) for a worked example.
