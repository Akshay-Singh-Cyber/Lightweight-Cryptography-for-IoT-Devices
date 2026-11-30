# A Lightweight Security Architecture for IoT Using RO-PUF and ASCON

**M.Tech Research Project · Information Security · NIT Rourkela**
Supervisor: Dr. Dev Narayan Yadav, Assistant Professor, Dept. of CSE, NIT Rourkela
Status: Ongoing (June 2026 – present)

> **Note:** This repository is a public overview of ongoing research. Source code, protocol design and detailed results are withheld until publication. For academic or recruitment purposes, details can be shared on request.

---

## Problem

Low-cost IoT devices usually store secret keys in flash memory, where physical attacks can read them out. They also lack the computing power and energy for conventional cryptography. This research builds a hardware-rooted security architecture that:

- derives a **device-unique identity from silicon**, so no key is ever stored, and
- secures device communication with **lightweight authenticated encryption** suited to constrained devices.

## Approach (high level)

| Component | Role |
| --- | --- |
| **RO-PUF** (Ring Oscillator Physical Unclonable Function) | Generates a device-unique, unclonable response from manufacturing variation on the FPGA |
| **ASCON** | NIST-selected lightweight authenticated-encryption algorithm for constrained devices |
| **FPGA (Basys3, Artix-7)** | Hardware platform for the PUF and cryptographic core |
| **Server** | Enrolls devices and authenticates them |

## Progress

- [x] Designed and implemented an RO-PUF in **Verilog** on the Basys3 FPGA
- [x] Evaluated PUF quality (uniqueness and reliability across boards)
- [x] Built a working prototype that **enrolls and authenticates two separate FPGA boards** with a server
- [ ] Integrate ASCON for secure device communication
- [ ] Extend to real IoT devices and publish results

## Results

| Metric | Ideal | Measured |
| --- | --- | --- |
| Uniqueness (inter-chip Hamming distance) | 50% | _to be added_ |
| Reliability (intra-chip stability) | 100% | _to be added_ |
| Boards enrolled and authenticated | | 2 |


## Tools and skills

Verilog HDL · Xilinx Vivado · Basys3 (Artix-7) FPGA · Hardware security · PUF design and evaluation · Lightweight cryptography (ASCON) · IoT security

## Publication

Paper in preparation. Citation details will be added once published.

## Contact

Akshay Singh · M.Tech CSE (Information Security), NIT Rourkela · [GitHub](https://github.com/Akshay-Singh-Cyber) · [LinkedIn](https://linkedin.com/in/akshay-singh-817318175/)

---

© 2026 Akshay Singh. All rights reserved. No part of this work may be reproduced or reused without permission.
