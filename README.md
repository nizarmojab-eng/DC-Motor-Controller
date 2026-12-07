# DC Motor Controller — STM32 & DRV8874

## Overview

A closed-loop brushed DC motor controller based on the STM32G070CBT6 microcontroller and the DRV8874 integrated H-bridge motor driver.

The hardware is designed to support motor speed, position, and torque control through PWM generation, current sensing, encoder feedback, and industrial communication interfaces.

## Key Features

- STM32G070CBT6 microcontroller
- DRV8874 bidirectional H-bridge motor driver
- PWM-based motor control
- Motor current sensing and regulation
- Input voltage monitoring
- Reverse-polarity protection
- Overvoltage and undervoltage protection
- Half-duplex RS485 communication
- Opto-isolated PWM inputs
- Absolute and incremental encoder interfaces
- Mechanical limit-switch inputs
- RGB status LED and buzzer
- SWD programming and debugging
- Custom KiCad libraries and 3D models

## Technical Specifications

| Parameter | Specification |
|---|---|
| Microcontroller | STM32G070CBT6 |
| CPU architecture | ARM Cortex-M0+ |
| CPU frequency | Up to 64 MHz |
| Motor driver | DRV8874PWPR |
| Motor type | Brushed DC motor |
| Driver topology | H-bridge |
| Intended input voltage range | 5.9–14.75 V |
| Battery compatibility target | LiPo 2S / 3S |
| Motor current regulation target | 2.6 A |
| Driver peak current rating | 6 A |
| Target PWM frequency | 32 kHz |
| Logic voltage | 3.3 V |
| Voltage regulator | MCP1703A |
| Input protection controller | LTC4365TS8 |
| RS485 transceiver | THVD1400D |
| Target RS485 data rate | Up to 500 kbps |
| Optocouplers | TLP2310 |
| Design software | KiCad 10 |
| MCU configuration | STM32CubeMX |

All electrical values are design targets or component ratings. Actual operating limits require independent electrical and thermal validation.

## Hardware Architecture

### Power Supply and Protection

The input protection circuitry uses an LTC4365 controller and back-to-back N-channel MOSFETs to protect the hardware against reverse polarity, undervoltage, and overvoltage conditions.

The MCP1703A linear regulator provides a 3.3 V supply for the microcontroller and logic circuits.

### Motor Driver

The DRV8874 integrated H-bridge supports bidirectional motor control, PWM operation, current regulation, and fault monitoring.

The IPROPI output provides motor current feedback to the microcontroller for monitoring and control.

### Microcontroller

The STM32G070CBT6 manages the motor driver, PWM generation, encoder acquisition, communication interfaces, and system supervision.

### RS485 Communication

The THVD1400D transceiver provides half-duplex differential communication with external controllers and multi-axis systems.

### Encoder Feedback

The hardware supports incremental quadrature encoders and absolute position sensors through dedicated interfaces.

### External Inputs

Opto-isolated inputs support external PWM or RC commands. Dedicated limit-switch inputs provide mechanical position detection.

## Supported Interfaces

| Interface | Function |
|---|---|
| PWM | Motor speed and direction control |
| RS485 | Industrial communication |
| SPI | Absolute encoder communication |
| I2C | Sensor communication |
| UART | Serial communication and diagnostics |
| ADC | Motor current and voltage measurements |
| SWD | Programming and debugging |
| GPIO | Limit switches and external control |

## Main Components

| Component | Function |
|---|---|
| STM32G070CBT6 | Embedded motor control |
| DRV8874PWPR | H-bridge motor driver |
| LTC4365TS8 | Input voltage and polarity protection |
| SiS412DN | Power protection MOSFETs |
| MCP1703A | 3.3 V voltage regulation |
| THVD1400D | RS485 communication |
| TLP2310 | Opto-isolated inputs |
| SMBJ15CA | Transient voltage protection |
| XT30 | Power and motor connections |

## PCB Design Considerations

- High-current motor power routing
- Power and signal return-current management
- Motor switching noise reduction
- MOSFET and driver thermal management
- Current sensing signal integrity
- Power supply decoupling
- RS485 signal integrity
- ESD and transient protection
- Component placement optimization
- Design for manufacturing and assembly

## Applications

- Robotics
- Industrial motor control
- Embedded mechatronic systems
- Closed-loop actuators
- Position and speed control
- Multi-axis control systems
- Laboratory motor control platforms

## Repository Structure

| File or Directory | Description |
|---|---|
| `KinetiCoreDC.kicad_pro` | KiCad project configuration |
| `KinetiCoreDC.kicad_sch` | Main electronic schematic |
| `KinetiCoreDC.kicad_pcb` | PCB layout |
| `Power.kicad_sch` | Power supply and motor driver circuits |
| `Interface.kicad_sch` | Communication and sensor interfaces |
| `Connector.kicad_sch` | External connectors |
| `DriverMotor.kicad_sch` | Additional schematic file |
| `KinetiCoreDC.ioc` | STM32CubeMX configuration |
| `lib/` | Custom symbols, footprints, and 3D models |
| `Document/` | Editable engineering documentation |
| `LICENSE` | Open hardware license |

## Design Verification

| Verification | Status |
|---|---|
| Schematic review | Pending |
| Electrical Rule Check (ERC) | Pending independent verification |
| Component placement review | Pending |
| PCB routing | Incomplete |
| Design Rule Check (DRC) | Pending |
| Current sensing validation | Pending |
| Thermal analysis | Pending |
| RS485 communication testing | Pending |
| Motor control firmware validation | Pending |
| Physical prototype testing | Pending |

## License

Licensed under the CERN Open Hardware Licence Version 2 — Strongly Reciprocal (CERN-OHL-S-2.0).

Copyright © 2025–2026 Paul Miailhe (Berry Rocket).

Source reference: https://github.com/axpaul/KinetiCoreDC

Modification notice — December 7, 2026: repository organization and technical documentation updated. No electrical or PCB layout modifications are claimed at this stage.

See the `LICENSE` file for the applicable licensing and source distribution requirements.