# AWS Account Management

[Management & Governance](README.md) · [AWS Organizations](aws-organizations.md) · [AWS IAM](../security-identity-compliance/aws-iam.md)

AWS Account Management manages settings and contact details for AWS accounts. Identify account settings that need central ownership and route security, billing, and operations notices appropriately. References reviewed December 9, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [User guide](https://docs.aws.amazon.com/accounts/latest/reference/) | Read the service model, supported workflows, and getting-started material. |
| [Official product or reference page](https://docs.aws.amazon.com/accounts/latest/reference/managing-accounts.html) | Check common questions, availability, and product scope. |
| [Account Management API](https://docs.aws.amazon.com/accounts/latest/reference/API_Operations.html) | Check available operations, properties, or workflow prerequisites. |
| [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/account-access.html) | Check the service limits, available endpoints, and related scope for the design. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Primary and alternate contacts](https://docs.aws.amazon.com/accounts/latest/reference/manage-acct-update-contact-alternate.html) | Separate account ownership information from the role-based contacts for billing, security, and operations. |
| [Organization integration](https://docs.aws.amazon.com/accounts/latest/reference/using-orgs.html) | Central actions depend on trusted access, caller permissions, and the API’s rules for management or delegated administrator accounts. |

### Contact maintenance after reorganization

**Design exercise** using fictional inputs.

A fictional organization has three workload accounts whose security notifications must reach one monitored queue.

Plan a central update of security alternate contacts for the member accounts. Keep billing and operations queues separately owned.

Central updates reduce per-account drift. Verify the organization relationship and ownership before making a bulk change.

The fictional inventory can report the intended contact class and recipient for every account, with a named backup owner for each queue.

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| A member contact update is denied | Check organization membership and trusted access, the caller’s authority, and whether the request addresses the management account or a member account. | [AWS guidance](https://docs.aws.amazon.com/accounts/latest/reference/using-orgs-trusted-access.html) |

## Videos and training

Use public recordings as viewing material. Consult the linked AWS documentation for current service behavior and interface details.

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [How do I change the email address that's associated with my AWS account?](https://www.youtube.com/watch?v=AxW9Rpek9jo) | Amazon Web Services | 2022-09 | Primary account email workflow and ownership. |
| [How do I manage multiple AWS accounts together using AWS Organizations?](https://www.youtube.com/watch?v=9LkX3mb3ceQ) | Amazon Web Services | 2022-09 | Related context on managing accounts in Organizations. |
| [How do I add or update billing contact information?](https://www.youtube.com/watch?v=c-zqzo4ivvA) | Amazon Web Services | 2024-11 | Billing contact workflow and escalation ownership. |

Use the [alternate contacts guide](https://docs.aws.amazon.com/accounts/latest/reference/manage-acct-update-contact-alternate.html) for the organization-level workflow.

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| Configuration and scope review | Review ContactType, account targeting, and permissions on paper. Record changes without embedding real contact information in the repository. | [Implementation reference](https://docs.aws.amazon.com/accounts/latest/reference/API_PutAlternateContact.html) |
| AWS CLI and SDK | Read the requested contact type for the intended account. Compare authorized management or delegated-administrator context and keep contact data out of shared evidence. | [CLI get-alternate-contact](https://docs.aws.amazon.com/cli/latest/reference/account/get-alternate-contact.html) · [Boto3 account](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/account.html) |
| CI/CD or operational review | Reconcile an inventory of synthetic security, billing, and operations contacts against an approved owner list. Require an authorized reviewer for exceptions and avoid storing real contact values. | [AWS Account Management guidance](https://docs.aws.amazon.com/accounts/latest/reference/API_GetAlternateContact.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Account owner and contact data boundaries | Use controlled organizational addresses and review escalation coverage when a team changes. [AWS architecture or security guidance](https://docs.aws.amazon.com/prescriptive-guidance/latest/aws-startup-security-baseline/acct-01.html) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Read the service guide and compare the components in the topic table. | Read the user guide and explain the difference between primary and alternate contacts and organization integration in this service. |
| 2 | Work through [Contact maintenance after reorganization](#contact-maintenance-after-reorganization). | Assign owners to three fictitious alternate contacts and outline how to detect a stale value. |
| 3 | Review the troubleshooting evidence and the change decision. | Use the sample symptom, “A member contact update is denied”, to choose the first check and explain how its result would change the next check. |

## Start-here bookmarks

- [User guide](https://docs.aws.amazon.com/accounts/latest/reference/) for the supported workflow and the prerequisites.
- [Primary and alternate contacts](https://docs.aws.amazon.com/accounts/latest/reference/manage-acct-update-contact-alternate.html) before sketching the worked design.
- [Troubleshooting reference](https://docs.aws.amazon.com/accounts/latest/reference/using-orgs-trusted-access.html) when reviewing the fictional symptom.
