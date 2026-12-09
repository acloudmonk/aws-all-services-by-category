# AWS End User Messaging Push

[Business Applications](README.md) · [Amazon Connect Customer](amazon-connect-customer.md) · [AWS End User Messaging SMS](aws-end-user-messaging-sms.md) · [Amazon EventBridge](../application-integration/amazon-eventbridge.md)

AWS End User Messaging Push sends messages via mobile push providers. Design device-token ownership, provider configuration, expiry and response handling for a fictional app.

References reviewed December 9, 2026.

## Official documentation and service essentials

- [Push User Guide](https://docs.aws.amazon.com/push-notifications/latest/userguide/what-is-service.html)
- [Messaging FAQ](https://aws.amazon.com/end-user-messaging/faqs/)
- [Messaging pricing](https://aws.amazon.com/end-user-messaging/pricing/)
- [Direct-send reference](https://docs.aws.amazon.com/push-notifications/latest/userguide/reference-send-message.html)
- [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/end-user-messaging.html)
- [Push application setup](https://docs.aws.amazon.com/push-notifications/latest/userguide/procedure-enable-push.html)
- [Amazon Pinpoint end-of-support notice](https://docs.aws.amazon.com/pinpoint/latest/userguide/migrate.html). The notice identifies mobile push among the APIs that continue.

## Topic-wise references

- **Provider options and application configuration.** Select supported APNs or FCM configuration matching the app and environment. Keep provider credentials in approved storage. Compare environment and app identity before evaluating a device token. [Provider options and application configuration](https://docs.aws.amazon.com/push-notifications/latest/userguide/procedure-enable-push.html)
- **Device registration and token status.** Coordinate registration, replacement and revocation with the application backend. A token identifies an app installation for a particular provider. Keep notification preferences and account ownership separate from the token. [Device registration and token status](https://docs.aws.amazon.com/end-user-messaging/latest/userguide/push-get-set-up-prerequisites.html)
- **Direct push and Pinpoint lifecycle.** AWS ended support for Amazon Pinpoint on October 30, 2026. Mobile push APIs continue under End User Messaging. Use current direct-send guidance and keep application audience and preference data in your own approved system. [Direct push and Pinpoint lifecycle](https://docs.aws.amazon.com/pinpoint/latest/userguide/migrate.html)
- **Delivery outcomes and expiration.** Set message purpose and expiry according to the experience. Classify provider responses and keep accepted device delivery distinct from a user reading the notification. Remove invalid tokens from the active set under a documented policy. [Delivery outcomes and expiration](https://docs.aws.amazon.com/push-notifications/latest/userguide/reference-send-message.html)

### Evaluate notification delivery for a fictional app

**Verification** Design exercise.

- **Requirements.** A resolved order case has a valid token, an expired token and a user who disabled notifications. The fixture includes a provider response for the first attempt and an unavailable token signal for the second.
- **Design.** Look up preference and token eligibility before modeling a send. Process results per installation and mark the invalid token for re-registration. Use an opaque request identifier in logs.
- **Trade-off.** Retrying a transient failure can benefit time-sensitive updates and needs a time limit. A stale or invalid-token condition calls for registration updates instead of blindly repeating the same request.
- **Expected result.** Only the eligible valid installation produces a ready intent. An invalid-token response remains observable and the preference-disabled user is skipped.

| Installation state | Expected result |
| --- | --- |
| Current token and approved notification preference | Produce a ready intent. |
| Invalid token returned by provider | Record the status and request registration refresh. |
| User disabled push | Withhold the intent. |

Use the [contact routing and follow-up fixture](amazon-connect-customer.md#simulate-order-support-routing-and-follow-up) as the shared source of abstract intents. This channel's provider responses are synthetic.

## Development and troubleshooting tools

- **Push works in one build and fails in another.** Compare app and environment registration, provider credentials, platform token and returned status. Verify the current provider requirements and expected registration lifecycle. [Troubleshooting reference](https://docs.aws.amazon.com/push-notifications/latest/userguide/procedure-enable-push.html)

## Videos and training

### Topic deep dives

- [Getting Started with Firebase Cloud Messaging on Android - Firecasts](https://www.youtube.com/watch?v=KPpK65BX80o) · Firebase. Review the Firebase registration and device token lifecycle. This is provider context. Use the AWS Push documentation for the AWS delivery request and current provider requirements.

Use the current AWS [application setup](https://docs.aws.amazon.com/push-notifications/latest/userguide/procedure-enable-push.html) and [direct-send reference](https://docs.aws.amazon.com/push-notifications/latest/userguide/reference-send-message.html) for the service workflow. Older Pinpoint campaign demos describe the retired campaign experience.

## DevOps and infrastructure as code

- **Push reference send request.** Version platform payload schemas, timeout and retry policies. Use a fake provider-response fixture before deployment and limit delivery status logs to necessary fields. [Push reference send request](https://docs.aws.amazon.com/push-notifications/latest/userguide/reference-send-message.html)

## Security and enterprise architecture

- **Provider credential and user preference controls.** Assign separate owners for app registration, credential rotation and preference policy. Keep lock-screen content sparse and exclude secrets and raw device tokens from reporting. [Provider credential and user preference controls](https://docs.aws.amazon.com/end-user-messaging/latest/userguide/push-get-set-up-prerequisites.html)

## Study plan

1. Read about [Provider options and application configuration](https://docs.aws.amazon.com/push-notifications/latest/userguide/procedure-enable-push.html) and watch [Getting Started with Firebase Cloud Messaging on Android - Firecasts](https://www.youtube.com/watch?v=KPpK65BX80o). Sketch provider registration and direct push setup. Distinguish app identity, device token and account preferences.
2. Work through [Evaluate notification delivery for a fictional app](#evaluate-notification-delivery-for-a-fictional-app). Trace the notification eligibility and invalid-token outcomes in the fictional app.
3. Choose response states that the application can report directly and identify what would require separate telemetry.

## Start-here bookmarks

- [Push User Guide](https://docs.aws.amazon.com/push-notifications/latest/userguide/what-is-service.html) for service boundaries.
- [Provider options and application configuration](https://docs.aws.amazon.com/push-notifications/latest/userguide/procedure-enable-push.html) for the first design decisions.
- [Evaluate notification delivery for a fictional app](#evaluate-notification-delivery-for-a-fictional-app) for a worked example and expected evidence.
