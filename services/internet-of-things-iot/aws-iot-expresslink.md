# AWS IoT ExpressLink

[Internet of Things (IoT)](README.md) · [AWS IoT Core](aws-iot-core.md) · [AWS IoT Device Management](aws-iot-device-management.md) · [FreeRTOS](freertos.md)

AWS IoT ExpressLink defines a host interface for qualified connectivity modules. Review the division between host firmware and module behavior and predict what happens across connect, reset and update events.

References reviewed December 9, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [Programmer’s Guide](https://docs.aws.amazon.com/iot-expresslink/latest/programmersguide/) | Read the service model and prerequisites. |
| [Service FAQ](https://aws.amazon.com/iot-expresslink/faqs/) | Review common use cases and operating constraints. |
| [Related IoT Core usage pricing](https://aws.amazon.com/iot-core/pricing/) | Check the cost model and billing dimensions. |
| [Host command reference](https://docs.aws.amazon.com/iot-expresslink/latest/programmersguide/elpg-commands.html) | Read the service model and prerequisites. |
| [Getting Started Guide](https://docs.aws.amazon.com/iot-expresslink/latest/gettingstartedguide/elgsg.html) | Read the service model and prerequisites. |
| [Module partner list](https://aws.amazon.com/iot-expresslink/partners/) | Confirm the hardware price, transport options and firmware support with the module vendor. Check IoT Core usage charges and any separate carrier plan when applicable |

## Topic-wise references

| Topic | What to learn | References |
| --- | --- | --- |
| Host, module and interface | Check a qualified module, supported host interface, power and wiring assumptions. Separate sensing and local decisions on the host from the module's supported connectivity functions. | [Host, module and interface](https://docs.aws.amazon.com/iot-expresslink/latest/programmersguide/elpg-hardware.html) |
| Run states and asynchronous events | Every serial exchange starts at the host. The module queues asynchronous events and signals them on the Event pin. A host with limited pins can poll instead. Track local command acceptance, connectivity and downstream receipt as three separate observations. | [Run states and asynchronous events](https://docs.aws.amazon.com/iot-expresslink/latest/programmersguide/elpg-event-handling.html) |
| Onboarding and unique identity | Trace manufacturer-supported identities and the approved onboarding workflow. Keep a device identifier and intended provisioning state in inventory. Protect credentials and onboarding artifacts. | [Onboarding and unique identity](https://docs.aws.amazon.com/iot-expresslink/latest/oemonboardingguide/oemog.html) |
| Module updates and host compatibility | Compare module firmware and host compatibility and define when a small pilot is approved. Confirm behavior on reset or interrupted update and keep a recovery route available. | [Module updates and host compatibility](https://docs.aws.amazon.com/iot-expresslink/latest/programmersguide/elpg-ota-updates.html) |

### Diagnose a fictional module reconnect

**Verification** Design exercise.

- **Requirements.** A warehouse temperature sensor uses a host MCU and a qualified connectivity module in the design. A mock transcript reports module response after reset, then an offline period before a successful connection event.
- **Design.** Use the host's event loop to distinguish local readiness from confirmed connectivity, and preserve a synthetic measurement until the app's delivery condition is met. Apply bounded retry and clear diagnostic states for reset and reconnect.
- **Trade-off.** Offloading connectivity simplifies part of the firmware and adds module version and interface dependencies. Shorter reconnect intervals can recover quickly and increase resource use during persistent failures.
- **Expected result.** The sample keeps the reading through a disconnected state and submits it once connectivity is confirmed. The test records the initial module response separately from downstream receipt.

| Event in the fictional transcript | Host action |
| --- | --- |
| Module responds to a local command | Mark the interface ready. |
| Connection attempt is pending | Retain the queued measurement and show a retryable state. |
| Connection succeeds | Submit the queued sample and record the downstream delivery outcome separately. |
| Reset occurs before the application confirms delivery | On restart, look for the pending reading in the host queue. If the design requires it to survive a power loss, use persistent host storage and replay the same event ID. |

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| The host reports success and telemetry is missing | Compare command response, asynchronous events, current module state, and downstream acknowledgment. Check module firmware and the expected endpoint before retrying. | [Reference](https://docs.aws.amazon.com/iot-expresslink/latest/programmersguide/elpg-run-states.html) |

## Videos and training

### Foundations

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS IoT ExpressLink Overview](https://www.youtube.com/watch?v=6K9knXZpC8A) | AWS IoT | 2023-01 | Identify the interface boundary between a host processor and a connectivity module. |

### Topic deep dives

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Espressif's AWS IoT ExpressLink Solution](https://www.youtube.com/watch?v=NSGCVH0OU7w) | Espressif Systems | 2022-08 | Review Espressif’s implementation as an example of a partner module. |

### Architecture and project walkthroughs

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Get started with AWS ExpressLink and STM32](https://www.youtube.com/watch?v=IPsFjMB-Fi0) | STMicroelectronics | 2025-04 | Follow the host and module setup and compare it with the hardware and commands in the programmer's guide. |
| [Easily Connect to AWS Cloud with ExpressLink Over Wi-Fi -- AWS, u-blox and Mouser](https://www.youtube.com/watch?v=oeEjft0K6SA) | EE Journal | 2024-05 | Review a Wi-Fi module example with AWS and u-blox. Use the current module documentation to verify hardware details. |

Use the [ExpressLink update guide](https://docs.aws.amazon.com/iot-expresslink/latest/programmersguide/elpg-ota-updates.html) for module firmware events and update handling.

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| ExpressLink commands and event contract | Version the module selection, firmware, host contract and event fixtures. Keep approved settings and recovery behavior in review before changing host or module versions. | [ExpressLink commands and event contract](https://docs.aws.amazon.com/iot-expresslink/latest/programmersguide/elpg-commands.html) |
| CI/CD or operational review | Use this expected result as the acceptance check. The sample keeps the reading through a disconnected state and submits it once connectivity is confirmed. The test records the initial module response separately from downstream receipt. | [ExpressLink commands and event contract](https://docs.aws.amazon.com/iot-expresslink/latest/programmersguide/elpg-commands.html) |

## Security and enterprise architecture

- **ExpressLink onboarding guidance.** Give factory provisioning, cloud authorization and firmware approvals separate owners. Use hardware-specific documentation for production and avoid placing unique device material in learning artifacts. [ExpressLink onboarding guidance](https://docs.aws.amazon.com/iot-expresslink/latest/oemonboardingguide/oemog.html)
- Treat the module and host as separately versioned interfaces. Document which events are handled after reconnect, which updates target the module, and how recovery behaves if an update is interrupted. [ExpressLink updates](https://docs.aws.amazon.com/iot-expresslink/latest/programmersguide/elpg-ota-updates.html)

## Study plan

| Step | Study or activity |
| --- | --- |
| 1 | Watch the [ExpressLink overview](https://www.youtube.com/watch?v=6K9knXZpC8A) and read the [hardware guide](https://docs.aws.amazon.com/iot-expresslink/latest/programmersguide/elpg-hardware.html). Draw the host, serial interface and module boundary. |
| 2 | Use the [event commands](https://docs.aws.amazon.com/iot-expresslink/latest/programmersguide/elpg-event-handling.html) to classify each step in the [mock reconnect](#diagnose-a-fictional-module-reconnect) and decide when to release the pending reading. |
| 3 | Compare the [STM32 walkthrough](https://www.youtube.com/watch?v=IPsFjMB-Fi0) with the [update guide](https://docs.aws.amazon.com/iot-expresslink/latest/programmersguide/elpg-ota-updates.html). Write down which host and module versions must be tested together and what the host does after an interrupted update. |

## Start-here bookmarks

- [Start with the service guide](https://docs.aws.amazon.com/iot-expresslink/latest/programmersguide/) to map the main components.
- [Run states and asynchronous events](https://docs.aws.amazon.com/iot-expresslink/latest/programmersguide/elpg-event-handling.html) for the first design decisions.
- [Diagnose a fictional module reconnect](#diagnose-a-fictional-module-reconnect) to apply the design to a fixed example.
