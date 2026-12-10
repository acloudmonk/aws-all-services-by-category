# AWS Private Certificate Authority

[Cryptography & PKI](README.md) · [AWS Certificate Manager](aws-certificate-manager.md) · [AWS CloudHSM](aws-cloudhsm.md) · [Amazon VPC](../networking-content-delivery/amazon-vpc.md)

AWS Private CA provides issuer infrastructure for certificates trusted within a defined organization or workload. Design the CA hierarchy, issuance policy, and relying-party trust lifecycle. References reviewed December 8, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [User guide](https://docs.aws.amazon.com/privateca/latest/userguide/PcaWelcome.html) | Review the service model and supported workflows. |
| [Official FAQ](https://aws.amazon.com/private-ca/faqs/) | Check common questions and product scope. |
| [Pricing](https://aws.amazon.com/private-ca/pricing/) | Review billable use and related costs. |
| [API reference](https://docs.aws.amazon.com/privateca/latest/APIReference/Welcome.html) | Review the operations and configuration options. |
| [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/pca.html) | Check regional endpoints and service limits. |
| [Getting started](https://docs.aws.amazon.com/privateca/latest/userguide/create-CA.html) | Review the prerequisites and first supported workflow. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Root and subordinate issuer hierarchy](https://docs.aws.amazon.com/privateca/latest/userguide/ca-hierarchy.html) | Distribute a controlled root as the trust anchor and delegate leaf issuance to a subordinate. Decide which team may operate each CA, remain within path length constraints, and plan how to replace a CA before the underlying certificate expires. |
| [Templates and workload identity](https://docs.aws.amazon.com/privateca/latest/userguide/UsingTemplates.html) | Restrict which principals may issue using approved templates. Review subject alternative names, extended key usage, validity, and allowed issuer before using a leaf for mTLS or a server endpoint. |
| [Certificate issuance and enrollment](https://docs.aws.amazon.com/privateca/latest/APIReference/API_IssueCertificate.html) | For direct issuance, trace CSR creation, template choice, issuance and chain retrieval. For integration-managed issuance and renewal, check the integration's permissions and manage the private key wherever the workload stores it. |
| [CA modes and validity](https://docs.aws.amazon.com/privateca/latest/userguide/creating-managing.html) | Compare general-purpose and short-lived CA modes using the expected certificate lifetime, fleet size and renewal tolerance. Review both an active CA's fixed charges and per-certificate or infrastructure charges. |
| [Revocation and trust distribution](https://docs.aws.amazon.com/privateca/latest/userguide/revocation-setup.html) | Choose certificate revocation lists (CRLs) or an Online Certificate Status Protocol (OCSP) response according to what the relying parties can check. Distribute trust roots and intermediates and monitor whether status and trust-bundle updates reach clients. |
| [Cross-account operations and audit](https://docs.aws.amazon.com/privateca/latest/userguide/pca-ram.html) | Share a CA only with approved accounts and restrict what may be issued there. Use issuance evidence and CloudTrail to identify the caller. Plan migration with an overlap window to distribute the new trust bundle before retiring an issuer. |

### Issue an internal checkout service identity

**Design exercise** using fictional inputs.

The fictional inventory service at inventory.checkout.example.test accepts connections from the checkout workload over a private network. The learning fixture uses an offline mock root, one subordinate and a server leaf.

Trust the mock root in the checkout client, have the subordinate issue the inventory leaf, and verify the presented chain and exact hostname. Set an approved server-auth identity template. If adding mTLS, separately plan how the server trusts and authorizes client certificates.

A subordinate keeps root issuance limited and adds a chain and trust-bundle lifecycle. Short-lived leaves reduce the duration of stale identities and require reliable issuance and rotation. Revocation checking depends on relying-party configuration.

| Presented chain and requested name | Client trust | Expected check |
| --- | --- | --- |
| Inventory leaf and issuing CA for `inventory.checkout.example.test`. | Mock root. | Pass. |
| Inventory leaf with no issuing CA. | Mock root. | Fail chain construction. |
| Inventory leaf and issuing CA. | Unrelated root. | Fail trust validation. |
| Inventory leaf and issuing CA requested as `checkout.example.test`. | Mock root. | Fail hostname validation. |

The Python example below uses local OpenSSL and disposable certificates in a temporary directory. Run it as a local Python script with OpenSSL on your PATH, or pass the executable path as the first argument. It also verifies the separate [Certificate Manager viewer example](aws-certificate-manager.md#plan-public-tls-for-the-fictional-checkout-endpoint). It does not configure revocation checking or install a root into the system trust store.

```python
from pathlib import Path
from subprocess import run
from tempfile import TemporaryDirectory
import sys

openssl = sys.argv[1] if len(sys.argv) > 1 else "openssl"


def execute(*args, expected=True, error=None):
    result = run([openssl, *args], cwd=folder, capture_output=True, text=True)
    if (result.returncode == 0) != expected:
        raise RuntimeError(" ".join(args) + "\n" + result.stdout + result.stderr)
    if error and error.lower() not in (result.stdout + result.stderr).lower():
        raise RuntimeError(result.stdout + result.stderr)


with TemporaryDirectory(prefix="aws-pki-offline-") as directory:
    folder = Path(directory)
    (folder / "request.cnf").write_text("[req]\ndistinguished_name=dn\n[dn]\n", encoding="ascii")
    (folder / "roles.cnf").write_text(
        "[issuer]\n"
        "basicConstraints=critical,CA:TRUE,pathlen:0\n"
        "keyUsage=critical,keyCertSign,cRLSign\n"
        "subjectKeyIdentifier=hash\n"
        "authorityKeyIdentifier=keyid,issuer\n"
        "[inventory]\n"
        "basicConstraints=critical,CA:FALSE\n"
        "keyUsage=critical,digitalSignature\n"
        "extendedKeyUsage=serverAuth\n"
        "subjectAltName=DNS:inventory.checkout.example.test\n"
        "[viewer]\n"
        "basicConstraints=critical,CA:FALSE\n"
        "keyUsage=critical,digitalSignature\n"
        "extendedKeyUsage=serverAuth\n"
        "subjectAltName=DNS:checkout.example.test\n",
        encoding="ascii",
    )
    for name, subject in [("root", "/CN=Example Local Root"), ("unrelated", "/CN=Unrelated Local Root")]:
        execute("req", "-x509", "-newkey", "rsa:2048", "-nodes", "-days", "5",
                "-config", "request.cnf", "-subj", subject, "-keyout", f"{name}.key",
                "-out", f"{name}.pem", "-addext", "basicConstraints=critical,CA:TRUE,pathlen:1",
                "-addext", "keyUsage=critical,keyCertSign,cRLSign",
                "-addext", "subjectKeyIdentifier=hash")
    for name, subject in [
        ("issuer", "/CN=Example Issuing CA"),
        ("inventory", "/CN=inventory.checkout.example.test"),
        ("viewer", "/CN=checkout.example.test"),
    ]:
        execute("req", "-new", "-newkey", "rsa:2048", "-nodes", "-config", "request.cnf",
                "-subj", subject, "-keyout", f"{name}.key", "-out", f"{name}.csr")
        ca = "issuer" if name == "inventory" else "root"
        execute("x509", "-req", "-in", f"{name}.csr", "-CA", f"{ca}.pem", "-CAkey", f"{ca}.key",
                "-CAcreateserial", "-out", f"{name}.pem", "-days", "2", "-sha256",
                "-extfile", "roles.cnf", "-extensions", name)

    verify = ("verify", "-purpose", "sslserver", "-verify_hostname")
    execute(*verify, "checkout.example.test", "-CAfile", "root.pem", "viewer.pem", expected=True)
    execute(*verify, "admin.example.test", "-CAfile", "root.pem", "viewer.pem", expected=False, error="hostname mismatch")
    execute(*verify, "inventory.checkout.example.test", "-CAfile", "root.pem", "-untrusted", "issuer.pem", "inventory.pem", expected=True)
    execute(*verify, "inventory.checkout.example.test", "-CAfile", "root.pem", "inventory.pem", expected=False, error="unable to get local issuer certificate")
    execute(*verify, "inventory.checkout.example.test", "-CAfile", "unrelated.pem", "-untrusted", "issuer.pem", "inventory.pem", expected=False, error="unable to get local issuer certificate")
    execute(*verify, "checkout.example.test", "-CAfile", "root.pem", "-untrusted", "issuer.pem", "inventory.pem", expected=False, error="hostname mismatch")
    print("Six certificate checks passed: viewer identity, private chain, and the expected failures.")
```

Local validation accepts a complete chain with the approved root and intended hostname. It rejects the chain when the intermediate is missing, when an unrelated root is trusted, or when the client requests a different hostname.

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| The client reports an unknown issuer | Compare the presented intermediate chain and the client's trust bundle. Verify the correct issuer was configured before reissuing a leaf certificate. | [AWS guidance](https://docs.aws.amazon.com/privateca/latest/userguide/ca-hierarchy.html) |
| Issuance fails or the certificate is not valid for the endpoint | Check CA state, allowed issuance template, CSR names and certificate validity. Compare server and client key usage before changing the service TLS configuration. | [AWS guidance](https://docs.aws.amazon.com/privateca/latest/userguide/UsingTemplates.html) |
| Revocation does not change enforcement | Review certificate revocation configuration and whether the client checks and can reach the advertised service. Test relying-party behavior under an unreachable status endpoint. | [AWS guidance](https://docs.aws.amazon.com/privateca/latest/userguide/revocation-setup.html) |

## Videos and training

Older recordings use the name ACM Private CA. Check the current Private CA documentation and integration prerequisites when following a demo.

### Foundations

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [What is AWS Private Certificate Authority? \| Amazon Web Services](https://www.youtube.com/watch?v=9-Mj7NNEzlY) | Amazon Web Services | 2022-10 | Identify issuer responsibilities and the relationship between ACM and Private CA. |

### Topic deep dives

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [ACM Private CA - Reduce Costs by Sharing Private CAs Using AWS RAM](https://www.youtube.com/watch?v=Nx_k9hoWLd8) | Amazon Web Services | 2022-04 | Follow a shared CA design and check the permissions and cost boundaries. |
| [AWS Private CA - Fully Managed OCSP Demo \| Amazon Web Services](https://www.youtube.com/watch?v=TbDFZ5VJXhs) | Amazon Web Services | 2023-01 | Trace OCSP, status checking, and how a relying party uses revocation information. |

### Architecture and project walkthroughs

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [ACM Private CA - Creating a New Private Certificate Authority](https://www.youtube.com/watch?v=pKymN_ICpv8) | Amazon Web Services | 2022-04 | Review the creation of a private CA and compare the old console terminology with current documentation. |
| [AWS re:Invent 2024 - Reduce costs and operational overhead by building enterprise-scale PKI (SEC341)](https://www.youtube.com/watch?v=bL8EGTDQBxM) | AWS Events | 2024-12 | Compare operating models for PKI at scale and review where to centralize trust. |
| [TLS-enabled Kubernetes clusters with ACM Private CA and Amazon EKS \| Amazon Web Services](https://www.youtube.com/watch?v=IkSeDOeC1uo) | Amazon Web Services | 2021-09 | Follow a Kubernetes TLS deployment example with a private issuer. |
| [AWS Private CA Connector for SCEP - Integrating with Microsoft Intune \| Amazon Web Services](https://www.youtube.com/watch?v=sqlyaQqyUnw) | Amazon Web Services | 2024-10 | Review certificate enrollment through the SCEP connector for a device-management workflow. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| AWS CloudFormation | Review CA mode, key algorithm, subject settings and revocation output configuration. Version trust bundle changes and keep an issuer rollout and rollback sequence with dependent applications. | [CloudFormation ACM PCA CertificateAuthority](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-acmpca-certificateauthority.html) |
| Terraform AWS provider | Review CA type and key algorithm. Check issuer ownership, revocation and the effect of replacing the CA. | [Terraform acmpca_certificate_authority](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/acmpca_certificate_authority) |
| AWS CLI and SDK | Inspect the request and response for `describe-certificate-authority`. Compare service state and identifiers with those expected in the worked example. | [CLI describe-certificate-authority](https://docs.aws.amazon.com/cli/latest/reference/acm-pca/describe-certificate-authority.html) · [Boto3 acm-pca](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/acm-pca.html) |
| CI/CD or operational review | Use the worked example to define the expected result and the evidence required before approving a configuration change. Review the rollback or handoff where applicable. | [CloudFormation ACM PCA CertificateAuthority](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-acmpca-certificateauthority.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Security and operational ownership | Restrict root administration, issuance and trust-bundle updates to distinct roles. Assign owners for certificate inventory, renewal response and revocation monitoring, and record how clients respond to missing or expired status data. [AWS Private CA security](https://docs.aws.amazon.com/privateca/latest/userguide/security.html) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Read and map the core concepts | Draw the trust root, issuing CA, workload and relying party. |
| 2 | Work through the example | Trace a successful request and three local verification failures. |
| 3 | Check operational evidence | Plan trust-bundle overlap and retirement when the issuer rotates. |

## Start-here bookmarks

- [Overview](https://docs.aws.amazon.com/privateca/latest/userguide/PcaWelcome.html) to identify the service's responsibilities.
- [Root and subordinate issuer hierarchy](https://docs.aws.amazon.com/privateca/latest/userguide/ca-hierarchy.html) for the first architecture decision.
- [Cross-account operations and audit](https://docs.aws.amazon.com/privateca/latest/userguide/pca-ram.html) for an operating or integration concern to review next.
