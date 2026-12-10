# AWS Certificate Manager

[Cryptography & PKI](README.md) · [AWS Private Certificate Authority](aws-private-certificate-authority.md) · [Networking & Content Delivery](../networking-content-delivery/README.md)

AWS Certificate Manager issues, manages, and imports certificates for TLS. Choose a certificate for a public endpoint, then verify validation, client identity checks and renewal ownership. References reviewed December 8, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [User guide](https://docs.aws.amazon.com/acm/latest/userguide/acm-overview.html) | Review the service model and supported workflows. |
| [Official FAQ](https://aws.amazon.com/certificate-manager/faqs/) | Check common questions and product scope. |
| [Pricing](https://aws.amazon.com/certificate-manager/pricing/) | Review billable use and related costs. |
| [API reference](https://docs.aws.amazon.com/acm/latest/APIReference/Welcome.html) | Review the operations and configuration options. |
| [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/acm.html) | Check regional endpoints and service limits. |
| [Getting started](https://docs.aws.amazon.com/acm/latest/userguide/gs.html) | Review the prerequisites and first supported workflow. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Choose ACM-issued, exportable or imported certificates](https://docs.aws.amazon.com/acm/latest/userguide/certificate-types.html) | Start with the endpoint that will present the certificate. Decide where the private key may be held and who performs installation. For imported certificates, review the external issuer's renewal process and ACM reimport requirements. |
| [Domain ownership and TLS names](https://docs.aws.amazon.com/acm/latest/userguide/dns-validation.html) | Plan the validated domain, requested subject alternative names, and DNS control owner. Check the authoritative DNS record and keep the validation CNAME when using DNS-based managed renewal. |
| [Regional integrations and SNI](https://docs.aws.amazon.com/acm/latest/userguide/acm-services.html) | Match the certificate's Region to the integration. CloudFront viewer certificates require ACM in us-east-1. For a load balancer, review listener assignment and the certificate the client actually sees for its requested hostname. |
| [Managed renewal and imported certificates](https://docs.aws.amazon.com/acm/latest/userguide/managed-renewal.html) | Identify whether the certificate is eligible for ACM-managed renewal and use the corresponding validation path. Assign separate replacement and expiry monitoring for imported material. |
| [Export and redeployment](https://docs.aws.amazon.com/acm/latest/userguide/acm-exportable-certificates.html) | Confirm exportability when requesting a certificate. Renewed exportable certificates used outside an ACM integration need to be exported and deployed to the target again. Compare renewal and request costs and restrict access to exported material. |
| [ACME for customer-managed infrastructure](https://docs.aws.amazon.com/acm/latest/userguide/acm-acme.html) | Where eligible, use an ACME client for public certificates on infrastructure you deploy, such as external servers or Kubernetes. Review validation, client ownership and reinstallation. Keep that workflow separate from attaching a certificate to an AWS-integrated endpoint. |
| [Expiry and handshake review](https://docs.aws.amazon.com/acm/latest/userguide/check-certificate-renewal-status.html) | Use ACM certificate and renewal status to inspect the control plane. Independently check which chain the client receives, the hostname it presents, and the expiry evidence at the application endpoint. |

### Plan public TLS for the fictional checkout endpoint

**Design exercise** using fictional inputs.

The checkout service serves checkout.example.test and admin.example.test in a synthetic local fixture. The architecture has a public CloudFront viewer endpoint in front of a separate backend. The .test names are used only in the fixture.

Use an eligible ACM-issued public viewer certificate in us-east-1 for a real public domain in the proposed design. Assign the DNS zone owner responsibility for validation and track the hostname presented by the client. Treat the backend TLS connection as an independent hop with its own certificate.

One certificate can cover several reviewed names but creates a shared renewal and ownership boundary. Exportable material fits a target that requires its own installation and adds private-key handling and redeployment responsibility.

| Verification point | Viewer hop | Origin hop |
| --- | --- | --- |
| Hostname reviewed | `checkout.example.test` in the local fixture. In a real design use the DNS name covered by the viewer certificate. | Review the configured origin name and the name required by the origin TLS policy. |
| Deployment owner | The distribution owner attaches the viewer certificate with the DNS zone owner's validation. | The origin owner controls which certificate the service actually presents. |
| Typical failure | The requested hostname falls outside the leaf certificate's SANs. | An expired or untrusted origin certificate breaks the independent connection. |

Use the [local Private CA fixture](aws-private-certificate-authority.md#issue-an-internal-checkout-service-identity) to compare the viewer certificate for `checkout.example.test` with a request for `admin.example.test`. The root is explicitly trusted by the fixture for both attempts. The first passes and the second fails because the viewer leaf contains only the checkout name. In an actual public deployment the browser uses its public trust store.

A local verification fixture accepts the reviewed checkout name and chain. An unrelated hostname is rejected even when the chain is trusted. An internal CA root by itself does not represent public trust.

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| Issuance stays pending after creating the DNS record | Query the authoritative hosted zone and compare exact CNAME name and value with ACM. Check for a duplicate zone suffix and any domain authorization requirement before requesting another certificate. | [AWS guidance](https://docs.aws.amazon.com/acm/latest/userguide/troubleshooting-DNS-validation.html) |
| Endpoint still serves the old or wrong certificate | Inspect the endpoint and client hostname together. Check the CloudFront distribution or load balancer listener, the chosen certificate, and whether replacement actually reached the endpoint. | [AWS guidance](https://docs.aws.amazon.com/acm/latest/userguide/acm-services.html) |
| ACM renewed but an external endpoint is nearing expiry | Confirm the deployment uses exported material and that the renewed certificate was re-exported and installed. Compare the endpoint's observed expiry against ACM rather than using status alone. | [AWS guidance](https://docs.aws.amazon.com/acm/latest/userguide/acm-exportable-certificates.html) |

## Videos and training

Older certificate and load balancer videos show the interface and offerings at publication. The ACM documentation describes the current choices for exports, DNS validation, managed renewal, and ACME.

### Foundations

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [How do I use my ACM certificate?](https://www.youtube.com/watch?v=Y4c29dLTj1U) | Amazon Web Services | 2024-12 | Identify the locations where ACM certificates are attached and the Region requirement. |

### Topic deep dives

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS Certificate Manager Introduces Exportable Public Certificates \| Amazon Web Services](https://www.youtube.com/watch?v=lMRuybJwoAo) | Amazon Web Services | 2025-07 | Compare exportable public certificates with installation on an integrated service. |
| [ACM Certificate DNS Validation Troubleshooting](https://aws.amazon.com/video/watch/d5faa7b3aa5/) | Amazon Web Services | 2025-08 | Follow the authoritative DNS checks for a validation request that remains pending. |
| [AWS ACM Certificate \| Troubleshooting ACM Certificate validation with Route 53 \| Route 53 DNS](https://www.youtube.com/watch?v=obXuxyrUdNc) | Cloud For Free | 2023-08 | See a separate Route 53 DNS troubleshooting example and compare failure symptoms. |

### Architecture and project walkthroughs

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS re:Invent 2025 - Automating Certificate Management with Exportable Public Certificates (SEC322)](https://www.youtube.com/watch?v=IMe7SjVwdm8) | AWS Events | 2025-12 | Review a complete export and redeployment workflow for external endpoints. |
| [How to associate an ACM SSL/TLS certificate with an Application, Network, or Classic Load Balancer?](https://www.youtube.com/watch?v=adABzUW5UR8) | Amazon Web Services | 2024-11 | Compare certificate association across supported load balancer types. |
| [How to add a Custom Domain to CloudFront with Free SSL \| Free SSL Using AWS ACM](https://www.youtube.com/watch?v=lkj_gRXetoo) | Saurabh Bhargav | 2025-05 | Trace the viewer certificate and custom DNS name in a CloudFront setup. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| AWS CloudFormation | Review the domain list, validation method and DNS ownership together with the endpoint. Preserve the existing healthy certificate until the replacement is issued and attached. Gate rollout on client-side hostname and trust checks. | [CloudFormation ACM Certificate](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-certificatemanager-certificate.html) |
| Terraform AWS provider | Review DNS validation, replacement timing and which listeners or endpoints consume the certificate. | [Terraform acm_certificate](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/acm_certificate) |
| AWS CLI and SDK | Inspect the request and response for `describe-certificate`. Compare service state and identifiers with those expected in the worked example. | [CLI describe-certificate](https://docs.aws.amazon.com/cli/latest/reference/acm/describe-certificate.html) · [Boto3 acm](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/acm.html) |
| CI/CD or operational review | Use the worked example to define the expected result and the evidence required before approving a configuration change. Review the rollback or handoff where applicable. | [CloudFormation ACM Certificate](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-certificatemanager-certificate.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Security and operational ownership | Separate certificate request, validation, deployment and export permissions. Assign incident owners for expiration, wrong endpoint mappings and private-key rotation. Keep exported keys encrypted in transit and protected at rest and restrict backups. [Certificate Manager security](https://docs.aws.amazon.com/acm/latest/userguide/security.html) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Read and map the core concepts | Map viewer and backend TLS as two independent hops. |
| 2 | Work through the example | Compare certificate ownership, Region and renewal for a load balancer and for CloudFront. |
| 3 | Check operational evidence | Use the local verification fixture to distinguish DNS validation, certificate name mismatch and an untrusted chain. |

## Start-here bookmarks

- [Overview](https://docs.aws.amazon.com/acm/latest/userguide/acm-overview.html) to identify the service's responsibilities.
- [Choose ACM-issued, exportable or imported certificates](https://docs.aws.amazon.com/acm/latest/userguide/certificate-types.html) for the first architecture decision.
- [Expiry and handshake review](https://docs.aws.amazon.com/acm/latest/userguide/check-certificate-renewal-status.html) for an operating or integration concern to review next.
