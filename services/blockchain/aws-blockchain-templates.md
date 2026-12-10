# AWS Blockchain Templates

[Blockchain](README.md) · [Amazon Managed Blockchain](amazon-managed-blockchain.md) · [AWS CloudFormation](../management-governance/aws-cloudformation.md) · [Amazon EC2](../compute/amazon-ec2.md) · [Amazon ECS](../containers/amazon-ecs.md) · [Amazon VPC](../networking-content-delivery/amazon-vpc.md)

AWS Blockchain Templates are documented CloudFormation examples for Ethereum and Hyperledger Fabric. Review their historical infrastructure, then trace what an operator would own and how node readiness, network access, and backup responsibilities would be verified in a current design.

References reviewed December 9, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [Blockchain Templates guide](https://docs.aws.amazon.com/blockchain-templates/latest/developerguide/what-are-blockchain-templates.html) | Read the service model and prerequisites. |
| [Template features and supported examples](https://docs.aws.amazon.com/blockchain-templates/latest/developerguide/blockchain-template-features.html) | Read the service model and prerequisites. |
| [EC2 pricing](https://aws.amazon.com/ec2/pricing/) | Check the cost model and billing dimensions. |
| [CloudFormation API reference](https://docs.aws.amazon.com/AWSCloudFormation/latest/APIReference/Welcome.html) | Review the supported operations and the permissions they require. |
| [Historical getting-started guide](https://docs.aws.amazon.com/blockchain-templates/latest/developerguide/blockchain-templates-getting-started.html) | Read the service model and prerequisites. |
| [Original launch and component cost model](https://aws.amazon.com/blogs/aws/get-started-with-blockchain-using-the-new-aws-blockchain-templates/) · [CloudFormation pricing](https://aws.amazon.com/cloudformation/pricing/) · [ECS pricing](https://aws.amazon.com/ecs/pricing/) | , , and . The original template offering uses separately billed AWS infrastructure |
| [Ethereum nodes and clients](https://ethereum.org/developers/docs/nodes-and-clients/) · [current upstream Fabric topology](https://hyperledger-fabric.readthedocs.io/en/latest/network/network.html) | And  for framework behavior. Use the applicable infrastructure references for Region and quota checks |

## Topic-wise references

| Topic | What to learn | References |
| --- | --- | --- |
| Template scope and shared responsibility | The templates describe resources deployed through CloudFormation. The customer owns the nodes, container versions, surrounding network and operational recovery. Use the developer guide as a historical architecture walkthrough and check supported software independently for a current design. | [Template scope and shared responsibility](https://docs.aws.amazon.com/blockchain-templates/latest/developerguide/what-are-blockchain-templates.html) |
| Historical Ethereum topology | The historical ECS option runs containers on multiple EC2 instances with an internal load balancer. The docker-local option runs containers on one EC2 instance. The example describes its own network and genesis configuration. Treat it as an infrastructure example and verify current Ethereum client and consensus requirements separately. | [Historical Ethereum topology](https://docs.aws.amazon.com/blockchain-templates/latest/developerguide/blockchain-templates-ethereum.html) |
| Historical Hyperledger Fabric topology | The Fabric template puts the ordering service and peers from three logical organizations on one EC2 host using Docker. The Explorer and its database share that host. Count infrastructure failure domains separately from logical organizations. | [Historical Hyperledger Fabric topology](https://docs.aws.amazon.com/blockchain-templates/latest/developerguide/blockchain-templates-hyperledger.html) |
| Identity, dependency and network boundaries | Map template inputs to pre-existing VPC and subnet choices, security groups and IAM roles. Distinguish deployment authority from the instance profile, then trace which approved clients can reach the internal endpoint. Prefer isolated management and application paths in a modern design. | [Identity, dependency and network boundaries](https://docs.aws.amazon.com/blockchain-templates/latest/developerguide/blockchain-template-getting-started-prerequisites.html) |
| Readiness, persistence and recovery | After CloudFormation completes provisioning, verify application health, state and connectivity separately. Identify where ledger and configuration data live. Inventory every stack-owned or shared dependency and define what should be retained or restored before cleanup. | [Readiness, persistence and recovery](https://docs.aws.amazon.com/blockchain-templates/latest/developerguide/blockchain-templates-cleanup.html) |
| Version review and modern alternatives | The documented release history lists 2018 entries. Review current upstream client support, image provenance, runtime, operating system and security controls before designing a replacement. Compare the current Node Runners guidance and Fabric operator documentation independently of the historical examples. | [Version review and modern alternatives](https://docs.aws.amazon.com/blockchain-templates/latest/developerguide/doc-history.html) |

### Review a fictional consortium test network

**Verification** Design exercise.

- **Requirements.** A proof-of-concept charter calls for three simulated organizations and asks whether their peers can survive a host outage. The reviewer is given the documented Fabric template diagram, a small dependency inventory and a fake stack completion event.
- **Design.** Trace stack and prerequisite resources separately. Mark which processes share a host, walk an approved client's endpoint path, and document which state would be recovered before proposing any modern deployment.
- **Trade-off.** A single-host proof of concept can make topology and ownership easy to inspect and puts all peer and ordering availability in the same failure domain. Additional independent hosts add operations and recovery complexity.
- **Expected result.** The reviewer identifies one shared host, classifies the test topology as unable to survive losing it, and names separate checks for provisioning, node health, client reachability and state restoration.

| Review item | Evidence in the exercise | Decision |
| --- | --- | --- |
| Stack layout | Three Fabric peer processes, ordering, and Explorer share one EC2 host. | Treat host failure as affecting all these processes. |
| Prerequisites | The VPC and instance profile are external to the fictional stack. | Inventory ownership and protect shared resources during cleanup. |
| Client access | The intended client has an approved private network path. | Verify the route, security group and application authorization independently. |
| Restore | The ledger and configuration require separate recovery evidence. | Require a tested recovery checkpoint and verify expected state before declaring the network healthy. |
| Ethereum comparison | The historical ECS route uses an internal load balancer while docker-local runs on a single EC2 host. | Review frontend and node failure domains independently when comparing configurations. |

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| The root stack reports success but a peer is unreachable | Check application processes, internal routes and security groups, and the client-facing path. Separate an unhealthy process from a healthy one behind restricted networking. | [Troubleshooting reference](https://docs.aws.amazon.com/blockchain-templates/latest/developerguide/blockchain-templates-hyperledger.html) |
| A nested resource reports a failure during deployment review | Locate the affected logical resource and reason in the CloudFormation events. Compare prerequisite references, IAM scope and image availability with the intended dependency graph. | [Troubleshooting reference](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/troubleshooting.html) |

## Videos and training

### Foundations

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Introducing Hyperledger Fabric Architecture and IBM Blockchain Platform](https://www.youtube.com/watch?v=Jl4JdExHRcQ) | LF Decentralized Trust | 2020-10 | Identify peers, channels and ordering in a Fabric architecture presentation from LF Decentralized Trust. The IBM platform example provides framework context for the AWS diagram. |

### Topic deep dives

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [How To: Change Set In CloudFormation \| AWS \| Preview Stack Changes Before Deploying](https://www.youtube.com/watch?v=7ufLD7lIzI8) | Gokce DB | 2023-03 | Follow a CloudFormation change-set review and identify which resource replacements would need a restore plan. This video illustrates the infrastructure tool used by the templates. |

### Architecture and project walkthroughs

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [How to deploy an Ethereum node on AWS \| Amazon Web Services](https://www.youtube.com/watch?v=Hj_XboG9FM4) | Amazon Web Services | 2023-08 | Compare a self-managed Ethereum node on AWS with the historical template. Focus on node ownership, current client components and operational responsibility. |

Video resources cover the framework, deployment tool and a self-managed node example. Use the original [Ethereum](https://docs.aws.amazon.com/blockchain-templates/latest/developerguide/blockchain-templates-ethereum.html) and [Fabric](https://docs.aws.amazon.com/blockchain-templates/latest/developerguide/blockchain-templates-hyperledger.html) architecture diagrams for the specific historical stacks.

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| CloudFormation resource and change review | Identify which resources a change would replace and which dependencies are shared or pre-existing. Version reviewed infrastructure and record backup and recovery evidence before accepting replacements or deletion. | [CloudFormation resource and change review](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/using-cfn-updating-stacks-changesets.html) |
| CI/CD or operational review | Use this expected result as the acceptance check. The reviewer identifies one shared host, classifies the test topology as unable to survive losing it, and names separate checks for provisioning, node health, client reachability and state restoration. | [CloudFormation resource and change review](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/using-cfn-updating-stacks-changesets.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Stack data retention and review | Assign infrastructure, node and credential ownership. Review permitted traffic, identity, encryption and restore tests separately. Make retention expectations explicit for stack-managed volumes, external data and shared prerequisites. [Stack data retention and review](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-attribute-deletionpolicy.html) |

## Study plan

| Step | Study or activity |
| --- | --- |
| 1 | Read [Template scope and shared responsibility](https://docs.aws.amazon.com/blockchain-templates/latest/developerguide/what-are-blockchain-templates.html) and watch [Introducing Hyperledger Fabric Architecture and IBM Blockchain Platform](https://www.youtube.com/watch?v=Jl4JdExHRcQ). Read the architecture and document history. Sketch which resources come from the Ethereum and Fabric templates and which are prerequisites. |
| 2 | Work through [Review a fictional consortium test network](#review-a-fictional-consortium-test-network). Walk the fictional consortium charter. Trace the shared host outage and decide what proof would show that a future design has independent failure domains. |
| 3 | Use the CloudFormation change and retention guidance to classify a node replacement, shared VPC and retained data volume. Write down who must approve each change. |

## Start-here bookmarks

- [Blockchain Templates guide](https://docs.aws.amazon.com/blockchain-templates/latest/developerguide/what-are-blockchain-templates.html) for the service or template boundaries.
- [Template scope and shared responsibility](https://docs.aws.amazon.com/blockchain-templates/latest/developerguide/what-are-blockchain-templates.html) for the first architecture decisions.
- [Review a fictional consortium test network](#review-a-fictional-consortium-test-network) for a worked comparison with expected evidence.
