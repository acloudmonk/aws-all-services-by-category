# Internet of Things (IoT)

[All categories](../../README.md#categories) · [Learning roadmap](../../ROADMAP.md)

## Services

**Existing customers only** marks restricted onboarding. See the [AWS lifecycle sources](../../README.md#aws-sources) for details.

| S. No. | Service name | Description |
| ---: | --- | --- |
| 1 | [AWS IoT Core](aws-iot-core.md) | Connects devices to AWS and routes their messages to applications and services. |
| 2 | [AWS IoT Device Defender](aws-iot-device-defender.md) | Audits IoT configurations and helps detect suspicious behavior in device fleets. |
| 3 | [AWS IoT Device Management](aws-iot-device-management.md) | Registers, organizes, monitors, and updates fleets of connected devices. |
| 4 | [AWS IoT ExpressLink](aws-iot-expresslink.md) | Provides connectivity software for hardware modules that help devices connect to AWS IoT. |
| 5 | [AWS IoT FleetWise](aws-iot-fleetwise.md) | Collects selected telemetry from connected vehicles for analysis in the cloud. **Availability** existing customers only. |
| 6 | [AWS IoT Greengrass](aws-iot-greengrass.md) | Runs application components and processes device data on edge hardware. |
| 7 | [AWS IoT SiteWise](aws-iot-sitewise.md) | Collects and models industrial equipment data for monitoring and analysis. |
| 8 | [AWS IoT TwinMaker](aws-iot-twinmaker.md) | Builds digital twins that combine asset models and data from industrial systems. |
| 9 | [AWS IoT Wireless](aws-iot-wireless.md) | Connects supported LoRaWAN devices, gateways, and Amazon Sidewalk devices through AWS IoT. |
| 10 | [FreeRTOS](freertos.md) | Provides an open-source real-time operating system for microcontrollers and small embedded devices. |

## Suggested learning order

1. Start with [AWS IoT Core](aws-iot-core.md) for device identity, MQTT and the route from a message to an application.
2. Study [Device Management](aws-iot-device-management.md) and [Device Defender](aws-iot-device-defender.md) for fleet updates, audit evidence and maintenance.
3. Trace the warehouse readings through [Greengrass](aws-iot-greengrass.md), [SiteWise](aws-iot-sitewise.md) and [TwinMaker](aws-iot-twinmaker.md). Run the Greengrass simulation locally to verify duplicate handling before designing the asset metric and display.
4. Explore [IoT Wireless](aws-iot-wireless.md), [ExpressLink](aws-iot-expresslink.md) and [FreeRTOS](freertos.md) for radio networking and embedded firmware. Use the [FleetWise guide](aws-iot-fleetwise.md) to study existing vehicle telemetry designs and a migration path.
