# Red Hat OpenShift Service on AWS (ROSA)

[Containers](README.md) · [Amazon EKS](amazon-eks.md) · [Amazon ECR](amazon-ecr.md) · [Amazon VPC](../networking-content-delivery/amazon-vpc.md) · [AWS IAM](../security-identity-compliance/aws-iam.md)

ROSA provides a managed Red Hat OpenShift platform on AWS. Learn to choose an architectural model, assign responsibilities across AWS, Red Hat and the customer, and review an OpenShift application deployment for identity, policy, and operational fit. References reviewed December 8, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [ROSA overview](https://aws.amazon.com/rosa/) · [AWS User Guide](https://docs.aws.amazon.com/rosa/latest/userguide/what-is-rosa.html) · [Red Hat product documentation](https://docs.redhat.com/en/documentation/red_hat_openshift_service_on_aws/4) · [FAQ](https://aws.amazon.com/rosa/faqs/) | Review architecture, platform features, access and responsibilities. |
| [AWS Marketplace integration](https://docs.aws.amazon.com/rosa/latest/userguide/integration-marketplace.html) · [ROSA pricing](https://aws.amazon.com/rosa/pricing/) · [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/rosa.html) | Review subscription, service costs, eligible Regions, and AWS infrastructure or quota requirements. |
| [ROSA CLI reference](https://docs.redhat.com/en/documentation/red_hat_openshift_service_on_aws/4/html/cli_tools/rosa-cli) · [ROSA with HCP getting started](https://docs.aws.amazon.com/rosa/latest/userguide/getting-started-hcp.html) | Read cluster and workload workflow documentation using account-free assumptions. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Architecture models](https://docs.aws.amazon.com/rosa/latest/userguide/rosa-architecture-models.html) | ROSA with hosted control planes places the control plane in a Red Hat-owned AWS account and workloads in the customer AWS account. ROSA classic places the cluster components in the customer AWS account. Check availability, networking, migration, and cost constraints for each. |
| [Responsibilities](https://docs.aws.amazon.com/rosa/latest/userguide/rosa-responsibilities.html) | Identify the Red Hat SRE, AWS infrastructure, and customer workload responsibilities. Assign a clear owner for network prerequisites, installation requirements, identity integration, Kubernetes configuration and incident handoffs. |
| [Projects, workloads and security constraints](https://docs.redhat.com/en/documentation/red_hat_openshift_service_on_aws/4/html/authentication_and_authorization/managing-pod-security-policies) | Review project and service-account permissions and the permitted security context for an image. Validate which users can route, deploy and access each workload. |
| [Private connectivity](https://docs.aws.amazon.com/rosa/latest/userguide/getting-started-hcp.html) · [AWS IAM configuration](https://docs.aws.amazon.com/rosa/latest/userguide/security-iam.html) | Confirm platform connectivity, workload subnets, and the AWS roles required for the selected architecture. Plan client endpoints and public or private ingress separately. |

### Bring the checkout worker to an existing OpenShift platform

**Design exercise** using fictional inputs.

A fictional organization already operates OpenShift and wants to run the checkout worker with existing project and security conventions. Its design uses ROSA with hosted control planes where the required features and Region are supported.

| Decision | Expected result |
| --- | --- |
| Identify supported platform and boundaries | Review network, quota, account and identity prerequisites. Give Red Hat and the AWS platform team separate ownership for the components in their published responsibility matrix. |
| Organize the application | Place the worker in a designated project and ServiceAccount boundary. Use an approved ECR digest and verify the image can run with the applicable OpenShift security constraints. |
| Expose only the required paths | The worker polls SQS as an internal workload and uses AWS APIs under scoped permissions. For a separate HTTP status component, review whether an OpenShift Route and an internal or external ingress option are appropriate. |
| Recover from a bad rollout | Restore the previous deployment digest after a bad image or incompatible security context. Keep the queue contract stable, verify in-flight message handling, and escalate platform issues through the assigned support path. |

An existing OpenShift team can reuse project, routing, and policy practices. The platform still needs explicit ownership, subscription and infrastructure cost review, and workload compatibility tests. The expected decision records which requirements justify the platform and whether operational or networking prerequisites are feasible. [ROSA architecture models](https://docs.aws.amazon.com/rosa/latest/userguide/rosa-architecture-models.html) · [Responsibilities](https://docs.aws.amazon.com/rosa/latest/userguide/rosa-responsibilities.html)

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| A deployment is rejected before its Pod starts | Read project events and admission errors. Check the ServiceAccount, allowed security context and image runtime assumptions, including file permissions when it runs as the allowed user. | [OpenShift security context constraints](https://docs.redhat.com/en/documentation/red_hat_openshift_service_on_aws/4/html/authentication_and_authorization/managing-pod-security-policies) |
| A running worker cannot reach SQS | Separate workload AWS permissions, route and DNS from managed control plane health. Check the app's error detail and the declared AWS network dependencies. | [ROSA architecture models](https://docs.aws.amazon.com/rosa/latest/userguide/rosa-architecture-models.html) |
| An HTTP component has a route but no usable response | Check the route's target service, healthy endpoints, TLS termination and network ingress. Compare a working in-cluster service request with the ingress result. | [Red Hat networking documentation](https://docs.redhat.com/en/documentation/red_hat_openshift_service_on_aws/4/html/ingress_and_load_balancing/routes) |

## Videos and training

Use public recordings as viewing material. Review current AWS, Kubernetes or Red Hat documentation for current defaults, feature support and interface details.

### Foundations

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Introducing ROSA Hosted Control Plane (HCP) on AWS \| Amazon Web Services](https://www.youtube.com/watch?v=xlgzh2WSE1c) | Amazon Web Services | 2024-04 | Hosted control plane architecture and operating boundaries. |
| [ROSA: Who Does What? \| Amazon Web Services](https://www.youtube.com/watch?v=N6asiOaNAgg) | Amazon Web Services | 2022-10 | Shared responsibilities and incident ownership in ROSA. |

### Topic deep dives

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [How do SREs Manage ROSA (private link) \| Amazon Web Services](https://www.youtube.com/watch?v=NIE7TbS5CmE) | Amazon Web Services | 2022-10 | PrivateLink and ROSA site reliability engineer connectivity considerations. |
| [Migrating from ROSA classic to Hosted Control Planes (HCP) \| Amazon Web Services](https://www.youtube.com/watch?v=qNRZhc4SSPs) | Amazon Web Services | 2024-04 | Review migration steps from classic to hosted control planes. |

### Architecture and project walkthroughs

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Deploying Red Hat OpenShift Service on AWS with Hosted Control Planes](https://www.youtube.com/watch?v=roiCLvcR8fE) | OpenShift | 2023-11 | Cluster provisioning walkthrough for hosted control planes. |
| [How to deploy a Red Hat OpenShift Service on AWS (ROSA) cluster](https://www.youtube.com/watch?v=gAMr3sI5bdY) | OpenShift | 2022-06 | Deployment walkthrough and account prerequisites. Check architecture and version-specific details against the current guides. |

ROSA classic and ROSA with HCP have distinct setup and networking requirements. Check the model used in each recording before comparing deployment steps.

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| Configuration and change review | Review the cluster architecture and account prerequisites separately from project, ServiceAccount and deployment configurations. Pin images by digest, review ingress and network permissions, record compatible versions, and confirm the change owner knows whether its approval covers the platform or an application rollout. | [ROSA with HCP workflow](https://docs.aws.amazon.com/rosa/latest/userguide/getting-started-hcp.html) · [Red Hat ROSA architecture](https://docs.redhat.com/en/documentation/red_hat_openshift_service_on_aws/4/html/introduction_to_rosa/rosa-architecture-models) |
| CI/CD or operational review | Use the worked example to define the expected result and the evidence required before approving a configuration change. Review the rollback or handoff where applicable. | [ROSA with HCP workflow](https://docs.aws.amazon.com/rosa/latest/userguide/getting-started-hcp.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Security and operational ownership | Use scoped personas for platform access, project administration, deployment and workload identity. Document the shared responsibility matrix and escalation path for platform control plane, AWS network and application failures. Monitor version compatibility, app readiness, and the ability to recover one workload without unnecessary platform changes. [ROSA security](https://docs.aws.amazon.com/rosa/latest/userguide/security.html) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Read and map the core concepts | Draw the HCP and classic architecture boundaries and assign incident owners. |
| 2 | Work through the example | Check the fictional worker's project, image, security context, and AWS permissions. |
| 3 | Check operational evidence | Explain which changes belong to a workload release versus a managed platform maintenance or support action. |

## Start-here bookmarks

- [ROSA architecture models](https://docs.aws.amazon.com/rosa/latest/userguide/rosa-architecture-models.html) for cluster selection.
- [Responsibilities for ROSA](https://docs.aws.amazon.com/rosa/latest/userguide/rosa-responsibilities.html) for ownership and support.
- [Red Hat ROSA documentation](https://docs.redhat.com/en/documentation/red_hat_openshift_service_on_aws/4) for platform operations.
