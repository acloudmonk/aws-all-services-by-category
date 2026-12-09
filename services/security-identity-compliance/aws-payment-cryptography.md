# AWS Payment Cryptography

[Security, Identity & Compliance](README.md) · [AWS KMS](../cryptography-pki/aws-kms.md) · [AWS IAM](aws-iam.md)

AWS Payment Cryptography provides managed cryptographic key management and supported operations for payments. Learn to separate key management from permitted data operations and to audit lifecycle ownership.

References reviewed December 9, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [Payment Cryptography User Guide](https://docs.aws.amazon.com/payment-cryptography/latest/userguide/what-is.html) | Separate key administration from application-side payment operations. |
| [FAQ](https://aws.amazon.com/payment-cryptography/faqs/) | Check supported algorithms, integrations and key-management responsibilities. |
| [Pricing](https://aws.amazon.com/payment-cryptography/pricing/) | Estimate operation and key-related costs for the proposed use. |
| [Control Plane API](https://docs.aws.amazon.com/payment-cryptography/latest/APIReference/API_CreateKey.html) | Review key attributes, use and modes on the control plane. |
| [AWS security reference project](https://aws.amazon.com/blogs/industries/best-practices-for-securing-aws-payment-cryptography-deployments/) | Map key ownership, permissions and observability to a deployment design. |
| [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/payment-cryptography.html) | Check Regional support and request quotas. |

## Topic-wise references

| Topic | What to learn | References |
| --- | --- | --- |
| Management and data planes | Separate administrators who create and manage keys from applications authorized to perform specific payment operations. Check supported algorithms and attribute compatibility for the actual workload. | [Least-privilege architecture and key management](https://aws.amazon.com/blogs/industries/best-practices-for-securing-aws-payment-cryptography-deployments/) · [Service overview](https://docs.aws.amazon.com/payment-cryptography/latest/userguide/what-is.html) |
| Key lifecycle | Track approved key ownership, usage and transition state. Review import or rotation only through supported and approved procedures. Keep key material out of logs and development fixtures. | [Payment Cryptography key management](https://docs.aws.amazon.com/payment-cryptography/latest/userguide/keys-manage.html) |
| Operational controls | Verify identity, allowed use, data handling obligations and audit evidence separately. Use fictional operation identifiers for any learning example. | [Payment Cryptography security controls](https://docs.aws.amazon.com/payment-cryptography/latest/userguide/security.html) |

### Review fictional key permissions

**Verification** Design exercise.

- **Requirements.** A payment app needs an approved operation under an existing key. A separate operator manages key metadata and rotation approval.
- **Design.** Record identities, key purpose and permitted operations. Review audit records for management and data-plane events separately.
- **Trade-off.** Separating roles reduces cross-scope access but requires clear rotation and recovery ownership.
- **Expected result.** Application access is limited to the intended purpose and key lifecycle approval stays with designated operators.

| Observation | First check or decision |
| --- | --- |
| App identity and approved key purpose | Allow only defined operations through review |
| Operator requested to use payment key directly | Escalate according to the separation of duties |
| Replacement key still pending validation | Keep it out of normal application use |

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| An operation fails for an otherwise accessible key | Check key status, intended usage, algorithm and applicable role permissions. | [CLI get-key](https://docs.aws.amazon.com/cli/latest/reference/payment-cryptography/get-key.html) |
| A new key lacks promotion evidence | Review approval records, intended usage and required application validation. | [CLI list-keys](https://docs.aws.amazon.com/cli/latest/reference/payment-cryptography/list-keys.html) |
| Auditing shows gaps | Compare management and data events and authorized log configuration. | [Payment Cryptography security controls](https://docs.aws.amazon.com/payment-cryptography/latest/userguide/security.html) |

## Videos and training

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS Payment Cryptography \| Amazon Web Services](https://www.youtube.com/watch?v=0ciruSx3XbE) | Amazon Web Services | 2023-06 | Review the service overview and key management responsibilities. |
| [AWS On Air ft. Integrate secure cryptography  with AWS Payment Cryptography](https://www.youtube.com/watch?v=ywcCmM1Ndg8) | AWS Events | 2023-07 | Trace approved integration boundaries and operations. |
| [AWS Payment Cryptography【AWS Black Belt】](https://www.youtube.com/watch?v=chFD3-qXHFE) | Amazon Web Services Japan 公式 | 2024-09 | Use this Japanese-language session to explore payments architecture and supported workflows. |

Use the [AWS security architecture guidance](https://aws.amazon.com/blogs/industries/best-practices-for-securing-aws-payment-cryptography-deployments/) for least privilege and operational depth.

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| AWS CloudFormation | Review key usage, algorithms, permitted modes and destruction implications before approval. Version purpose, ownership and role boundaries with obvious example identifiers. Inspect control-plane key properties before approving changes. | [CloudFormation key](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-paymentcryptography-key.html) |
| Terraform | Review usage and deletion controls with separate ownership for application integrations. | [AWS provider paymentcryptography_key](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/paymentcryptography_key) |
| AWS CLI and SDK | Review the request inputs and response fields for get key. Use synthetic values for any local readback checks. | [CLI get-key](https://docs.aws.amazon.com/cli/latest/reference/payment-cryptography/get-key.html) · [Boto3 payment-cryptography](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/payment-cryptography.html) |
| CI/CD or operational review | Check a synthetic manifest of key purpose and allowed operations before promotion. Keep approvals separate from the application that requests a payment operation. Build synthetic positive and negative authorization cases. Validate integration against non-sensitive fixtures. | [Payment Cryptography deployment best practices](https://aws.amazon.com/blogs/industries/best-practices-for-securing-aws-payment-cryptography-deployments/) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Ownership and access | Separate duties and retain an auditable lifecycle. Keep payment data and key material out of training and general support records. |
| Design and operational trade-offs | Review data plane permissions, monitoring, compatibility and consumption pricing before selecting a design. |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Separate actions into key administration and approved payment processing. | Classify key administration and payment application permissions by plane and owner. |
| 2 | Work through [review fictional key permissions](#review-fictional-key-permissions). | Explain why key existence or metadata visibility does not imply permission to use it. |
| 3 | Plan an approved replacement with a validation gate and owner. | List the approvals and non-sensitive checks required before switching integrations to a replacement key. |

## Start-here bookmarks

- [Payment Cryptography User Guide](https://docs.aws.amazon.com/payment-cryptography/latest/userguide/what-is.html) for the operating model.
- [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/payment-cryptography.html) for service-specific constraints.
- [Review fictional key permissions](#review-fictional-key-permissions) for a worked example.
