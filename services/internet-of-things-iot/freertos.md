# FreeRTOS

[Internet of Things (IoT)](README.md) · [AWS IoT Core](aws-iot-core.md) · [AWS IoT Greengrass](aws-iot-greengrass.md) · [AWS IoT ExpressLink](aws-iot-expresslink.md)

FreeRTOS provides a real-time kernel and optional libraries for embedded devices. Design a task and queue boundary, account for stack and timing budgets, and explain which parts of a device depend on connectivity.

References reviewed December 9, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [FreeRTOS kernel guide](https://docs.aws.amazon.com/freertos/latest/userguide/dev-guide-freertos-kernel.html) | Read the service model and prerequisites. |
| [FreeRTOS FAQ](https://aws.amazon.com/freertos/faqs/) | Review common use cases and operating constraints. |
| [Related IoT Core usage pricing](https://aws.amazon.com/iot-core/pricing/) | Check the cost model and billing dimensions. |
| [Kernel API example for task creation](https://www.freertos.org/Documentation/02-Kernel/04-API-references/01-Task-creation/01-xTaskCreate) | Review the supported operations and the permissions they require. |
| [Related IoT Core endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/iot-core.html) | Confirm limits, endpoint scope and Regional availability. |
| [FreeRTOS Kernel Quick Start Guide](https://docs.freertos.org/Documentation/01-FreeRTOS-quick-start/01-Beginners-guide/02-Quick-start-guide) | Read the service model and prerequisites. |
| [FreeRTOS kernel source and license](https://github.com/FreeRTOS/FreeRTOS-Kernel) | The open-source kernel runs on the device. IoT Core pricing and quotas apply when that firmware uses IoT Core |

## Topic-wise references

| Topic | What to learn | References |
| --- | --- | --- |
| Tasks, scheduling and timing | Separate time-sensitive sampling from potentially slow I/O. Define priority, blocking behavior, sample period and the expected worst-case time before measuring on the target board. | [Tasks, scheduling and timing](https://docs.aws.amazon.com/freertos/latest/userguide/freertos-kernel-scheduler.html) |
| Queues, ownership and backpressure | Use a bounded queue to transfer work between tasks. Define item size and the full-queue policy upfront. If messages hold pointers, document who owns the pointed-to buffer and when it may be reused. | [Queues, ownership and backpressure](https://docs.freertos.org/Documentation/02-Kernel/02-Kernel-features/02-Queues-mutexes-and-semaphores/01-Queues) |
| Stack budgets and failure evidence | Inspect stack high-water marks under realistic workloads and check the target port and configuration. Review error handling for task or queue creation, and preserve boot and reset reason evidence. | [Stack budgets and failure evidence](https://docs.freertos.org/Documentation/02-Kernel/02-Kernel-features/09-Memory-management/02-Stack-usage-and-stack-overflow-checking) |
| Networking libraries and lifecycle | Choose optional libraries based on protocol and board requirements. Track the kernel, dependencies, toolchain and board support package together. | [FreeRTOS LTS release information](https://aws.amazon.com/about-aws/whats-new/2026/04/freertos-lts/) · [Networking libraries and lifecycle](https://docs.aws.amazon.com/freertos/latest/userguide/dev-guide-freertos-libraries.html) |

### Budget a fictional microcontroller's telemetry queue

**Verification** Design exercise.

- **Requirements.** A periodic sampling task continues while the network task is unavailable. The queue has two slots and three samples arrive before a consumer is ready.
- **Design.** Keep network calls in the consumer task. Try to enqueue each sample without waiting and increment the overflow counter on a full queue.
- **Trade-off.** Dropping the newest sample preserves the queued history at the expense of freshness. Alarm or actuator events require an independently justified design.
- **Expected result.** The first two samples wait in order, the third increments the drop counter, and the sensor timing remains independent of reconnect. Compare that outcome with a latest-value mailbox design.

| Sampling tick | Queue after sampling | Drop count |
| --- | --- | ---: |
| 1 | Sample 1 | 0 |
| 2 | Samples 1 and 2 | 0 |
| 3 | Samples 1 and 2 | 1 |
| Consumer resumes after tick 3 | Empty after processing both queued samples | 1 |

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| Sampling slows during reconnect | Compare the sampling task's scheduled time, queue send return value and network task timing. Check for an unintended blocking send or a shared lock around I/O before changing priorities. | [Reference](https://docs.freertos.org/Documentation/02-Kernel/02-Kernel-features/02-Queues-mutexes-and-semaphores/01-Queues) |
| A firmware image resets only under sustained activity | Collect the reset reason, stack high-water marks and heap or task creation results under the failing workload. Retain the board, build and kernel configuration to reproduce the failure. | [Reference](https://docs.freertos.org/Documentation/02-Kernel/02-Kernel-features/09-Memory-management/02-Stack-usage-and-stack-overflow-checking) |

## Videos and training

### Foundations

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Introduction to RTOS Part 1 - What is a Real-Time Operating System (RTOS)? \| Digi-Key Electronics](https://www.youtube.com/watch?v=F321087yYy4) | DigiKey | 2021-01 | Review the timing and scheduling problem that an RTOS solves. |
| [FreeRTOS Fundamentals Explained in 10 Minutes!](https://www.youtube.com/watch?v=SWbw4mrdPKo) | Embedded Programmer | 2026-07 | Review an independent overview of FreeRTOS primitives. |

### Topic deep dives

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Introduction to RTOS Part 4 - Memory Management \| Digi-Key Electronics](https://www.youtube.com/watch?v=Qske3yZRW5I) | DigiKey | 2021-01 | Identify memory failure modes and what to measure on the target board. |
| [Introduction to RTOS Part 5 - Queue \| Digi-Key Electronics](https://www.youtube.com/watch?v=pHJ3lxOoWeI) | DigiKey | Unknown | Follow bounded communication between FreeRTOS tasks and compare it with the sampling exercise. |
| [Introduction to RTOS Part 6 - Mutex \| Digi-Key Electronics](https://www.youtube.com/watch?v=I55auRpbiTs) | DigiKey | 2021-02 | Identify when tasks need mutually exclusive access to a resource. |
| [FreeRTOS Kernel 編【AWS Black Belt】](https://www.youtube.com/watch?v=teYSM3WMStY) | Amazon Web Services Japan 公式 | Unknown | Review the kernel and its primitives in this Japanese-language AWS Black Belt session. |

### Architecture and project walkthroughs

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [What is Amazon FreeRTOS?](https://www.youtube.com/watch?v=aeP0A67eNEg) | Amazon Web Services | 2017-11 | Place optional AWS connectivity libraries in context. This uses the older Amazon FreeRTOS branding. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| FreeRTOS reference integrations | Record the target board and toolchain, the kernel and library versions, and the assumptions in FreeRTOSConfig.h. Validate task timing and memory use on each supported hardware revision. | [FreeRTOS reference integrations](https://docs.aws.amazon.com/freertos/latest/userguide/freertos-prereqs.html) |
| CI/CD or operational review | Use this expected result as the acceptance check. The first two samples wait in order, the third increments the drop counter, and the sensor timing remains independent of reconnect. Compare that outcome with a latest-value mailbox design. | [FreeRTOS reference integrations](https://docs.aws.amazon.com/freertos/latest/userguide/freertos-prereqs.html) |

## Security and enterprise architecture

- **FreeRTOS security updates.** Track component versions, authentication material ownership and the firmware signing and recovery process. Measure queue drops and reset frequency to decide whether the device design is robust. [FreeRTOS security updates](https://github.com/FreeRTOS/FreeRTOS-Kernel/security)
- Estimate task stack and queue storage before setting the FreeRTOS configuration. Exercise queue saturation, reconnect and watchdog recovery together on the target board before accepting a firmware release. [FreeRTOS kernel fundamentals](https://docs.aws.amazon.com/freertos/latest/userguide/dev-guide-freertos-kernel.html)

## Study plan

| Step | Study or activity |
| --- | --- |
| 1 | Read the [scheduler guide](https://docs.aws.amazon.com/freertos/latest/userguide/freertos-kernel-scheduler.html) and watch the [RTOS introduction](https://www.youtube.com/watch?v=F321087yYy4). Draw the sampler and network task and define who owns each sample buffer. |
| 2 | Watch the [queue walkthrough](https://www.youtube.com/watch?v=pHJ3lxOoWeI), then predict the [two-slot queue](#budget-a-fictional-microcontrollers-telemetry-queue) contents and drop count at each tick. |
| 3 | Use the [stack usage guide](https://docs.freertos.org/Documentation/02-Kernel/02-Kernel-features/09-Memory-management/02-Stack-usage-and-stack-overflow-checking) to plan how you would measure timing, stack use and reset evidence on the intended board. |

## Start-here bookmarks

- [Start with the service guide](https://docs.aws.amazon.com/freertos/latest/userguide/dev-guide-freertos-kernel.html) to map the main components.
- [Queues, ownership and backpressure](https://docs.freertos.org/Documentation/02-Kernel/02-Kernel-features/02-Queues-mutexes-and-semaphores/01-Queues) for the first design decisions.
- [Budget a fictional microcontroller's telemetry queue](#budget-a-fictional-microcontrollers-telemetry-queue) to apply the design to a fixed example.
