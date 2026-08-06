# External Optical Modulation System Design & Characterization for a Direct-to-Earth Comms Terminal

Master's thesis, MSc Satellite Technology, University of Würzburg, completed in partnership with Odysseus Space on their free-space optical (laser) communication terminal for Direct-to-Earth (DTE) links from Low Earth Orbit.

**Supervisors:** Prof. Dr. Sergio Montenegro, Prof. Dr. Guido Dietl (University of Würzburg); Tilemachos Papatheodorou (Odysseus Space)

> **Note on confidentiality:** This thesis was completed in partnership with Odysseus Space and the full document is not cleared for public release. The written thesis itself is not published here. Select circuit designs, Simulink models, and test scripts that don't disclose proprietary product details have been included below.

## Overview

Laser communication offers far higher data rates than RF for space-to-ground links, but requires precise external modulation of the optical carrier. This thesis focused on the **RF amplifier and bias controller design** for a **Mach-Zehnder Modulator (MZM)**, a core component of the terminal's Laser Sub-System (LAS), addressing the challenge of maintaining a stable **quadrature bias point**, which directly determines modulation efficiency and link performance.

## Approach

1. **Simulation**: modeled bias control behavior in MATLAB Simulink
2. **Prototyping**: implemented the bias control approach on an STM32F302 Nucleo board
3. **Radiation testing**: conducted Total Ionizing Dose (TID) testing on the RF amplifier under gamma radiation exposure, to characterize reliability under space-like conditions

## Key Finding

Prototyping on the STM32F302 revealed a hardware limitation: the board's onboard DAC/ADC 12-bit resolution was insufficient to maintain a stable quadrature bias point, directly impacting modulation performance. This is a concrete, verifiable result, not a vague "it didn't work" outcome, and it directly informs the recommended next hardware iteration (see below).

## Results

- Working MATLAB Simulink model of the bias control loop
- STM32-based prototype implementation, with a clearly identified resolution bottleneck (12-bit DAC/ADC) limiting bias stability
- TID radiation test results characterizing the RF amplifier's resilience to gamma exposure, relevant to real satellite deployment reliability

## Future Work (as identified in the thesis)

- Upgrade to higher-resolution DAC/ADC hardware to resolve the bias-stability limitation
- Explore FPGA-based control solutions for tighter timing/precision
- Design a custom PCB for the complete Laser Sub-System

## Files

- `circuits/`: selected circuit designs from the bias controller and RF amplifier work
- `simulink/`: MATLAB Simulink model for the bias control loop
- `scripts/`: test scripts used for RF amplifier lab testing, TID testing, and microcontroller ADC simulation

The full written thesis is not included. Only the items above and the summary in this README are published; anything referencing proprietary product specifics from Odysseus Space has been left out.
