# AWS Snowball Edge

[Storage](README.md) · [Amazon S3](amazon-s3.md) · [AWS DataSync](../migration-transfer/aws-datasync.md) · [AWS Data Transfer Terminal](../migration-transfer/aws-data-transfer-terminal.md)

AWS Snowball Edge supports physical data transfer and selected edge workloads for eligible existing customers. AWS no longer offers Snowball Edge to new customers. Learn to trace a job, verify imported data, and choose current alternatives for an offline transfer.

References reviewed December 9, 2026.

## Official documentation and service essentials

- [Availability and alternatives](https://docs.aws.amazon.com/snowball/latest/developer-guide/snowball-edge-availability-change.html) · [FAQ](https://aws.amazon.com/snowball/faqs/) · [Pricing](https://aws.amazon.com/snowball/pricing/)
- [Developer Guide](https://docs.aws.amazon.com/snowball/latest/developer-guide/whatisedge.html) · [API reference](https://docs.aws.amazon.com/snowball/latest/api-reference/Welcome.html) · [Service quotas](https://docs.aws.amazon.com/snowball/latest/developer-guide/limits.html)

## Topic-wise references

- **Job and data path.** Existing customers should confirm eligibility, order options and destination support. Plan the source inventory, local transfer, transport and import as separate stages. Keep evidence and owners for each handoff. [Snowball Edge guide](https://docs.aws.amazon.com/snowball/latest/developer-guide/whatisedge.html)
- **Integrity and timing.** Track expected object keys, lengths and checksums. Reconcile the destination after import, including retries and exclusions. Include physical transport and staging time alongside copy throughput when estimating the migration. [FAQ](https://aws.amazon.com/snowball/faqs/)
- **Current alternatives.** Compare AWS DataSync for supported online transfers, AWS Data Transfer Terminal for secure physical transfer scenarios, and AWS Partner options for suitable use cases. Check facility and operating eligibility before selecting a design. [Availability and alternatives](https://docs.aws.amazon.com/snowball/latest/developer-guide/snowball-edge-availability-change.html)

### Reconcile a fictional offline import

**Verification** Simulated.

- **Requirements.** Verify an expected set of three files against a fictional destination manifest before authorizing source cleanup.
- **Design.** Compare lengths and checksums per object. Flag mismatched, missing or unexpected objects for separate review.
- **Trade-off.** Full reconciliation requires an accurate source manifest. It prevents a total byte count from hiding a missing or corrupted item.
- **Expected result.** One file matches, one differs and one is missing. A new object in the destination needs separate review.

Save the example locally and run it with Python 3. It uses synthetic inputs and the standard library without network access.

```python
expected = {"report": (12, "a"), "image": (20, "b"), "ledger": (7, "c")}
received = {"report": (12, "a"), "image": (20, "d"), "extra": (9, "e")}
for name, signature in expected.items():
    print(f"{name}:",
          "missing" if name not in received
          else "matched" if received[name] == signature else "mismatch")
unexpected = sorted(received.keys() - expected.keys())
assert unexpected == ["extra"]
assert received["report"] == expected["report"] and received["image"] != expected["image"]
assert "ledger" not in received
print("Unexpected:", ", ".join(unexpected))
```

```text
report: matched
image: mismatch
ledger: missing
Unexpected: extra
```

## Development and troubleshooting tools

| Symptom | Evidence to inspect |
| --- | --- |
| Job does not advance to the next stage | Verify current job status and which team owns the physical or AWS handoff. [API reference](https://docs.aws.amazon.com/snowball/latest/api-reference/Welcome.html) |
| Imported object count is lower than expected | Compare the import report and destination manifest with source selection and transfer records. [Developer Guide](https://docs.aws.amazon.com/snowball/latest/developer-guide/whatisedge.html) |
| A planned workflow is unavailable | Verify current customer and service eligibility, then compare listed alternatives. [Availability and alternatives](https://docs.aws.amazon.com/snowball/latest/developer-guide/snowball-edge-availability-change.html) |

## Videos and training

- [Introduction to the AWS Snowball - Large-Scale Data Transfers‎ on AWS](https://www.youtube.com/watch?v=9uc2DSZ1wL8) · Amazon Web Services. Understand offline transfer as a historical Snowball workflow.
- [Copying Data to AWS Snowball Edge using Amazon S3](https://www.youtube.com/watch?v=Bw8rzQhT1nM) · Amazon Web Services. Trace data copy and client responsibilities for eligible existing systems.
- [Pushing Physical Limits with AWS Snowball Edge](https://www.youtube.com/watch?v=__ooXhq5gZ4) · Amazon Web Services. Use the historical edge examples to distinguish local processing from import jobs.

The videos document past workflows and devices. Use the [current availability and alternatives guide](https://docs.aws.amazon.com/snowball/latest/developer-guide/snowball-edge-availability-change.html) for current eligibility.

## DevOps and infrastructure as code

- Version the reconciliation tool and synthetic fixtures. Track job status and identifiers from the [Snowball Edge API](https://docs.aws.amazon.com/snowball/latest/api-reference/Welcome.html) in an access-controlled record.
- Require destination validation and named sign-off before cleanup. Preserve source manifests and a retry record for any excluded objects.

## Security and enterprise architecture

- Protect job activation material and credentials. Establish chain of custody, and assign the owner who can approve delivery, handoff and cleanup.
- Review destination data access, encryption, retention and transfer fees. Keep offline transfer estimates tied to current availability and capacity. [Pricing](https://aws.amazon.com/snowball/pricing/)

## Study plan

1. Draw the offline path and identify each team responsible for a handoff.
2. Run the [manifest model](#reconcile-a-fictional-offline-import) and explain why matching length fails for one file.
3. Choose a present-day alternative using the [availability guide](https://docs.aws.amazon.com/snowball/latest/developer-guide/snowball-edge-availability-change.html).

## Start-here bookmarks

- [Snowball Edge availability and alternatives](https://docs.aws.amazon.com/snowball/latest/developer-guide/snowball-edge-availability-change.html) for planning.
- [AWS Snowball FAQ](https://aws.amazon.com/snowball/faqs/) for job and device context.
