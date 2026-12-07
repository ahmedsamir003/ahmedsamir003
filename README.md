# Hi, I'm Ahmed Samir

<p align="center">
  <b>Digital ASIC Design | Electronics &amp; Communication Engineering Student</b><br>
  RTL Design • Verification • Lint/CDC/RDC Sign-off • Synthesis • STA • RTL to GDSII
</p>

## About Me

I'm a senior Electronics and Communication Engineering student at **Sphinx University** (CGPA 3.645 / 4.00, graduating June 2027), focused on **digital ASIC design**.

I've taken designs through the **full ASIC flow**, from microarchitecture and RTL through verification, SpyGlass sign-off, synthesis, equivalence checking and STA, down to GDSII. I enjoy the parts of a design where things can quietly go wrong, such as clock-domain crossings, reset behavior and bus protocols.

---

## 📂 Projects

### [MIPI I³C Basic v1.2 Controller & Target](https://github.com/ahmedsamir003/i3c-basic-asic) · *Graduation project, 2026 – present*

A controller and a target on one chip, taken from RTL to sign-off.
- Dynamic address assignment (ENTDAA), open-drain to push-pull switching, CCCs, in-band interrupts, Hot-Join, target reset and TE0–TE6 error detection
- SCL-clocked target protocol engine, with Gray-coded async FIFOs and toggle synchronizers between clock domains
- Self-checking testbench on ModelSim and Verilator: **31 tests and 142 checks at block level, 25 tests and 114 checks at chip level, 0 failures**
- SpyGlass lint, CDC and RDC sign-off with **0 unwaived violations**
- Next: synthesis, place and route, and sign-off in **ASAP7**

**Focus:** Protocol Design • Multi-Clock RTL • CDC/RDC • Self-Checking Verification • SpyGlass

---

### [RTL-to-GDS Low-Power Configurable Multi-Clock System](https://github.com/ahmedsamir003/RTL-to-GDS-Implementation-of-Low-Power-Configurable-Multi-Clock-Digital-System) · *TSMC 130 nm*

The full ASIC flow, from RTL to GDSII.
- ALU, RegFile, async FIFO, controller, synchronizers, clock gating, clock divider and UART TX/RX, written in Verilog
- SpyGlass lint, CDC and RDC → Design Compiler synthesis with Tcl constraints → Formality equivalence → STA → layout → post-layout gate-level simulation

**Focus:** Full ASIC Flow • Low Power (Clock Gating) • Synthesis • Formal Equivalence • STA • Physical Design

---

### [Multi-Clock UART with Asynchronous FIFO](https://github.com/ahmedsamir003/Multi-Clock-UART-System-with-Asynchronous-FIFO) · *TSMC 130 nm*

- Four-clock-domain bridge: oversampling UART RX, an 8-bit Gray-coded async FIFO with 2-flop synchronizers, and a UART TX with configurable parity
- Clean in SpyGlass lint, CDC and RDC; synthesized with Design Compiler Ultra; verified with a self-checking testbench

**Focus:** CDC • Async FIFO • UART • Synthesis • Verification

---

### [VeriRISC: Accumulator-Based RISC CPU](https://github.com/ahmedsamir003/VeriRISC-Project)

- Multi-phase clock generator, PC, IR, ALU, accumulator, tri-state bus driver and a controller FSM
- Self-checking testbench covering fetch, decode, execute and store cycles in ModelSim

**Focus:** CPU Architecture • Datapath & Control • FSM • Verification

---

### [FPGA Digital Design Portfolio](https://github.com/ahmedsamir003/FPGA-Digital-Design-Portfolio)

RTL designs from the NTI *Digital IC Design using FPGA* course, built with Intel Quartus.

**Focus:** RTL Design • FPGA Implementation

---

## 🧰 Languages & Tools

| Category | Technologies |
|---|---|
| **HDL** | Verilog, SystemVerilog |
| **Simulation** | ModelSim, Verilator |
| **Sign-off** | Synopsys SpyGlass (lint, CDC, RDC), Formality, PrimeTime |
| **Implementation** | Synopsys Design Compiler, Cadence Encounter |
| **FPGA** | Intel Quartus |
| **Scripting** | Tcl, C, MATLAB |
| **Version Control** | Git, GitHub |

## 🎓 Training

- Digital IC Design Diploma, under Eng. Ali El-Temsah
- Digital IC Design using FPGA, National Telecommunication Institute (NTI)

## 🚀 Next Up

- Physical design of the I³C chip in **ASAP7**: synthesis, floorplanning, placement, CTS, routing and sign-off
- Timing constraints (SDC) for a multi-clock design with an SCL-driven domain

---

## 📫 Connect With Me

<p>
  <a href="https://www.linkedin.com/in/ahmed-samir-668326380/">
    <img src="https://img.shields.io/badge/LinkedIn-Ahmed%20Samir-0A66C2?logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  <a href="mailto:ahmedsamir08040@gmail.com">
    <img src="https://img.shields.io/badge/Gmail-ahmedsamir08040-EA4335?logo=gmail&logoColor=white" alt="Gmail" />
  </a>
  <a href="https://github.com/ahmedsamir003/ahmedsamir003/blob/main/Ahmed_Samir_CV.pdf">
    <img src="https://img.shields.io/badge/CV-Download-F58220?logo=adobeacrobatreader&logoColor=white" alt="CV" />
  </a>
</p>

---

<p align="center">
  <i>Building digital hardware, one RTL block at a time.

.</i>
</p>
