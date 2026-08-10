# Automotive-Grade 4S Battery Management System (BMS)

## 📌 Project Overview
This repository contains the hardware design, firmware, and documentation for a scalable, automotive-grade Battery Management System (BMS) built from scratch. Designed with electric vehicle (EV) applications in mind, this project demonstrates full-stack hardware engineering capabilities—from component selection and PCB design in Altium Designer to digital signal processing (DSP) for State of Charge (SoC) estimation and CAN bus communication.

## ⚙️ System Architecture
The system is built around a **4S Lithium-ion architecture (14.8V nominal, 16.8V max)**. This low-voltage setup allows for safe prototyping and cost-effective manufacturing while retaining the exact same sampling, balancing, and hardware-level protection logic used in high-voltage EV battery packs.

### Core Components (Phase 1 Selected)
*   **Analog Front-End (AFE):** Texas Instruments `BQ7692003PWR`
    *   *Features:* 16-bit ADC, hardware-level OVP/UVP/OCP protection, built-in Coulomb counter, and passive cell balancing.
*   **Microcontroller (MCU):** `STM32F103C8T6` (ARM Cortex-M Series)
    *   *Features:* Handles high-frequency I2C communication, DSP filtering for current sensing, and state machine logic.
*   **Automotive Communication:** `SN65HVD230DR` CAN Transceiver
    *   *Features:* Broadcasts battery states (Voltage, Current, Temp, Alarms) via standard automotive CAN bus protocol.
*   **Current Sensing:** FOJAN `FRM252WFR001TML` (1mΩ, 2W, ±1%, ±50ppm/°C Alloy Shunt)
    *   *Features:* High-precision alloy resistor utilizing Kelvin connection layout for accurate Coulomb counting under heavy loads (up to ~44A).
*   **Power Switching:** `AOD4184A` N-Channel MOSFETs (TO-252)
    *   *Features:* Back-to-back configuration for independent charge and discharge cutoff.

## 🚀 Development Roadmap

- [x] **Phase 1: System Architecture & Component Selection** (Completed)
    - Defined 4S architecture and safety parameters.
    - Selected automotive-standard ICs and high-precision passives.
    - Verified supply chain availability (DFM) for JLCPCB manufacturing.
- [ ] **Phase 2: Schematic Design (Altium Designer)** (In Progress)
    - Hardware RC filtering for cell voltage inputs (Anti-aliasing).
    - Kelvin connection routing for current sense (SRP/SRN).
    - I2C & CAN communication interfaces.
- [ ] **Phase 3: PCB Layout & Manufacturing**
    - High-current trace width calculations and thermal management.
    - Ground plane isolation and noise reduction routing.
    - SMT assembly via JLCPCB.
- [ ] **Phase 4: Firmware & DSP Algorithms**
    - STM32 I2C drivers for BQ76920.
    - Coulomb counting and Kalman filter implementation for SoC estimation.
    - CAN bus packet framing and error handling.

## 🛠️ Tools & Technologies
*   **EDA:** Altium Designer
*   **Firmware:** C (STM32 HAL / CMSIS)
*   **Manufacturing:** JLCPCB (PCB Fabrication & SMT Assembly)
*   **Algorithms:** Digital Signal Processing (DSP) for current noise filtering.
