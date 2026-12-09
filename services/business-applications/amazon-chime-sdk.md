# Amazon Chime SDK

[Business Applications](README.md) · [Amazon Connect Customer](amazon-connect-customer.md) · [AWS Lambda](../compute/aws-lambda.md) · [Amazon S3](../storage/amazon-s3.md)

Amazon Chime SDK adds communications capabilities to an application. Design who creates meetings and attendee credentials, how users join, and which media and messaging functions the application actually needs.

References reviewed December 9, 2026.

## Official documentation and service essentials

- [Service guide](https://docs.aws.amazon.com/chime-sdk/latest/dg/what-is-chime-sdk.html)
- [Service FAQ](https://aws.amazon.com/chime/chime-sdk/faq/)
- [Pricing](https://aws.amazon.com/chime/chime-sdk/pricing/)
- [API reference](https://docs.aws.amazon.com/chime-sdk/latest/APIReference/welcome.html)
- [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/chime-sdk.html)
- [Getting started](https://docs.aws.amazon.com/chime-sdk/latest/dg/meetings-sdk.html)
- [Chime SDK messaging](https://docs.aws.amazon.com/chime-sdk/latest/dg/using-the-messaging-sdk.html) and [PSTN Audio availability](https://docs.aws.amazon.com/chime-sdk/latest/ag/sip-applications-maintenance-mode.html). AWS documents the SDK separately from the discontinued Chime application.

## Topic-wise references

- **Application, meeting and attendee.** The application backend creates a meeting and supplies attendee credentials to authorized clients. Keep the application's login and room membership checks on the backend. The client manages its audiovisual join and device state. [Application, meeting and attendee](https://docs.aws.amazon.com/chime-sdk/latest/dg/meetings-sdk.html)
- **Media path and permissions.** Review control and media Regions, client permissions and endpoint connectivity. Compare service events with the client experience and test microphone, camera and screen sharing separately. [Media path and permissions](https://docs.aws.amazon.com/chime-sdk/latest/dg/chime-sdk-meetings-regions.html)
- **Capture and storage.** Treat capture as a separate media pipeline with its own purpose, permissions and lifetime. Grant the capture workflow access to the intended destination, then validate output membership and retention. [Capture and storage](https://docs.aws.amazon.com/chime-sdk/latest/dg/media-pipelines.html)
- **Messaging and telephony scope.** Messaging uses channels and membership independent of a meeting. SDK voice features have separate network and operational requirements. AWS put PSTN Audio into maintenance and closed it to new customers. Use the official notice when interpreting SIP media application examples. [PSTN Audio maintenance notice](https://docs.aws.amazon.com/chime-sdk/latest/ag/sip-applications-maintenance-mode.html) [Messaging and telephony scope](https://docs.aws.amazon.com/chime-sdk/latest/dg/using-the-messaging-sdk.html)

### Design a support co-browsing call

**Verification** Design exercise.

- **Requirements.** An order agent invites one signed-in customer to a support video call. A third person with a copied page URL should have no room access. No recording is requested.
- **Design.** Authorize room membership in the backend before creating an attendee. Evaluate join success, device permission and network transport as distinct milestones.
- **Trade-off.** A separate authorization check gives the application control of who joins and adds backend and token lifecycle work. Capturing media would require a separate approved workflow.
- **Expected result.** The authorized agent and customer can receive attendance grants. The unassigned user cannot join, and a microphone permission error can be distinguished from meeting authorization.

| Case | Expected evidence |
| --- | --- |
| Assigned customer and agent | Each receives an attendee grant after authorization. |
| Copied URL from a third identity | The backend denies the attendee grant. |
| Assigned client cannot start a microphone | The client has joined and device permission is checked separately. |

## Development and troubleshooting tools

- **Sign-in succeeds but the join fails.** Compare the application's authorization decision, meeting identity and attendee context before inspecting audio. A missing grant differs from a granted attendee whose client cannot negotiate media. [Troubleshooting reference](https://docs.aws.amazon.com/chime-sdk/latest/dg/meetings-sdk.html)
- **The meeting runs but media capture is missing.** Inspect pipeline creation and lifecycle evidence and the destination permissions. Compare your expected artifact list with what the configured pipeline produces. [Troubleshooting reference](https://docs.aws.amazon.com/chime-sdk/latest/dg/media-pipelines.html)

## Videos and training

### Foundations

- [Amazon Chime SDK Overview](https://www.youtube.com/watch?v=FHNxywAprSM) · Amazon Web Services. Identify client media, meeting control and messaging boundaries.

### Topic deep dives

- [Amazon Chime SDK Demo and Code Walkthrough](https://www.youtube.com/watch?v=xAEaCzYLlt4) · Amazon Web Services. Follow how the sample backend and client divide meeting creation and join responsibilities. Check current service namespaces before using code shown.
- [Building Real-Time Audio and Video Calling in Your Applications with the Amazon Chime SDK](https://www.youtube.com/watch?v=v9KFalEv6gw) · AWS Developers. Trace the calling workflow and the client and backend evidence available at each stage.
- [Transform your contact center with Conversational AI and Real-time Call Analytics](https://www.youtube.com/watch?v=lIRwLvaFl70) · AWS Developers. Identify where call analytics and media processing fit alongside a contact flow and where to limit recording access.

### Architecture and project walkthroughs

- [AWS re:Invent 2021 - Embed scalable communication services into applications with AWS](https://www.youtube.com/watch?v=CM48Y_Uu_EU) · AWS Events. Compare embedded communications architectures and identify which use cases require separate provider capabilities.
- [AWS Summit DC 2021: Blackboard delivers quality classes with Amazon Chime SDK](https://www.youtube.com/watch?v=oumZm4JK6a4) · AWS Events. Study a real education communications example and compare monitoring and session management with the support fixture.

## DevOps and infrastructure as code

- **Chime SDK Meetings API.** Version room authorization and meeting creation as separate backend behavior. Track meeting and attendee events with opaque correlation IDs and keep join credentials out of logs. [Chime SDK Meetings API](https://docs.aws.amazon.com/chime-sdk/latest/APIReference/API_meeting-chime_CreateMeeting.html)

## Security and enterprise architecture

- **Chime SDK security.** Separate meeting creation, recording administration and application user roles. Scope media and recording access and document retention, end-user notification and cleanup. [Chime SDK security](https://docs.aws.amazon.com/chime-sdk/latest/ag/security.html)

## Study plan

1. Read about [Application, meeting and attendee](https://docs.aws.amazon.com/chime-sdk/latest/dg/meetings-sdk.html) and watch [Amazon Chime SDK Overview](https://www.youtube.com/watch?v=FHNxywAprSM). Map the backend authorization and client join sequence.
2. Work through [Design a support co-browsing call](#design-a-support-co-browsing-call). Review the allowed and denied room requests and predict the evidence from a failed microphone check.
3. Describe which new permissions and evidence a recording workflow would need.

## Start-here bookmarks

- [Service guide](https://docs.aws.amazon.com/chime-sdk/latest/dg/what-is-chime-sdk.html) for service boundaries.
- [Application, meeting and attendee](https://docs.aws.amazon.com/chime-sdk/latest/dg/meetings-sdk.html) for the first design decisions.
- [Design a support co-browsing call](#design-a-support-co-browsing-call) for a worked example and expected evidence.
