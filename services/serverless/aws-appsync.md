# AWS AppSync

[Serverless](README.md) · [Amazon API Gateway](amazon-api-gateway.md) · [Amazon DynamoDB](../databases/amazon-dynamodb.md) · [AWS Lambda](../compute/aws-lambda.md) · [Amazon EventBridge](../application-integration/amazon-eventbridge.md) · [AWS IAM](../security-identity-compliance/aws-iam.md)

AWS AppSync provides a managed GraphQL API and a managed Events API. Learn to resolve data for one authorized caller, decide how clients receive updates, and recover a status view after a reconnect or out-of-order event. References reviewed December 8, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [AppSync overview](https://aws.amazon.com/appsync/) · [FAQ](https://aws.amazon.com/appsync/faqs/) | Compare GraphQL, subscriptions, and event APIs for client applications. |
| [GraphQL Developer Guide](https://docs.aws.amazon.com/appsync/latest/devguide/what-is-appsync.html) · [AppSync Events User Guide](https://docs.aws.amazon.com/appsync/latest/eventapi/) | Review the schema, data source and resolver model, and separately learn event channels, namespaces and handlers. |
| [Design a GraphQL schema](https://docs.aws.amazon.com/appsync/latest/devguide/designing-your-schema.html) · [Get started with AppSync Events](https://docs.aws.amazon.com/appsync/latest/eventapi/event-api-getting-started.html) | Read through a basic GraphQL API and a managed publish/subscribe workflow. |
| [Pricing](https://aws.amazon.com/appsync/pricing/) · [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/appsync.html) · [Service API](https://docs.aws.amazon.com/appsync/latest/APIReference/Welcome.html) | Check query and mutation volume, real-time messages and connection demand, data-source invocations, and applicable quotas. Review API resource properties. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Schema and operations](https://docs.aws.amazon.com/appsync/latest/devguide/designing-your-schema.html) · [Resolver reference](https://docs.aws.amazon.com/appsync/latest/devguide/resolver-reference-overview-js.html) | The schema defines queries, mutations and subscriptions. A resolver maps a field to application logic and supported data sources. Use a unit resolver for a single operation or a pipeline when a field needs staged authorization, lookup or transformation. |
| [GraphQL auth modes](https://docs.aws.amazon.com/appsync/latest/devguide/security-authz.html) | Pick an authorization mode for how the caller is identified. Then check object-level access in resolver or data-source logic. A verified user may read only the order status records within that user's authorized scope. |
| [GraphQL subscriptions](https://docs.aws.amazon.com/appsync/latest/devguide/aws-appsync-real-time-data.html) · [Enhanced filtering](https://docs.aws.amazon.com/appsync/latest/devguide/aws-appsync-real-time-enhanced-filtering.html) | AppSync GraphQL subscriptions use a schema-linked mutation to publish a result. Review the mutation's selection set and subscription filters. Derive access from verified identity and scope the filter for the subscriber. Direct writes to a data store need an explicit publishing path. |
| [Events channels and namespaces](https://docs.aws.amazon.com/appsync/latest/eventapi/channel-namespaces.html) · [Events authorization](https://docs.aws.amazon.com/appsync/latest/eventapi/configure-event-api-auth.html) | A namespace groups event channels and defines authorization and optional processing hooks. Make publisher and subscriber access decisions separately and enforce the appropriate channel boundary. |
| [Events publishing](https://docs.aws.amazon.com/appsync/latest/eventapi/publish-http.html) · [WebSocket protocol](https://docs.aws.amazon.com/appsync/latest/eventapi/event-api-websocket-protocol.html) | A service can publish over HTTP, while subscribed clients get updates over WebSocket. Design a separate source of current state so a reconnect can recover from missed updates. |
| [GraphQL query limits](https://docs.aws.amazon.com/appsync/latest/devguide/configuration-limits.html) · [Caching](https://docs.aws.amazon.com/appsync/latest/devguide/enabling-caching.html) | Limit costly query depth and resolver fan-out where applicable. When introducing caching, review caller-specific cache keys and freshness before exposing private or changing data. |

### Show the status of an accepted order

**Design exercise** using fictional inputs.

The authenticated order request returns `order-104` with `statusVersion = 1`. The RDS ledger remains the source of record. The fulfillment workflow records a new order status version with each ledger transition and emits approved events containing that version. The status version orders updates for one order. The separate schema version describes the event format. A projection worker upserts a compact DynamoDB status item and accepts an event only when the incoming version is newer than the stored one. The publisher uses the stable event ID and publishes along an explicit delivery path. The application can query current status even if real-time delivery was interrupted.

| Decision | Design and expected result |
| --- | --- |
| Read current status | Use a GraphQL `getOrderStatus(orderId)` query backed by a DynamoDB resolver. The resolver maps verified caller identity to the tenant and shopper key space. A user-supplied order ID determines the item to look up within that authorized scope. |
| Push a status hint | Publish to the AppSync Events channel `/orders/tenant-demo/shopper-demo/order-104` from an authorized backend identity. The namespace's subscribe handler checks the authenticated tenant and shopper against the channel segments. The publisher derives those segments from trusted order ownership. |
| Reject broad subscriptions | The user-facing namespace allows only the exact per-order path shape. The handler checks the channel segments from the event context and the tenant and shopper values from verified identity. It rejects wildcard requests and any identity mismatch. [Event API handler context](https://docs.aws.amazon.com/appsync/latest/eventapi/context-reference.html) A service publisher uses a separate permission path. |
| Recover after a disconnect | Subscribe and query the current status with a reconciliation step. Track `statusVersion` and ignore old or repeated updates. A notification can prompt a fresh query. After reconnecting, obtain a current snapshot regardless of whether an update was received while offline. |
| Keep data contracts separate | The view contains the order ID, status and version. Sensitive ledger data stays in the authorized backend. In this design, update the projection and persist its publish record in the same DynamoDB transaction. A relay can retry the hint with the stable event ID after an ambiguous response. |

```json
{
  "eventId": "evt-104-fulfilled-v1",
  "orderId": "order-104",
  "status": "FULFILLED",
  "statusVersion": 2
}
```

A client can recover current state with this GraphQL selection:

```graphql
query CurrentOrderStatus {
  getOrderStatus(orderId: "order-104") {
    orderId
    status
    statusVersion
  }
}
```

If v2 is processed before a late v1, the authorization scope remains the same and the conditional update retains v2. The client that reconnects can retrieve it through the query. The GraphQL plus Events design uses separate API contracts and gives the backend a channel-based publishing interface. A GraphQL-only design can use a controlled mutation that resolves the appropriate status fields and triggers a verified, scoped subscription. [AppSync Events handlers](https://docs.aws.amazon.com/appsync/latest/eventapi/channel-namespace-handlers.html) · [GraphQL subscriptions](https://docs.aws.amazon.com/appsync/latest/devguide/aws-appsync-real-time-data.html) · [DynamoDB conditional expressions](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Expressions.ConditionExpressions.html)

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| A GraphQL response contains partial data and an error | Inspect the GraphQL errors, field path and resolver logs. Check whether the selected auth mode was accepted, which resolver ran, and whether the data-source role and ownership rules permit that lookup. | [AppSync CloudWatch monitoring](https://docs.aws.amazon.com/appsync/latest/devguide/monitoring.html) |
| GraphQL query sees the new status but the subscription stayed quiet | In a GraphQL subscription design, trace the triggering mutation, its selection set and filter values. In the Events design, check publisher acknowledgement, channel namespace, subscriber authorization, and reconnection. The snapshot and publish paths have independent checkpoints. | [GraphQL subscriptions](https://docs.aws.amazon.com/appsync/latest/devguide/aws-appsync-real-time-data.html) · [Event API WebSocket protocol](https://docs.aws.amazon.com/appsync/latest/eventapi/event-api-websocket-protocol.html) |
| Subscriber receives v1 after observing v2 | Check the stable event ID and version through projection, publication, and client handling. Compare against an authorized snapshot. Confirm that both the projection and the view model retain the newest known version. | [DynamoDB condition expressions](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Expressions.ConditionExpressions.html) |
| One shopper can subscribe to more orders than expected | Compare the auth mode with namespace and handler rules. Check normalization, wildcard requests, and the tenant and shopper values derived from authenticated identity. Use fixtures for a valid same-owner request and a failing cross-owner request. | [Events authorization](https://docs.aws.amazon.com/appsync/latest/eventapi/configure-event-api-auth.html) · [Writing event handlers](https://docs.aws.amazon.com/appsync/latest/eventapi/writing-event-handlers.html) |

## Videos and training

Use public recordings as viewing material. Consult current AWS documentation for service behavior, quotas, and interface differences.

### Foundations

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Creating Your First AWS AppSync GraphQL API](https://www.youtube.com/watch?v=_ayZeVjwRPk) | Amazon Web Services | 2018-11 | Create a first GraphQL API and understand the schema workflow. |
| [Executing Queries within the AWS AppSync Console](https://www.youtube.com/watch?v=SxwMHqRUrBk) | Amazon Web Services | 2018-11 | Read GraphQL selection sets and execute example queries in the AppSync console. |

### Topic deep dives

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS re:Invent 2020: Unify access to siloed data with AWS AppSync GraphQL resolvers](https://www.youtube.com/watch?v=wj33jJ6DQdo) | AWS Events | 2021-02 | Combine data sources and map fields through resolvers. Use the current JavaScript runtime guide when adapting older examples. |
| [How do I configure an AWS AppSync schema to handle nested JSON data in DynamoDB?](https://www.youtube.com/watch?v=nz4ErDhcwVY) | Amazon Web Services | 2022-10 | Map nested JSON document fields to an AppSync schema. |
| [Implementing GraphQL API security best practices with AWS AppSync \| AWS Events](https://www.youtube.com/watch?v=1ASMLeJ_15U) | AWS Events | 2022-02 | Design GraphQL authorization controls and validate access boundaries. |
| [Filtering GraphQL Subscriptions with Arguments with AWS Amplify & AWS AppSync](https://www.youtube.com/watch?v=CeeoFqE2OU0) | Nader Dabit | 2020-12 | Understand GraphQL subscription arguments and their basic filtering behavior. Pair this with current identity-based filtering guidance. |
| [AWS re:Invent 2020: Best practices to securely operate GraphQL at scale with AWS AppSync](https://www.youtube.com/watch?v=f6jupY6inDM) | AWS Events | 2021-02 | Historical session on operating GraphQL securely at scale. Use the current docs for runtime and feature details. |
| [Building Real-Time Applications at Scale \| Serverless Office Hours](https://www.youtube.com/watch?v=BEYav6kl0vM) | AWS Events | 2026-04 | Evaluate the real-time Events service, channel-based updates, and delivery architecture. |

### Architecture and project walkthroughs

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS Summit London 2025 - Building real-time interactive applications with AWS AppSync](https://www.youtube.com/watch?v=wX6koR0kJ0I) | AWS Events | 2025-11 | Design interactive client applications with AppSync. |
| [AWS Workshop: Build a real-time multiplayer game with AWS Amplify & AWS AppSync](https://www.youtube.com/watch?v=ZVcLy7_05YQ) | RS School in English | 2023-09 | Follow a multiplayer application workshop and trace client-side update handling. |
| [Next.js with AWS Amplify Gen 2 Ultimate Guide (With AppSync Events)](https://www.youtube.com/watch?v=fRG4HllTkfs) | AWS Developers | 2025-04 | Independent Next.js and Amplify Gen 2 walkthrough that includes AppSync Events. |
| [AWS re:Invent 2022 - Create real-time, event-driven apps w/Amazon EventBridge & AWS AppSync (FWM315)](https://www.youtube.com/watch?v=zFk-iePwyY8) | AWS Events | 2022-11 | Study an EventBridge and GraphQL integration that predates the dedicated AppSync Events API. |
| [Building GraphQL APIs with AWS AppSync \| AWS CDK \| AWS Amplify \| Zero to Hero Tutorial for Beginners](https://www.youtube.com/watch?v=5cqotVEkaVc) | Coderjony | 2024-08 | Independent GraphQL application walkthrough using AWS CDK and Amplify. |
| [Building Serverless SAM Applications with GraphQL and AWS AppSync and Cognito](https://www.youtube.com/watch?v=RQ634iOKHVQ) | Cloud Guru | 2024-12 | Trace a sample AppSync, Cognito, and AWS SAM application across its identity and data boundaries. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| AWS CloudFormation | Review the GraphQL API auth modes, schema, data sources, resolver runtime and access roles together. For the Event API, review namespace configuration, connection and publish or subscribe auth modes, and handler code as separate resources. Keep schema and event fixtures that test authorization, mixed versions, and subscription routing. Add schema fields compatibly and account for older clients on reconnect. | [CloudFormation AppSync resources](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/AWS_AppSync.html) · [GraphQL Resolver resource](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-appsync-resolver.html) · [ChannelNamespace resource](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-appsync-channelnamespace.html) |
| Terraform AWS provider | Review resolver type, data source and field-level authorization. Check the input and response contract with a sample operation. | [Terraform appsync_resolver](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/appsync_resolver) |
| AWS CLI and SDK | Inspect the request and response for `get-resolver`. Compare service state and identifiers with those expected in the worked example. | [CLI get-resolver](https://docs.aws.amazon.com/cli/latest/reference/appsync/get-resolver.html) · [Boto3 appsync](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/appsync.html) |
| CI/CD or operational review | Use the worked example to define the expected result and the evidence required before approving a configuration change. Review the rollback or handoff where applicable. | [CloudFormation AppSync resources](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/AWS_AppSync.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Security and operational ownership | The API owner sets authorization modes, channel policies, query limits and logging. The ledger and projection owners define order ownership, versioning and repeat handling. Scope service publishers separately from browser subscribers, avoid placing credentials or personal information in events and log payloads, and protect identity-sensitive cache entries. Establish a read-after-reconnect process, alert on write-to-publish lag, and estimate query, message and connection load independently. [GraphQL auth](https://docs.aws.amazon.com/appsync/latest/devguide/security-authz.html) · [Events auth](https://docs.aws.amazon.com/appsync/latest/eventapi/configure-event-api-auth.html) · [AppSync pricing](https://aws.amazon.com/appsync/pricing/) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Read and map the core concepts | Define an order-status field and its authorized data path to DynamoDB. Explain which identity controls the lookup. |
| 2 | Work through the example | Trace an update through either a GraphQL mutation and subscription or an AppSync Events publish and subscribe path. |
| 3 | Check operational evidence | Compare v1 and v2 delivery in order, out of order, and across a disconnect. Explain when to fetch a fresh snapshot. |
| 4 | Compare trade-offs and recovery | Review two authorized channel requests and two cross-owner or wildcard requests and predict the handler decisions. |

## Start-here bookmarks

- [GraphQL resolver reference](https://docs.aws.amazon.com/appsync/latest/devguide/resolver-reference-overview-js.html) for the authorized lookup.
- [GraphQL subscriptions](https://docs.aws.amazon.com/appsync/latest/devguide/aws-appsync-real-time-data.html) for mutation-triggered updates.
- [Event namespaces](https://docs.aws.amazon.com/appsync/latest/eventapi/channel-namespaces.html) for per-order channel design.
- [Event API authorization](https://docs.aws.amazon.com/appsync/latest/eventapi/configure-event-api-auth.html) for separate publisher and subscriber scopes.
