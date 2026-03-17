# Multiply-Accumulate (MAC) Unit


## Overview
This repository contains the schematic design and simulation of a Multiply-Accumulate (MAC) unit, built and verified using the open-source EDA tool, eSim. 

MAC units are the core computational blocks in Digital Signal Processors (DSPs) and hardware accelerators for machine learning. This project demonstrates the integration of a multiplier and an accumulator register to compute the product of two numbers and add that product to an accumulator, verifying the architecture through rigorous waveform analysis.

### Circuit Schematic
![MAC Schematic](sim/schematic.png)

### Simulation Waveforms
![MAC Waveforms](sim/waveform.png)

## Repository Structure
* **`src/`**: Contains the circuit schematic (`.sch`) and netlist (`.cir`) files.
* **`sim/`**: Contains simulation output waveforms validating the compute cycles.
* **`docs/`**: Contains related project documentation and design notes.

## Tools Used
* **eSim**: Open-source EDA tool for circuit design and simulation.
* **Ngspice**: Mixed-level/mixed-signal circuit simulator.
