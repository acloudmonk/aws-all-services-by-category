# Amazon Connect Talent

[Business Applications](README.md) · [Amazon Connect Customer](amazon-connect-customer.md) · [AWS IAM](../security-identity-compliance/aws-iam.md)

Amazon Connect Talent supports recruiting workflows that include candidate interactions and AI-assisted interview review. Design the handoff between the candidate experience, reviewed evidence, and accountable human hiring decisions.

References reviewed December 9, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [Talent Administrator Guide](https://docs.aws.amazon.com/talent/latest/adminguide/what-is-talent.html) | Read the service model and prerequisites. |
| [Service FAQ](https://aws.amazon.com/products/connect/talent/faqs/) | Review common use cases and operating constraints. |
| [Pricing](https://aws.amazon.com/products/connect/talent/pricing/) | Check the cost model and billing dimensions. |
| [Endpoints and quotas](https://docs.aws.amazon.com/talent/latest/adminguide/endpoints-quotas.html) | Confirm limits, endpoint scope and Regional availability. |
| [Candidate experience](https://docs.aws.amazon.com/talent/latest/userguide/candidate-experience.html) | Read the service model and prerequisites. |
| [Responsible AI service card](https://docs.aws.amazon.com/ai/responsible-ai/amazon-connect-talent/overview.html) · [candidate experience](https://docs.aws.amazon.com/talent/latest/userguide/candidate-experience.html) | And |

## Topic-wise references

| Topic | What to learn | References |
| --- | --- | --- |
| Role and interview definition | Use documented workflow controls and reviewed job-related criteria. Define expectations for recruiters and reviewers before sending an invitation. Test the experience with fictional submissions and approved reviewer roles. | [Role and interview definition](https://docs.aws.amazon.com/talent/latest/userguide/what-is-talent.html) |
| Candidate lifecycle | Follow invitation, participation and completion states and distinguish incomplete technical evidence from interview content. Make sure candidates can reach the recruiting team about accessibility and technical interruptions. | [Candidate lifecycle](https://docs.aws.amazon.com/talent/latest/userguide/candidate-experience.html) |
| AI assistance and reviewer responsibility | Review generated summaries against the available original evidence. Keep consequential hiring decisions with authorized people. Preserve a way to review output quality, handle incomplete evidence and document corrections. | [AI assistance and reviewer responsibility](https://docs.aws.amazon.com/ai/responsible-ai/amazon-connect-talent/overview.html) |
| Identity and information boundaries | Limit access to interview records and related materials by role. Establish what information is needed, who may read it and which retention policy applies to synthetic versus production data. | [Identity and information boundaries](https://docs.aws.amazon.com/talent/latest/adminguide/what-is-talent.html) |

### Review a fictional interview workflow interruption

**Verification** Design exercise.

- **Requirements.** A candidate test record shows an interview disconnected before the final section. An AI-generated note is available, but the missing section has no verified evidence.
- **Design.** Place the record in a recruiter review state, record the interruption, and follow the approved accommodation or rescheduling process before any evaluation relying on the missing evidence.
- **Trade-off.** Review and rescheduling take recruiting time and provide a clearer record of what was observed. Maintain appropriate access and avoid collecting unrelated personal information.
- **Expected result.** The record is marked incomplete. A named reviewer checks the original evidence and records the follow-up action. The workflow performs no automated acceptance or rejection.

| Evidence | Reviewer action |
| --- | --- |
| Candidate reaches the workflow | Verify the invitation and expected interaction stage. |
| Interaction stops before it completes | Confirm technical evidence and apply the approved candidate-support process. |
| A generated summary is available | Check against the evidence and record unresolved gaps. |

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| A recruiter sees an incomplete record after an interview | Check candidate state, timestamps and available source evidence. Compare the generated summary with the original data and route unresolved technical cases through the support process. | [Troubleshooting reference](https://docs.aws.amazon.com/talent/latest/userguide/candidate-experience.html) |

## Videos and training

### Foundations

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Amazon Connect Talent Introduction](https://www.youtube.com/watch?v=0X1PH7ZwvRo) | Amazon Connect Enablement | 2026-06 | Trace the candidate and recruiter workflow. Identify when a recruiter needs to review evidence or handle an interruption. |

### Topic deep dives

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Introducing Amazon Connect Talent \| Your AI-powered hiring solution \| Amazon Web Services](https://www.youtube.com/watch?v=S-9PcsGF9NU) | Amazon Web Services | 2026-04 | Observe the intended user roles and product boundaries and check them against the current service card. |

### Architecture and project walkthroughs

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [What's Next with AWS - AI-powered hiring with Amazon Connect Talent \| AWS Events](https://www.youtube.com/watch?v=d_mQJdT799U) | AWS Events | 2026-05 | Follow the recruiting workflow demonstration and locate the points where candidate outcomes need accountable human review. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| Talent administrator and user documentation | Version approved role definitions, question sets and synthetic regression cases in internal review. Changes to candidate-facing configuration need a tested recovery path and clear reviewer ownership. | [Talent administrator and user documentation](https://docs.aws.amazon.com/talent/) |
| CI/CD or operational review | Use this expected result as the acceptance check. The record is marked incomplete. A named reviewer checks the original evidence and records the follow-up action. The workflow performs no automated acceptance or rejection. | [Talent administrator and user documentation](https://docs.aws.amazon.com/talent/) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Responsible AI service card | Keep candidate information accessible only to approved roles. Define human review, correction and escalations and evaluate the workflow with non-production cases before changes reach applicants. [Responsible AI service card](https://docs.aws.amazon.com/ai/responsible-ai/amazon-connect-talent/overview.html) |

## Study plan

| Step | Study or activity |
| --- | --- |
| 1 | Read about [Role and interview definition](https://docs.aws.amazon.com/talent/latest/userguide/what-is-talent.html) and watch [Amazon Connect Talent Introduction](https://www.youtube.com/watch?v=0X1PH7ZwvRo). Map the recruiter, reviewer and candidate roles with a fictional workflow. |
| 2 | Work through [Review a fictional interview workflow interruption](#review-a-fictional-interview-workflow-interruption). Walk through the interruption and identify what evidence remains incomplete and where the support request belongs. |
| 3 | Draft a human review and correction step that preserves source evidence and protects candidate records. |

## Start-here bookmarks

- [Talent Administrator Guide](https://docs.aws.amazon.com/talent/latest/adminguide/what-is-talent.html) for service boundaries.
- [Role and interview definition](https://docs.aws.amazon.com/talent/latest/userguide/what-is-talent.html) for the first design decisions.
- [Review a fictional interview workflow interruption](#review-a-fictional-interview-workflow-interruption) for a worked example and expected evidence.
