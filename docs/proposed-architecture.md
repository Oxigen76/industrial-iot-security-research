# A model for monitoring industrial IoT systems

[Study overview](../README.md) · [Survey evidence](findings.md) · [Limitations](limitations.md)

The dissertation asks how a security team could combine local observations with the wider view available through a cloud platform. Figure 18 proposes three tiers. The arrows show how each tier informs the next.

<picture>
  <source media="(max-width: 640px)" srcset="../assets/architecture-mobile.svg">
  <img src="../assets/architecture.svg" width="100%" alt="A three-tier model for industrial monitoring, with risk assessment, cloud services and coordinated threat detection.">
</picture>

## 1. Map the operating environment

A network map identifies which devices, services and suppliers support a process. The risk assessment adds context about access to critical equipment, the consequences of a failure and which connections deserve attention.

## 2. Define the cloud service

The proposal places shared security controls on a cloud platform. A site would need to agree with its provider which controls the service supplies, what level of availability to expect and how to handle interruptions.

## 3. Combine signals and human review

| Component | Proposed role |
| --- | --- |
| Edge computing | Process observations close to the equipment. |
| IoT swarm | Share enough information to compare the behaviour of related devices. |
| Machine learning | Flag departures from an expected pattern for review. |
| Human oversight | Check the context, assess uncertainty and decide what warrants investigation. |

The original model connects these functions with authentication and AI-assisted analysis. It leaves the detailed protocol, thresholds and model selection open.

## An illustrative monitoring scenario

A sensor stops sending its regular status messages. An analyst could compare the last message time with nearby sensors, the gateway status and the maintenance schedule.

| Observation | Question for the analyst |
| --- | --- |
| One sensor falls silent while its neighbours keep reporting | Did power, configuration or connectivity change on this device? |
| Every sensor on one gateway falls silent at the same time | Did the shared network path or gateway fail? |
| The gateway reports normal local traffic but cloud records stop | Is there a delay or interruption in data collection? |

This example illustrates how to investigate missing telemetry. It was added for the portfolio and was not run as part of the dissertation. A gap in reporting alone cannot establish a security incident.

[Source and diagram notes](references.md)
