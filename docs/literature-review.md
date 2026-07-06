# Literature Review

## Introduction

Lightweight cryptography is a branch of cryptography designed for devices with limited computational capability, memory, power consumption, and hardware resources. Typical applications include Internet of Things (IoT) devices, wireless sensor networks, RFID tags, wearable devices, and embedded systems.

Unlike traditional cryptographic algorithms that primarily target desktop and server environments, lightweight cryptographic algorithms aim to achieve an optimal balance between security and implementation cost.

---

## NIST Lightweight Cryptography Standardization

To address the increasing demand for efficient cryptographic solutions for constrained devices, the National Institute of Standards and Technology (NIST) initiated the Lightweight Cryptography (LWC) Standardization Project.

The competition evaluated numerous authenticated encryption and hashing algorithms based on security, performance, hardware efficiency, software efficiency, and implementation cost.

In February 2023, NIST selected **ASCON** as the standard algorithm for lightweight cryptography.

---

## ASCON

ASCON is a family of lightweight cryptographic algorithms providing authenticated encryption with associated data (AEAD) and hashing capabilities.

The algorithm is based on a sponge construction using a permutation operating on a 320-bit internal state.

Major design goals include:

- Low hardware area
- Low power consumption
- High security
- Efficient FPGA implementation
- Efficient software implementation

---

## FPGA-Based Implementation

Field Programmable Gate Arrays (FPGAs) provide an excellent platform for evaluating lightweight cryptographic algorithms because they allow rapid hardware prototyping while providing detailed information regarding:

- Resource utilization
- Timing performance
- Throughput
- Power consumption
- Scalability

---

## Research Gap

Although several FPGA implementations of ASCON have been published, implementation techniques vary significantly depending on:

- Design architecture
- Optimization strategy
- FPGA family
- Performance objectives

This project focuses on understanding the hardware architecture of ASCON and implementing a modular design suitable for resource-constrained IoT applications using the Digilent Basys3 FPGA platform.

---

## Research Objectives

- Study the ASCON algorithm.
- Design a modular SystemVerilog implementation.
- Verify functional correctness.
- Implement the design on FPGA.
- Evaluate implementation metrics.
- Compare results with published work.

---

## Scope of Work

The current scope includes:

- Literature survey
- RTL design
- Functional simulation
- FPGA implementation
- Performance evaluation

Future work may include:

- Side-channel attack analysis
- Hardware optimization
- Comparison with additional lightweight cryptographic algorithms

---

## References

The references used throughout this project are maintained in `docs/references.md`.
