# AWS Data Transfer Terminal

[Migration & Transfer](README.md) · [AWS DataSync](aws-datasync.md) · [Amazon S3](../storage/amazon-s3.md) · [AWS KMS](../cryptography-pki/aws-kms.md)

AWS Data Transfer Terminal provides facilities for scheduled physical upload of data into AWS. Estimate transfer time, confirm who can access the appointment, and prove what arrived. References reviewed December 9, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [User guide](https://docs.aws.amazon.com/datatransferterminal/latest/userguide/what-is-dtt.html) | Read the core service model and supported workflows. |
| [Official FAQ](https://aws.amazon.com/data-transfer-terminal/faqs/) | Check common questions, scope and availability. |
| [Pricing](https://aws.amazon.com/data-transfer-terminal/pricing/) | Review billable usage and costs of related services. |
| [API actions and resources](https://docs.aws.amazon.com/datatransferterminal/latest/userguide/datadepot-api-references.html) | Review the available reservation and access actions. |
| [Locations and availability](https://aws.amazon.com/data-transfer-terminal/) | Check the current product and site information for the transfer. |
| [Getting started](https://docs.aws.amazon.com/datatransferterminal/latest/userguide/getting-started.html) | Walk through the prerequisites and initial workflow. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Choose a facility and reservation](https://docs.aws.amazon.com/datatransferterminal/latest/userguide/setting-up.html) | Check current locations, eligibility, team and appointment requirements. Confirm the selected destination Region and an operator for the full reservation window. |
| [Equipment and sustained throughput](https://docs.aws.amazon.com/datatransferterminal/latest/userguide/tech-requirements.html) | Plan compatible equipment, network interfaces, storage read rates and transfer tooling. Estimate duration from measured end-to-end throughput and allow time for verification and retries. |
| [Performance planning](https://aws.amazon.com/blogs/migration-and-modernization/optimize-transfer-performance-with-aws-data-transfer-terminal/) | Run a representative dry run and distinguish network link capacity from transfer throughput. Test source read performance, file sizes, concurrency and destination behavior. |
| [Data custody and destination](https://docs.aws.amazon.com/datatransferterminal/latest/userguide/data-protection.html) | Review who can carry media, access equipment and write to the target. Choose data protection controls that apply before, during and after the appointment. |
| [Transfer evidence and handoff](https://docs.aws.amazon.com/datatransferterminal/latest/userguide/accessing-site.html) | Record object count, bytes, completed and failed batches, and expected proof at the destination. Plan a second reconciliation window if an incomplete upload cannot be retried during the appointment. |

### Plan a fictional archival upload appointment

**Design exercise** using fictional inputs.

The checkout archive contains 6 TiB of historical data. A local rehearsal measures 1 GiB/s sustained end-to-end throughput. A team needs time to set up, verify and record incomplete files.

Estimate a 6,144-second transfer, or 102.4 minutes. Add a 30-minute planning buffer in the exercise. Prepare the expected inventory and use a destination verification list before leaving the facility.

A scheduled physical transfer may help where the usual connection is constrained. Media handling, equipment readiness, staffing and facility charges affect the decision. Compare total verified throughput with a network transfer plan.

| Window component | Toy assumption | Planning allowance |
| --- | --- | ---: |
| Copy 6 TiB | 6,144 GiB at a measured 1 GiB/s. | 102.4 minutes |
| Setup and validation | Equipment checks, manifest comparison and limited retry time. | 30 minutes |
| Total | 132.4 minutes before rounding. | 133 minutes |

At the midpoint, compare actual bytes copied and verified with the remaining window. Prioritize complete batches with known identifiers and record any unverified batch for follow-up.

The plan budgets about 133 minutes, identifies a destination manifest owner, and specifies which failed batches require a new reservation or another transfer path.

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| Observed transfer falls below rehearsal speed | Check local disk read rate, link negotiation, transfer concurrency and destination permissions. Compare completed bytes with the remaining window before deciding whether to continue or split the upload. | [AWS guidance](https://docs.aws.amazon.com/datatransferterminal/latest/userguide/tech-requirements.html) |

## Videos and training

Use public recordings as viewing material. Review the official documentation for current options and availability.

The facility workflow is useful across the recordings. Confirm the current locations, equipment prerequisites, and costs when comparing the examples.

### Foundations

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [How to Use AWS Data Transfer Terminal \| Amazon Web Services](https://www.youtube.com/watch?v=2TArYW1C3WU) | Amazon Web Services | 2025-07 | Follow reservation, arrival, equipment setup, and a transfer at a facility. |

### Topic deep dives

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS re:Invent 2024-Accelerate data transfer to the cloud with AWS Data Transfer Terminal(NET217-NEW)](https://www.youtube.com/watch?v=rAAJSs2mgyI) | AWS Events | 2024-12 | Use the launch session to learn the operating model and review current locations and rules separately. |

### Architecture and project walkthroughs

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS re:Invent 2025 - 3x faster data migration with AWS Data Transfer Terminal (MAM224)](https://www.youtube.com/watch?v=EZKgN72E-ys) | AWS Events | 2025-12 | Review an example of comparing facility throughput with another transfer path. Calculate the appropriate window for your own measured rate. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| Configuration and change review | Keep equipment checks, data manifests and acceptance evidence in a reviewed runbook. Version the upload admission and retry plan separately from the reservation. | [Reservation and team workflow](https://docs.aws.amazon.com/datatransferterminal/latest/userguide/reservationdetails.html) |
| CI/CD or operational review | Use the worked example to define the expected result and the evidence required before approving a configuration change. Review the rollback or handoff where applicable. | [Reservation and team workflow](https://docs.aws.amazon.com/datatransferterminal/latest/userguide/reservationdetails.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Security and operational ownership | Assign responsibility for physical media, authorized staff, the destination account's access, and upload evidence. Use scoped credentials for any real transfer and keep all curriculum examples fictional. [Data Transfer Terminal data protection](https://docs.aws.amazon.com/datatransferterminal/latest/userguide/data-protection.html) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Read and map the core concepts | Estimate the window from the supplied throughput and buffer. |
| 2 | Work through the example | Trace how the team proves what arrived before the handoff. |
| 3 | Check operational evidence | Define a decision for remaining files if the reservation ends. |

## Start-here bookmarks

- [Overview](https://docs.aws.amazon.com/datatransferterminal/latest/userguide/what-is-dtt.html) for the service boundary.
- [Choose a facility and reservation](https://docs.aws.amazon.com/datatransferterminal/latest/userguide/setting-up.html) for the first design decision.
- [Transfer evidence and handoff](https://docs.aws.amazon.com/datatransferterminal/latest/userguide/accessing-site.html) for the related operational or lifecycle decision.
