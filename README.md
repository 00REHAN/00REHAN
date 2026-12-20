# Rehan Saleem

**Electronics & Communication Engineering | Digital IC Design · Embedded Systems · Robotics**

I build hardware systems across the stack, from Verilog RTL and ASIC physical implementation to register-level firmware, vehicle telemetry and camera-based robotics. My current focus is digital design and verification, building on hands-on experience with microcontrollers, sensors, communication protocols and physical prototypes.

## Current work

### [Protocol Emulator ASIC](https://github.com/00REHAN/protocol-emulator-asic) — In development

Developing a programmable protocol emulator for the Jane Street ASIC competition. Working through instruction execution, program counter and instruction memory design, modular RTL implementation and functional verification before system integration and physical implementation.

### [4-bit Synchronous Counter ASIC](https://github.com/00REHAN/tt-4bit-counter)

A Verilog design taken from RTL through synthesis, placement, routing and physical verification using Tiny Tapeout and the IHP 130 nm CMOS5L PDK.

[![RTL tests](https://github.com/00REHAN/tt-4bit-counter/actions/workflows/test.yaml/badge.svg)](https://github.com/00REHAN/tt-4bit-counter/actions/workflows/test.yaml)
[![GDS build](https://github.com/00REHAN/tt-4bit-counter/actions/workflows/gds.yaml/badge.svg)](https://github.com/00REHAN/tt-4bit-counter/actions/workflows/gds.yaml)

| Implementation milestone | Result |
| --- | --- |
| RTL and gate-level simulation | Passed |
| Timing target | 50 MHz, met at all three analysed corners |
| Physical verification | DRC, LVS and Tiny Tapeout precheck passed |
| Standard-cell utilisation | 2.445% |
| Implementation status | Verified GDSII layout; no fabricated silicon measurements |

<a href="https://github.com/00REHAN/tt-4bit-counter"><img src="https://raw.githubusercontent.com/00REHAN/tt-4bit-counter/main/docs/images/routing.webp" alt="Routed ASIC metal interconnects and standard cells" width="550"></a>

<a href="https://github.com/00REHAN/tt-4bit-counter"><img src="https://raw.githubusercontent.com/00REHAN/tt-4bit-counter/main/docs/images/rtl.webp" alt="Synthesized RTL schematic" width="270"></a> <a href="https://github.com/00REHAN/tt-4bit-counter"><img src="https://raw.githubusercontent.com/00REHAN/tt-4bit-counter/main/docs/images/waveform.webp" alt="Counter simulation waveform" width="270"></a>

[Interactive layout](https://00rehan.github.io/tt-4bit-counter/) · [Verification and implementation results](https://github.com/00REHAN/tt-4bit-counter)

## Embedded systems, robotics & research

### [Electric Kart DAQ v2](https://github.com/00REHAN/daq_prototype_v2)
ESP32-S3 firmware that collects Hall, IMU, and CAN BMS data, logs it to microSD, and sends telemetry over LoRa and ESP-NOW. Built for Team Karting Manipal. The second iteration adds CAN BMS integration and LoRa ground telemetry to the earlier wireless DAQ architecture.

[Prototype v1](https://github.com/00REHAN/GOKART-DAQ-PROT1) — ESP32 sensor acquisition, GPS, IMU, Bluetooth telemetry, SD logging and an LVGL dashboard.

<a href="https://github.com/00REHAN/daq_prototype_v2#dashboard-and-design-references"><img src="https://raw.githubusercontent.com/00REHAN/daq_prototype_v2/main/docs/media/dashboard-demo.jpg" alt="Powered-on electric kart dashboard in demo mode" width="580"></a>

*Dashboard bench demo. On-screen values are demo readings.*

<a href="https://github.com/00REHAN/daq_prototype_v2/blob/main/docs/media/daq-wiring-schematic.jpg"><img src="https://raw.githubusercontent.com/00REHAN/daq_prototype_v2/main/docs/media/daq-wiring-schematic.jpg" alt="DAQ wiring schematic" width="235"></a> <a href="https://github.com/00REHAN/daq_prototype_v2/blob/main/docs/media/kart-system-flowchart.jpg"><img src="https://raw.githubusercontent.com/00REHAN/daq_prototype_v2/main/docs/media/kart-system-flowchart.jpg" alt="Electric kart electrical system flowchart showing DAQ connections" width="235"></a>

[Wiring schematic](https://github.com/00REHAN/daq_prototype_v2/blob/main/docs/media/daq-wiring-schematic.jpg) · [Kart electrical system flowchart](https://github.com/00REHAN/daq_prototype_v2/blob/main/docs/media/kart-system-flowchart.jpg) · [DAQ signal-flow diagram](https://github.com/00REHAN/daq_prototype_v2#how-the-data-moves)

### [Gait Rover](https://github.com/00REHAN/gait_rover)
Camera-based human-following research rover, with work spanning mechanical design, image processing, face matching, PID control and 3D reconstruction. The public repository documents the mechanical CAD: chassis, drivetrain mounts, Raspberry Pi enclosure and adjustable camera mast.

<a href="https://github.com/00REHAN/gait_rover"><img src="https://raw.githubusercontent.com/00REHAN/gait_rover/main/CAD/assembly/Gaitrover_Assembly_Package_v1/Gaitrover_Assembly_v1/Gaitrover_Assembly_Preview.png" alt="CAD render of the Gait Rover chassis and drivetrain assembly" width="480"></a>

<a href="https://github.com/00REHAN/gait_rover#adjustable-camera-mast"><img src="https://raw.githubusercontent.com/00REHAN/gait_rover/main/docs/images/adjustable-camera-mast.png" alt="Gait Rover adjustable camera mast CAD showing both heights, the camera tilt mount, and the base" width="540"></a>

*Adjustable camera mast, shown at 2.5 ft and 3.5 ft.*

### [STM32H7 Traffic Controller](https://github.com/00REHAN/stm32h7_traffic_light_system)
A four-lane tabletop controller built in register-level C, with ADC-based adjustable signal timing, pedestrian requests, an IR-triggered emergency mode and multiplexed displays. Uses ARM Cortex-M7 peripherals including GPIO, ADC, SysTick and EXTI.

<a href="https://github.com/00REHAN/stm32h7_traffic_light_system"><img src="https://raw.githubusercontent.com/00REHAN/stm32h7_traffic_light_system/main/docs/images/hardware-prototype.webp" alt="Assembled STM32 traffic-light prototype with breadboards, LEDs, and a display" width="480"></a>

### [GICXER — Smart Dental Cement Mixer](https://github.com/00REHAN/GICXER-dental-assistant)

ESP32-controlled dental automation prototype with a servo-driven mixing mechanism, smartphone control and nine selectable speed modes.

## Technical toolkit

| Area | Technologies and experience |
| --- | --- |
| Digital design | Verilog, combinational and sequential logic, FSMs, computer architecture |
| Verification | cocotb, Icarus Verilog, GTKWave, RTL and gate-level simulation |
| ASIC implementation | Tiny Tapeout, IHP 130 nm PDK, Yosys, LibreLane, OpenROAD, OpenSTA, KLayout, DRC/LVS |
| Embedded firmware | C/C++, STM32H7, ARM Cortex-M7, ESP32/ESP32-S3, register-level programming |
| Interfaces & telemetry | CAN/TWAI, SPI, I²C, UART, Bluetooth, ESP-NOW, LoRa, LVGL |
| Robotics & prototyping | Raspberry Pi, camera-based perception, PID control, mechanical CAD, 3D printing |

Currently expanding my skills in RTL design, design verification and ASIC implementation while continuing to develop embedded and robotic systems.

[Explore all repositories](https://github.com/00REHAN?tab=repositories)
