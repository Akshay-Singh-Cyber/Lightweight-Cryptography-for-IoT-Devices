# ASCON Overview

## Introduction

ASCON is a family of lightweight cryptographic algorithms designed for resource-constrained devices such as IoT nodes, wireless sensors, RFID systems, and embedded platforms.

It was selected by the National Institute of Standards and Technology (NIST) as the standard for Lightweight Cryptography in 2023 due to its strong security, efficient hardware implementation, and low resource requirements.

---

# Features

- Authenticated Encryption with Associated Data (AEAD)
- Hashing
- Extendable Output Function (XOF)
- Lightweight hardware implementation
- Efficient software implementation
- Strong resistance against known cryptanalytic attacks

---

# Why ASCON?

Many IoT devices have limited:

- Processing capability
- Memory
- Battery capacity
- Hardware resources

Traditional algorithms such as AES provide excellent security but may not always be optimal for highly constrained embedded systems.

ASCON was specifically designed to provide high security while minimizing implementation cost.

---

# ASCON Family

The ASCON family includes several variants.

| Algorithm | Purpose |
|------------|----------|
| ASCON-128 | Authenticated Encryption |
| ASCON-128a | Authenticated Encryption |
| ASCON-Hash256 | Cryptographic Hash Function |
| ASCON-XOF128 | Extendable Output Function |
| ASCON-CXOF128 | Customizable Extendable Output Function |

This project primarily focuses on **ASCON-128** for FPGA implementation.

---

# Internal State

ASCON uses a **320-bit internal state** divided into five 64-bit words.

```
+---------+---------+---------+---------+---------+
|   S0    |   S1    |   S2    |   S3    |   S4    |
| 64 bits | 64 bits | 64 bits | 64 bits | 64 bits |
+---------+---------+---------+---------+---------+
```

The state is updated through repeated permutation operations.

---

# Permutation

The ASCON permutation consists of three layers.

## 1. Addition of Round Constant

A round-dependent constant is XORed into the state.

↓

## 2. Substitution Layer

A nonlinear substitution layer (5-bit S-box) provides confusion.

↓

## 3. Linear Diffusion Layer

Bitwise rotations and XOR operations provide diffusion.

These three layers are repeated for multiple rounds.

---

# Operation Flow

Authenticated encryption consists of four major phases.

```
Initialization
      │
      ▼
Associated Data Processing
      │
      ▼
Plaintext Encryption
      │
      ▼
Finalization
      │
      ▼
Authentication Tag
```

---

# Hardware Implementation

For FPGA implementation, the design will consist of modular hardware blocks including:

- Control FSM
- State Register
- Round Constant Generator
- S-box Layer
- Linear Diffusion Layer
- Datapath
- UART Interface
- Top Module

---

# Target Platform

- Digilent Basys3 FPGA
- Xilinx Artix-7 FPGA
- SystemVerilog RTL

---

# Future Sections

As the project progresses, this document will be expanded with:

- State initialization
- Round implementation
- Encryption process
- Decryption process
- RTL architecture
- Timing diagrams
- Simulation results
- FPGA synthesis reports
