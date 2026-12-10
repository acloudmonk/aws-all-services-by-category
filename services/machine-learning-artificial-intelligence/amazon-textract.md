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
| [Table relationships and merged cells](https://docs.aws.amazon.com/textract/latest/dg/how-it-works-tables.html) | Follow the TABLE relationships to cells, merged cells, titles and footers. Resolve references by block ID and distinguish a displayed heading spanning columns from duplicated line items. |
| [Queries for specific fields](https://docs.aws.amazon.com/textract/latest/dg/how-it-works-analyzing.html) | Define a business question and map its answer to the response block and page. For varied layouts, compare query accuracy with form and table extraction on labeled examples. |
| [Expense and identity operations](https://docs.aws.amazon.com/textract/latest/APIReference/API_AnalyzeExpense.html) | AnalyzeExpense uses an expense schema with summary fields and line item groups. The separate [AnalyzeID operation](https://docs.aws.amazon.com/textract/latest/APIReference/API_AnalyzeID.html) returns normalized fields for supported identity documents. Use fictional data when evaluating which output schema fits. |
| [Asynchronous notifications, replay and pagination](https://docs.aws.amazon.com/textract/latest/dg/api-async.html) | Persist the source version, client request token, job ID and result status. Retrieve every response page through NextToken and reconcile repeated completion notifications with one document-level publication. |
| [Human review and legacy A2I integration](https://docs.aws.amazon.com/sagemaker/latest/dg/a2i-textract-task-type.html) | Review how a human loop can be triggered for uncertain form keys in the existing-customer integration. For the exercise, keep human review routing in the design and link each correction to a source field. |
| [Custom Queries adapters](https://docs.aws.amazon.com/textract/latest/dg/textract-using-adapters.html) | Compare generic queries with an adapter trained for recurring document layouts. Keep a separate evaluation set and record the adapter version with each extraction result. |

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

| Extraction decision | Evidence to retain | Expected disposition |
| --- | --- | --- |
| Header comes from an expense summary field. | Source page and original value. | Normalize 37.50 USD to 3,750 cents. |
| Two table rows give 12.50 and 25.00 USD. | Page, cell relationships and each row's amount. | The line sum reconciles with the header. |
| The table heading spans columns. | Merged-cell metadata. | Keep the heading out of the arithmetic. |
| One extracted digit is uncertain. | Raw candidate, confidence and geometry. | Hold publication and ask a reviewer to confirm from the page. |

In the asynchronous design, the same document version can yield a completion notification more than once. Match the notification to the stored job and collect all paginated results. Publish once after both the reconciliation and reviewed-field checks pass. Rerunning the file with changed extraction settings creates a separate reviewed result.

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| Result ends after the first page | Compare document page count with returned blocks. Follow any output pagination token and check asynchronous job status and input version. | [AWS guidance](https://docs.aws.amazon.com/textract/latest/dg/api-async.html) |
| A line item is counted twice | Check row and column spans and table relationships. Compare leaf cells and merged cells with the visible row layout before aggregating. | [AWS guidance](https://docs.aws.amazon.com/textract/latest/dg/how-it-works-tables.html) |
| Repeated completion creates duplicate output | Look up the stable input version and recorded job ID before processing. Compare the submission token and publication state with the duplicate notification. | [AWS guidance](https://docs.aws.amazon.com/textract/latest/dg/api-async.html) |
| Query returns a plausible value from the wrong page | Check query wording, intended page scope, and response relationships. Compare the raw answer and page with the labeled field before trusting confidence. | [AWS guidance](https://docs.aws.amazon.com/textract/latest/dg/how-it-works-analyzing.html) |

## Videos and training

Use public recordings as viewing material. Check documentation for current behavior, interface details, and supported options.

### Foundations

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [What is Amazon Textract?](https://www.youtube.com/watch?v=5Cs4_e2CJRo) | Amazon Web Services | 2020-06 | Connect text recognition with layout and structured extraction. |

### Topic deep dives

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Amazon Textract Tutorial \| Extract Text, Tables, and Forms from Documents with AI](https://www.youtube.com/watch?v=wQ5fIQYW-sw) | KnoDAX | 2025-04 | Compare forms, tables, and text results. |
| [Amazon Textract Custom Queries Tutorial](https://aws.amazon.com/video/watch/07696cbb036/) | Amazon Web Services | 2024-11 | Review targeted extraction queries and how to evaluate their output. |
| [Amazon Textract demo - Expense Analysis](https://www.youtube.com/watch?v=B5mlNC66GsA) | KloudKlips-demos | 2024-02 | Compare invoice summary fields with extracted line-item groups. |

### Architecture and project walkthroughs

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [How To Extract PDF File Table Data Using Amazon Textract and AWS Lambda Asynchronously](https://www.youtube.com/watch?v=kzOBNLzpRLE) | Cloud Quick Labs | 2022-09 | Follow a multipage asynchronous extraction design with Lambda. |
| [Learn how to add human reviews to your document processing pipelines](https://www.youtube.com/watch?v=U2J_pq17POA) | Amazon Web Services | 2021-06 | Follow a document review integration. Check the availability note before relying on any historical A2I setup. |
| [AWS re:Invent 2020: Intelligent document processing: Extract data & insights from documents](https://www.youtube.com/watch?v=IWxSR07Y5u8) | AWS Events | 2021-02 | Trace ingestion, extraction, and downstream use in an AWS document-processing design. |
| [Enhancing Document Processing with Generative AI](https://aws.amazon.com/video/watch/acacd14fdf8/) | Amazon Web Services | 2024-11 | Review where generative AI can augment a document pipeline and compare it with deterministic invoice reconciliation. |

### Additional walkthroughs

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Using Amazon Textract Custom Queries to Analyze Text Documents \| Amazon Web Services](https://www.youtube.com/watch?v=we-bv-NXgL0) | Amazon Web Services | 2024-02 | Follow a custom-query workflow from labeled examples to evaluation. Use representative synthetic documents to check accuracy before adopting an adapter. |
| [Extract specific information from documents using Queries from Amazon Textract - AWS](https://www.youtube.com/watch?v=FsdQYWh-6qo) | AWS Developers | Unknown | Compare query text and extracted fields in an independent example. Identify which fields should be routed for review when confidence is low. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| Configuration and change review | Version required feature types, field contracts and human review rules. Use a stable document version key when tracking asynchronous work. | [AnalyzeDocument API](https://docs.aws.amazon.com/textract/latest/dg/API_AnalyzeDocument.html) |
| Configuration and change review | Use a publication key that includes document identity, source version and extraction settings. Keep original blocks available for reviewed issues and store the normalized document schema separately. Make partial output and a failed retry visible to operations. |  |
| AWS CLI and SDK | Check asynchronous job status, page coverage and pagination, then review low-confidence fields against the source document. | [CLI get-document-analysis](https://docs.aws.amazon.com/cli/latest/reference/textract/get-document-analysis.html) · [Boto3 textract](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/textract.html) |
| CI/CD or operational review | Use the worked example to define the expected result and the evidence required before approving a configuration change. Review the rollback or handoff where applicable. | [AnalyzeDocument API](https://docs.aws.amazon.com/textract/latest/dg/API_AnalyzeDocument.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Security and operational ownership | Restrict access to source pages, derived text and review output. Assign responsibility for review latency, encryption and orphaned jobs. [Textract security](https://docs.aws.amazon.com/textract/latest/dg/security.html) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Read and map the core concepts | Compare plain OCR, forms, tables, queries, and the expense schema against the two-page example. |
| 2 | Work through the example | Reconcile the header and line items while tracing each field to its page. Classify the smudged variant for review. |
| 3 | Check operational evidence | Walk the notification and pagination path on a duplicate or partial result and show when publication becomes safe. |

## Start-here bookmarks

- [Overview](https://docs.aws.amazon.com/textract/latest/dg/what-is.html) for service boundaries and terminology.
- [AnalyzeDocument features and blocks](https://docs.aws.amazon.com/textract/latest/dg/how-it-works-analyzing.html) for the first design decision.
- [Asynchronous multipage workflow](https://docs.aws.amazon.com/textract/latest/dg/api-async.html) for a workflow or operating concern to review next.
