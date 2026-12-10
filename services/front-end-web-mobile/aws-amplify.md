# AWS Amplify

[Front-End Web & Mobile](README.md) · [AWS AppSync](../serverless/aws-appsync.md) · [Amazon API Gateway](../serverless/amazon-api-gateway.md) · [AWS Device Farm](aws-device-farm.md) · [AWS CodeBuild](../developer-tools/aws-codebuild.md)

AWS Amplify provides frontend libraries, a way to define application backends, and managed web hosting. Learn to choose the parts an application needs, connect to an existing backend, and diagnose where a deployment, sign-in, GraphQL request, or real-time update fails. References reviewed December 8, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [AWS Amplify overview](https://aws.amazon.com/amplify/) · [FAQ](https://aws.amazon.com/amplify/faqs/) · [Gen 2 React documentation](https://docs.amplify.aws/react/) | Compare the Amplify toolchain, framework support, and how Gen 2 models a backend in code. |
| [Amplify Hosting User Guide](https://docs.aws.amazon.com/amplify/hosting/userguide/welcome.html) · [Connect to existing AWS resources](https://docs.amplify.aws/react/frontend/connect-to-existing-resources/) | Review hosting and connect a client to backend resources already owned by another team. |
| [Amplify pricing](https://aws.amazon.com/amplify/pricing/) · [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/amplify.html) | Estimate build time, hosting traffic, storage and applicable SSR charges. Include connected backend services in the cost model. |
| [Amplify API reference](https://docs.aws.amazon.com/amplify/latest/APIReference/Welcome.html) · [CLI command reference](https://docs.aws.amazon.com/cli/latest/reference/amplify/) | Review hosting app, branch, job, and domain resources as reading material. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Gen 2 backend model](https://docs.amplify.aws/react/build-a-backend/) · [Existing resources](https://docs.amplify.aws/react/frontend/connect-to-existing-resources/) | Gen 2 models backend resources in code. A frontend can also connect to resources managed elsewhere. Track resource ownership, generated outputs, and client configuration per environment. |
| [Authentication](https://docs.amplify.aws/react/build-a-backend/auth/set-up-auth/) · [Reuse Cognito resources](https://docs.amplify.aws/react/build-a-backend/auth/use-existing-cognito-resources/) | Choose who owns the user pool and app client. Configure callback origins and token behavior. Backend resolvers and middleware enforce the caller's rights to each order and operation. |
| [GraphQL client configuration](https://docs.amplify.aws/react/frontend/connect-to-existing-resources/) · [AppSync Events](https://docs.amplify.aws/react/frontend/data/connect-event-api/) | Match the endpoint and auth mode to each API. Think through a one-time query, a realtime subscription, and an interrupted connection. Keep the authorized snapshot available after a missed event. |
| [Hosting build settings](https://docs.aws.amazon.com/amplify/hosting/userguide/build-settings.html) · [SSR support](https://docs.aws.amazon.com/amplify/hosting/userguide/ssr-supported-features.html) | Choose static hosting or supported SSR according to the app's rendering needs. Align runtime version, build output path, branch settings, and server-side access. |
| [Pull request previews](https://docs.aws.amazon.com/amplify/hosting/userguide/pr-previews.html) · [Custom domains](https://docs.aws.amazon.com/amplify/hosting/userguide/custom-domains.html) | Point each preview at approved test configuration. Verify DNS, publication, and auth callback domains for the environments that actually serve traffic. |

### Follow the order after checkout

**Design exercise** using fictional inputs.

The React page submits one authenticated order through the API Gateway design. Assume Cognito for sign-in and use the AppSync GraphQL status query and separate AppSync Events namespace from the Serverless lessons. The visible state starts at `ACCEPTED` with version 1. A later event for `order-104` carries `FULFILLED` with version 2.

| Step | Frontend contract |
| --- | --- |
| Sign in | Use the approved environment's authentication configuration. Keep only the public client configuration needed by the bundle, and confirm the callback URL belongs to that environment. |
| Submit | Generate and store the stable idempotency key for the checkout attempt before sending it. When the response is ambiguous, retry the same intent with the same key. Route to the accepted order using the returned order ID. |
| Read the authorized order | Use AppSync to obtain the current snapshot through the GraphQL query. Preserve the server's owner check. A visitor outside the order's authorization scope gets the application's denied or unavailable state. |
| Listen and reconnect | Subscribe to the approved per-order channel. Apply a newer status version or refresh the authorized snapshot. After disconnect and reauthentication, reconnect and reconcile with a fresh query before trusting the displayed state. |
| Review a preview deployment | Use a preview that points to fictional or approved non-production contracts. Check build and test results, custom-domain or callback configuration, accessibility, and version update handling before approving the feature. |

A static frontend fits this design because backend requests enforce identity and ownership. SSR can help when the application needs server-side rendering during a request and introduces runtime, caching and permissions decisions. Snapshot reads and status hints carry separate operational needs. Test them both for retries and reconnects before exposing the page. [Amplify existing resources](https://docs.amplify.aws/react/frontend/connect-to-existing-resources/) · [Supported SSR features](https://docs.aws.amazon.com/amplify/hosting/userguide/ssr-supported-features.html)

This normalized fixture exercises the visible status. In the test, the connection drops after v1, the authorized snapshot contains v2, and then v1 arrives again.

```json
{
  "orderId": "order-104",
  "initial": {"status": "ACCEPTED", "version": 1},
  "snapshotAfterReconnect": {"status": "FULFILLED", "version": 2},
  "lateUpdate": {"status": "ACCEPTED", "version": 1},
  "expectedFinal": {"status": "FULFILLED", "version": 2}
}
```

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| Build succeeds but the browser gets a missing route | Compare the output artifact directory, branch and nested route behavior with the chosen static or SSR deployment. Check applicable rewrite rules and framework logs. | [Build settings](https://docs.aws.amazon.com/amplify/hosting/userguide/build-settings.html) · [Troubleshoot SSR](https://docs.aws.amazon.com/amplify/hosting/userguide/troubleshooting-SSR.html) |
| Sign-in works on one branch and loops on another | Compare domain, callback path and auth configuration. Check the app client and observed redirect target. Keep token values out of screenshots and logs. | [Configure external identity providers](https://docs.amplify.aws/react/build-a-backend/auth/concepts/external-identity-providers/) |
| Status query works but updates stop | Check network and connection events, the Events endpoint and authorization mode, and the exact subscription channel. Compare the last version in the UI with a fresh authorized query. | [Connect to AppSync Events](https://docs.amplify.aws/react/frontend/data/connect-event-api/) |
| A preview reads production data | Inspect the branch's public configuration and any server-side identity or privileged variables. Compare which backend and auth resource each environment references. | [Hosting environment variables](https://docs.aws.amazon.com/amplify/hosting/userguide/environment-variables.html) |

## Videos and training

Use these recordings as viewing material. Consult the current documentation for supported versions, configuration and availability.

### Foundations

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Build a Fullstack TypeScript app with AWS Amplify \| Amazon Web Services](https://www.youtube.com/watch?v=LnB9W8FAd0c) | Amazon Web Services | 2024-05 | Build a TypeScript application and trace the Gen 2 backend. |
| [Use AWS Amplify Gen 2 To Create A Full Stack App: With Type Safety \| AWS Events](https://www.youtube.com/watch?v=_htSwKMdk2Y) | AWS Events | 2024-02 | Understand typed backend definitions and how the frontend consumes them. |

### Topic deep dives

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Create a React Authentication Flow with AWS Amplify](https://www.youtube.com/watch?v=tx0k7daEoUA) | Ali Spittel | 2022-01 | Create and test a React sign-in flow. Compare the recording's auth library version with current Gen 2 docs. |
| [Part 04: AWS AppSync: Working with existing AppSync APIs \| Serverless Framework & AWS Amplify](https://www.youtube.com/watch?v=oqzJmH5r7gA) | Enlear Academy | Unknown | Connect an Amplify frontend to an existing AppSync API. Review current configuration syntax. |
| [Next.js 13 SSR vs. SSG vs. ISR with AWS Amplify Hosting \| Amazon Web Services](https://www.youtube.com/watch?v=TG8yA3WIr9g) | Amazon Web Services | 2022-12 | Compare static, server-rendered and regenerated pages in Next.js, using current hosting support docs for versions. |
| [How to Enable Pull Request Previews with Amplify Console Hosting](https://www.youtube.com/watch?v=NMln6UpcodE) | Nader Dabit | 2020-01 | Review pull-request preview behavior and assumptions for branch access. |
| [Configuring Lambda Settings in an Amplify Project - Environment Variables, Memory, and Runtime](https://www.youtube.com/watch?v=T3vy3ksa4oc) | Nader Dabit | 2021-02 | Review runtime settings for an Amplify-backed function, including environment configuration boundaries. |

### Architecture and project walkthroughs

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS Amplify Gen 2 Tutorial \| Build a React To-Do App \| AWS Projects](https://www.youtube.com/watch?v=7-7ugqAxgxI) | Tiny Technical Tutorials | 2024-10 | Independent React To-Do project and its Gen 2 resource flow. |
| [Next.js with AWS Amplify Gen 2 Ultimate Guide (With AppSync Events)](https://www.youtube.com/watch?v=fRG4HllTkfs) | AWS Developers | 2025-04 | Build a Next.js frontend using Gen 2 and AppSync Events. |
| [Deploy React App to AWS Amplify with Staging + Custom Domain + Password Protection (Full Guide)](https://www.youtube.com/watch?v=kz_wxBTsLQk) | Code with Jay | 2026-03 | Independent staging, custom-domain and access settings walkthrough. |
| [How to Deploy Your Frontend App with AWS Amplify (GitHub Integration & Custom Domain Setup) \[032\]](https://www.youtube.com/watch?v=AwVbFe0oEJo) | David Aw \| The Cloud Security Guy | 2025-10 | Follow the source-to-host workflow with GitHub and a custom domain. |
| [Migrating a Full Stack App to AWS Amplify Gen 2 w/ Brian Tarbox (Amplify, Route53, CloudShell, IAM)](https://www.youtube.com/watch?v=6rNZKhRI1I8) | Brian H. Hough  \|  Tech Stack Playbook | 2025-03 | Independent migration project from an existing app to Gen 2. |
| [Zero-Config Deploy of a Next.js 13 SSR App with AWS Amplify Hosting \| Amazon Web Services](https://www.youtube.com/watch?v=s7rh9ci3hgw) | Amazon Web Services | 2022-12 | Deploy an SSR project to Amplify Hosting and inspect the deployment context. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| AWS CloudFormation | Keep the frontend source, reviewed build settings, and public environment mappings versioned. Check `amplify.yml` for its build commands and artifact path where applicable. Review the separate hosting branch, data endpoint, auth configuration and callback URLs as one release contract. Run local fixtures for repeat submission, unauthorized navigation, lost connectivity, and out-of-order updates. Use the existing AppSync and API Gateway guides for backend ownership. | [Amplify build configuration](https://docs.aws.amazon.com/amplify/hosting/userguide/build-settings.html) · [CloudFormation Amplify App](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-amplify-app.html) |
| Terraform AWS provider | Review build settings, repository access and branch promotion as separate choices. | [Terraform amplify_app](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/amplify_app) |
| AWS CLI and SDK | Inspect the request and response for `get-app`. Compare service state and identifiers with those expected in the worked example. | [CLI get-app](https://docs.aws.amazon.com/cli/latest/reference/amplify/get-app.html) · [Boto3 amplify](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/amplify.html) |
| CI/CD or operational review | Use the worked example to define the expected result and the evidence required before approving a configuration change. Review the rollback or handoff where applicable. | [Amplify build configuration](https://docs.aws.amazon.com/amplify/hosting/userguide/build-settings.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Security and operational ownership | The frontend team owns client state, retry logic and accessibility. The identity and backend owners enforce authorization and token handling, and the hosting owner maintains build and domain access. Bundle only public values, keep secrets in approved backend configuration, scope preview environments, and plan how to recover a release with incompatible auth callbacks or stale browser code. [Amplify Hosting security](https://docs.aws.amazon.com/amplify/hosting/userguide/security.html) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Read and map the core concepts | Draw the relationships among Amplify Hosting, the client library, Cognito, API Gateway, and the two AppSync APIs. |
| 2 | Work through the example | Trace a duplicate order submission with the same key and check which status version the client can display. |
| 3 | Check operational evidence | Test a reconnect and a denied order with fictional API responses. |
| 4 | Compare trade-offs and recovery | Select static or SSR hosting and review what changes across a preview, staging branch, and production. |

## Start-here bookmarks

- [Connect to existing resources](https://docs.amplify.aws/react/frontend/connect-to-existing-resources/) for the backend wiring.
- [AppSync Events integration](https://docs.amplify.aws/react/frontend/data/connect-event-api/) for state recovery around real-time updates.
- [Hosting build settings](https://docs.aws.amazon.com/amplify/hosting/userguide/build-settings.html) for the release workflow.
