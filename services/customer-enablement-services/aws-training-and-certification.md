# AWS Training and Certification

[Customer Enablement Services](README.md) · [AWS Support](aws-support.md) · [AWS Professional Services](aws-professional-services.md) · [Amazon Athena](../analytics/amazon-athena.md) · [AWS Identity and Access Management](../security-identity-compliance/aws-iam.md)

AWS Training and Certification provides role-based learning and certification paths. Choose a plan that builds skill in your work, use current exam guidance where relevant, and measure what you can explain or reproduce. References reviewed December 9, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [AWS Training overview](https://aws.amazon.com/training/) | Find available learning formats and official training resources. |
| [Training FAQ](https://aws.amazon.com/training/faqs/) | Check enrollment, learning resources and program questions. |
| [Digital training and subscriptions](https://aws.amazon.com/training/digital/) | Compare learning access and subscription options. Review separate [certification exam fees](https://aws.amazon.com/certification/faqs/). |
| [Exam preparation resources](https://aws.amazon.com/certification/certification-prep/) | Use the current exam guide and official practice options for a chosen certification. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Role-based learning and service fundamentals](https://aws.amazon.com/training/learn-about/) | Start with the responsibilities you need to perform. Define learning outcomes around a design, troubleshooting task, or local exercise, and record which evidence demonstrates the outcome. |
| [Skill Builder and learning formats](https://aws.amazon.com/training/digital/) | Compare digital learning, optional subscriptions, and hands-on offerings. Check sign-in, access and attendance requirements separately and select public readings and local fixtures for this repository's exercises. |
| [Certification targets and exam guides](https://aws.amazon.com/certification/) | Choose a current certification if it aligns with your role. Use its exam guide to set scope, sources and time allocation. Review the [certification FAQs](https://aws.amazon.com/certification/faqs/) for current fees and delivery options before booking. |
| [Exam preparation and evidence](https://aws.amazon.com/certification/certification-prep/) | Use approved sample questions, practice assessments and your own architecture explanations to find weak topics. Record why each option works or fails and revisit source material before repeating the assessment. |
| [Renewal and ongoing capability](https://aws.amazon.com/certification/recertification/) | Check current validity and renewal pathways for the specific certification. Maintain a revision calendar and use new lessons and project reviews to reinforce skills over time. |

### Design a fictional cloud learning sprint

**Design exercise** using fictional inputs.

A developer joining the checkout team needs to explain IAM access, queues and monitoring. The learner has six available study hours and wants evidence of progress before choosing a certification.

Allocate two hours per domain. Use a public guide and one exercise for each. Write a sample authorization decision, sketch a queue retry design, and interpret the monitoring timeline in the Support and IDR lessons.

A certification gives a structured target. A short work-based sprint gives direct evidence about specific operational skills, while a broader readiness review takes more time.

| Two-hour block | Learning artifact | Review criterion |
| --- | --- | --- |
| IAM | Explain which role may publish the review artifact and which may read it. | Trace both one allow and one deny decision. |
| Queue and retries | Draw the message and retry path for a fictional checkout worker. | Explain how a redelivery avoids a duplicate effect. |
| Monitoring | Review the checkout incident timeline and calculate alarm-to-acknowledgment time. | Explain the alert threshold and why one healthy window is insufficient. |

For the queue exercise, start from the [Amazon SQS lesson](../application-integration/amazon-sqs.md). For each artifact, record the reference used and one gap to revisit.

The learner produces three reviewed artifacts and can explain a trade-off in each domain. Weak topics get a second practice task before the learner commits to an exam plan.

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| Courses are complete and scenario reasoning remains weak | Compare artifacts with the learning objective. Replace some review time with an independently explained design or troubleshooting case and capture what evidence supports the decision. | [AWS guidance](https://aws.amazon.com/certification/certification-prep/) |
| The exam guide changes while you are studying | Compare the currently published exam guide with the version used to draft the study plan. Map existing artifacts to the revised objectives and schedule a new exercise for uncovered concepts. | [AWS guidance](https://aws.amazon.com/certification/) |

## Videos and training

Use public recordings as viewing material. Consult the AWS sources for current policy, availability, and configuration.

Learning tools, exam versions, pricing and renewal options can change. Use the current exam guide and AWS Training and Certification pages to plan study.

### Foundations

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Build your career in the cloud with AWS Skill Builder \| Amazon Web Services](https://www.youtube.com/watch?v=sxGwfc46wPs) | Amazon Web Services | 2023-07 | Orient yourself to the Skill Builder learning formats and career pathways. |

### Topic deep dives

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS Cloud Quest 2.0 \| Amazon Web Services](https://www.youtube.com/watch?v=JnPkam4giq8) | Amazon Web Services | 2026-08 | Compare scenario-based Cloud Quest activities with a repository design exercise. |
| [Build Skills Through Immersive AI-Powered Simulations with AWS SimuLearn \| Amazon Web Services](https://www.youtube.com/watch?v=eQMF1Du4y94) | Amazon Web Services | 2024-07 | See how a simulated case tests the steps a learner would take. |
| [AWS Digital Classroom: Flexible Cloud Training](https://aws.amazon.com/video/watch/e72b7fe41bd/) | Amazon Web Services | 2024-11 | Compare Digital Classroom instruction and pacing with self-guided study. |
| [How to maintain your AWS Certification \| Amazon Web Services](https://www.youtube.com/watch?v=6LvmvtdZb3U) | Amazon Web Services | 2026-06 | Review renewal options and verify the current route for the chosen certification. |
| [AWS Cloud Quest: Recertify Cloud Practitioner](https://aws.amazon.com/video/watch/807e9b7139c/) | Amazon Web Services | 2024-11 | Review the Cloud Practitioner-specific renewal path and confirm current eligibility in AWS guidance. |

### Architecture and project walkthroughs

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS Escape Room: Exam Prep for AWS Certified AI Practitioner \| Amazon Web Services](https://www.youtube.com/watch?v=0XKgyQ8yCas) | Amazon Web Services | 2024-09 | Use a certification prep activity to identify gaps and compare it with your own review artifacts. |
| [AWS Solutions Architect Certification: How to prepare](https://www.youtube.com/watch?v=58MYl3hBxxM) | Unus AWS | 2023-07 | Review an independent study plan and use the current exam guide for tested domains. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| Configuration and change review | Version the study objectives, environment assumptions, source links and sample outputs. Use repeatable account-free exercises and update references when tools or exam guides change. | [AWS Training learning resources](https://aws.amazon.com/training/) |
| CI/CD or operational review | Use the worked example to define the expected result and the evidence required before approving a configuration change. Review the rollback or handoff where applicable. | [AWS Training learning resources](https://aws.amazon.com/training/) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Security and operational ownership | Use approved practice content. Keep personal candidate information and results out of public materials and document which learning artifacts may be shared. [AWS Certification policies](https://aws.amazon.com/certification/policies/before-testing/) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Read and map the core concepts | Select three outcomes and the AWS sources that support them. |
| 2 | Work through the example | Complete one local or design task per topic and keep the decision evidence. |
| 3 | Check operational evidence | Use the results and official exam guide to create a targeted review plan. |

## Start-here bookmarks

- [Overview](https://aws.amazon.com/training/) for scope and supported workflows.
- [Role-based learning and service fundamentals](https://aws.amazon.com/training/learn-about/) to prepare the first scenario decision.
- [Renewal and ongoing capability](https://aws.amazon.com/certification/recertification/) for an operational decision to review next.
