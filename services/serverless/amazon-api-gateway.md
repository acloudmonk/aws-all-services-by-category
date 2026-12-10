# Amazon API Gateway

[Serverless](README.md) · [AWS AppSync](aws-appsync.md) · [AWS Lambda](../compute/aws-lambda.md) · [Amazon RDS](../databases/amazon-rds.md) · [Amazon EventBridge](../application-integration/amazon-eventbridge.md) · [Amazon CloudWatch](../management-governance/amazon-cloudwatch.md)

Amazon API Gateway provides managed HTTP endpoints and WebSocket connections for application backends. Learn to select an API type, follow an authenticated request through a route and integration, and diagnose which layer rejected or failed a request. References reviewed December 8, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [API Gateway overview](https://aws.amazon.com/api-gateway/) · [Developer Guide](https://docs.aws.amazon.com/apigateway/latest/developerguide/) · [FAQ](https://aws.amazon.com/api-gateway/faqs/) | Compare supported API types, security options, and integration models. |
| [HTTP API getting started](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-dynamo-db.html) · [REST and HTTP feature comparison](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-vs-rest.html) | Read the route and backend walkthrough and confirm which features belong to each API type. |
| [Pricing](https://aws.amazon.com/api-gateway/pricing/) · [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/apigateway.html) · [REST API quotas](https://docs.aws.amazon.com/apigateway/latest/developerguide/api-gateway-execution-service-limits-table.html) | Model request and data volume, applicable caching or WebSocket connection costs, and the integration and throttling quotas for the selected API. |
| [API Gateway REST API reference](https://docs.aws.amazon.com/apigateway/latest/api/Welcome.html) · [API Gateway v2 reference](https://docs.aws.amazon.com/apigatewayv2/latest/api-reference/) · [AWS CLI v2 API Gateway](https://docs.aws.amazon.com/cli/latest/reference/apigatewayv2/) | Check control-plane resources for REST, HTTP, and WebSocket deployments. |

## Topic-wise references

| API type | Choose it when | Trade-off to review |
| --- | --- | --- |
| [HTTP API](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-vs-rest.html) | You need a straightforward HTTP endpoint, built-in JWT authorization, and a supported Lambda or HTTP integration. | Review the feature matrix if the design needs REST-specific capabilities, such as API keys and usage plans, request validation, or a private API endpoint. |
| [REST API](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-vs-rest.html) | Requirements include REST features such as usage plans, stage caching or private API endpoints. | Model the extra configuration, applicable charges, and deployment snapshots. Confirm which endpoint types and quota changes fit the chosen integration. |
| [WebSocket API](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-websocket-api-overview.html) | The application needs bidirectional communication and custom handling of connection routes, messages and callbacks. | The application owns connection identity, per-message permissions, reconnect behavior, and stale connection cleanup. Check AppSync Events for managed channel-based publishing and subscribing. |

| Topic | What to understand |
| --- | --- |
| [Routes and Lambda integration](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-develop-integrations-lambda.html) | Match the method and path, then pass the event through the selected integration. Align the Lambda handler and response with the configured payload format. |
| [JWT authorizer](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-jwt-authorizer.html) · [HTTP API CORS](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-cors.html) | Check trusted issuer and audience or client ID and require the appropriate access-token scopes. CORS determines what the browser allows across origins. Keep request authentication and authorization independent. |
| [REST API private endpoints](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-private-apis.html) · [HTTP API private integrations](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-develop-integrations-private.html) | A private API endpoint limits how clients reach the API. A private integration uses VPC connectivity from the API to a private backend. Review both sides of the request path when selecting a design. |
| [Stages](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-stages.html) · [REST usage plans](https://docs.aws.amazon.com/apigateway/latest/developerguide/api-gateway-api-usage-plans.html) · [HTTP API throttling](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-throttling.html) | Check what a stage exposes and when changes deploy. Keys associate a consumer with a REST usage plan. Use separate identity controls and treat usage-plan limits as best-effort controls. |
| [REST API response streaming](https://docs.aws.amazon.com/apigateway/latest/developerguide/response-transfer-mode.html) | Use streaming where early response chunks are useful and the proxy integration supports it. Confirm transfer mode, idle and maximum duration limits, and the difference between streaming and an asynchronous acceptance response. |

### Submit the checkout order

**Design exercise** using fictional inputs.

The shop publishes `POST /orders` to authenticated browser clients. The client supplies a stable idempotency key for a checkout attempt. The backend must validate the basket and price against its authoritative data. It accepts the order only after the relational ledger and outbox entry for the already authorized order are durably recorded. Fulfillment continues asynchronously after acceptance.

| Boundary | Expected behavior |
| --- | --- |
| Authenticate and route | An HTTP API matches `POST /orders`, uses a JWT authorizer with an order-write scope, then invokes the Lambda integration with payload format 2.0. The Lambda gets the caller identity from validated authorizer claims in `requestContext.authorizer.jwt.claims`. |
| Validate and persist | Resolve tenant and shopper from identity, validate the request, and enforce the idempotency key under that caller. Persist the accepted order reference and outbox entry using the ledger's transaction boundary. |
| Respond | Return `202 Accepted` with the stable order ID and a status reference after the durable acceptance. A repeated key with the same request retrieves the prior acceptance. The same key with different request data returns a conflict. |
| Continue fulfillment | The event relay publishes the accepted order to the EventBridge and SQS path. The client can use the AppSync status lesson's query and subscription design to follow updates. |

A compact response fixture illustrates the status contract:

```json
{
  "orderId": "order-104",
  "status": "ACCEPTED",
  "statusVersion": 1
}
```

A synchronous call can wait for a short definitive result, but it ties up the client request while fulfillment and downstream recovery proceed. The 202 response exposes acceptance early and requires a status surface and a durable retry contract. Scope the key by verified tenant and shopper, and maintain a separate idempotency contract with any payment provider. [HTTP API Lambda payload format](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-develop-integrations-lambda.html) · [Transactional outbox](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/transactional-outbox.html)

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| Client gets 401 or 403 before the function invocation | Check the deployed route and stage, issuer, audience and scope, then inspect resource and identity policies where used. Distinguish authorization failure from a browser preflight error. | [JWT authorizer configuration](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-jwt-authorizer.html) |
| Browser blocks the response while a non-browser client works | Compare the configured origin, method and headers with the browser's preflight. Check whether authorization on a default route can affect OPTIONS. | [HTTP API CORS](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-cors.html) |
| Gateway returns 502 or 504 | Compare request ID, integration status and latency with the Lambda logs. For 502, check invocation errors and the response envelope. For 504, review backend duration against the integration timeout and distinguish it from a completed order whose response was lost. | [Lambda errors with API Gateway](https://docs.aws.amazon.com/lambda/latest/dg/services-apigateway-errors.html) · [API Gateway HTTP 504 troubleshooting](https://repost.aws/knowledge-center/api-gateway-504-errors) |
| Clients receive 429 during a rush | Review stage or route throttling, applicable account and Region limits, and backend Lambda concurrency and database connections. Back off with jitter. Reuse the stable idempotency key when retrying an order. | [HTTP API logging](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-logging.html) · [HTTP API throttling](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-throttling.html) |

## Videos and training

Use public recordings as viewing material. Consult current AWS documentation for service behavior, quotas, and interface differences.

### Foundations

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [REST vs HTTP APIs in API Gateway (1/2)](https://www.youtube.com/watch?v=5VikkwAxr-E) | Be A Better Dev | 2021-06 | REST API and HTTP API selection from an independent practitioner. |
| [AWS API Gateway to Lambda Tutorial in Python \| Build a HTTP API (2/2)](https://www.youtube.com/watch?v=M91vXdjve7A) | Be A Better Dev | 2021-06 | Build an HTTP API backed by Lambda and inspect the integration response. |

### Topic deep dives

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [How To: Authorize AWS API With JWT & Cognito (4 Min) \| API Gateway with JWT Authorizer, User Pool](https://www.youtube.com/watch?v=uSwXzdGOubg) | Gokce DB | Unknown | Configure a JWT authorizer with a Cognito user pool. Review scopes and token type in the current docs. |
| [How do I troubleshoot CORS errors from my Amazon API Gateway API?](https://www.youtube.com/watch?v=6VYOvZynKXo) | Amazon Web Services | 2024-08 | Diagnose browser CORS failures separately from API authorization. |
| [How do I enable CloudWatch Logs while troubleshooting my API Gateway API?](https://www.youtube.com/watch?v=ayDevCKdyUw) | Amazon Web Services | 2021-09 | Enable and interpret API Gateway logs for a support case. |
| [How do I troubleshoot "429 Too Many Requests" or "Limit Exceeded" errors on my API Gateway REST API?](https://www.youtube.com/watch?v=uLSotaYR7Ng) | Amazon Web Services | Unknown | Identify the cause of REST API throttling and 429 responses. |
| [How do I troubleshoot HTTP 504 errors from my API Gateway REST API?](https://www.youtube.com/watch?v=9tpE9W-SCZM) | Amazon Web Services | 2022-08 | Use integration timing and logs to investigate REST API 504 responses. |
| [How can I set up a custom domain name for my API Gateway API?](https://www.youtube.com/watch?v=-YNXlAyMDOc) | Amazon Web Services | 2024-04 | Associate an API with a custom domain and confirm the mapping. |
| [AWS API Gateway Explained \| Throttling, API Keys, Usage Plans, Canary Deployments & Timeouts](https://www.youtube.com/watch?v=owkixuzKi6w) | DevOps4Solutions | 2026-01 | Review usage plans, stage canaries, throttling, and timeouts. Check the current feature matrix and quotas. |
| [New: Amazon API Gateway response streaming \| Serverless Office Hours](https://www.youtube.com/watch?v=OOyPRuIuA5w) | AWS Events | 2026-01 | Understand response streaming for supported REST proxy integrations. |

### Architecture and project walkthroughs

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [How do I create a private integration with an Application Load Balancer for an API Gateway HTTP API?](https://www.youtube.com/watch?v=KJqAM4ubC78) | Amazon Web Services | 2025-12 | Connect an HTTP API to a private application load balancer through a private integration. |
| [How do I use an interface VPC endpoint to access an API Gateway private REST API in another account?](https://www.youtube.com/watch?v=k4Nh0o2GdGw) | Amazon Web Services | 2025-11 | Access a private REST endpoint across accounts through an interface VPC endpoint. |
| [Back to Basics: Building Serverless Async Webapps Using API Gateway and Websockets](https://www.youtube.com/watch?v=4pG07Wgw2cE) | Amazon Web Services | 2023-06 | Design asynchronous client updates with API Gateway WebSocket routes. |
| [AWS API Gateway WebSocket Integration \| COMPLETELY SERVERLESS!](https://www.youtube.com/watch?v=s4j66hmSot0) | Cloud Guru | 2022-01 | Independent WebSocket integration walkthrough and connection handling. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| AWS CloudFormation | Review the HTTP API, authorizer, route, integration, and stage together. Specify the intended `RouteKey`, authorization and scopes, integration's `PayloadFormatVersion`, stage `AutoDeploy` behavior, and access logging. Scope the Lambda invoke permission to the intended API and routes where appropriate. Keep test fixtures for unauthenticated, valid, duplicate, conflict and slow-backend requests, and review deployed custom-domain mappings separately. | [CloudFormation API Gateway v2 resources](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/AWS_ApiGatewayV2.html) · [Lambda permissions for API Gateway](https://docs.aws.amazon.com/lambda/latest/dg/services-apigateway.html) |
| AWS CloudFormation | Review the resource properties and update behavior before applying a change. Compare them with the approved api gateway design. | [CloudFormation resource](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-apigatewayv2-api.html) |
| Terraform AWS provider | Review whether the API uses the HTTP or WebSocket resource model. Check route, integration and authorization changes together. | [Terraform apigatewayv2_api](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/apigatewayv2_api) |
| AWS CLI and SDK | Inspect the request and response for `get-api`. Compare service state and identifiers with those expected in the worked example. | [CLI get-api](https://docs.aws.amazon.com/cli/latest/reference/apigatewayv2/get-api.html) · [Boto3 apigatewayv2](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/apigatewayv2.html) |
| CI/CD or operational review | Use the worked example to define the expected result and the evidence required before approving a configuration change. Review the rollback or handoff where applicable. | [CloudFormation API Gateway v2 resources](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/AWS_ApiGatewayV2.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Security and operational ownership | The API team owns the endpoint type, identity checks, limits, stage deployment and access logs. Application owners enforce object ownership, request validity, idempotency, and database capacity. Use narrowly scoped integration permissions, controlled network paths, TLS, and a request ID that can be correlated across services. Keep authorization headers, payment information, and entire request bodies out of routine logs. Define how the team restores access after deployment changes and how clients handle ambiguous outcomes. [API Gateway security](https://docs.aws.amazon.com/apigateway/latest/developerguide/security.html) · [API Gateway and Lambda metrics](https://docs.aws.amazon.com/apigateway/latest/developerguide/monitoring-cloudwatch.html) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Read and map the core concepts | Choose an API type for an authenticated order request, a private client endpoint, and a custom duplex client. |
| 2 | Work through the example | Trace the authorized request through the route, integration, handler, durable write and 202 response. |
| 3 | Check operational evidence | Explain what happens when a browser fails preflight or a client retries after losing the acceptance response. |
| 4 | Compare trade-offs and recovery | Use the diagnostic table to separate gateway access controls, throttling, integration failures, and backend latency. |

## Start-here bookmarks

- [REST and HTTP API comparison](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-vs-rest.html) for API type selection.
- [JWT authorizers](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-jwt-authorizer.html) for the checkout route.
- [Lambda integration payload formats](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-develop-integrations-lambda.html) for the request and response contract.
- [HTTP API access logging](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-logging.html) for the diagnostic exercise.
