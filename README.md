# Smart Grass Cutter | ESP8266 Wi-Fi Control

A five-student robotics project from the Department of Information and Communication Engineering at Daffodil International University.

![ESP8266](https://img.shields.io/badge/ESP8266-24292F?style=flat-square&logo=espressif&logoColor=white) ![Robotics](https://img.shields.io/badge/Robotics-24292F?style=flat-square) ![WiFi](https://img.shields.io/badge/WiFi-24292F?style=flat-square)

## Project Overview

Our team explored how an operator could steer a small grass cutter and control its cutting motor from a phone. The project poster describes two separate control paths. One handles the wheels, and the other switches the cutting motor. Both respond to the same stop command.

<p align="center">
  <img src="prototype.jpg" width="420" alt="Top view of the four-wheel prototype with a wireless development board, motor shield, wiring, switch and battery holder">
</p>

*Team prototype, photographed from above. The cutting assembly is outside the visible area of this photograph.*

## Key Features

| Operator action | Intended response in the project poster |
| --- | --- |
| Connect | Use a mobile or web interface over Wi-Fi, through a network or a hotspot hosted by the ESP8266. |
| Steer | The controller sends movement commands to the wheel motor driver. |
| Cut | A separate relay switches the cutting motor. |
| Stop | The controller stops both wheel movement and cutting. |

## System Design

~~~mermaid
flowchart TD
    UI[Mobile or web interface] -->|Wi-Fi| MCU[ESP8266]
    MCU -->|Movement| Drive[Motor driver]
    MCU -->|Cutting control| Switch[Relay]
    Drive --> Wheels[Wheel motors]
    Switch --> Cutter[Cutting motor]
~~~

This functional diagram summarizes the poster. It omits wiring and pin assignments. The poster describes operator control over Wi-Fi. The available materials do not establish autonomous navigation.

## Technologies and Hardware

| Subsystem | What the records show |
| --- | --- |
| Wireless control | The poster identifies an ESP8266. A development board is visible near the front of the chassis. |
| Mobility | The photo shows a four-wheel platform. The poster lists geared BO motors for movement. |
| Motor control | The poster specifies an L298N. The blue motor shield in the photo has a different layout from the illustrated module, so the exact driver in the photographed build remains uncertain. |
| Cutting | The poster lists a relay and a separate motor with a blade. The photograph alone cannot confirm cutting performance. |
| Power | The photo shows three cylindrical cells in a holder. The poster lists a two-cell holder. The final battery configuration is unconfirmed. |

## Learning Objectives

- Trace how a wireless command reaches a physical actuator.
- Distinguish directional motor control from simple on/off switching.
- Compare a proposed circuit with the assembled prototype and identify details that need verification.

## Project Archive

| File | Contents |
| --- | --- |
| [README.md](README.md) | Retrospective case study based on the original poster and prototype photograph |
| [prototype.jpg](prototype.jpg) | Original photograph recovered from the team project entry on LinkedIn |

The original poster contains student IDs and is omitted from this public archive. The original firmware, interface files, and test records are unavailable. The stop command describes intended behavior. No independent emergency stop, connection-loss response, or operating safety tests could be verified.

**Team credit** — Afnan Tabassum and four classmates, Information and Communication Engineering, Daffodil International University.
