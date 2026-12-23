
# Hardware Documentation

## 1. Hardware Overview

The Gesture Controlled Robot integrates a custom PCB, embedded controllers, a camera module and a motor driver to support wireless robotic vehicle control.

## 2. Hardware Components

| Component | Quantity | Description |
|---|---:|---|
| ESP32 DevKit V1 | 1 | Main motor controller |
| ESP32-CAM | 1 | Camera module |
| DRV8833 | 1 | Dual H-bridge motor driver |
| LM7805 | 1 | 5 V linear voltage regulator |
| DC Gear Motor | 4 | Vehicle movement |
| Capacitor | 1 | Power supply filtering |
| Power Terminal | 1 | External power input |
| Motor Connector | 4 | Motor connections |
| Robot Chassis | 1 | Mechanical platform |

## 3. ESP32 Motor Driver Pin Mapping

| ESP32 GPIO | DRV8833 Input |
|---|---|
| GPIO 25 | IN1 |
| GPIO 26 | IN2 |
| GPIO 14 | IN3 |
| GPIO 27 | IN4 |
| GND | GND |

## 4. Motor Connections

| Driver Outputs | Motor Connectors |
|---|---|
| OUT1 and OUT2 | J2 and J4 (Motor 1 and Motor 3) |
| OUT3 and OUT4 | J3 and J5 (Motor 2 and Motor 4) |

The four motors are arranged into two motor-control channels.

## 5. Power Supply Architecture

- External power is connected through terminal J1.
- The input supply is connected to the DRV8833 and LM7805.
- The LM7805 provides a regulated 5 V supply to the ESP32 DevKit V1 and ESP32-CAM.
- All modules share a common ground.
- Capacitor C1 is connected across the input supply.

## 6. PCB Design

The electronics subsystem is designed using KiCad.

The PCB design integrates the microcontrollers, power regulation, motor driver and external connectors.

| File | Description |
|---|---|
| [PCB Schematic](Elec/PCB.kicad_sch) | Electrical circuit design |
| [PCB Layout](Elec/PCB.kicad_pcb) | PCB placement and routing |
| [KiCad Project](Elec/PCB.kicad_pro) | Main project file |

## 7. Mechanical Design

Mechanical design files are available in the [Chassis](Chassis/) directory.

## 8. Design Verification

The input voltage, capacitor value, motor current rating, regulator thermal performance and motor driver enable configuration require confirmation against the physical prototype before fabrication or hardware replication.
