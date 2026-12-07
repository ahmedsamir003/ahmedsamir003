## Hi, I'm Ahmed Samir 👋

Senior Electronics and Communication Engineering student at Sphinx University (CGPA 3.645 / 4.00, graduating June 2027), focused on **digital ASIC design**: RTL, verification, lint/CDC/RDC sign-off, synthesis, STA and physical design down to GDSII.

---

### 📂 Projects

#### 🔹 [MIPI I³C Basic v1.2 Controller & Target](https://github.com/ahmedsamir003/i3c-basic-asic) · *Graduation project, 2026 – present*
A controller and a target on one chip, taken from RTL to sign-off.
- Dynamic address assignment (ENTDAA), open-drain to push-pull switching, CCCs, in-band interrupts, Hot-Join, target reset and TE0–TE6 error detection
- SCL-clocked target protocol engine, with Gray-coded async FIFOs and toggle synchronizers between clock domains
- Self-checking testbench on ModelSim and Verilator: **31 tests and 142 checks at block level, 25 tests and 114 checks at chip level, 0 failures**
- SpyGlass lint, CDC and RDC sign-off with **0 unwaived violations**
- Next: synthesis, place and route, and sign-off in **ASAP7**

#### 🔹 [RTL-to-GDS Low-Power Configurable Multi-Clock System](https://github.com/ahmedsamir003/RTL-to-GDS-Implementation-of-Low-Power-Configurable-Multi-Clock-Digital-System) · *TSMC 130 nm*
The full ASIC flow, from RTL to GDSII.
- ALU, RegFile, async FIFO, controller, synchronizers, clock gating, clock divider and UART TX/RX, written in Verilog
- SpyGlass lint, CDC and RDC → Design Compiler synthesis with Tcl constraints → Formality equivalence → STA → layout → post-layout gate-level simulation

#### 🔹 [Multi-Clock UART with Asynchronous FIFO](https://github.com/ahmedsamir003/Multi-Clock-UART-System-with-Asynchronous-FIFO) · *TSMC 130 nm*
- Four-clock-domain bridge: oversampling UART RX, an 8-bit Gray-coded async FIFO with 2-flop synchronizers, and a UART TX with configurable parity
- Clean in SpyGlass lint, CDC and RDC; synthesized with Design Compiler Ultra; verified with a self-checking testbench

#### 🔹 [VeriRISC: Accumulator-Based RISC CPU](https://github.com/ahmedsamir003/VeriRISC-Project)
- Multi-phase clock generator, PC, IR, ALU, accumulator, tri-state bus driver and a controller FSM
- Self-checking testbench covering fetch, decode, execute and store cycles in ModelSim

#### 🔹 [FPGA Digital Design Portfolio](https://github.com/ahmedsamir003/FPGA-Digital-Design-Portfolio)
- RTL designs from the NTI *Digital IC Design using FPGA* course, built with Intel Quartus

---

### 🧰 Tools and skills

| | |
|---|---|
| **HDL** | Verilog, SystemVerilog |
| **Simulation** | ModelSim, Verilator |
| **Sign-off** | Synopsys SpyGlass (lint, CDC, RDC), Formality, PrimeTime |
| **Implementation** | Synopsys Design Compiler, Cadence Encounter |
| **FPGA** | Intel Quartus |
| **Scripting** | Tcl, C, MATLAB |
| **Protocols** | I³C, UART |

### 🎓 Training

- Digital IC Design Diploma, under Eng. Ali El-Temsah
- Digital IC Design using FPGA, National Telecommunication Institute (NTI)

### 📫 Contact

[LinkedIn](https://www.linkedin.com/in/ahmed-samir-668326380/) · ahmedsamir08040@gmail.com
