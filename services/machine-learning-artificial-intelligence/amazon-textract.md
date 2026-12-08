# Amazon Textract

[Machine Learning & Artificial Intelligence](README.md) · [Amazon Augmented AI (A2I)](amazon-augmented-ai.md) · [Amazon Comprehend](amazon-comprehend.md) · [Amazon S3](../storage/amazon-s3.md)

Textract extracts structured information from documents. Preserve page and geometry evidence when relying on detected fields or tables. Choose OCR, form, table, or query extraction and reconstruct reliable document data with source evidence. References reviewed December 8, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [User guide](https://docs.aws.amazon.com/textract/latest/dg/what-is.html) | Read the core service model and supported workflows. |
| [Official FAQ](https://aws.amazon.com/textract/faqs/) | Check common questions and service scope. |
| [Pricing](https://aws.amazon.com/textract/pricing/) | Review billing units and related charges. |
| [API reference](https://docs.aws.amazon.com/textract/latest/APIReference/) | Review request shapes, operations, and configuration settings. |
| [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/textract.html) | Check regional connectivity and service limits. |
| [Getting started](https://docs.aws.amazon.com/textract/latest/dg/getting-started.html) | Walk through the first supported workflow. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [AnalyzeDocument features and blocks](https://docs.aws.amazon.com/textract/latest/dg/how-it-works-analyzing.html) | Keep document pages, relationships, geometry and confidence when reconstructing cells and field values. Compare text detection, forms, tables, and queries for the intended task. |
| [Asynchronous multipage workflow](https://docs.aws.amazon.com/textract/latest/dg/api-async.html) | Track job start, notification and result retrieval. Preserve document identity across callbacks and process paginated output before releasing parsed data. |

### Validate a two-page mock invoice

**Design exercise** using fictional inputs.

Page 1 has header total 37.50. Page 2 has two line items of 12.50 and 25.00. One test variant has a smudged final digit.

Record field evidence and page identifiers. Check that the sum in integer cents matches the header and route any missing or inconsistent results for review.

Field queries simplify targeted extraction and may miss valuable page context. Keep line-item validation separate and preserve geometry for reviewers.

| Page | Expected field or row | Value in cents |
| --- | --- | ---: |
| 1 | Invoice total | 3,750 |
| 2 | Line item A | 1,250 |
| 2 | Line item B | 2,500 |

The legible fixture balances at 3,750 cents. The smudged variant cannot be approved until the discrepancy is reconciled.

## Development and troubleshooting tools

| Symptom | First checks |
| --- | --- |
| Result ends after the first page | Compare document page count with returned blocks. Follow any output pagination token and check asynchronous job status and input version. [AWS guidance](https://docs.aws.amazon.com/textract/latest/dg/api-async.html) |

## Videos and training

Use public recordings as viewing material. Check documentation for current behavior, interface details, and supported options.

### Foundations

| Video | Creator | What to watch for |
| --- | --- | --- |
| [What is Amazon Textract?](https://www.youtube.com/watch?v=5Cs4_e2CJRo) | Amazon Web Services | Connect text recognition with layout and structured extraction. |

### Topic deep dives

| Video | Creator | What to watch for |
| --- | --- | --- |
| [Amazon Textract Tutorial \| Extract Text, Tables, and Forms from Documents with AI](https://www.youtube.com/watch?v=wQ5fIQYW-sw) | KnoDAX | Compare forms, tables, and text results. |
| [Amazon Textract Custom Queries Tutorial](https://aws.amazon.com/video/watch/07696cbb036/) | Amazon Web Services | Review targeted extraction queries and how to evaluate their output. |

### Architecture and project walkthroughs

| Video | Creator | What to watch for |
| --- | --- | --- |
| [How To Extract PDF File Table Data Using Amazon Textract and AWS Lambda Asynchronously](https://www.youtube.com/watch?v=kzOBNLzpRLE) | Cloud Quick Labs | Follow a multipage asynchronous extraction design with Lambda. |

## DevOps and infrastructure as code

Version required feature types, field contracts and human review rules. Use a stable document version key when tracking asynchronous work. [AnalyzeDocument API](https://docs.aws.amazon.com/textract/latest/dg/API_AnalyzeDocument.html)

## Security and enterprise architecture

Restrict access to source pages, derived text and review output. Assign responsibility for review latency, encryption and orphaned jobs. [Textract security](https://docs.aws.amazon.com/textract/latest/dg/security.html)

## Study plan

| Session | Outcome |
| --- | --- |
| 1 | Choose an extraction type for each piece of invoice data. |
| 2 | Trace an output value to the supporting page and block. |
| 3 | Use reconciliation and confidence to route the smudged fixture. |

## Start-here bookmarks

- [Overview](https://docs.aws.amazon.com/textract/latest/dg/what-is.html) for service boundaries and terminology.
- [AnalyzeDocument features and blocks](https://docs.aws.amazon.com/textract/latest/dg/how-it-works-analyzing.html) for the first design decision.
- [Asynchronous multipage workflow](https://docs.aws.amazon.com/textract/latest/dg/api-async.html) for a workflow or operating concern to review next.
