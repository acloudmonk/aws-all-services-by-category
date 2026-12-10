# Amazon WorkSpaces Secure Browser

[End User Computing](README.md) · [Amazon WorkSpaces Applications](amazon-workspaces-applications.md) · [Amazon WorkSpaces](amazon-workspaces.md) · [Amazon VPC](../networking-content-delivery/amazon-vpc.md) · [Amazon S3](../storage/amazon-s3.md)

WorkSpaces Secure Browser delivers a managed browser session for approved web resources. It is closed to new customers. Study how an existing portal separates identity, private application reachability and browser data controls, then design comparable tests for a successor.

References reviewed December 9, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [Secure Browser Administration Guide](https://docs.aws.amazon.com/workspaces-web/latest/adminguide/) | Read the service model and prerequisites. |
| [Secure Browser FAQ](https://aws.amazon.com/workspaces/secure-browser/faqs/) | Review common use cases and operating constraints. |
| [Secure Browser pricing](https://aws.amazon.com/workspaces/secure-browser/pricing/) | Check the cost model and billing dimensions. |
| [Secure Browser API reference](https://docs.aws.amazon.com/workspaces-web/latest/APIReference/Welcome.html) | Review the supported operations and the permissions they require. |
| [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/workspacesweb.html) | Confirm limits, endpoint scope and Regional availability. |
| [Portal settings](https://docs.aws.amazon.com/workspaces-web/latest/adminguide/portal-settings.html) | Read the service model and prerequisites. |
| [New customer availability notice](https://docs.aws.amazon.com/workspaces-web/latest/adminguide/workspaces-secure-browser-maintenance-mode.html) · [maintenance FAQ](https://docs.aws.amazon.com/workspaces-web/latest/adminguide/maintenance-mode-faqs.html) | And |

## Topic-wise references

| Topic | What to learn | References |
| --- | --- | --- |
| Portal, identity and browser session | The user reaches the configured portal, signs in through its identity provider and works inside the streamed browser. Confirm what the portal authorizes and where the target application applies its own user permissions. | [Portal, identity and browser session](https://docs.aws.amazon.com/workspaces-web/latest/adminguide/portal-settings.html) |
| Private application path | Network settings decide which subnets and security groups host the browser's network connection to approved destinations. Check the browser session's DNS and connectivity independently of the local user's portal access. | [Private application path](https://docs.aws.amazon.com/workspaces-web/latest/adminguide/setup-vpc.html) |
| Data movement boundaries | Review clipboard direction, file upload and download, printing, timeouts and browser settings. Test both allowed and denied cases using synthetic data and record which boundary enforced the outcome. | [Data movement boundaries](https://docs.aws.amazon.com/workspaces-web/latest/adminguide/user-settings.html) |
| Audit logging | User Access Logging streams critical events to Kinesis. Session Logger writes a broader set of selected session events to S3. Capture only necessary events, protect logs and review retention and downstream access. | [Audit logging](https://docs.aws.amazon.com/workspaces-web/latest/adminguide/user-logging.html) |
| Availability and transition | AWS closed onboarding for new customers on October 29, 2026. Existing portal operators should read the availability notice and compare the controls their workload requires. Keep portal access, application permissions and data controls separately testable during transition. | [Availability and transition](https://docs.aws.amazon.com/workspaces-web/latest/adminguide/workspaces-secure-browser-maintenance-mode.html) |

### Validate a fictional partner portal policy

**Verification** Design exercise.

- **Requirements.** Ten contractors need a private supplier web application using an existing portal. They should sign in and read assigned records. Download and printing must be blocked. The test data is synthetic.
- **Design.** Test portal authentication, application entitlement, private DNS and browser data controls separately. Require the same approved and denied outcomes from a candidate replacement.
- **Trade-off.** Restricting data movement reduces some exposure paths and introduces workflow friction. The application still enforces permissions on records, and audit collection needs a defined purpose and retention plan.
- **Expected result.** An assigned user can open the application and read an allowed record. An unassigned identity has no access, and an allowed user cannot download or print under the fixture policy.

| Identity or action in exercise | Expected evidence |
| --- | --- |
| Assigned contractor opens the portal and approved app | Portal authentication, session availability and app authorization succeed. |
| Unassigned contractor attempts portal access | Authorization denies access. |
| Assigned contractor tries to download or print | Browser controls block the requested action. |
| Private name cannot be resolved by the browser session | Portal sign-in succeeds and network triage starts with the browser session's DNS. |

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| A user opens the portal but the target application times out | Check whether a managed browser session starts, then compare DNS, routing, security rules and target application reachability from the configured portal network. | [Troubleshooting reference](https://docs.aws.amazon.com/workspaces-web/latest/adminguide/user-troubleshooting.html) |
| Expected session events never arrive | Confirm the logging mode, event selection and configured destination. Review the applicable S3 or Kinesis permissions and the expected delivery behavior before assuming the event was absent. | [Troubleshooting reference](https://docs.aws.amazon.com/workspaces-web/latest/adminguide/user-logging.html) |

## Videos and training

### Foundations

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS End User Computing Day: AWS On Air ft. Secure browser access with Amazon WorkSpaces Web](https://www.youtube.com/watch?v=TKIsYjqIJRw) | AWS Events | 2023-10 | Identify how the older WorkSpaces Web service serves a managed browser session and compare the demonstration with the current availability notice. |

### Topic deep dives

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS End User Computing Day: AWS On Air ft. Improve security of web-based workloads - WorkSpaces Web](https://www.youtube.com/watch?v=PFgY5Fo2aCc) | AWS Events | Unknown | Trace portal data controls for web-based workloads and compare them with the blocked download and print cases in the example. |

### Architecture and project walkthroughs

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS re:Invent 2022 - What’s new with Amazon WorkSpaces, AppStream 2.0 & WorkSpaces Web (EUC202)](https://www.youtube.com/watch?v=2HMPC6gXKmc) | AWS Events | 2022-12 | Use the WorkSpaces Web portion of this earlier multi-service conference session to compare browser sessions with full desktops and app streams. Apply current availability and portal guidance. |

The product demos predate the onboarding restriction. Use [portal settings](https://docs.aws.amazon.com/workspaces-web/latest/adminguide/portal-settings.html) for current details and the [maintenance FAQ](https://docs.aws.amazon.com/workspaces-web/latest/adminguide/maintenance-mode-faqs.html) for availability and replacement guidance.

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| CloudFormation WorkSpacesWeb Portal | Review the associated network, browser and user settings and the identity provider. Version the expected application paths and data control matrix with the portal configuration. | [CloudFormation WorkSpacesWeb Portal](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-workspacesweb-portal.html) |
| Terraform AWS provider | Review the resource arguments, state and documented update behavior alongside the guide’s design requirements. | [Terraform workspacesweb_portal](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/workspacesweb_portal) |
| AWS CLI and SDK | Inspect the request and response for `get-portal`. Compare service state and identifiers with those expected in the worked example. | [CLI get-portal](https://docs.aws.amazon.com/cli/latest/reference/workspaces-web/get-portal.html) · [Boto3 workspaces-web](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/workspaces-web.html) |
| CI/CD or operational review | Use this expected result as the acceptance check. An assigned user can open the application and read an allowed record. An unassigned identity has no access, and an allowed user cannot download or print under the fixture policy. | [CloudFormation WorkSpacesWeb Portal](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-workspacesweb-portal.html) |

## Security and enterprise architecture

- **Data protection in Secure Browser.** Separate portal operators, private app owners and the audit team. Review sensitive URL and session data handling. Use approved app and identity boundaries and verify protection before migrating an existing workflow. [Data protection in Secure Browser](https://docs.aws.amazon.com/workspaces-web/latest/adminguide/data-protection.html)
- Audit controls at the destination as well as the portal. Application authorization still decides which records are visible. Use the browser controls to govern session data paths and the logging policy to govern who may read the recorded events. [Configuring user settings](https://docs.aws.amazon.com/workspaces-web/latest/adminguide/user-settings.html)

## Study plan

| Step | Study or activity |
| --- | --- |
| 1 | Start with the [Secure Browser Administration Guide](https://docs.aws.amazon.com/workspaces-web/latest/adminguide/) and [AWS End User Computing Day: AWS On Air ft. Secure browser access with Amazon WorkSpaces Web](https://www.youtube.com/watch?v=TKIsYjqIJRw). Draw the identity and private application paths and identify the service availability check. |
| 2 | Work through [Validate a fictional partner portal policy](#validate-a-fictional-partner-portal-policy). Review the contractor acceptance matrix. Identify which checks belong to the portal, which belong to the application and which govern local download or printing. |
| 3 | Compare the two logging modes and identify the evidence an approved successor would have to retain for a migration pilot. |

## Start-here bookmarks

- [Secure Browser Administration Guide](https://docs.aws.amazon.com/workspaces-web/latest/adminguide/) for the main components and dependencies.
- [Portal, identity and browser session](https://docs.aws.amazon.com/workspaces-web/latest/adminguide/portal-settings.html) for the first design decisions.
- [Validate a fictional partner portal policy](#validate-a-fictional-partner-portal-policy) for a concrete design and its expected evidence.
