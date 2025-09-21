
# Microwatt-Integrated Programmable Digital Timer/PWM Controller

## Project Proposal — ChipFoundry Microwatt Design Challenge

---

## 1. Overview

This project implements a **programmable digital timer and PWM (Pulse Width Modulation) controller** as a peripheral for the [Microwatt](https://github.com/antonblanchard/microwatt) open-source POWER CPU core. It enables precise generation of timing events and PWM waveforms in digital embedded and control systems.  
The design meets all challenge requirements for reproducibility, open-source licensing, and technical documentation, and is intended for integration with the ChipFoundry OpenFrame SoC platform.

---

## 2. Motivation

**Timers and PWM peripherals are essential in digital systems**: controlling LEDs, motors, actuators, generating base clocks, and handling real-time events. By providing a reusable, open-source digital timer/PWM controller fully integrated with Microwatt, this project enables new practical applications and inspires further developments in the OpenPOWER community.

---

## 3. Project Objectives & Features

- **Configurable digital timer:** Adjustable period/width, enable/disable, optional prescaler.
- **Multi-channel PWM generator:** Multiple, independent or synchronized PWM outputs with programmable duty cycles.
- **Memory-mapped register file:** For configuration, accessible by software running on Microwatt.
- **Wishbone or AXI-compatible slave interface:** Easy digital integration with Microwatt and OpenFrame SoC.
- **Interrupt support:** Timer expiry and/or PWM cycle completion can generate IRQs.
- **Fully parameterized RTL in Verilog or VHDL** (open-source license).
- **Comprehensive testbenches:** For all features, including edge cases and integration.
- **Demonstration firmware:** Example C code to configure, start, and monitor the peripheral.
- **All design, simulation, and implementation flows and scripts public.**
- **Complete documentation, including AI prompt logs if used.**

---

## 4. Technical Approach

- The timer/PWM block will be coded in Verilog or VHDL, synthesized for Sky130 process (OpenLane), and simulated using Quartus Prime/Xilinx Vivado.
- The design will interface to the Microwatt CPU using Wishbone (or AXI, as needed).
- Firmware (C code) will demonstrate runtime configuration from the Microwatt processor (set timer, change duty cycle, read status).
- All prompts/logs from AI-powered code assistance (if used) will be included in the docs directory as per challenge guidelines.
- RTL, testbenches, results, and documentation will be fully open-sourced (MIT License).

---

## 5. Implementation Plan & Timeline

| Week | Tasks                                                      |
|------|------------------------------------------------------------|
|  1   | Define architecture, interfaces, write register map        |
|  2   | Develop RTL for timer, PWM blocks, register file           |
|  3   | Integrate bus (Wishbone/AXI), simulate, implement testbench|
|  4   | Synthesis (OpenLane/Sky130), verify constraints, clean docs|
|  5   | Write C firmware demo, README, finalize deliverables       |

---

## 6. Verification & Reproducibility

- **Testbenches:**  
  - Functional simulation for timer, PWM all features  
  - Corner and edge-case checks  
  - System-level simulation with Microwatt processor and software driver  
  - Scripts for Quartus/Xilinx Vivado/GHDL/Verilator and waveform dump

- **Implementation:**  
  - Synthesis using Yosys/OpenLane for Sky130  
  - All scripts, constraints, and logs included in repo

- **Documentation:**  
  - All AI code prompts and tool logs (if used) provided in `/docs/ai_logs/`
  - Step-by-step instructions for simulation, synthesis, and integration


---

## 7. Directory Structure

```
/rtl              # Verilog/VHDL source code
/tb               # Testbenches
/fw               # Example C firmware and test code
/scripts          # Simulation/synthesis/implementation scripts
/docs             # Diagrams, documentation, AI prompts/logs
/waveforms        # Sample output simulation results
```

---

## 8. Deliverables

- Full project source (RTL, C, scripts), licensed under MIT/Apache 2.0
- Digital testbench suite with documentation
- All design and simulation scripts (reproducibility focus)
- AI design prompts/logs if used
- Step-by-step "how to reproduce" guide (README)
- Short demonstration video and relevant screenshots



---

## 9. Contact

**Name:** [Pothula Jayachandra Reddy]  
**Email:** [pothula.jayachandra2025@vitstudent.ac.in]  

---

## 10. Acknowledgments

- [Microwatt CPU Core](https://github.com/antonblanchard/microwatt)
- [OpenPOWER Foundation](https://openpower.foundation/)
- [ChipFoundry](https://chipfoundry.io/) and OpenFrame SoC
- [OpenLane Project](https://github.com/The-OpenROAD-Project/OpenLane)

---
```
