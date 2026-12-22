<h1>Rehan Saleem</h1>

<p>I’m an electronics and communication engineering student working on digital IC design, embedded systems and robotics.</p>

<p>Right now I’m working on a <strong><a href="https://github.com/00REHAN/protocol-emulator-asic">programmable protocol emulator</a></strong> for Jane Street’s ASIC competition. The program counter passes its simulation tests. I’m now connecting it to instruction memory in Verilog.</p>

<table>
  <tr>
    <td width="40%"><a href="https://gds-viewer.tinytapeout.com/?pdk=ihp-sg13cmos5l&model=https%3A%2F%2F00rehan.github.io%2Ftt-mini-protocol-engine%2Ftinytapeout.oas"><img width="100%" src="https://raw.githubusercontent.com/00REHAN/tt-mini-protocol-engine/main/images/routing-3d.webp" alt="3D detail of the programmable engine’s metal routing"></a></td>
    <td>
      <strong><a href="https://github.com/00REHAN/tt-mini-protocol-engine">Programmable GPIO engine ASIC</a></strong>
      <p>I built a five-instruction Verilog engine that changes pulse timing as you rewrite its 16-byte program. I verified three waveforms in one simulation and took the design through layout and gate-level testing on IHP 130 nm.</p>
      <a href="https://raw.githubusercontent.com/00REHAN/tt-mini-protocol-engine/main/images/layout.webp">2D layout</a> · <a href="https://gds-viewer.tinytapeout.com/?pdk=ihp-sg13cmos5l&model=https%3A%2F%2F00rehan.github.io%2Ftt-mini-protocol-engine%2Ftinytapeout.oas">Explore in 3D</a> · <a href="https://github.com/00REHAN/tt-mini-protocol-engine/actions/runs/50926456502">Build results</a>
    </td>
  </tr>
  <tr>
    <td width="40%"><a href="https://github.com/00REHAN/tt-4bit-counter"><img width="100%" src="https://raw.githubusercontent.com/00REHAN/00REHAN/main/assets/counter-rtl.webp" alt="Yosys RTL schematic of the four-bit counter with synchronous reset and a feedback adder"></a></td>
    <td>
      <strong><a href="https://github.com/00REHAN/tt-4bit-counter">4-bit counter ASIC</a></strong>
      <p>I took a Verilog counter through Tiny Tapeout’s IHP 130 nm flow. The layout passed DRC and LVS, and static timing met 50 MHz at all three corners.</p>
      <a href="https://00rehan.github.io/tt-4bit-counter/">Explore layout</a> · <a href="https://github.com/00REHAN/tt-4bit-counter/actions/runs/50556214033/attempts/2">Build results</a>
    </td>
  </tr>
  <tr>
    <td width="40%"><a href="https://github.com/00REHAN/daq_prototype_v2"><img width="100%" src="https://raw.githubusercontent.com/00REHAN/daq_prototype_v2/main/docs/media/dashboard-demo.jpg" alt="Kart dashboard running on the bench with demo readings"></a></td>
    <td>
      <strong><a href="https://github.com/00REHAN/daq_prototype_v2">Electric kart telemetry</a></strong>
      <p>For Team Karting Manipal, I built an ESP32-S3 logger for wheel speed, IMU readings and battery data over CAN. It sends telemetry to the dash via ESP-NOW and to a ground receiver via LoRa.</p>
      <a href="https://github.com/00REHAN/daq_prototype_v2/blob/main/docs/media/daq-wiring-schematic.jpg">Wiring diagram</a> · <a href="https://github.com/00REHAN/GOKART-DAQ-PROT1">Prototype v1</a>
    </td>
  </tr>
  <tr>
    <td width="40%"><a href="https://github.com/00REHAN/gait_rover"><img width="100%" src="https://raw.githubusercontent.com/00REHAN/gait_rover/main/docs/images/adjustable-camera-mast.png" alt="Gait Rover adjustable camera mast in its retracted and extended positions"></a></td>
    <td>
      <strong><a href="https://github.com/00REHAN/gait_rover">Gait Rover</a></strong>
      <p>For a rover that follows a person, I designed the chassis, motor mounts and an adjustable camera mast. The mast extends from 2.5 to 3.5 ft.</p>
      <a href="https://github.com/00REHAN/gait_rover/tree/main/CAD">Assembly files</a> · <a href="https://github.com/00REHAN/gait_rover#adjustable-camera-mast">Camera mast</a>
    </td>
  </tr>
  <tr>
    <td width="40%"><a href="https://github.com/00REHAN/stm32h7_traffic_light_system"><img width="100%" src="https://raw.githubusercontent.com/00REHAN/stm32h7_traffic_light_system/main/docs/images/hardware-prototype.webp" alt="Four-lane traffic light prototype with STM32H7 board, signal LEDs and LCD"></a></td>
    <td>
      <strong><a href="https://github.com/00REHAN/stm32h7_traffic_light_system">STM32H7 traffic controller</a></strong>
      <p>I wrote the register-level C firmware for a four-lane model intersection. Four potentiometers simulate traffic demand, setting each green light to 5–20 seconds. The controller also handles pedestrian requests and an IR emergency override.</p>
      <a href="https://github.com/00REHAN/stm32h7_traffic_light_system/blob/main/docs/HARDWARE.md">Hardware wiring</a> · <a href="https://github.com/00REHAN/stm32h7_traffic_light_system/blob/main/docs/BEHAVIOR.md">Firmware logic</a>
    </td>
  </tr>
</table>

<h3>Other projects</h3>

<p><strong><a href="https://github.com/00REHAN/GICXER-dental-assistant">GICXER</a></strong> · A dental cement mixer with nine speed settings. A phone controls the servo through an ESP32.</p>

<details>
<summary>Design files and test results</summary>

<ul>
  <li>GPIO engine · <a href="https://github.com/00REHAN/tt-mini-protocol-engine#three-programs-one-simulation">Waveforms</a> · <a href="https://github.com/00REHAN/tt-mini-protocol-engine/tree/main/development/verification">Cocotb tests and reference model</a> · <a href="https://github.com/00REHAN/tt-mini-protocol-engine#physical-implementation">Timing report</a></li>
  <li>Counter · <a href="https://raw.githubusercontent.com/00REHAN/tt-4bit-counter/main/docs/images/rtl.webp">Synthesised circuit</a> · <a href="https://raw.githubusercontent.com/00REHAN/tt-4bit-counter/main/docs/images/waveform.webp">Simulation waveform</a> · <a href="https://github.com/00REHAN/tt-4bit-counter/actions/workflows/test.yaml">RTL tests</a></li>
  <li>Kart · <a href="https://raw.githubusercontent.com/00REHAN/daq_prototype_v2/main/docs/media/kart-system-flowchart.jpg">Electrical system</a> · <a href="https://github.com/00REHAN/daq_prototype_v2#how-the-data-moves">Signal flow</a> · <a href="https://raw.githubusercontent.com/00REHAN/daq_prototype_v2/main/docs/media/dashboard-demo.jpg">Dashboard in demo mode</a></li>
  <li>Rover · <a href="https://raw.githubusercontent.com/00REHAN/gait_rover/main/docs/images/adjustable-camera-mast.png">Mast dimensions</a> · <a href="https://github.com/00REHAN/gait_rover/blob/main/CAD/Gaitrover_Adjustable_Mast_CAD_v1/README.md">Assembly notes</a></li>
</ul>
</details>
