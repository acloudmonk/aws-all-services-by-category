# AWS DataSync

[Migration & Transfer](README.md) · [AWS Data Transfer Terminal](aws-data-transfer-terminal.md) · [AWS Transfer Family](aws-transfer-family.md) · [Amazon S3](../storage/amazon-s3.md) · [Amazon VPC](../networking-content-delivery/amazon-vpc.md)

AWS DataSync automates file and object transfers between supported storage locations. Design agent placement, incremental copy, and verification for the data the destination must actually serve. References reviewed December 9, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [User guide](https://docs.aws.amazon.com/datasync/latest/userguide/what-is-datasync.html) | Read the core service model and supported workflows. |
| [Official FAQ](https://aws.amazon.com/datasync/faqs/) | Check common questions, scope and availability. |
| [Pricing](https://aws.amazon.com/datasync/pricing/) | Review billable usage and costs of related services. |
| [API reference](https://docs.aws.amazon.com/datasync/latest/apireference/Welcome.html) | Review operations and supported configuration. |
| [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/datasync.html) | Check regional endpoints and applicable limits. |
| [Getting started](https://docs.aws.amazon.com/datasync/latest/userguide/getting-started.html) | Walk through the prerequisites and initial workflow. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Agents, locations and task flow](https://docs.aws.amazon.com/datasync/latest/userguide/how-datasync-transfer-works.html) | Trace source and target locations, agent requirements, network route, and storage permissions. Check what each storage integration expects and how agent connectivity is observed. |
| [Basic and Enhanced task modes](https://docs.aws.amazon.com/datasync/latest/userguide/choosing-task-mode.html) | Choose according to supported location pairs, scale, phase behavior, and availability of verification options. Review cost by mode and whether the task needs an agent. |
| [Selection, filters and manifests](https://docs.aws.amazon.com/datasync/latest/userguide/transferring-with-manifest.html) | Define the migration scope by approved paths and version the list. Choose whether to move everything eligible or only changed data. Keep scope, destination ownership, and any exclusions visible to reviewers. |
| [Preserving data and metadata](https://docs.aws.amazon.com/datasync/latest/userguide/metadata-copied.html) | Compare supported file metadata and object attributes for the exact source and target types. Review permissions, symlinks, timestamps, object naming, tags, and what the new consumers actually rely on. |
| [Overwrite, deletions and repeat runs](https://docs.aws.amazon.com/datasync/latest/userguide/configure-metadata.html) | Choose how existing destination objects are handled. Document what should happen to extra destination files and review overwrite and deletion options before scheduling a repeat transfer. |
| [Verification, reporting and acceptance](https://docs.aws.amazon.com/datasync/latest/userguide/configure-data-verification-options.html) | Choose verification supported by the task mode and location pair. Use task reports and a business-level manifest with key, byte count and checksum evidence to verify scope and catch false matches. |

### Copy a fictional checkout file archive to an S3 prefix

**Design exercise** using fictional inputs.

The checkout team needs two synthetic receipt files in a destination archive and plans an initial copy followed by incremental passes. A destination copy can have the same size as its source and still have different bytes.

Use a scoped list of relative paths, stage a copy before the freeze, and verify expected file summaries. Keep unmatched destination files for investigation. Review whether the actual transfer should preserve source metadata or only bytes and names.

Incremental runs shorten the final freeze and require a clear policy for concurrently updated files. Stronger verification provides better evidence at the cost of reads, time, and possibly storage or request charges.

| Expected verification item | Result before repair |
| --- | --- |
| Receipt 104 | Name, size, and checksum match. |
| Receipt 106 | Name and size match. The checksum differs. |
| Unreviewed file | Appears only on the destination. It needs an explicit disposition. |

The Python example creates tiny files in a temporary directory and verifies names, byte counts and SHA-256 digests. The local fixture removes its own extra file during repair. For real transfers, use the approved deletion policy and task evidence to reconcile extras.

```python
from hashlib import sha256
from pathlib import Path
from shutil import copyfile
from tempfile import TemporaryDirectory


def manifest(root):
    result = {}
    for item in sorted(root.rglob("*")):
        if item.is_file():
            relative_key = item.relative_to(root).as_posix()
            contents = item.read_bytes()
            result[relative_key] = (len(contents), sha256(contents).hexdigest())
    return result


with TemporaryDirectory(prefix="checkout-manifest-") as workspace:
    source, target = (Path(workspace) / name for name in ("source", "target"))
    source.mkdir()
    target.mkdir()
    (source / "receipt-104.txt").write_bytes(b"FULFILLED\n")
    (source / "receipt-106.txt").write_bytes(b"FULFILLED\n")
    for file in source.iterdir():
        copyfile(file, target / file.name)
    (target / "receipt-106.txt").write_bytes(b"CANCELLED\n")
    (target / "unreviewed.txt").write_bytes(b"fixture-only\n")

    expected = manifest(source)
    actual = manifest(target)
    mismatched = [name for name in expected if expected[name] != actual.get(name)]
    extras = sorted(actual.keys() - expected.keys())
    assert mismatched == ["receipt-106.txt"]
    assert extras == ["unreviewed.txt"]
    assert expected["receipt-106.txt"][0] == actual["receipt-106.txt"][0]

    copyfile(source / "receipt-106.txt", target / "receipt-106.txt")
    (target / "unreviewed.txt").unlink()
    assert manifest(target) == expected
    print("Found one equal-size checksum mismatch and one extra file. Repair passed.")
```

The local verifier flags one file with equal size but a different hash and one extra file. After repair and a reviewed removal from the fixture, the same manifest verifies cleanly. No AWS transfer task runs.

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| Task cannot connect or authorization fails | Check agent health where required, name resolution and approved routes. Then review source and destination credentials, storage policies and service role rights. | [AWS guidance](https://docs.aws.amazon.com/datasync/latest/userguide/troubleshooting-tasks.html) |
| Successful transfer has missing files | Compare included paths, transfer mode, task counters and available task report entries against the approved manifest. Confirm whether a file was changed during transfer. | [AWS guidance](https://docs.aws.amazon.com/datasync/latest/userguide/task-reports.html) |
| Verification mismatch after copy | Compare the destination key, file byte count and checksum results with the verified source boundary. Review the selected verification mode and whether metadata or content failed. | [AWS guidance](https://docs.aws.amazon.com/datasync/latest/userguide/troubleshooting-task-verification.html) |

## Videos and training

Use public recordings as viewing material. Review the official documentation for current options and availability.

Review supported task modes and verification options in the current AWS guide before following a historical walkthrough.

### Foundations

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS DataSync: Simplify Cloud Data Transfers](https://aws.amazon.com/video/watch/22c0aee3248/) | Amazon Web Services | 2024-11 | Connect agents, locations, tasks, and transfer outcomes. |

### Topic deep dives

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Cross partition data movement with AWS DataSync Enhanced mode \| Amazon Web Services](https://www.youtube.com/watch?v=BBcSHCUHjNk) | Amazon Web Services | 2026-09 | Review an Enhanced mode example across partitions and confirm present-day supported locations. |
| [AWS DataSyncScale out architectures and best practices \| Amazon Web Services](https://www.youtube.com/watch?v=9S8NFIvPPYo) | Amazon Web Services | 2025-10 | Compare scale-out transfer choices, throughput and scheduling. |
| [How to transfer data between Amazon S3 Buckets across AWS accounts with AWS DataSync](https://www.youtube.com/watch?v=iuJNm1J0AEI) | Amazon Web Services | 2025-02 | Identify both account permissions and the transfer locations in a cross-account S3 workflow. |
| [AWS re:Invent 2024 - Accelerate & automate secure data transfers at scale with AWS DataSync (STG204)](https://www.youtube.com/watch?v=XpiAezf3mPs) | AWS Events | 2024-12 | Review how automated transfer architecture and security choices change with scale. |

### Architecture and project walkthroughs

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Demo Walkthrough of "Migrating Data using AWS Datasync" - Part I \| Amazon Web Services](https://www.youtube.com/watch?v=1rfnciicxEQ) | Amazon Web Services | 2025-04 | Follow a transfer setup and execution walkthrough. |
| [AWS DataSync Agents – SMB to S3 Migration with Terraform](https://www.youtube.com/watch?v=k2k5fNkow8I) | Mike's Cloud Solutions | 2026-03 | Follow an independent SMB-to-S3 deployment example and review agent placement and IaC. |
| [How can I use DataSync to transfer data from an Amazon EFS file system to an S3 bucket?](https://www.youtube.com/watch?v=JuSBUiWqBDY) | Amazon Web Services | 2022-02 | Trace EFS as a source and S3 as a destination, including the role and target configuration. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| AWS CloudFormation | Version locations, execution schedule, manifest scope, and verification and overwrite settings. Use a separate approval for destination deletion and keep report retention aligned with the migration window. | [CloudFormation DataSync Task](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-datasync-task.html) |
| Terraform AWS provider | Review task mode, filters, verification settings and logs. Compare the resulting manifest with source and destination requirements. | [Terraform datasync_task](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/datasync_task) |
| AWS CLI and SDK | Inspect task source, destination and verification options, then check task execution counts and exceptions before approving cutover. | [CLI describe-task](https://docs.aws.amazon.com/cli/latest/reference/datasync/describe-task.html) · [Boto3 datasync](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/datasync.html) |
| CI/CD or operational review | Use the worked example to define the expected result and the evidence required before approving a configuration change. Review the rollback or handoff where applicable. | [CloudFormation DataSync Task](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-datasync-task.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Security and operational ownership | Scope roles to the approved source and target paths. Limit permission changes and log access, and assign ownership for manifest changes, quarantine, exception handling, and acceptance evidence. [AWS DataSync security](https://docs.aws.amazon.com/datasync/latest/userguide/security.html) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Read and map the core concepts | Map the locations, agent requirements, and transfer mode for the example. |
| 2 | Work through the example | Run the local manifest fixture and explain the two initial differences. |
| 3 | Check operational evidence | Plan the final incremental pass and what must be verified before promotion. |

## Start-here bookmarks

- [Overview](https://docs.aws.amazon.com/datasync/latest/userguide/what-is-datasync.html) for the service boundary.
- [Agents, locations and task flow](https://docs.aws.amazon.com/datasync/latest/userguide/how-datasync-transfer-works.html) for the first design decision.
- [Verification, reporting and acceptance](https://docs.aws.amazon.com/datasync/latest/userguide/configure-data-verification-options.html) for the related operational or lifecycle decision.
