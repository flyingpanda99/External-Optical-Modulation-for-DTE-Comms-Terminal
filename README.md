# External Optical Modulation System Design & Characterization for a Direct-to-Earth Comms Terminal

Master's thesis, MSc Satellite Technology, University of Würzburg — completed in partnership with Odysseus Space on their free-space optical (laser) communication terminal for Direct-to-Earth (DTE) links from Low Earth Orbit.

**Supervisors:** Prof. Dr. Sergio Montenegro, Prof. Dr. Guido Dietl (University of Würzburg); Tilemachos Papatheodorou (Odysseus Space)

> **Note on confidentiality:** This thesis was completed in partnership with Odysseus Space and is not cleared for full public release. Only the abstract-level summary and general findings below are safe to share. The full thesis document, detailed circuit designs, simulation/prototype code, and TID test data are **not** included here and should not be uploaded, pending explicit confirmation from Odysseus Space and the university on what (if anything) beyond this summary can be published.

## Overview

Laser communication offers far higher data rates than RF for space-to-ground links, but requires precise external modulation of the optical carrier. This thesis focused on the **RF amplifier and bias controller design** for a **Mach-Zehnder Modulator (MZM)** — a core component of the terminal's Laser Sub-System (LAS) — addressing the challenge of maintaining a stable **quadrature bias point**, which directly determines modulation efficiency and link performance.

## Approach

1. **Simulation** — modeled bias control behavior in MATLAB Simulink
2. **Prototyping** — implemented the bias control approach on an STM32F302 Nucleo board
3. **Radiation testing** — conducted Total Ionizing Dose (TID) testing on the RF amplifier under gamma radiation exposure, to characterize reliability under space-like conditions

## Key Finding

Prototyping on the STM32F302 revealed a hardware limitation: the board's onboard DAC/ADC 12-bit resolution was insufficient to maintain a stable quadrature bias point, directly impacting modulation performance. This is a concrete, verifiable result — not a vague "it didn't work" outcome — and it directly informs the recommended next hardware iteration (see below).

## Results

- Working MATLAB Simulink model of the bias control loop
- STM32-based prototype implementation, with a clearly identified resolution bottleneck (12-bit DAC/ADC) limiting bias stability
- TID radiation test results characterizing the RF amplifier's resilience to gamma exposure — relevant to real satellite deployment reliability

## Future Work (as identified in the thesis)

- Upgrade to higher-resolution DAC/ADC hardware to resolve the bias-stability limitation
- Explore FPGA-based control solutions for tighter timing/precision
- Design a custom PCB for the complete Laser Sub-System

## Files

- No files uploaded. This repository is documentation-only, presenting the abstract-level summary above. The full thesis, circuit designs, Simulink model, and test scripts are withheld pending confirmation of what Odysseus Space and the university clear for public release. If a redacted or approved excerpt becomes available, add it under `thesis/` with a clear note on what was included/excluded and by whose approval.
