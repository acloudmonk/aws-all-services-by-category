# AWS Signer

[Cryptography & PKI](README.md) · [AWS CodePipeline](../developer-tools/aws-codepipeline.md) · [AWS Lambda](../compute/aws-lambda.md) · [Amazon ECR](../containers/amazon-ecr.md)

AWS Signer manages signing identities and signing operations for supported software artifacts. Design release authorization and verification so a verifier can reject unapproved code and respond to revocation. References reviewed December 8, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [User guide](https://docs.aws.amazon.com/signer/latest/developerguide/Welcome.html) | Review the service model and supported workflows. |
| [AWS container-signing overview](https://aws.amazon.com/about-aws/whats-new/2023/06/aws-container-image-signing/) | Review service scope, supported integration, and related official references. |
| [Amazon ECR pricing](https://aws.amazon.com/ecr/pricing/) | Review managed signing, storage and usage costs for the container workflow. |
| [API reference](https://docs.aws.amazon.com/signer/latest/api/Welcome.html) | Review the operations and configuration options. |
| [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/signer.html) | Check regional endpoints and service limits. |
| [Container signing prerequisites](https://docs.aws.amazon.com/signer/latest/developerguide/image-signing-prerequisites.html) | Review account, Region, identity, tool, and registry prerequisites. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Signing profiles, platforms and release identity](https://docs.aws.amazon.com/signer/latest/developerguide/signing-profiles.html) | Choose a signing platform that matches the artifact and record which profile version authorizes the release. The signature establishes integrity and signing identity according to the verifying policy. Review and provenance still need their own release controls. |
| [Lambda packages and code signing configuration](https://docs.aws.amazon.com/lambda/latest/dg/configuration-codesigning.html) | Associate a Lambda code signing configuration with approved signing profile versions. Review the validation behavior and enforcement mode for deployment and the package workflow that produced the signature. |
| [Container images with Notation and managed ECR signing](https://docs.aws.amazon.com/AmazonECR/latest/userguide/image-signing.html) | Use a reviewed signing configuration and sign the image digest. Compare manual Notation signing with [managed ECR signing](https://docs.aws.amazon.com/AmazonECR/latest/userguide/managed-signing.html) and check how the target environment verifies the signature at admission or deployment. |
| [Trust policy and verification](https://docs.aws.amazon.com/AmazonECR/latest/userguide/image-signing-verification.html) | Verify the exact registry artifact and allowed signing identity. Keep verifier trust configuration and artifact promotion controls reviewable. A mutable image tag can point to a different digest than the one that passed verification. |
| [Revocation and response](https://docs.aws.amazon.com/signer/latest/developerguide/revocation.html) | Distinguish revoking an individual signature from revoking signatures from a profile version. Decide where verification checks revocation and how operators identify and replace affected artifacts. |
| [Supported device signing](https://docs.aws.amazon.com/signer/latest/developerguide/signing-jobs-iot.html) | Confirm that the device update path supports the intended signing platform and verifier. Establish a policy for signed artifacts, signer identity and rollback before accepting an update. |

### Verify the approved checkout release

**Design exercise** using fictional inputs.

A fictional CI service creates a text artifact representing the release package. The reviewer approves one digest and signing identity. A second artifact changes the bytes without changing the friendly label.

Sign the reviewed bytes in an offline fixture and verify with the approved public key. For a deployment design, compare the tested behavior with a Lambda code-signing policy or a container digest and Notation trust policy.

Using immutable digests makes release identity reviewable. Verification adds a release check and needs a controlled process for certificate rotation or signing revocation. A pipeline must monitor whether enforcement runs at its intended control point.

| Verification attempt | Result |
| --- | --- |
| Approved release bytes and approved public key. | Verify successfully. |
| Changed release bytes and original signature. | Fail integrity verification. |
| Original release bytes and unrelated public key. | Fail identity check. |

The Python example uses OpenSSL with synthetic artifact text and disposable keys. Run it locally with OpenSSL on your PATH, or pass the executable path as the first argument. An AWS release would also check the profile, trust policy and revocation status through the relevant deployment workflow.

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


with TemporaryDirectory(prefix="aws-signer-offline-") as directory:
    folder = Path(directory)
    for name in ("approved", "unapproved"):
        execute("genpkey", "-algorithm", "RSA", "-pkeyopt", "rsa_keygen_bits:2048", "-out", f"{name}.key")
        execute("pkey", "-in", f"{name}.key", "-pubout", "-out", f"{name}.pub")
    (folder / "release.txt").write_bytes(b"checkout-build=17\n")
    (folder / "altered.txt").write_bytes(b"checkout-build=18\n")
    execute("dgst", "-sha256", "-sign", "approved.key", "-out", "release.sig", "release.txt")
    execute("dgst", "-sha256", "-verify", "approved.pub", "-signature", "release.sig", "release.txt", expected=True)
    execute("dgst", "-sha256", "-verify", "approved.pub", "-signature", "release.sig", "altered.txt", expected=False, error="verification failure")
    execute("dgst", "-sha256", "-verify", "unapproved.pub", "-signature", "release.sig", "release.txt", expected=False, error="verification failure")
    print("Three signature checks passed: approved bytes, changed bytes, and wrong verification key.")
```

A local signature verifies for the approved bytes with the approved public key. Changing the bytes or attempting verification with an unrelated public key fails. The exercise models integrity and trust without creating an AWS signing profile.

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| Signed package is rejected during deploy | Confirm the artifact identity, signing profile version, signature validity and enforcement policy. Compare actual deployment receipt with the package that passed review. | [AWS guidance](https://docs.aws.amazon.com/lambda/latest/dg/configuration-codesigning.html) |
| Expected image digest does not verify | Check the manifest digest, registry path, available signature and trusted identity. Verify whether a tag moved to another digest during promotion. | [AWS guidance](https://docs.aws.amazon.com/AmazonECR/latest/userguide/image-signing-verification.html) |
| Old release remains in use after revocation | Identify which artifacts and profile versions are affected. Inspect where enforcement runs and use the incident workflow to inventory or replace already running deployments. | [AWS guidance](https://docs.aws.amazon.com/signer/latest/developerguide/revocation.html) |

## Videos and training

The container recordings cover AWS Signer and external verification integrations. Compare their steps with the current ECR guide for managed signing when it fits your registry workflow.

### Foundations

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Code Signing with AWS Signer - SCS-C03](https://www.youtube.com/watch?v=8ky1JvDY52g) | Cybr | 2026-05 | Identify a signing profile, signature and enforcement point in an overview. |

### Topic deep dives

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [How To: Lambda Code Signing In AWS (2 Min) \| AWS Signer \| Signing Configuration](https://www.youtube.com/watch?v=uJsIA3wwPj0) | Gokce DB | 2023-01 | Locate code signing configuration and its Lambda attachment. |

### Architecture and project walkthroughs

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Validate AWS Lambda code using AWS SIGNER 🚀](https://www.youtube.com/watch?v=rYFtC2XLLlw) | AWS cloud demos | 2025-04 | Trace a Lambda code signing setup and compare the accepted and rejected deployment paths. |
| [AWS re:Invent 2024 - Securing Amazon ECS workloads with AWS Signer and Amazon GuardDuty (SVS342)](https://www.youtube.com/watch?v=1fh7FennOOc) | AWS Events | 2024-12 | Review the relationship between signing and separate runtime controls in an ECS deployment. |
| [Signature Approved: Securing Kubernetes Workloads with Kyverno and AWS Signer](https://www.youtube.com/watch?v=ZGyccivF4OQ) | Cloud Türkiye | 2025-04 | See AWS Signer and Kyverno used for container signature verification at admission. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| AWS CloudFormation | Version the signing profile configuration alongside the deployment trust policy. Keep the workflow's artifact digest, successful signature verification and release approval linked. Tests should cover an artifact altered after signing. | [CloudFormation Signer SigningProfile](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-signer-signingprofile.html) |
| Terraform AWS provider | Review the signing platform and profile lifecycle. Confirm who can sign release artifacts and who can verify them. | [Terraform signer_signing_profile](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/signer_signing_profile) |
| AWS CLI and SDK | Inspect the request and response for `get-signing-profile`. Compare service state and identifiers with those expected in the worked example. | [CLI get-signing-profile](https://docs.aws.amazon.com/cli/latest/reference/signer/get-signing-profile.html) · [Boto3 signer](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/signer.html) |
| CI/CD or operational review | Use the worked example to define the expected result and the evidence required before approving a configuration change. Review the rollback or handoff where applicable. | [CloudFormation Signer SigningProfile](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-signer-signingprofile.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Security and operational ownership | Separate build, signing approval, signing execution, deployment and revocation. Give verification an independent policy owner and audit signer changes and artifact promotions. [AWS Signer security](https://docs.aws.amazon.com/signer/latest/developerguide/security.html) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Read and map the core concepts | Compare the verification choices for a Lambda package and a container digest. |
| 2 | Work through the example | Verify the three local signature outcomes using synthetic bytes and trusted or untrusted public keys. |
| 3 | Check operational evidence | Explain how to recover and roll forward after a revoked signing identity. |

## Start-here bookmarks

- [Overview](https://docs.aws.amazon.com/signer/latest/developerguide/Welcome.html) to identify the service's responsibilities.
- [Signing profiles, platforms and release identity](https://docs.aws.amazon.com/signer/latest/developerguide/signing-profiles.html) for the first architecture decision.
- [Supported device signing](https://docs.aws.amazon.com/signer/latest/developerguide/signing-jobs-iot.html) for an operating or integration concern to review next.
