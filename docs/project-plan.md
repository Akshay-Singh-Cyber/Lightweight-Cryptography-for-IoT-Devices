# Project Plan

## Project Title

**Hardware Implementation of the ASCON Lightweight Cryptographic Algorithm for Resource-Constrained IoT Devices**

---

## Research Motivation

Resource-constrained IoT devices require cryptographic algorithms that provide strong security while minimizing hardware area, power consumption, and computational overhead. Traditional algorithms such as AES may not always be suitable for ultra-lightweight embedded systems. ASCON, standardized by NIST for lightweight cryptography, is designed to address these constraints while providing authenticated encryption and hashing capabilities.

---

## Objectives

- Study the ASCON family of lightweight cryptographic algorithms.
- Understand the hardware architecture of ASCON.
- Develop a modular SystemVerilog implementation.
- Verify functionality through simulation.
- Implement the design on the Digilent Basys3 FPGA.
- Analyze hardware resource utilization.
- Evaluate latency and throughput.
- Document the implementation and experimental results.

---

## Methodology

### Phase 1 — Literature Survey

- Study the ASCON specification.
- Review NIST Lightweight Cryptography documentation.
- Analyze related FPGA implementations.

---

### Phase 2 — System Design

- Study ASCON permutation.
- Design datapath.
- Design control FSM.
- Design top-level architecture.

---

### Phase 3 — RTL Implementation

- Develop SystemVerilog modules.
- Create reusable components.
- Integrate the complete design.

---

### Phase 4 — Functional Verification

- Develop testbenches.
- Verify functionality using simulation.
- Validate against reference test vectors.

---

### Phase 5 — FPGA Implementation

- Synthesize using Vivado.
- Generate bitstream.
- Program the Basys3 FPGA.
- Verify hardware operation.

---

### Phase 6 — Performance Evaluation

- Resource utilization
- Timing analysis
- Latency
- Throughput
- Comparison with published implementations

---

## Expected Deliverables

- SystemVerilog implementation
- Simulation results
- FPGA implementation
- Resource utilization report
- Timing report
- Research documentation
- Final thesis/report

---

## Current Status

| Task | Status |
|------|--------|
| Literature Survey | ✅ Completed |
| Project Planning | ✅ Completed |
| Architecture Study | 🔄 In Progress |
| RTL Design | ⏳ Pending |
| FPGA Implementation | ⏳ Pending |
| Performance Analysis | ⏳ Pending |
