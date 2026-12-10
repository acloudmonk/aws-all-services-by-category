# AWS Wickr

[Business Applications](README.md) · [Amazon Chime SDK](amazon-chime-sdk.md) · [AWS IAM](../security-identity-compliance/aws-iam.md) · [Amazon S3](../storage/amazon-s3.md)

AWS Wickr provides encrypted communications for an organization. Design member and partner access, differentiate federation from sign-in, and trace administrative policy and retention requirements.

References reviewed December 9, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [Service guide](https://docs.aws.amazon.com/wickr/latest/adminguide/) | Read the service model and prerequisites. |
| [Service FAQ](https://aws.amazon.com/wickr/faqs/) | Review common use cases and operating constraints. |
| [Pricing](https://aws.amazon.com/wickr/pricing/) | Check the cost model and billing dimensions. |
| [API reference](https://docs.aws.amazon.com/wickr/latest/APIReference/) | Review the supported operations and the permissions they require. |
| [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/wickr.html) | Confirm limits, endpoint scope and Regional availability. |
| [Getting started](https://docs.aws.amazon.com/wickr/latest/adminguide/getting-started-step2.html) | Read the service model and prerequisites. |
| [Wickr SSO configuration](https://docs.aws.amazon.com/wickr/latest/adminguide/configure-sso.html) · [data retention](https://docs.aws.amazon.com/wickr/latest/adminguide/data-retention.html) | And |

## Topic-wise references

| Topic | What to learn | References |
| --- | --- | --- |
| Network and security groups | An organization establishes a network and operational settings. Decide which users and security groups can collaborate internally or across an approved boundary and who manages those changes. | [Network and security groups](https://docs.aws.amazon.com/wickr/latest/adminguide/getting-started-step2.html) |
| SSO and member lifecycle | Review identity-provider metadata and account assignment. Distinguish successful sign-in from acceptance into a network, relevant security groups and the ability to communicate with a partner. | [SSO and member lifecycle](https://docs.aws.amazon.com/wickr/latest/adminguide/configure-sso.html) |
| Federation and partner review | For an approved inter-organization workflow, review federation support and group policy. Test the allowed partner boundary and document how access is removed when the relationship ends. | [Federation and partner review](https://docs.aws.amazon.com/wickr/latest/adminguide/security-groups.html) |
| Retention and protected access | Evaluate administrative retention as a separate configured process. Review who can access retained records, how collection is verified and how retention and deletion responsibilities are assigned. | [Retention and protected access](https://docs.aws.amazon.com/wickr/latest/adminguide/data-retention.html) |

### Design a fictional supplier communication room

**Verification** Design exercise.

- **Requirements.** An internal support team needs to reach an approved supplier. A restricted group should have internal-only access under the fixture policy. A named owner must verify retention controls.
- **Design.** Define two group access policies and review the allowed federation relationship. Check membership, sign-in, group restrictions and retention evidence independently in the scenario.
- **Trade-off.** External collaboration supports coordination and adds identity and governance responsibilities. Retention depends on the intended configuration and access controls.
- **Expected result.** Designated staff reach the approved partner. Internal-only staff cannot use that external path. The retention owner verifies the selected group and policy.

| Member and policy | Outcome |
| --- | --- |
| Supplier liaison in the approved group | Expected partner path is available. |
| Internal-only member | No external partner route under the fixture policy. |
| Retention owner | Verifies retention evidence using the configured authorized path. |

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| A signed-in user cannot contact the supplier | Check the user's network and current group policy, approved federation controls and counterpart eligibility before changing the identity provider. | [Troubleshooting reference](https://docs.aws.amazon.com/wickr/latest/adminguide/security-groups.html) |

## Videos and training

### Foundations

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS Wickr \| Amazon Web Services](https://www.youtube.com/watch?v=qZp8F0x_axw) | Amazon Web Services | 2024-02 | Identify the network and collaboration boundary in the service overview. |

### Topic deep dives

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS On Air ft. Data retention using AWS Wickr](https://www.youtube.com/watch?v=UN5RXyFSDBY) | AWS Events | 2023-09 | Trace retention ownership and the decisions needed before turning on organizational capture. |
| [AWS Wickr \| Full Tutorial](https://www.youtube.com/watch?v=IjRino1s4gQ) | Wickr | 2022-10 | Follow a user-side walkthrough and identify what administration still needs to verify. |
| [Global Federation \| Calling Wickr Pro Contacts](https://www.youtube.com/watch?v=N_TM7-pKbNM) | Wickr | 2022-10 | Observe an older federation example. Apply current Wickr guides for the partner network and group policies. |

### Architecture and project walkthroughs

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS Wickr \| Product Demo](https://www.youtube.com/watch?v=kAE8h6LR2JI) | Wickr | 2022-10 | Identify the collaboration and calling workflow shown in the product demo. Map the approved external path to the fixture. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| Wickr administrative API | Automate only authorized administration tasks in the selected Region. Version desired policy and record changes to roles, members and groups. | [Wickr administrative API](https://docs.aws.amazon.com/wickr/latest/APIReference/) |
| AWS CLI and SDK | Inspect the request and response for `list-networks`. Compare service state and identifiers with those expected in the worked example. | [CLI list-networks](https://docs.aws.amazon.com/cli/latest/reference/wickr/list-networks.html) · [Boto3 wickr](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/wickr.html) |
| CI/CD or operational review | Use this expected result as the acceptance check. Designated staff reach the approved partner. Internal-only staff cannot use that external path. The retention owner verifies the selected group and policy. | [Wickr administrative API](https://docs.aws.amazon.com/wickr/latest/APIReference/) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Wickr retention and account controls | Restrict administration and retained-record access to assigned roles. Verify the retention path and escalation process and retire supplier access when the engagement ends. [Wickr retention and account controls](https://docs.aws.amazon.com/wickr/latest/adminguide/data-retention.html) |

## Study plan

| Step | Study or activity |
| --- | --- |
| 1 | Read about [Network and security groups](https://docs.aws.amazon.com/wickr/latest/adminguide/getting-started-step2.html) and watch [AWS Wickr \| Amazon Web Services](https://www.youtube.com/watch?v=qZp8F0x_axw). Draw member identity, security groups, federation and retention as separate controls. |
| 2 | Work through [Design a fictional supplier communication room](#design-a-fictional-supplier-communication-room). Review the two fictional groups and identify the expected partner and internal-only paths. |
| 3 | Propose evidence for a sign-in success followed by a failed external conversation, and name the retention owner. |

## Start-here bookmarks

- [Service guide](https://docs.aws.amazon.com/wickr/latest/adminguide/) for service boundaries.
- [Network and security groups](https://docs.aws.amazon.com/wickr/latest/adminguide/getting-started-step2.html) for the first design decisions.
- [Design a fictional supplier communication room](#design-a-fictional-supplier-communication-room) for a worked example and expected evidence.
