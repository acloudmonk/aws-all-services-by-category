# Service name

Link back to the category and relevant prerequisite lessons. State the problem the service solves, the decisions a reader should be able to make, and when the references were reviewed. Keep the lesson and its references in `services/<category>/<service-name>.md`.

Use tables for scannable references, comparisons, diagnostics and study steps. Keep each row focused on one decision or resource. Use prose, code blocks or diagrams for explanations and workflows that need more space. Preserve existing references and worked examples during format updates.

## Official documentation and service essentials

Include the guide, FAQ or official substitute, tutorials, API or CLI reference, pricing, quotas, endpoints, and regional or lifecycle information where applicable. Attach the most specific official source to the claim it supports.

| Resource | Use it for |
| --- | --- |
| Official overview and user guide | Explain the service model, prerequisites and getting started. |
| FAQ or official substitute | Answer common product and operating questions. |
| Pricing, quotas, endpoints and availability | Verify the cost basis, limits and constraints relevant to the lesson. |
| API or CLI reference | Identify the actual operations and settings used in the lesson. |

## Topic-wise references

Order topics from foundations to more advanced decisions as the service warrants. Use the explanation to connect components and show what changes the decision between configurations or related services.

| Topic | What to learn | References |
| --- | --- | --- |
| Foundation or configuration choice | Explain the component relationship or operating decision. | Link the relevant documentation, tutorial or architecture. |

### Worked design example

Label the exercise `Simulated`, `Design exercise` or `Tested in sandbox` according to its verification. For this repository, run all new exercises and validation locally or as design exercises with fictional inputs. State the requirements and assumptions, explain the choice and trade-off, and trace the expected result. Use a diagram, flow or decision table where it makes the example easier to follow.

## Development and troubleshooting tools

Show plausible symptoms and evidence that distinguishes the likely causes. Use public references and fictional diagnostics for tools that require AWS access.

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| Observable failure | Explain what the first checks establish and who owns the next action. | Link the relevant diagnostic, metric, log or configuration guide. |

## Videos and training

Plan for at least three relevant videos per service, with three to five as a starting range. Broad services can merit 10–15 or more when each video covers a distinct topic, technique or project. When suitable videos are scarce, identify the gap and link an official guide or workshop.

Include relevant AWS material and search for independent creators who demonstrate specific use cases, integrations, projects or troubleshooting. Check the demonstrated behavior against current official documentation. Group longer lists into foundations, topic deep dives and project or architecture walkthroughs.

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| Direct link to the video | Publishing channel or creator | `YYYY-MM` | State the use case, what to watch for and any verified behavior or interface differences. |

Confirm public availability, creator and publication month on the publisher's page or from its public metadata. Keep the video’s publication month separate from the lesson’s reference review date. Enter `Unknown` when the publisher gives no verifiable date. Add a timestamp when it helps readers find a relevant segment and you have verified it. Use current AWS documentation as the authority for present-day behavior.

## DevOps and infrastructure as code

Review the applicable AWS IaC, Terraform, SDK or CLI, and CI/CD options for each service. Give each relevant workflow a direct implementation reference and a concrete review point. Check service support before adding a tool. For a console-only or restricted workflow, document the applicable human review, export or audit process with its source.

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| AWS CloudFormation, CDK or SAM | Inspect the actual resource or construct, meaningful properties, permissions and replacement or deletion behavior. | Link the resource or construct reference. |
| Terraform | Review the provider resource, arguments, lifecycle and state implications. | Link the provider resource or a maintained example. |
| SDK, API or AWS CLI | Identify the relevant operation, response evidence, pagination or retry considerations where applicable. | Link the operation or SDK reference. |
| CI/CD or operational workflow | Show a service-specific validation, promotion, approval or rollback check. | Link a workflow reference, official guidance or a maintained project when available. |

Include a project or reference architecture when it illustrates a service integration. Use public references and local, fictional inputs for exercises.

## Security and enterprise architecture

Identify who owns configuration and operation, what permissions and network paths matter, and what can fail. Cover recovery, monitoring, scaling, isolation, and cost trade-offs where they influence the design. Ground decisions in official guidance. Use a table for comparisons or ownership mappings.

## Study plan

Sequence readings, videos and design prompts. Give each step an observable outcome and use fictional inputs and account-free activities.

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Read a starting reference or watch a walkthrough. | Explain a request path, choose a design or diagnose a failure. |

## Start-here bookmarks

List the few references the learner should open first. Use direct links and a clear reason to consult each source.
