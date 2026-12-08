# AWS CodeDeploy

[Developer Tools](README.md) · [Amazon ECS](../containers/amazon-ecs.md) · [AWS Lambda](../compute/aws-lambda.md) · [AWS CodePipeline](aws-codepipeline.md)

AWS CodeDeploy automates deployment of applications to supported targets such as EC2, ECS, and Lambda. Choose a deployment strategy for the target compute, review the application specification, and define health evidence for stopping or reversing traffic changes. References reviewed December 8, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [Official guide](https://docs.aws.amazon.com/codedeploy/latest/userguide/welcome.html) | Review the current feature and setup model. |
| [Official FAQ](https://aws.amazon.com/codedeploy/faqs/) | Check scope, prerequisites, and supported scenarios. |
| [Pricing](https://aws.amazon.com/codedeploy/pricing/) | Check billable use for the intended configuration. |
| [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/codedeploy.html) | Review service limits and availability. |
| [Implementation reference](https://docs.aws.amazon.com/codedeploy/latest/APIReference/Welcome.html) | Review supported operations, command options, and properties. |
| [Getting-started walkthrough](https://docs.aws.amazon.com/codedeploy/latest/userguide/getting-started-setting-up.html) | Read the setup or operation sequence using the fictional inputs. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Deployment targets and groups](https://docs.aws.amazon.com/codedeploy/latest/userguide/deployment-steps.html) | Review the supported target types and their deployment group boundaries. Agent-driven EC2 work, ECS traffic shifting, and Lambda alias shifting use different deployment contracts. |
| [AppSpec and lifecycle hooks](https://docs.aws.amazon.com/codedeploy/latest/userguide/reference-appspec-file.html) | An AppSpec identifies the deployable revision or target resource and controls lifecycle behavior. Review each hook's timeout and what success proves for the chosen platform. |
| [ECS blue/green deployment](https://docs.aws.amazon.com/codedeploy/latest/userguide/deployment-steps-ecs.html) | A supported ECS blue/green design uses separate task sets and traffic targets. Read the load balancer, listener, test traffic, and deployment controller prerequisites before choosing it. |
| [Alarms and rollback](https://docs.aws.amazon.com/codedeploy/latest/userguide/deployments-rollback-and-redeploy.html) | Decide what failure stops promotion and what rollback does for the selected platform. Verify that the previous application, schema and dependencies still work with current traffic. |

### Shift checkout status traffic to a new revision

**Design exercise** using fictional inputs.

A fictional HTTP status service for checkout runs behind an application load balancer. D1 is the healthy task-set image. The team wants a test gate before public traffic reaches D2. The pull-based fulfillment worker uses its separate ECS rollout design.

Choose a supported CodeDeploy-controlled ECS blue/green setup. Map the AppSpec to the D2 task definition and container port and define the old and new target groups. Test representative reads against the replacement. Stop or roll back according to configured alarms and hook outcomes.

Parallel task sets cost capacity and need a traffic switch, but allow validation before promotion. A reversal restores traffic for the application. Any database or external state change needs its own recovery contract.

A synthetic failing hook leaves the healthy task set serving traffic. In the success case, eligible traffic shifts to D2 and the release record identifies the source revision, tested digest and backout choice.

| Test outcome | Expected traffic decision |
| --- | --- |
| Replacement reaches test readiness and the validation check passes | Continue according to the approved traffic schedule and watch the monitored signals. |
| Test check fails before traffic shift | Keep public traffic on the healthy task set and investigate the replacement. |
| Error threshold breaches after a shift | Use the configured rollback path and validate restored reads and data assumptions. |

## Development and troubleshooting tools

| Symptom | First checks |
| --- | --- |
| ECS deployment waits at the traffic step | Check the deployment event, target health, listener and target-group mapping, container port, hook results and CodeDeploy service role. Verify which deployment controller owns the service. [Reference](https://docs.aws.amazon.com/codedeploy/latest/userguide/troubleshooting-ecs.html) |
| Rollback still returns data errors | Compare old task and schema assumptions, backing data state, and routing. Identify application recovery actions separate from traffic reversal. [Reference](https://docs.aws.amazon.com/codedeploy/latest/userguide/deployments-rollback-and-redeploy.html) |

## Videos and training

Use public recordings as viewing material. Check the current official documentation for supported versions, behavior and interface details.

### Foundations

| Video | Creator | What to watch for |
| --- | --- | --- |
| [What is AWS CodeDeploy?](https://www.youtube.com/watch?v=lbBg9FMnnPM) | Digital Cloud Training | Deployment model introduction. |

### Topic deep dives

| Video | Creator | What to watch for |
| --- | --- | --- |
| [AWS Devops CodeDeploy Deep Dive \| In-Place, Blue/Green Deployments, appspec.yml & EC2 Demo](https://www.youtube.com/watch?v=nvs5-0GTutw) | DheerajTechInsight | EC2 AppSpec and deployment strategies. |
| [The Complete Guide to ECS Blue/Green Deployments on AWS](https://www.youtube.com/watch?v=xnHD_dCzE_E) | AWS Developers | ECS blue/green deployment walkthrough. |
| [#31 - AWS CodeDeploy Linear vs Canary deployment & Auto Rollback with CloudWatch Alarm](https://www.youtube.com/watch?v=GPc6owvOMOs) | Viet Tran | Canary, linear traffic shifts, and rollback alarms. |
| [Stop Your Bad Lambda Deployments Before They Hit Production](https://www.youtube.com/watch?v=gsLkVmkkOxc) | James Eastham | Pre-traffic testing for Lambda. |
| [Validate or Roll Back Your Deployment with Amazon CloudWatch Synthetics](https://www.youtube.com/watch?v=DUIdbs_8AZA) | Amazon Web Services | Related validation and rollback evidence using Synthetics. |
| [AWS Lambda Versions & Aliases - Stop Deploying Lambda Functions Directly](https://www.youtube.com/watch?v=4ydMNj833nU) | System Design Lab | Related Lambda versions and alias prerequisites. |

### Architecture and project walkthroughs

| Video | Creator | What to watch for |
| --- | --- | --- |
| [Project 18 of 100: Build a Prod CI/CD Pipeline on AWS \| ECS Blue/Green Deployment with CodePipeline](https://www.youtube.com/watch?v=gifdzDwpL6E) | CloudGuard Portfolio | Worked ECS blue/green pipeline. |
| [#32 Blue/Green Deployment Amazon ECS Cluster with AWS CodePipline, CodeCommit, CodeBuild, CodeDeploy](https://www.youtube.com/watch?v=BFk_BwkEDHw) | Viet Tran | Trace CodeDeploy, CodeBuild and ECS in a blue/green project. |
| [AWS CodeDeploy Setup Step-by-Step 🚀 EC2 + IAM + GitHub Complete Guide](https://www.youtube.com/watch?v=fuxZm0WY8_o) | Cloud Guru | Independent EC2 setup with the deployment agent, IAM roles, and source integration. |

## DevOps and infrastructure as code

Review DeploymentStyle, LoadBalancerInfo, AlarmConfiguration, AutoRollbackConfiguration and the service role. Pair the template with reviewed AppSpec and hook evidence. [CloudFormation CodeDeploy DeploymentGroup](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-codedeploy-deploymentgroup.html)

## Security and enterprise architecture

Scope initiation, deployment, and lifecycle hook identities. Agree who can stop, approve or roll back a change, and review compatibility and loss of secondary capacity. [CodeDeploy security](https://docs.aws.amazon.com/codedeploy/latest/userguide/security.html)

## Study plan

| Session | Outcome |
| --- | --- |
| 1 | Explain which test result permits a traffic shift. |
| 2 | Compare an ECS AppSpec lifecycle with a Lambda alias rollout. |
| 3 | Trace a failed alarm and decide what application state needs separate reconciliation. |

## Start-here bookmarks

- [Official guide](https://docs.aws.amazon.com/codedeploy/latest/userguide/welcome.html) for supported features and workflows.
- [Deployment targets and groups](https://docs.aws.amazon.com/codedeploy/latest/userguide/deployment-steps.html) before tracing the worked design.
- [ECS deployment waits at the traffic step](https://docs.aws.amazon.com/codedeploy/latest/userguide/troubleshooting-ecs.html) for the first diagnostic.
