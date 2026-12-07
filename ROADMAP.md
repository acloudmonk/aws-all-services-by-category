# AWS service learning roadmap

Study one service at a time. Start with the dependencies that recur across AWS, then follow the category tracks. Use the [service catalog](README.md#categories) as the coverage list. The services shown below are starting points for each track.

All lessons and verification are account-free. Work from public documentation and use fictional resources, local simulations, or design exercises. Complete the exercises without AWS credentials, console sign-in, API requests, or deployments. Discuss pricing and cleanup as architecture topics when they help explain the service.

## Study order

| Phase | AWS catalog categories | Suggested starting services |
| --- | --- | --- |
| 1. Foundations | Security, Identity & Compliance, AWS Management Console, Cloud Financial Management, Networking & Content Delivery, Storage, Compute, Management & Governance | IAM → AWS Budgets → Amazon VPC → Amazon S3 → Amazon EC2 → Amazon CloudWatch → AWS CloudTrail |
| 2. Application building | Databases, Application Integration, Serverless, Containers, Developer Tools, Front-End Web & Mobile | Amazon RDS → Amazon DynamoDB → AWS Lambda → Amazon API Gateway → Amazon SQS → Amazon EventBridge → Amazon ECR → Amazon ECS → AWS Amplify |
| 3. Data and AI | Analytics, Machine Learning & Artificial Intelligence | Amazon Athena → AWS Glue → Amazon Redshift → Amazon SageMaker AI → Amazon Bedrock |
| 4. Operations and migration | Cryptography & PKI, Migration & Transfer, Customer Enablement Services, High Performance Computing | AWS KMS → AWS Certificate Manager → AWS DataSync → AWS Database Migration Service → AWS Support → AWS Parallel Computing Service |
| 5. Specialized workloads | Internet of Things, Media Services, End User Computing, Business Applications, Game Development, Blockchain, Quantum Computing, Satellite, Marketplace, Partner Central | AWS IoT Core → Amazon Interactive Video Service → Amazon WorkSpaces → Amazon Connect Customer → Amazon GameLift Servers → Amazon Managed Blockchain → Amazon Braket → AWS Ground Station → AWS Marketplace → AWS Partner Central |

The phases establish study order. After the first pass, return to each category and work through its remaining catalog entries using their prerequisites. For example, finish IAM policies and roles before IAM Identity Center, and cover Amazon ECR and Amazon ECS before moving to Amazon EKS. Use an offline design or migration exercise when a service is preview-only, restricted, or retired. Verify current availability before writing the lesson. [AWS service lifecycle](https://docs.aws.amazon.com/general/latest/gr/service-lifecycle.html)

## Repository layout

```text
README.md                                  # Links to category indexes
ROADMAP.md                                 # Study order and coverage rules
CONTRIBUTING.md                            # Authoring, Git, and credential handling
.gitignore                                 # Local AWS and lab artifacts
.github/pull_request_template.md           # Manual review checklist
templates/service-lesson.md                # Reusable lesson outline
templates/service-references.md            # Reusable source and video format
services/<category>/README.md              # Category service list and lesson links
services/<category>/<service>/
  README.md                                # One service lesson
  references.md                            # Official sources and curated videos
  lab/                                     # Optional assets for an account-free exercise
```

Use lowercase, hyphenated directory names, such as `services/security-identity-compliance/aws-iam/`. Keep one canonical lesson per service. For cross-listed services, link other catalog entries to that same lesson. Cover editions and features in the parent lesson when they share its core model and workflow. Give a distinct product its own lesson when it has separate concepts and workflows.

A catalog listing becomes a published lesson when its pull request is reviewed and merged. Create the service folder and link the service name from its category index in that same PR. Update any other category indexes that list the service so they point to the same lesson. For the first lesson, use IAM to explain roles, policies, and temporary credentials, and include a least-privilege policy evaluation exercise. [IAM User Guide](https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html)
