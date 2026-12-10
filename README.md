# 📡 Design and Implementation of a Bluetooth Low Energy (BLE) Transceiver

**RTL design, UVM verification and ASIC implementation of the BLE PHY layer, with RSSI and AGC.**

Graduation Project: Communication Systems Program (I-CHEP), Faculty of Engineering, Ain Shams University, 2025/2026

---

## 📑 Table of Contents

- [Overview](#-overview)
- [Key Features](#-key-features)
- [System Architecture](#-system-architecture)
- [Block Descriptions](#-block-descriptions)
- [Verification](#-verification)
- [ASIC Flow & Results](#-asic-flow--results)
- [Repository Structure](#-repository-structure)
- [Getting Started](#-getting-started)
- [Known Limitations](#-known-limitations)
- [Team](#-team)
- [Supervisors](#-supervisors)

---

## 🔍 Overview

This project implements the complete **Physical Layer (PHY)** of a Bluetooth Low Energy transceiver, together with a **Received Signal Strength Indicator (RSSI)** unit and an **Automatic Gain Control (AGC)** module. The goal is to optimize performance while keeping power consumption low.

The scope covers the full digital design flow:

1. **RTL design** of the TX/RX PHY, RSSI and AGC
2. **Functional verification** using the Universal Verification Methodology (UVM)
3. **ASIC implementation**: synthesis, DFT, floorplanning, placement, clock tree synthesis, routing, timing analysis and physical verification

BLE operates in the 2.4 GHz ISM band and uses **GFSK** (Gaussian Frequency Shift Keying) modulation. This design targets the mandatory **LE 1M PHY** (1 Mbps).

---

## ✨ Key Features

- Complete digital GFSK **transmitter** and **receiver** PHY
- **RSSI** with a power estimator, average filter and logarithmic conversion
- **Digital feedback AGC** with a programmable step size
- **12-bit signed I/Q** datapath, 8 samples per symbol
- **UVM testbench** with constrained-random stimulus, scoreboard and golden reference models, and functional coverage
- **Channel emulator** testbench for AGC verification under weak, normal and strong signal conditions
- Full **ASIC flow** with scan-chain **DFT** and formal verification

---

## 🏗 System Architecture

```
            ┌───────────────────────── TX PATH ─────────────────────────┐
 Bits ───▶  │ NRZ ─▶ Up-sample ─▶ Gaussian ─▶ Accumulator ─▶ Phase Table │ ───▶ I/Q (12-bit)
            │ Encode   (×8)        Filter      (phase)       (sin / cos) │
            └────────────────────────────────────────────────────────────┘

            ┌───────────────────────── RX PATH ─────────────────────────┐
 I/Q ───▶   │  AGC ─▶ FSK Demodulator ─▶ Bit Down-sampler (÷8) │ ───▶ Bits
 (12-bit)   │   ▲                                               │
            │   └── RSSI (Power Estimator ─▶ Avg Filter ─▶ Log) │ ───▶ RSSI / signal flag
            └────────────────────────────────────────────────────────────┘
```

*Replace this sketch with the figure from the report, e.g. `docs/images/phy_block_diagram.png`.*

---

## 🧩 Block Descriptions

### Transmitter

| Block | Function |
|-------|----------|
| **Binary NRZ encoding** | Maps bits to ±1 symbols |
| **Up-sampler** | Expands each symbol to 8 samples so pulse shaping can be applied |
| **Gaussian filter** | FIR pulse-shaping filter that limits spectral occupancy; the taps depend on the BT product and oversampling rate |
| **Accumulator** | Integrates the frequency deviation to produce the carrier phase |
| **Phase table** | Converts phase to sinusoidal I/Q samples (the report discusses Taylor-series and CORDIC options) |

### Receiver

| Block | Function |
|-------|----------|
| **FSK demodulator** | Recovers bits from the sign of the I/Q cross-product `I(n−1)·Q(n) − I(n)·Q(n−1)` |
| **Down-sampler** | Picks one sample per symbol period (8 samples per symbol) |

### RSSI

Power estimator (shift-and-add), then an average filter, then a logarithmic conversion that gives the signal-strength indication and a signal flag.

### AGC

Feedback-based digital AGC. A gain calculation and comparator block adjusts a gain word (initial value 256, i.e. unity gain in Q8), and a gain multiplier applies it to the I/Q samples, with the output clipped to the 12-bit signed range.

---

## ✅ Verification

Verification uses a **UVM** environment around the PHY DUT.

- **Components:** interface, sequence item, sequences, sequencer, driver, monitor, agent, environment, test
- **Scoreboard:** `PHY_sb` with golden reference models for the TX path, the RX path (FSK demodulator and bit down-sampler), RSSI and the AGC
- **Stimulus:** constrained-random, with TX/RX mutual exclusion, valid-signal biasing, and RX I/Q amplitude zones
- **Sequences:** five sequences defined in `PHY_seq_pkg`, executed in a defined test order
- **Coverage:** functional coverage models for the TX and RX paths, plus code coverage
- **Result:** the report states zero scoreboard errors and 100% functional coverage closure

### Channel emulator test (AGC)

An alpha-scaling channel emulator is placed between the TX and the AGC/RX to test the system under attenuated and amplified signals (for example α = 0.1, 0.5, nominal, and about 1.9).

---

## 🏭 ASIC Flow & Results

| Stage | Tool / Setting |
|-------|----------------|
| Synthesis | Synopsys Design Compiler, 45 nm standard-cell library, 16 MHz clock (62.5 ns) |
| DFT | Scan-chain insertion, ATPG-ready |
| Formal verification | Post-synthesis, post-DFT, post-PnR |
| Place & route | Synopsys IC Compiler, Nangate Open Cell Library (FreePDK45), 60% target core utilization |
| Signoff checks | Timing, DRC, LVS |

### Final layout results (post-route)

| Metric | Value |
|--------|-------|
| Total cell area | 46,739.92 µm² |
| Chip area | 58,078.24 µm² |
| Utilization | 58.53% |
| Standard cells | 34,702 |
| Routed nets | 14,648 |
| Routing completion | 100% |
| Setup / hold violations | 0 / 0 |
| Critical path delay | 8.31 ns |
| Maximum operating frequency | 120.34 MHz |
| Dynamic power | 795.05 µW |
| Leakage power | 292.10 µW |
| **Total power** | **1.087 mW** |

---

## 📂 Repository Structure

*Adjust this to match what you actually upload.*

```
.
├── README.md
├── docs/
│   ├── BLE_Thesis.pdf          # Full graduation project report
│   └── images/                 # Block diagrams, layout, waveforms
├── rtl/
│   ├── tx/                     # NRZ, up-sampler, Gaussian filter, accumulator, phase table
│   ├── rx/                     # FSK demodulator, bit down-sampler
│   ├── rssi/                   # Power estimator, average filter, log conversion
│   ├── agc/                    # Gain control, gain multiplier
│   └── top/                    # PHY top level
├── verification/
│   ├── uvm/                    # Interface, agent, sequences, scoreboard, coverage, tests
│   └── channel_emulator/       # Channel emulator + AGC testbench
├── asic/
│   ├── synthesis/              # Scripts, SDC, reports
│   ├── dft/                    # DFT scripts and reports
│   ├── pnr/                    # Place-and-route scripts and reports
│   └── formal/                 # Formal verification reports
└── LICENSE
```

---

## 🚀 Getting Started

### Prerequisites

- A SystemVerilog/UVM-capable simulator (for example QuestaSim/ModelSim)
- Synopsys Design Compiler and IC Compiler (for the ASIC flow only)

### Run the UVM simulation

```bash
# Example, adjust file lists and test name to your repo
vlib work
vlog -sv +incdir+verification/uvm rtl/**/*.v verification/uvm/*.sv
vsim -c work.top -do "run -all; quit" +UVM_TESTNAME=PHY_test
```

### Run synthesis

```bash
cd asic/synthesis
dc_shell -f synth.tcl
```

*Replace the commands above with your actual scripts and file names.*

---

## ⚠️ Known Limitations

- **12-bit clipping boundary:** the receiver recovers data correctly up to an amplitude scale of about 1.91× nominal. Above about 1.95×, clipping corrupts the cross-product sign and bit errors occur.
- **AGC warm-up:** the feedback loop needs time to converge. For very weak signals (α ≈ 0.1) the gain must climb from 256 to roughly 8192, so a long alternating-bit preamble is needed. The testbench uses a 128-bit warm-up, whereas a real BLE preamble is 8 bits.

---

## 👥 Team

| Name |
|------|
| Abdelrahman Sameh Kamal Galal |
| Islam Mohamed Sayed Ali |
| Julia Rami Emil Amir |
| Kareem Ahmed Mohamed Shawky |
| Nada Girgis Helmi Mikhail |

## 🎓 Supervisors

- Prof. Mohamed Abouelatta
- Assoc. Prof. Ahmed Saeed

**Institution:** Faculty of Engineering, Ain Shams University, Communication Systems Program (I-CHEP)

---

## 📜 License

Add a license of your choice (for example MIT) before making the repository public.
