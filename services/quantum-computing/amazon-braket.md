# Amazon Braket

[Quantum Computing](README.md) · [Amazon S3](../storage/amazon-s3.md) · [Amazon CloudWatch](../management-governance/amazon-cloudwatch.md) · [AWS IAM](../security-identity-compliance/aws-iam.md)

Amazon Braket provides a managed service for running quantum experiments on simulators and compatible quantum processing units (QPUs). Learn to predict what a circuit measures, choose an execution target and diagnose the path from a circuit to a result. The worked example uses the Braket SDK's local simulator.

References reviewed December 9, 2026.

## Official documentation and service essentials

| Resource |
| --- |
| [Amazon Braket Developer Guide](https://docs.aws.amazon.com/braket/latest/developerguide/) |
| [Amazon Braket FAQ](https://aws.amazon.com/braket/faqs/) |
| [Pricing and billing examples](https://aws.amazon.com/braket/pricing/) |
| [Braket API reference](https://docs.aws.amazon.com/braket/latest/APIReference/Welcome.html) |
| [Regional endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/braket.html) · [Device and Region availability](https://docs.aws.amazon.com/braket/latest/developerguide/braket-devices.html) · [Service quotas](https://docs.aws.amazon.com/braket/latest/developerguide/braket-quotas.html) |
| [Build your first circuit](https://docs.aws.amazon.com/braket/latest/developerguide/braket-get-started-run-circuit.html) · [Test with the local simulator](https://docs.aws.amazon.com/braket/latest/developerguide/braket-send-to-local-simulator.html) |

## Topic-wise references

### Circuit model and measurement

- **Qubits, gates and basis.** A circuit prepares a state and applies gates, then the measurement basis determines the possible observed bit strings. In the example, Hadamard prepares a superposition and a controlled-NOT correlates the two qubits. A Hadamard on each qubit before computational-basis measurement lets the same simulator observe the X basis. [First circuit and result handling](https://docs.aws.amazon.com/braket/latest/developerguide/braket-get-started-run-circuit.html)
- **Shot counts and exact probabilities.** A shot is one repeated trial of state preparation and measurement. Finite counts fluctuate. Use exact probabilities with a supported simulator result type to debug a small circuit, then verify that shot totals, expected outcomes and qubit ordering tell the same story. [Local simulator guide](https://docs.aws.amazon.com/braket/latest/developerguide/braket-send-to-local-simulator.html)
- **Interpretation.** An ideal Bell state yields correlated outcomes in both the Z and X bases in this exercise. Z-basis correlation alone also occurs for an equal classical mixture of `00` and `11`. Checking the X basis helps distinguish those cases. For real device results, plan a quantitative witness or other verification method with a noise model and uncertainty. [Braket terms and concepts](https://docs.aws.amazon.com/braket/latest/developerguide/braket-terms.html)

### Execution and experiment design

- **Local and managed simulators.** Use a local state-vector simulator to verify small circuits. The managed state-vector, density-matrix and tensor-network options address different simulation needs. Compare circuit structure, number of qubits, expected entanglement, noise modeling and the cost of execution. Simulator capability, memory and run time depend on the model and workload. [Compare simulators](https://docs.aws.amazon.com/braket/latest/developerguide/choose-a-simulator.html)
- **Device compatibility and hardware.** Match gate-based or other supported program models to the device. Check action type, native gates, connectivity, shot limits, operating windows and Region. Device properties and pricing inform how to translate a small validated circuit into a managed experiment. Hardware noise, compile choices and calibration affect observed outputs. [Supported Regions and devices](https://docs.aws.amazon.com/braket/latest/developerguide/braket-devices.html)
- **Tasks and results.** A cloud quantum task has its own state, target and result path. Use a stable request identity for retries, record the task ARN and expected program parameters, and check the requested output bucket and prefix. Separate queue time from execution time and from result retrieval when investigating delays. [How Braket works](https://docs.aws.amazon.com/braket/latest/developerguide/braket-how-it-works.html) · [GetQuantumTask API](https://docs.aws.amazon.com/braket/latest/APIReference/API_GetQuantumTask.html)
- **Hybrid Jobs.** A managed hybrid job coordinates classical computation and one or more calls to a quantum device or simulator. Choose an algorithm stopping condition and track classical run time, device calls, shots, and any checkpoints independently. Decide whether you need a managed loop or a locally reproducible circuit with fixed parameters. [Hybrid Jobs concepts](https://docs.aws.amazon.com/braket/latest/developerguide/braket-jobs-concepts.html)

### Compare a Bell state with a product-state baseline

**Verification** Simulated.

- **Requirements.** Compare an ideal entangled circuit with a product-state baseline on the same local simulator. The baseline prepares qubit 0 in a superposition and leaves qubit 1 in zero.
- **Design.** Prepare Bell with Hadamard on qubit 0 and controlled-NOT from qubit 0 to qubit 1. Measure the two circuits in Z and X. For each circuit, verify the exact probabilities and check that 1,024 sampled outcomes fall in the expected support.
- **Trade-off.** Exact results make the two-qubit experiment reproducible. The finite-shot results exercise how circuit predictions become bit strings. The ideal model gives a baseline for later noise or hardware experiments.
- **Expected result.** Bell yields only `00` and `11` in both bases, each with probability 0.5. The product circuit produces `00` or `10` in Z and `00` or `01` in X, each with probability 0.5.

| Preparation | Measurement | Outcome support and probability |
| --- | --- | --- |
| Bell | Z | `00` or `11`, 0.5 each |
| Product | Z | `00` or `10`, 0.5 each |
| Bell | X | `00` or `11`, 0.5 each |
| Product | X | `00` or `01`, 0.5 each |

In a local Python environment with Python 3.12, install `amazon-braket-sdk==1.127.0` from [PyPI](https://pypi.org/project/amazon-braket-sdk/1.127.0/). Save the script to a local file and run it with Python. The script uses `LocalSimulator` and has no AWS credentials, cloud device calls or cloud resources.

```shell
python -m pip install amazon-braket-sdk==1.127.0
```

```python
from math import isclose

from braket.circuits import Circuit
from braket.devices import LocalSimulator


simulator = LocalSimulator()
shots = 1024

cases = [
    ("Bell, Z basis", Circuit().h(0).cnot(0, 1), (0.5, 0, 0, 0.5)),
    ("Product, Z basis", Circuit().h(0).i(1), (0.5, 0, 0.5, 0)),
    ("Bell, X basis", Circuit().h(0).cnot(0, 1).h(0).h(1), (0.5, 0, 0, 0.5)),
    ("Product, X basis", Circuit().h(0).i(1).h(0).h(1), (0.5, 0.5, 0, 0)),
]
basis_states = ("00", "01", "10", "11")

for name, circuit, expected in cases:
    exact_task = simulator.run(circuit.copy().probability(target=[0, 1]), shots=0)
    probabilities = tuple(float(p) for p in exact_task.result().values[0])
    assert len(probabilities) == len(expected), probabilities
    assert all(
        isclose(actual, target, abs_tol=1e-12)
        for actual, target in zip(probabilities, expected)
    ), (name, probabilities)

    counts = simulator.run(circuit, shots=shots).result().measurement_counts
    allowed = {state for state, probability in zip(basis_states, expected) if probability}
    assert sum(counts.values()) == shots and counts.keys() <= allowed, (name, counts)
    distribution = " ".join(
        f"{state}={p:.2f}" for state, p in zip(basis_states, probabilities)
    )
    print(f"{name}: {distribution} ({shots} shots checked)")
```

The script prints exact probabilities and checks sampled outcome support for each case.

```text
Bell, Z basis: 00=0.50 01=0.00 10=0.00 11=0.50 (1024 shots checked)
Product, Z basis: 00=0.50 01=0.00 10=0.50 11=0.00 (1024 shots checked)
Bell, X basis: 00=0.50 01=0.00 10=0.00 11=0.50 (1024 shots checked)
Product, X basis: 00=0.50 01=0.50 10=0.00 11=0.00 (1024 shots checked)
```

A total of 4,096 shots are checked across the four runs. The counts for individual outcomes can vary between runs.

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| Unexpected bit strings in a local ideal circuit | Confirm gate order, CNOT control and target, and qubit ordering in the result. Compare the zero-shot exact probability result with the sampled circuit. | [Local simulator test](https://docs.aws.amazon.com/braket/latest/developerguide/braket-send-to-local-simulator.html) |
| A managed task waits longer than the circuit should run | Check the task state, target device status, operating window and queue information before resubmitting. Capture the original task ARN. | [Device availability](https://docs.aws.amazon.com/braket/latest/developerguide/braket-devices.html) |
| A circuit is rejected when moving from the simulator to a device | Check allowed gates or program format, connectivity, valid result types and the permitted shot range for the target action. | [Submitting quantum tasks](https://docs.aws.amazon.com/braket/latest/developerguide/braket-submit-tasks-simulators.html) |
| A hybrid job stalls after starting | Compare its recorded progress and logs with the individual task states, checkpoint behavior and output location. | [Hybrid Jobs concepts](https://docs.aws.amazon.com/braket/latest/developerguide/braket-jobs-concepts.html) · [Braket EventBridge events](https://docs.aws.amazon.com/braket/latest/developerguide/braket-monitor-eventbridge.html) |

## Videos and training

### Foundations

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Curious about Quantum Computing, with Werner Vogels \| Amazon Web Services](https://www.youtube.com/watch?v=tcTF_ag_wWU) | Amazon Web Services | 2022-03 | Build intuition about quantum states and current hardware. Use the developer guide for service capabilities. |
| [Introduction to Amazon Braket (for programming quantum computers)](https://www.youtube.com/watch?v=LvvxGPH7cwM) | Dr. Q | 2021-03 | Q. Follow an independent SDK walkthrough and use the current Braket docs for device names and setup. |
| [Amazon Braket Service Dashboard Walkthrough \| Amazon Web Services](https://www.youtube.com/watch?v=D8uRXePPip0) | Amazon Web Services | 2022-08 | Identify devices and task evidence in the dashboard. Console labels can change. |

### Topic deep dives

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS on Air ft: Amazon Braket and Qiskit \| AWS Events](https://www.youtube.com/watch?v=RFfbLiv14SA) | AWS Events | 2022-06 | Distinguish circuit construction and backend selection when reviewing the Qiskit integration. |
| [Combining quantum and classical compute with Hybrid Jobs on Amazon Braket](https://www.youtube.com/watch?v=Rwl-ZSQzXXk) | HPC Tech Shorts | 2023-09 | Trace where a classical optimizer repeatedly calls a quantum device and where task outputs feed the loop. |
| [サービスアップデート Quantum 編: Amazon Braket Hybrid Jobs](https://www.youtube.com/watch?v=ujYd2EFCBsk) | Amazon Web Services Japan 公式 | 2022-02 | Use the Japanese-language Hybrid Jobs launch-era overview to compare workflow stages with the current developer guide. |
| [Immersion Days: Amazon Braket Hybrid Jobs \| Amazon Web Services](https://www.youtube.com/watch?v=2tbEU5do_xk) | Amazon Web Services | 2022-12 | Follow hybrid-job configuration and runtime evidence. Read current docs for limits and job execution roles. |

### Research and deployment walkthroughs

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Quantum computing research in the cloud with Amazon Braket [QCT21/22, Seminar #5]](https://www.youtube.com/watch?v=AJ5hCZCTz1w) | UPM Quantum Computing Technology | 2023-02 | Review how a research team frames a quantum experiment and compares execution approaches. |
| [AWS re:Invent 2025 - Quantum Computing with Amazon Braket: From Exploration to Enterprise (CMP411)](https://www.youtube.com/watch?v=xqb5i8RxmwE) | AWS Events | 2025-12 | Compare proof-of-concept exploration, operating controls and validation in a larger research program. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| Version the experiment | Keep the circuit, SDK version, target configuration, result assertion, and shot count together. Run small ideal simulations in CI and compare exact probabilities, using a finite-shot test to check the outcome contract. | [Braket SDK source and examples](https://github.com/amazon-braket/amazon-braket-sdk-python) |
| Version cloud submission decisions | Model the device ARN, idempotency token, action, shots, and S3 output path in the submitter. For a future cloud workload, use a scoped execution role and capture task state transitions. | [CreateQuantumTask API](https://docs.aws.amazon.com/braket/latest/APIReference/API_CreateQuantumTask.html) · [Braket EventBridge events](https://docs.aws.amazon.com/braket/latest/developerguide/braket-monitor-eventbridge.html) |
| AWS CLI and SDK | Inspect the request and response for `get-quantum-task`. Compare service state and identifiers with those expected in the worked example. | [CLI get-quantum-task](https://docs.aws.amazon.com/cli/latest/reference/braket/get-quantum-task.html) · [Boto3 braket](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/braket.html) |
| CI/CD or operational review | Use this expected result as the acceptance check. Bell yields only `00` and `11` in both bases, each with probability 0.5. The product circuit produces `00` or `10` in Z and `00` or `01` in X, each with probability 0.5. | [Braket SDK source and examples](https://github.com/amazon-braket/amazon-braket-sdk-python) |

## Security and enterprise architecture

- Give circuit developers and runtime operators separate permissions for cloud job submission, output access and monitoring. Isolate input and result buckets or prefixes and review service-role access. Use fictional inputs while developing the local workflow. [IAM for Amazon Braket](https://docs.aws.amazon.com/service-authorization/latest/reference/list_braket.html)
- Set the target Region, acceptable queue delay, task and shot budget, and a stop condition for a hybrid job. Compare QPU task or shot charges and simulator pricing with S3 and classical compute charges under the documented model. Use local tests before any managed execution. [Service quotas](https://docs.aws.amazon.com/braket/latest/developerguide/braket-quotas.html) · [Pricing](https://aws.amazon.com/braket/pricing/)

## Study plan

| Step | Study or activity |
| --- | --- |
| 1 | Read [Build your first circuit](https://docs.aws.amazon.com/braket/latest/developerguide/braket-get-started-run-circuit.html) and watch [Curious about Quantum Computing](https://www.youtube.com/watch?v=tcTF_ag_wWU). Predict what the bits mean in the Bell and product circuits. |
| 2 | Run the [local Bell comparison](#compare-a-bell-state-with-a-product-state-baseline). Explain each change between circuit preparation, measurement basis, exact results and sampled outcomes. |
| 3 | Read the [device comparison](https://docs.aws.amazon.com/braket/latest/developerguide/choose-a-simulator.html) and [Hybrid Jobs concepts](https://docs.aws.amazon.com/braket/latest/developerguide/braket-jobs-concepts.html). Describe a fictional workload that needs a managed simulator, one that needs hardware, and one that needs repeated classical feedback. |

## Start-here bookmarks

- [Braket Developer Guide](https://docs.aws.amazon.com/braket/latest/developerguide/) for service and device scope.
- [Test with the local simulator](https://docs.aws.amazon.com/braket/latest/developerguide/braket-send-to-local-simulator.html) for the account-free workflow.
- [Compare a Bell state with a product-state baseline](#compare-a-bell-state-with-a-product-state-baseline) for a concrete experiment and expected outcomes.
