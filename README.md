# Lightweight Cryptography for IoT Devices

> Hardware implementation of the NIST-standardized ASCON lightweight cryptographic algorithm for resource-constrained IoT devices using FPGA.

![Research](https://img.shields.io/badge/Research-Hardware%20Security-blue)
![Language](https://img.shields.io/badge/Language-SystemVerilog-orange)
![Platform](https://img.shields.io/badge/FPGA-Basys3-success)
![Algorithm](https://img.shields.io/badge/Algorithm-ASCON-red)
![Status](https://img.shields.io/badge/Status-Work%20in%20Progress-yellow)

---

## Overview

The rapid growth of Internet of Things (IoT) devices has created a demand for cryptographic algorithms that provide strong security while operating within the limited computational, memory, and power constraints of embedded systems.

This repository documents my M.Tech research project on the hardware implementation of the **ASCON** lightweight cryptographic algorithm, selected by **NIST** for lightweight cryptography standardization. The implementation targets the **Digilent Basys3 FPGA** platform using **SystemVerilog**, with the objective of designing an efficient architecture suitable for secure IoT applications.

The repository will be updated throughout the course of the project with implementation details, hardware designs, simulation results, FPGA synthesis reports, and documentation.

---

## Objectives

- Study lightweight cryptography for IoT devices.
- Understand the ASCON authenticated encryption algorithm.
- Design the hardware architecture using SystemVerilog.
- Verify the implementation through simulation.
- Implement the design on the Basys3 FPGA.
- Analyze FPGA resource utilization.
- Measure latency and throughput.
- Explore hardware security considerations.

---

## Hardware

- Digilent Basys3 FPGA
- Xilinx Artix-7 FPGA

---

## Development Tools

- Xilinx Vivado
- SystemVerilog
- Icarus Verilog
- GTKWave

---

## Repository Structure

```text
lightweight-cryptography-iot/
│
├── docs/
│   ├── papers/
│   ├── reports/
│   ├── project-plan.md
│   └── references.md
│
├── hardware/
│   ├── ascon/
│   ├── uart/
│   ├── testbench/
│   ├── constraints/
│   └── synthesis/
│
├── images/
│
├── results/
│
├── .gitignore
└── README.md
```

---

## Current Progress

| Task | Status |
|------|--------|
| Literature Survey | ✅ Completed |
| ASCON Specification Study | 🔄 In Progress |
| Hardware Architecture Design | ⏳ Planned |
| RTL Implementation | ⏳ Planned |
| Functional Simulation | ⏳ Planned |
| FPGA Implementation | ⏳ Planned |
| Performance Evaluation | ⏳ Planned |
| Documentation | 🔄 Ongoing |

---

## Future Work

- Complete RTL implementation of ASCON.
- Functional verification using simulation.
- FPGA synthesis and implementation.
- Resource utilization analysis.
- Timing and throughput evaluation.
- Performance comparison with existing lightweight cryptographic implementations.
- Investigation of hardware security aspects.

---

## References

- ASCON Specification
- NIST Lightweight Cryptography Standardization Project
- Digilent Basys3 FPGA Reference Manual
- Xilinx Vivado Documentation

---

## Author

**Akshay Singh**

M.Tech, Computer Science & Engineering (Information Security)

National Institute of Technology Rourkela

---

> **Note:** This repository is an active research project and will be updated regularly as the implementation progresses.
