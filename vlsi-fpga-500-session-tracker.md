# VLSI & FPGA 2-Year Roadmap & 500-Session Tracker

**Track:** Broad Foundation (RTL + FPGA + Verification) → Year 2 Specialization (ASIC / Architecture / UVM) **Background:** EE (Defense DSP Algorithms) → Hardware Pivot (FPGA / ASIC / DV) **Cadence:** Self-paced sequential sessions (30–60 min/session; skipping a calendar day never puts you behind) **Machine Target:** Windows (450 GB free) + WSL2 Ubuntu + AMD Vivado ML Standard + EDA Playground

## Status Dashboard

* **Current Session:** `1` / `500`
* **Current Phase:** `Phase 1: RTL, Verilog-2001, SystemVerilog & Dev Workflow`
* **Last Completed Date:** `____-__-__`
* **Target Job-Ready Gate 1 (Defense FPGA / DSP-on-FPGA / Junior DV):** Session `250`
* **Target Job-Ready Gate 2 (ASIC RTL / Full UVM / Senior Pivot):** Session `500`
* **Selected Year 2 Capstone Track:** `[ ] FPGA/DSP DDC` | `[ ] ASIC RTL RV32I SoC` | `[ ] Full UVM Verification`
* **Active Weak Spots to Revisit:** *(log tricky topics here so your mentor agents quiz you on them)*
  * `[ ]` \_____________________________\_

## Daily Session Split

* **30-minute session:** 10 min NotebookLM reading/quiz + 20 min one small RTL/testbench commit or Logicode problem.
* **60-minute session:** 15 min NotebookLM theory/spec reading + 35 min Antigravity lab or simulation/waveform debug + 10 min updating this file and pushing to Git.

## Windows & Open-Source Toolchain Setup Checklist

* \[ \] Install WSL2 + Ubuntu (22.04 or 24.04) on Windows
* \[ \] Install Git, Python 3, `pip`, and `make` inside WSL2
* \[ \] Install `verilator`, `iverilog` (Icarus Verilog), `yosys`, and `gtkwave` (or Surfer) inside WSL2
* \[ \] Install `cocotb`, `pytest`, `numpy`, and `scipy` in Python virtual environment
* \[ \] Install **AMD Vivado ML Standard Edition** (free) on Windows for FPGA synthesis/timing reports
* \[ \] Create a free **EDA Playground** account (for running UVM 1.2 simulations)
* \[ \] Initialize Git repo `vlsi-fpga-journey/` and place this tracker inside it
* \[ \] *(Year 2, Phase 6)* Install Docker + **OpenLane / OpenROAD** with the **Sky130 PDK** + **KLayout** or **Magic**

## Mentor Agent Prompts (Copy-Paste Ready)

Save this file in your repo root (`vlsi-fpga-journey/PROGRESS.md`). Open the relevant mentor at the start of a session and reference your current session number.

### 1. NotebookLM — Theory, Specs & Quiz Tutor

> Using only the uploaded sources in this notebook, teach me today's concept for **Session \[X\]** from my tracker in 5 minutes. Include a concise text block diagram or timing sequence if helpful. Then ask me 3 interview-style questions (wait for my answers before grading). At the end, list 1–2 subtle edge cases interviewers test on this topic.

### 2. Google Antigravity — RTL & FPGA Coach

> You are a senior RTL/FPGA engineer mentoring me through `PROGRESS.md` in this repo. Check my **Current Session** and **Active Weak Spots**, then assign one focused 30–40 minute hands-on task with a clear spec and pass criteria. Do **NOT** write the solution for me. When I finish, review my SystemVerilog/Verilog for synthesizability, width mismatches, inferred latches, reset safety, and CDC bugs, help me run Verilator/Icarus/Yosys, and wait for my go-ahead before updating `PROGRESS.md`.

### 3. Google Antigravity — DV & UVM Coach

> You are a staff Design Verification engineer mentoring me through `PROGRESS.md`. Check my current session and assign one focused verification task (self-checking testbench, SVA, functional coverage, cocotb, or UVM). Challenge my corner cases, check assertions for vacuous passes, and push me to plant and catch bugs in my own DUT. Do **NOT** write the final solution for me.

### 4. Google Antigravity — Timing, CDC & DSP-to-Hardware Mentor

> You are a principal FPGA/DSP hardware architect. Help me bridge DSP algorithms to synthesizable fixed-point RTL (Q-format math, bit growth, rounding/saturation, pipelining, DSP48/BRAM inference, AXI4-Stream backpressure, STA, and CDC). Review my RTL and constraints (`sdc`/`xdc`) for real timing closure and PPA trade-offs.

## Core Resource Stack & NotebookLM Source Packs

| Phase | Recommended NotebookLM Uploads (PDFs / Articles / Specs) | Primary Practice Tools |
| :--- | :--- | :--- |
| 1\. RTL & Tooling | ChipVerify Verilog & SV guides; Clifford Cummings *Nonblocking Assignments* & *FSM Coding* papers | HDLBits, Logicode, Verilator, Yosys |
| 2\. Interfaces & DSP | Arm AMBA AXI4-Stream & AXI4-Lite PDF specs; ZipCPU AXI/skid-buffer posts; Meyer-Baese FIR chapter | Logicode, Verilator, NumPy |
| 3\. Timing, CDC & FPGA | Cummings *CDC Design & Verification* & *Async FIFO* papers; AMD Vivado Timing Closure guides | AMD Vivado, Verilator, Logicode |
| 4\. Verification | ChipVerify SV OOP/SVA/Coverage guides; *The Art of Verification* Lessons 1–4 | EDA Playground, cocotb, pytest |
| 5\. Comp Arch & RISC-V | Harris & Harris microarchitecture/memory chapters; RISC-V Unprivileged ISA spec (RV32I) | Ripes, Verilator, GCC RISC-V |
| 6\. VLSI & RTL-to-GDSII | Weste & Harris CMOS/delay/power chapters; OpenLane/OpenROAD docs | Yosys, OpenLane, Sky130, KLayout |
| 7\. UVM & Formal | ChipVerify UVM tutorials; *The Art of Verification* Lessons 5–8; ZipCPU formal verification series | EDA Playground (UVM 1.2), SymbiYosys |
| 8\. Capstone & Interviews | Your own project specs, timing reports, and interview notes | Full stack + Mock interviews |

## 500-Session Tracker

Mark `[x]` as you finish each session and jot the date + short takeaway or Git commit note.

### Phase 1: RTL, Verilog-2001, SystemVerilog & Dev Workflow (Sessions 1–60)

**Exit Milestone:** 20+ simulated/synthesized RTL blocks, parameterized sync FIFO, round-robin arbiter, pipelined MAC, and clean Makefiles in Git.

| Session | Done | Task / Topic | Date | Notes / Commit |
| :--- | :---: | :--- | :--- | :--- |
| 1 | \[ \] | Create GitHub repo `vlsi-fpga-journey/`, add this tracker, install WSL2 + Ubuntu |  |  |
| 2 | \[ \] | Install `verilator`, `iverilog`, `yosys`, `gtkwave`, Python, `cocotb`; run smoke test |  |  |
| 3 | \[ \] | NotebookLM Phase 1 setup: SV `logic` vs `wire`/`reg`, `always_ff`/`always_comb` |  |  |
| 4 | \[ \] | Logicode P-01: Edge Detector in SystemVerilog; inspect waveform & netlist |  |  |
| 5 | \[ \] | Parameterized synchronous N-bit counter with enable & sync active-low reset + TB |  |  |
| 6 | \[ \] | Verilog-2001 refresh: ANSI vs non-ANSI ports, signed vs unsigned arithmetic |  |  |
| 7 | \[ \] | Blocking (`=`) vs nonblocking (`<=`) assignment rules & race conditions quiz |  |  |
| 8 | \[ \] | Write reusable `Makefile` template for Verilator lint + sim + waveform |  |  |
| 9 | \[ \] | HDLBits combinational logic sprint (muxes, decoders, encoders) |  |  |
| 10 | \[ \] | HDLBits arithmetic sprint (full adder, ripple-carry, signed overflow) |  |  |
| 11 | \[ \] | Unintended latches: create one intentionally, spot warning in Verilator/Yosys, fix it |  |  |
| 12 | \[ \] | Bit-width mismatches, truncation, sign extension drills |  |  |
| 13 | \[ \] | Priority encoder (parameterized width) + self-checking TB |  |  |
| 14 | \[ \] | Barrel shifter (logical left/right, arithmetic right) + TB |  |  |
| 15 | \[ \] | Phase 1 checkpoint: Git hygiene, Linux bash scripting basics, clean README |  |  |
| 16 | \[ \] | Sequential basics: D-FF, sync vs async reset pros/cons (Cummings reset paper) |  |  |
| 17 | \[ \] | Shift registers: SISO, SIPO, PISO + waveform check |  |  |
| 18 | \[ \] | LFSR (pseudo-random sequence generator) + period verification |  |  |
| 19 | \[ \] | Clock enable vs gated clock (why not to gate clocks in RTL) |  |  |
| 20 | \[ \] | Moore vs Mealy FSM theory + Cummings FSM coding style |  |  |
| 21 | \[ \] | Logicode P-02: Sequence Detector (overlapping & non-overlapping) |  |  |
| 22 | \[ \] | Traffic-light or vending-machine FSM with one-hot vs binary encoding |  |  |
| 23 | \[ \] | Compare Yosys synthesis area/FF count for one-hot vs binary FSM |  |  |
| 24 | \[ \] | Debouncer / glitch filter for slow digital inputs |  |  |
| 25 | \[ \] | Pulse stretcher & programmable timer module |  |  |
| 26 | \[ \] | Fixed-priority arbiter (request/grant) + basic TB |  |  |
| 27 | \[ \] | Logicode P-03: Round-Robin Arbiter design |  |  |
| 28 | \[ \] | Round-Robin Arbiter corner-case testbench & waveform debug |  |  |
| 29 | \[ \] | Single-port synchronous RAM inference template |  |  |
| 30 | \[ \] | Simple dual-port synchronous RAM inference template |  |  |
| 31 | \[ \] | Parameterized synchronous FIFO: pointer logic & full/empty flags |  |  |
| 32 | \[ \] | Synchronous FIFO: write TB for simultaneous read/write, full, empty, wrap |  |  |
| 33 | \[ \] | Synchronous FIFO: add `almost_full`, `almost_empty`, occupancy counter |  |  |
| 34 | \[ \] | Synchronous FIFO: first-word fall-through (FWFT) variant |  |  |
| 35 | \[ \] | Run Yosys synthesis on Sync FIFO; inspect critical path & netlist |  |  |
| 36 | \[ \] | Pipeline basics: throughput vs latency vs initiation interval (II) |  |  |
| 37 | \[ \] | Combinational multiplier vs registered multiplier PPA comparison |  |  |
| 38 | \[ \] | Logicode P-04: Pipelined Multiply-Accumulate (MAC) unit |  |  |
| 39 | \[ \] | Add saturation & rounding options to MAC unit |  |  |
| 40 | \[ \] | `generate` blocks (`for`/`if`) for scalable RTL hardware |  |  |
| 41 | \[ \] | SystemVerilog `package`, `typedef enum`, `typedef struct packed` |  |  |
| 42 | \[ \] | SystemVerilog `interface` and `modport` syntax basics |  |  |
| 43 | \[ \] | Functions & tasks in synthesizable RTL vs testbenches |  |  |
| 44 | \[ \] | Python refresher: generate hex test vectors for Verilator `$readmemh` |  |  |
| 45 | \[ \] | Python refresher: parse simulation output log & assert golden match |  |  |
| 46 | \[ \] | C refresher: write a C++ Verilator wrapper (`sim_main.cpp`) |  |  |
| 47 | \[ \] | Verilator C++ harness driving your Sync FIFO |  |  |
| 48 | \[ \] | Verilator C++ harness driving your Pipelined MAC |  |  |
| 49 | \[ \] | Logicode practice: 1–2 easy/medium RTL problems (timed) |  |  |
| 50 | \[ \] | Logicode practice: 1–2 easy/medium RTL problems (optimize area) |  |  |
| 51 | \[ \] | Logicode practice: 1–2 easy/medium RTL problems (optimize Fmax) |  |  |
| 52 | \[ \] | Lint cleanup day: run `verilator --lint-only -Wall` on all Phase 1 RTL |  |  |
| 53 | \[ \] | Document block diagrams (ASCII or Mermaid) for FIFO, Arbiter, MAC |  |  |
| 54 | \[ \] | Linux CLI drill: `grep`, `awk`, `sed`, `find`, shell loops on sim logs |  |  |
| 55 | \[ \] | Git drill: branches, rebase/merge, `.gitignore` for build/VCD files |  |  |
| 56 | \[ \] | Review Phase 1 weak spots with NotebookLM quiz |  |  |
| 57 | \[ \] | Timed build: design & verify a small spec from scratch (45 min) |  |  |
| 58 | \[ \] | Refactor Phase 1 repo structure (`rtl/`, `tb/`, `scripts/`, `docs/`) |  |  |
| 59 | \[ \] | Phase 1 review & interview Q&A with Antigravity RTL Coach |  |  |
| 60 | \[ \] | **Phase 1 Milestone Sign-Off** — push clean tag `phase-1-complete` |  |  |

### Phase 2: Standard Interfaces & DSP-to-Hardware Edge (Sessions 61–125)

**Exit Milestone:** Verified UART TX/RX, SPI Master, I2C basics, AXI4-Lite slave, skid buffer, and a parameterized AXI4-Stream FIR filter matching NumPy.

| Session | Done | Task / Topic | Date | Notes / Commit |
| :--- | :---: | :--- | :--- | :--- |
| 61 | \[ \] | Serial protocol fundamentals: timing, framing, parity, baud error |  |  |
| 62 | \[ \] | UART baud tick generator (integer + fractional note) |  |  |
| 63 | \[ \] | UART TX FSM design + self-checking TB |  |  |
| 64 | \[ \] | UART RX 16x oversampling theory & start-bit glitch rejection |  |  |
| 65 | \[ \] | UART RX FSM design + loopback TB with TX |  |  |
| 66 | \[ \] | Add Sync FIFO buffering to UART TX/RX |  |  |
| 67 | \[ \] | Logicode/interview drill: UART bug-hunt or refactor |  |  |
| 68 | \[ \] | SPI protocol basics: CPOL, CPHA modes 0–3, CS framing |  |  |
| 69 | \[ \] | SPI Master RTL design (Mode 0) |  |  |
| 70 | \[ \] | SPI Master multi-mode support & configurable clock divider |  |  |
| 71 | \[ \] | SPI Master + dummy Slave model verification |  |  |
| 72 | \[ \] | I2C protocol theory: open-drain, START/STOP, ACK/NACK, clock stretching |  |  |
| 73 | \[ \] | I2C Master FSM design (single-byte write/read) |  |  |
| 74 | \[ \] | I2C basic testbench & waveform timing check |  |  |
| 75 | \[ \] | Peripheral protocol comparison notes (UART vs SPI vs I2C) |  |  |
| 76 | \[ \] | Valid/Ready handshaking rules (the 3 golden rules of backpressure) |  |  |
| 77 | \[ \] | Simple pipeline stage with `valid/ready` (forward-register slice) |  |  |
| 78 | \[ \] | Combinational deadlock & loop hazards in `valid/ready` |  |  |
| 79 | \[ \] | Skid Buffer (full-throughput register slice) theory — ZipCPU |  |  |
| 80 | \[ \] | Skid Buffer RTL implementation in SystemVerilog |  |  |
| 81 | \[ \] | Skid Buffer randomized backpressure testbench |  |  |
| 82 | \[ \] | AMBA AXI4-Stream spec reading: `TVALID`, `TREADY`, `TDATA`, `TLAST`, `TKEEP` |  |  |
| 83 | \[ \] | AXI4-Stream pass-through & packet-counter module |  |  |
| 84 | \[ \] | AXI4-Stream width converter (narrow-to-wide or wide-to-narrow) |  |  |
| 85 | \[ \] | AXI4-Stream packet FIFO with `TLAST` tracking |  |  |
| 86 | \[ \] | AMBA AXI4-Lite spec reading: 5 independent channels (AW, W, B, AR, R) |  |  |
| 87 | \[ \] | AXI4-Lite write channel ordering & `BRESP`/`RRESP` rules |  |  |
| 88 | \[ \] | Design AXI4-Lite register-map slave (4–8 R/W & RO CSRs) |  |  |
| 89 | \[ \] | Write AXI4-Lite BFM-style tasks (`axi_write`, `axi_read`) in TB |  |  |
| 90 | \[ \] | Test AXI4-Lite slave with AW before W, W before AW, and stalled BREADY |  |  |
| 91 | \[ \] | Connect AXI4-Lite CSRs to UART TX/RX status & control registers |  |  |
| 92 | \[ \] | AXI4-Full overview: bursts (`INCR`, `WRAP`, `FIXED`), IDs, `AWLEN`/`AWSIZE` |  |  |
| 93 | \[ \] | NotebookLM quiz on AXI4-Stream & AXI4-Lite rules (15 min) |  |  |
| 94 | \[ \] | Interface synthesis check: run Yosys on Skid Buffer & AXI4-Lite slave |  |  |
| 95 | \[ \] | Phase 2 midpoint review & Git cleanup |  |  |
| 96 | \[ \] | DSP-to-HW: fixed-point Q-format (`Qm.n`) representation & dynamic range |  |  |
| 97 | \[ \] | DSP-to-HW: bit-growth rules for addition, subtraction, multiplication |  |  |
| 98 | \[ \] | Rounding modes (truncation, round-half-up, convergent/round-to-even) |  |  |
| 99 | \[ \] | Overflow handling: wrap-around vs symmetric saturation RTL block |  |  |
| 100 | \[ \] | Python script: compare float FIR vs fixed-point quantized FIR SQNR |  |  |
| 101 | \[ \] | Direct-form FIR filter architecture vs transposed-form FIR architecture |  |  |
| 102 | \[ \] | Implement parameterized transposed-form FIR filter (symmetric coeffs optional) |  |  |
| 103 | \[ \] | Logicode P-06: FIR Filter interview problem |  |  |
| 104 | \[ \] | Wrap FIR filter in AXI4-Stream (`TVALID`/`TREADY`/`TLAST`) |  |  |
| 105 | \[ \] | Handle backpressure stalls cleanly across FIR pipeline stages |  |  |
| 106 | \[ \] | Generate golden impulse, step, and chirp test vectors in Python/NumPy |  |  |
| 107 | \[ \] | Verify AXI-Stream FIR filter bit-exact against Python golden model |  |  |
| 108 | \[ \] | Symmetric coefficient folding (halve multipliers for linear-phase FIR) |  |  |
| 109 | \[ \] | NCO / DDS theory: phase accumulator, phase truncation, spurious-free range |  |  |
| 110 | \[ \] | Implement quarter-wave or full-wave sine/cosine LUT ROM in SV |  |  |
| 111 | \[ \] | Build AXI4-Stream NCO/DDS module with tunable frequency control word |  |  |
| 112 | \[ \] | Python FFT check of NCO output spectrum (verify SFDR & tone frequency) |  |  |
| 113 | \[ \] | Add AXI4-Lite slave interface to tune NCO frequency & load FIR coeffs |  |  |
| 114 | \[ \] | CIC (Cascaded Integrator-Comb) filter architecture notes (no multipliers!) |  |  |
| 115 | \[ \] | Implement small CIC decimator (optional bit-growth pruning study) |  |  |
| 116 | \[ \] | Verify CIC decimator frequency response via Python script |  |  |
| 117 | \[ \] | DSP datapath lint & Yosys synthesis check |  |  |
| 118 | \[ \] | Draw clean block diagram & latency table for AXI-Stream FIR + NCO |  |  |
| 119 | \[ \] | Write interview cheat sheet: Fixed-point math & AXI4-Stream pitfalls |  |  |
| 120 | \[ \] | Logicode medium/hard practice session (1 problem) |  |  |
| 121 | \[ \] | Debug drill: inject a 1-bit sign/rounding bug in FIR and catch via script |  |  |
| 122 | \[ \] | Polish Phase 2 README with plots (NumPy vs RTL output) |  |  |
| 123 | \[ \] | NotebookLM quiz: SPI/UART/AXI/DSP-to-HW |  |  |
| 124 | \[ \] | Phase 2 mock interview Q&A with Antigravity |  |  |
| 125 | \[ \] | **Phase 2 Milestone Sign-Off** — push tag `phase-2-complete` |  |  |

### Phase 3: Static Timing Analysis (STA), CDC & FPGA Implementation (Sessions 126–190)

**Exit Milestone:** Verified Dual-Clock Async FIFO + AXI-Stream FIR filter implemented in AMD Vivado with clean timing closure and utilization/Fmax report.

| Session | Done | Task / Topic | Date | Notes / Commit |
| :--- | :---: | :--- | :--- | :--- |
| 126 | \[ \] | STA fundamentals: launch flop, capture flop, data path, clock path |  |  |
| 127 | \[ \] | Setup equation derivation (`T_clk >= T_cq + T_comb + T_su - T_skew`) |  |  |
| 128 | \[ \] | Hold equation derivation (`T_cq + T_comb >= T_h + T_skew`) & why clock period doesn't fix hold |  |  |
| 129 | \[ \] | Clock skew, jitter, uncertainty, and OCV (on-chip variation) intuition |  |  |
| 130 | \[ \] | Timing paths: reg-to-reg, in-to-reg, reg-to-out, in-to-out |  |  |
| 131 | \[ \] | Solved STA math practice (5 timing path calculations by hand) |  |  |
| 132 | \[ \] | Pipelining & retiming calculations to meet target `Fmax` |  |  |
| 133 | \[ \] | SDC/XDC basics: `create_clock`, `create_generated_clock` |  |  |
| 134 | \[ \] | SDC/XDC: `set_input_delay`, `set_output_delay` |  |  |
| 135 | \[ \] | SDC/XDC: `set_false_path`, `set_multicycle_path`, `set_clock_groups` |  |  |
| 136 | \[ \] | Hazards of over-constraining or misusing `set_false_path` |  |  |
| 137 | \[ \] | Reset recovery & removal timing checks |  |  |
| 138 | \[ \] | NotebookLM quiz on STA equations & XDC constraints |  |  |
| 139 | \[ \] | STA practice: read and interpret a sample negative-slack report |  |  |
| 140 | \[ \] | Phase 3 STA summary notes added to repo |  |  |
| 141 | \[ \] | CDC fundamentals: metastability, resolution window, MTBF equation |  |  |
| 142 | \[ \] | Why 2-FF synchronizer works (and what `ASYNC_REG` attribute does) |  |  |
| 143 | \[ \] | Single-bit level synchronizer RTL + TB with random phase clocks |  |  |
| 144 | \[ \] | Pulse / toggle synchronizer (fast-to-slow vs slow-to-fast edge cases) |  |  |
| 145 | \[ \] | Implement closed-loop toggle-ack pulse synchronizer |  |  |
| 146 | \[ \] | Why you must NEVER 2-FF synchronize a multi-bit binary bus directly |  |  |
| 147 | \[ \] | Reconvergent fanout & data coherence CDC bugs (sketch examples) |  |  |
| 148 | \[ \] | Reset synchronizer: asynchronous assert, synchronous deassert |  |  |
| 149 | \[ \] | Mux / handshake (req-ack) multi-bit CDC synchronizer RTL |  |  |
| 150 | \[ \] | Gray code math: binary-to-Gray, Gray-to-binary, single-bit transition property |  |  |
| 151 | \[ \] | Cummings Async FIFO paper deep read: extra MSB pointer trick |  |  |
| 152 | \[ \] | Async FIFO full-flag & empty-flag comparison in Gray domain |  |  |
| 153 | \[ \] | Logicode P-05: Asynchronous FIFO (Dual-Clock) RTL design |  |  |
| 154 | \[ \] | Async FIFO TB: fast-write/slow-read, slow-write/fast-read, bursty traffic |  |  |
| 155 | \[ \] | Async FIFO TB: reset while active & pointer wrap-around checks |  |  |
| 156 | \[ \] | Async FIFO XDC constraints (`set_max_delay -datapath_only`) |  |  |
| 157 | \[ \] | CDC sign-off checklist (what tools like SpyGlass/Questa CDC look for) |  |  |
| 158 | \[ \] | NotebookLM quiz on Cummings CDC & Async FIFO papers |  |  |
| 159 | \[ \] | Whiteboard drill: derive Async FIFO full condition from scratch |  |  |
| 160 | \[ \] | Commit documented CDC library (`sync_2ff`, `sync_pulse`, `reset_sync`, `async_fifo`) |  |  |
| 161 | \[ \] | FPGA fabric internals: LUT4/LUT6, CLB/Slice, Flip-Flops, fast carry chains |  |  |
| 162 | \[ \] | FPGA Block RAM (BRAM) vs Distributed RAM vs UltraRAM inference rules |  |  |
| 163 | \[ \] | FPGA DSP48 slice internals: pre-adder, multiplier, accumulator, pipeline regs |  |  |
| 164 | \[ \] | Clocking resources: MMCM/PLL, global buffers (`BUFG`), regional buffers |  |  |
| 165 | \[ \] | Install/open **AMD Vivado ML Standard** & create non-project TCL script |  |  |
| 166 | \[ \] | Synthesize Sync FIFO & Async FIFO in Vivado; check LUT/FF/BRAM reports |  |  |
| 167 | \[ \] | Run `report_cdc` and `report_methodology` in Vivado on Async FIFO |  |  |
| 168 | \[ \] | Synthesize AXI-Stream FIR filter in Vivado; verify DSP48 inference! |  |  |
| 169 | \[ \] | Run Vivado Implementation (Place & Route) on FIR filter; inspect WNS/TNS/WHS |  |  |
| 170 | \[ \] | Push FIR `Fmax` up by adding input/output DSP48 pipeline registers |  |  |
| 171 | \[ \] | Inspect critical path schematic in Vivado after P&R |  |  |
| 172 | \[ \] | Learn Vivado `report_utilization -hierarchical` & power estimation basics |  |  |
| 173 | \[ \] | Compare Yosys (ASIC-ish gates) vs Vivado (LUT/DSP48) results for FIR |  |  |
| 174 | \[ \] | Connect NCO -> FIR -> Async FIFO in Vivado top-level wrapper |  |  |
| 175 | \[ \] | Write complete `.xdc` constraints for dual-clock NCO-FIR-FIFO system |  |  |
| 176 | \[ \] | Run Vivado P&R & achieve positive WNS and WHS slack |  |  |
| 177 | \[ \] | Check `report_clock_interaction` & resolve any unsafe crossings |  |  |
| 178 | \[ \] | Defense FPGA awareness: DO-254 concepts, SEU/TMR basics, repeatability |  |  |
| 179 | \[ \] | Logicode CDC/FIFO/timing review problem |  |  |
| 180 | \[ \] | Optional: research budget FPGA dev board if you want hardware labs |  |  |
| 181 | \[ \] | Document Vivado Fmax/LUT/FF/DSP48/BRAM tables in repo README |  |  |
| 182 | \[ \] | Capture 2–3 clean screenshots of timing & schematic views for portfolio |  |  |
| 183 | \[ \] | TCL basics: automate Vivado batch synth + impl from CLI |  |  |
| 184 | \[ \] | Python script: parse Vivado utilization/timing summary reports |  |  |
| 185 | \[ \] | STA/CDC interview drill: 10 rapid-fire questions with Antigravity |  |  |
| 186 | \[ \] | Fix any remaining Phase 3 warnings or weak spots |  |  |
| 187 | \[ \] | NotebookLM Audio Overview review of STA + CDC concepts |  |  |
| 188 | \[ \] | Phase 3 mock interview (FPGA Design Engineer style) |  |  |
| 189 | \[ \] | Tag portfolio snapshot for Year 1 FPGA/DSP roles |  |  |
| 190 | \[ \] | **Phase 3 Milestone Sign-Off** — push tag `phase-3-complete` |  |  |

### Phase 4: Verification Foundations & Job-Ready Gate 1 (Sessions 191–250)

**Exit Milestone:** OOP SystemVerilog testbench, SVA assertion suite, functional coverage, cocotb+NumPy verification of FIR, and polished portfolio (**Start applying internally / defense FPGA / DSP-on-FPGA / DV roles here!**).

| Session | Done | Task / Topic | Date | Notes / Commit |
| :--- | :---: | :--- | :--- | :--- |
| 191 | \[ \] | Verification mindset (*The Art of Verification* Lesson 1): spec to scenarios |  |  |
| 192 | \[ \] | Writing a verification plan (features, corner cases, pass/fail criteria) |  |  |
| 193 | \[ \] | SV data structures for TB: dynamic arrays, queues, associative arrays |  |  |
| 194 | \[ \] | SV OOP: classes, constructors, handles, shallow vs deep copy |  |  |
| 195 | \[ \] | SV OOP: inheritance, `virtual` methods, polymorphism |  |  |
| 196 | \[ \] | SV `virtual interface` & clocking blocks (`cb`, skew, race-free driving) |  |  |
| 197 | \[ \] | SV constrained-random: `rand`, `randc`, `constraint`, `inside`, `dist` |  |  |
| 198 | \[ \] | Constraint debugging: `solve...before`, soft constraints, inline `with` |  |  |
| 199 | \[ \] | SV IPC: `mailbox`, `semaphore`, `event` & `fork...join / join_any / join_none` |  |  |
| 200 | \[ \] | Layered SV TB architecture: Generator, Driver, Monitor, Scoreboard, Env |  |  |
| 201 | \[ \] | Run *Art of Verification* Lesson 2 demo on EDA Playground (`+BUG=n`) |  |  |
| 202 | \[ \] | Build transaction class & generator for Sync FIFO |  |  |
| 203 | \[ \] | Build Driver & Monitor for Sync FIFO using virtual interface |  |  |
| 204 | \[ \] | Build Scoreboard & Env for Sync FIFO |  |  |
| 205 | \[ \] | Plant 3 subtle bugs in Sync FIFO; confirm your OOP TB catches all 3 |  |  |
| 206 | \[ \] | SVA basics: immediate vs concurrent assertions, sampling regions |  |  |
| 207 | \[ \] | SVA operators: \` | \->`, ` | =>`, `##\[m:n\]`, `\$past`, `\$rose`, `\$fell`, `\$stable\` |
| 208 | \[ \] | SVA vacuous pass trap & how to write meaningful `cover property` |  |  |
| 209 | \[ \] | Write SVA checker module for FIFO (no overflow, no underflow, reset) |  |  |
| 210 | \[ \] | Write SVA checker module for AXI4-Stream (`TVALID`/`TDATA` stability under stall) |  |  |
| 211 | \[ \] | Write SVA checker for Round-Robin Arbiter (one-hot grant, fairness) |  |  |
| 212 | \[ \] | Functional coverage: `covergroup`, `coverpoint`, bins, `illegal_bins` |  |  |
| 213 | \[ \] | Cross coverage & exclusion rules |  |  |
| 214 | \[ \] | Code coverage concepts: line, branch, toggle, FSM, condition |  |  |
| 215 | \[ \] | Add covergroup to Sync FIFO TB; reach 100% functional coverage |  |  |
| 216 | \[ \] | Run *Art of Verification* Lessons 3–4 on EDA Playground |  |  |
| 217 | \[ \] | Debug drill: why is coverage 100% yet a bug escaped? |  |  |
| 218 | \[ \] | NotebookLM quiz: SV OOP, randomization, SVA, coverage |  |  |
| 219 | \[ \] | SV verification interview Q&A practice |  |  |
| 220 | \[ \] | Commit complete OOP SV + SVA + Coverage FIFO TB |  |  |
| 221 | \[ \] | `cocotb` architecture: Python coroutines driving Verilator/Icarus |  |  |
| 222 | \[ \] | First `cocotb` testbench for Sync FIFO with randomized ops |  |  |
| 223 | \[ \] | `cocotb` AXI4-Stream driver/monitor setup |  |  |
| 224 | \[ \] | Connect `cocotb` testbench to your AXI-Stream FIR filter |  |  |
| 225 | \[ \] | Bit-exact cycle-accurate comparison vs NumPy/SciPy golden model in `cocotb` |  |  |
| 226 | \[ \] | Add randomized `TVALID`/`TREADY` bubble/stall stress tests in `cocotb` |  |  |
| 227 | \[ \] | Run `cocotb` regression across 10 random seeds via `pytest` |  |  |
| 228 | \[ \] | `cocotb` testbench for Dual-Clock Async FIFO |  |  |
| 229 | \[ \] | Python CI basics: optional GitHub Actions workflow to lint RTL with Verilator |  |  |
| 230 | \[ \] | Write verification plan PDF/Markdown for your FIR + Async FIFO |  |  |
| 231 | \[ \] | **Resume Refresh #1:** Quantify DSP-to-FPGA results (LUT/DSP48/Fmax/coverage) |  |  |
| 232 | \[ \] | Polish GitHub top-level `README.md` with project showcase & diagrams |  |  |
| 233 | \[ \] | Research internal defense FPGA / DSP-on-FPGA / DV job descriptions |  |  |
| 234 | \[ \] | Map your current repo skills directly against 3 real job postings |  |  |
| 235 | \[ \] | Logicode review sprint: 2 medium/hard problems |  |  |
| 236 | \[ \] | Whiteboard practice: sketch AXI-Stream FIR + CDC boundary |  |  |
| 237 | \[ \] | Whiteboard practice: explain SVA vs testbench checker trade-offs |  |  |
| 238 | \[ \] | Mock interview #1 (60 min): Defense FPGA / DSP-on-FPGA role |  |  |
| 239 | \[ \] | Address top 2 gaps surfaced in Mock Interview #1 |  |  |
| 240 | \[ \] | Review Phase 4 weak spots in NotebookLM |  |  |
| 241 | \[ \] | Update LinkedIn / internal resume with GitHub portfolio link |  |  |
| 242 | \[ \] | Draft 1-minute pitch: "Why I'm pivoting from DSP algorithms to FPGA/ASIC" |  |  |
| 243 | \[ \] | Practice explaining one subtle bug you found & fixed in waveforms |  |  |
| 244 | \[ \] | Practice explaining setup/hold & metastability clearly without jargon |  |  |
| 245 | \[ \] | Optional: apply to 2–3 stretch/internal FPGA or DV roles to calibrate |  |  |
| 246 | \[ \] | Clean up Year 1 repo tags & archive scratch files |  |  |
| 247 | \[ \] | Set Year 2 Capstone preference (FPGA/DSP, ASIC RTL, or UVM) |  |  |
| 248 | \[ \] | Quick Year 1 retrospective in `progress.md` |  |  |
| 249 | \[ \] | Download Phase 5 specs (RISC-V RV32I + Harris & Harris) into NotebookLM |  |  |
| 250 | \[ \] | **Job-Ready Gate 1 Sign-Off** — push tag `year-1-complete` |  |  |

### Phase 5: Computer Architecture & RISC-V (Sessions 251–315)

**Exit Milestone:** Working 5-stage pipelined RV32I core with hazard forwarding/stalling running a cross-compiled bare-metal C program in Verilator.

| Session | Done | Task / Topic | Date | Notes / Commit |
| :--- | :---: | :--- | :--- | :--- |
| 251 | \[ \] | Computer architecture overview: ISA vs microarchitecture, CPI equation |  |  |
| 252 | \[ \] | RISC-V RV32I registers, calling convention, memory map |  |  |
| 253 | \[ \] | RV32I instruction formats: R, I, S, B, U, J + immediate decoding |  |  |
| 254 | \[ \] | Hand-assemble 10 RV32I instructions (add, lw, sw, beq, jal) |  |  |
| 255 | \[ \] | Explore single-cycle vs pipelined execution in **Ripes** |  |  |
| 256 | \[ \] | Design RV32I ALU + branch comparator |  |  |
| 257 | \[ \] | Design 32x32 Register File (`x0` hardwired to 0) |  |  |
| 258 | \[ \] | Design Immediate Generator (`imm_gen`) |  |  |
| 259 | \[ \] | Design RV32I Control Unit / Decoder |  |  |
| 260 | \[ \] | Integrate Single-Cycle RV32I datapath (IMEM + DMEM) |  |  |
| 261 | \[ \] | Simulate arithmetic & memory program on Single-Cycle core |  |  |
| 262 | \[ \] | Simulate loop with branches & `jal`/`jalr` on Single-Cycle core |  |  |
| 263 | \[ \] | Debug Single-Cycle core mismatches via waveform |  |  |
| 264 | \[ \] | Yosys synthesis of Single-Cycle core: identify critical path |  |  |
| 265 | \[ \] | Single-Cycle checkpoint commit & README diagram |  |  |
| 266 | \[ \] | Pipelining theory: classic 5-stage (IF, ID, EX, MEM, WB) |  |  |
| 267 | \[ \] | Structural, data, and control hazards overview |  |  |
| 268 | \[ \] | Insert pipeline registers (`IF/ID`, `ID/EX`, `EX/MEM`, `MEM/WB`) |  |  |
| 269 | \[ \] | Test pipelined core with manual `nop` padding (no hazard unit yet) |  |  |
| 270 | \[ \] | Data hazard forwarding equations (EX-to-EX, MEM-to-EX) |  |  |
| 271 | \[ \] | Implement Forwarding Unit & bypass muxes |  |  |
| 272 | \[ \] | Verify RAW hazards resolved with forwarding |  |  |
| 273 | \[ \] | Load-use hazard detection (stall PC + IF/ID, flush ID/EX) |  |  |
| 274 | \[ \] | Implement Hazard Detection Unit |  |  |
| 275 | \[ \] | Verify load-use stall waveforms cycle by cycle |  |  |
| 276 | \[ \] | Control hazards: branch resolution in EX stage + pipeline flush |  |  |
| 277 | \[ \] | Static branch prediction (predict not-taken) vs 2-bit saturating counter |  |  |
| 278 | \[ \] | Verify branch taken/not-taken + `jal`/`jalr` flush behavior |  |  |
| 279 | \[ \] | Edge case: simultaneous forwarding + branch + stall |  |  |
| 280 | \[ \] | Pipelined RV32I checkpoint & IPC calculation |  |  |
| 281 | \[ \] | Install `riscv64-unknown-elf-gcc` (or `gcc-riscv64-linux-gnu`) in WSL2 |  |  |
| 282 | \[ \] | Write minimal bare-metal C program (array sum / Fibonacci) + linker script |  |  |
| 283 | \[ \] | Compile C → ELF → `.hex` and run on your RV32I core! |  |  |
| 284 | \[ \] | Verify final memory/register values match expected C output |  |  |
| 285 | \[ \] | Add memory-mapped peripheral (e.g., UART TX or simple output reg) |  |  |
| 286 | \[ \] | Memory hierarchy basics: locality, AMAT formula |  |  |
| 287 | \[ \] | Direct-mapped vs N-way set-associative cache geometry |  |  |
| 288 | \[ \] | Tag/Index/Offset math practice (5 cache problems by hand) |  |  |
| 289 | \[ \] | Write-through vs write-back, write-allocate vs no-write-allocate |  |  |
| 290 | \[ \] | Implement small direct-mapped instruction cache (or cache simulator in Python) |  |  |
| 291 | \[ \] | Cache miss handling & stall integration notes |  |  |
| 292 | \[ \] | Virtual memory & TLB concepts (page tables, page faults) |  |  |
| 293 | \[ \] | Superscalar, out-of-order (Tomasulo/ROB), and scoreboarding high-level overview |  |  |
| 294 | \[ \] | Cache coherence overview (MESI protocol basics) |  |  |
| 295 | \[ \] | Memory ordering & atomic instructions intuition |  |  |
| 296 | \[ \] | Synthesize 5-stage RV32I in Yosys & compare `Fmax`/area vs single-cycle |  |  |
| 297 | \[ \] | Synthesize 5-stage RV32I in Vivado & record LUT/FF/Fmax |  |  |
| 298 | \[ \] | Write SVA properties for RV32I (`x0 == 0`, valid PC alignment) |  |  |
| 299 | \[ \] | Run `cocotb` regression running 3 small RV32I test programs |  |  |
| 300 | \[ \] | Document RV32I pipeline diagram, CPI, and forwarding table |  |  |
| 301 | \[ \] | NotebookLM quiz: hazards, forwarding, caches, virtual memory |  |  |
| 302 | \[ \] | Comp-arch interview drill: calculate CPI with branch/cache penalties |  |  |
| 303 | \[ \] | Comp-arch interview drill: explain forwarding vs stalling trade-off |  |  |
| 304 | \[ \] | C-to-hardware reflection: how C loops map to RV32I assembly |  |  |
| 305 | \[ \] | Optional stretch: add simple CSR or cycle counter (`mcycle`) |  |  |
| 306 | \[ \] | Review & clean RV32I code with `verilator --lint-only -Wall` |  |  |
| 307 | \[ \] | Logicode review sprint (1 medium/hard problem) |  |  |
| 308 | \[ \] | Update top-level portfolio README with RV32I results |  |  |
| 309 | \[ \] | Check weak spots in `PROGRESS.md` |  |  |
| 310 | \[ \] | Phase 5 mock interview Q&A (ASIC RTL / Comp Arch focus) |  |  |
| 311 | \[ \] | Verify OpenLane/Docker disk space & pull Phase 6 docs |  |  |
| 312 | \[ \] | Quick review: ASIC vs FPGA architectural differences |  |  |
| 313 | \[ \] | Sketch how AXI4-Lite connects RV32I to your FIR/NCO peripheral |  |  |
| 314 | \[ \] | Phase 5 wrap-up & retrospective notes |  |  |
| 315 | \[ \] | **Phase 5 Milestone Sign-Off** — push tag `phase-5-complete` |  |  |

### Phase 6: VLSI Fundamentals, CMOS & RTL-to-GDSII (Sessions 316–380)

**Exit Milestone:** Solid CMOS/delay/power intuition + one real RTL block pushed all the way through **OpenLane/Sky130** to a clean GDSII layout inspected in KLayout/Magic.

| Session | Done | Task / Topic | Date | Notes / Commit |
| :--- | :---: | :--- | :--- | :--- |
| 316 | \[ \] | MOSFET basics: NMOS/PMOS switches, `V_th`, pull-up/pull-down networks |  |  |
| 317 | \[ \] | CMOS inverter: VTC, switching threshold, noise margins |  |  |
| 318 | \[ \] | CMOS gate construction: NAND, NOR, AOI/OAI transistor sizing |  |  |
| 319 | \[ \] | Why NAND is faster/smaller than NOR in CMOS (electron vs hole mobility) |  |  |
| 320 | \[ \] | Pass transistors & transmission gates (muxes & latches) |  |  |
| 321 | \[ \] | RC delay model & Elmore delay basics |  |  |
| 322 | \[ \] | Logical effort overview: path effort, optimal stage count |  |  |
| 323 | \[ \] | Dynamic power (`P = α C V² f`), short-circuit power, static leakage |  |  |
| 324 | \[ \] | Low-power techniques: clock gating, power gating, multi-Vt, DVFS |  |  |
| 325 | \[ \] | Interconnect parasitics: wire resistance, coupling capacitance, repeater insertion |  |  |
| 326 | \[ \] | Setup/hold revisited at transistor level (latch/flop internal paths) |  |  |
| 327 | \[ \] | Electromigration, IR drop, and antenna effect high-level overview |  |  |
| 328 | \[ \] | NotebookLM quiz on CMOS, delay, and power equations |  |  |
| 329 | \[ \] | ASIC standard cell libraries: what `.lib` (Liberty), `.lef`, `.gds` contain |  |  |
| 330 | \[ \] | PVT corners (Process, Voltage, Temperature) & worst-case sign-off |  |  |
| 331 | \[ \] | Multi-corner multi-mode (MCMM) STA intuition |  |  |
| 332 | \[ \] | ASIC RTL-to-GDSII flow map (RTL → Synth → Floorplan → P&R → Sign-off) |  |  |
| 333 | \[ \] | DFT basics: scan chains, ATPG, BIST, why testability matters |  |  |
| 334 | \[ \] | Logic equivalence checking (LEC) & post-synthesis gate-level sim |  |  |
| 335 | \[ \] | Set up Docker + **OpenLane** (or OpenLane 2) with **Sky130 PDK** in WSL2 |  |  |
| 336 | \[ \] | Install **KLayout** or **Magic** to inspect GDSII files |  |  |
| 337 | \[ \] | Run OpenLane smoke-test design (e.g., `spm` or simple counter) |  |  |
| 338 | \[ \] | Inspect OpenLane directory structure, configs (`config.json`), & reports |  |  |
| 339 | \[ \] | Stage 1 deep dive: **Yosys** synthesis & ABC mapping to Sky130 cells |  |  |
| 340 | \[ \] | Stage 2 deep dive: **Floorplanning**, core utilization, aspect ratio, power grid |  |  |
| 341 | \[ \] | Stage 3 deep dive: **Placement** (global & detailed), cell density, congestion |  |  |
| 342 | \[ \] | Stage 4 deep dive: **Clock Tree Synthesis (CTS)**, skew, insertion delay |  |  |
| 343 | \[ \] | Stage 5 deep dive: **Routing** (global & detailed), metal layers, vias |  |  |
| 344 | \[ \] | Stage 6 deep dive: **DRC** (Design Rule Check) & **LVS** (Layout vs Schematic) |  |  |
| 345 | \[ \] | Stage 7 deep dive: **OpenSTA** post-route timing & parasitic extraction (SPEF) |  |  |
| 346 | \[ \] | Prepare your Pipelined MAC (or FIR) RTL & SDC for OpenLane |  |  |
| 347 | \[ \] | Run OpenLane end-to-end on your Pipelined MAC |  |  |
| 348 | \[ \] | Inspect final GDSII layout of your MAC in KLayout/Magic |  |  |
| 349 | \[ \] | Analyze OpenSTA setup/hold slack, area, wirelength, and power report |  |  |
| 350 | \[ \] | Experiment: tighten clock period constraint → re-run → observe slack/area |  |  |
| 351 | \[ \] | Experiment: lower core utilization → observe routing congestion change |  |  |
| 352 | \[ \] | Compare ASIC Sky130 area/power/Fmax vs Vivado FPGA report for same RTL |  |  |
| 353 | \[ \] | Screenshot your GDSII layout & clock tree for portfolio README |  |  |
| 354 | \[ \] | Check DRC/LVS clean status & log final metrics |  |  |
| 355 | \[ \] | Optional: inspect TinyTapeout flow/requirements (real silicon concept!) |  |  |
| 356 | \[ \] | CMOS/VLSI interview drill: inverter sizing & dynamic power math |  |  |
| 357 | \[ \] | Backend interview drill: fixing setup vs hold violations post-P&R |  |  |
| 358 | \[ \] | Backend interview drill: CTS skew, useful skew, clock gating cells |  |  |
| 359 | \[ \] | ASIC synthesis pitfalls: comb loops, unreset flops, multi-driven nets |  |  |
| 360 | \[ \] | NotebookLM quiz: OpenLane stages, PVT corners, DRC/LVS, DFT |  |  |
| 361 | \[ \] | Write short engineering summary: "What changed when my RTL hit Sky130" |  |  |
| 362 | \[ \] | Push OpenLane config, SDC, summary reports, and GDS screenshot to Git |  |  |
| 363 | \[ \] | Phase 6 Logicode practice (2 problems) |  |  |
| 364 | \[ \] | Review weak spots across Phases 1–6 |  |  |
| 365 | \[ \] | Phase 6 mock interview Q&A (VLSI / ASIC front-end) |  |  |
| 366 | \[ \] | Upload Phase 7 docs (ChipVerify UVM + *Art of Verification* 5–8) to NotebookLM |  |  |
| 367 | \[ \] | Set up reusable EDA Playground UVM 1.2 template |  |  |
| 368 | \[ \] | Review SV OOP/virtual interfaces before starting UVM |  |  |
| 369 | \[ \] | Review SV randomization & TLM basics |  |  |
| 370 | \[ \] | Refresh Python scripting for regression summaries |  |  |
| 371 | \[ \] | Buffer/catch-up session for any OpenLane debugging |  |  |
| 372 | \[ \] | Buffer/catch-up session for CMOS/STA weak spots |  |  |
| 373 | \[ \] | Buffer/catch-up session for RV32I or FIR cleanup |  |  |
| 374 | \[ \] | Organize `docs/` folder in Git repo with clean index |  |  |
| 375 | \[ \] | Sketch target UVM testbench block diagram for Phase 7 |  |  |
| 376 | \[ \] | Define DUT + planted bugs list for Phase 7 UVM env |  |  |
| 377 | \[ \] | Define Phase 7 verification plan (features, sequences, covergroups) |  |  |
| 378 | \[ \] | Re-read favorite Sunburst paper section for retention |  |  |
| 379 | \[ \] | Phase 6 retrospective in `PROGRESS.md` |  |  |
| 380 | \[ \] | **Phase 6 Milestone Sign-Off** — push tag `phase-6-complete` |  |  |

### Phase 7: Full UVM & Formal Verification (Sessions 381–445)

**Exit Milestone:** Complete UVM 1.2 verification environment (sequences, scoreboard, coverage, factory overrides, RAL basics) running on EDA Playground + formal verification proofs via SymbiYosys.

| Session | Done | Task / Topic | Date | Notes / Commit |
| :--- | :---: | :--- | :--- | :--- |
| 381 | \[ \] | Why UVM exists: reusability, separation of concerns, standard phasing |  |  |
| 382 | \[ \] | `uvm_object` vs `uvm_component` & UVM hierarchy tree |  |  |
| 383 | \[ \] | UVM Factory: registration macros & `type_id::create()` |  |  |
| 384 | \[ \] | Factory overrides: `set_type_override` vs `set_inst_override` |  |  |
| 385 | \[ \] | UVM Phases: build (top-down), connect (bottom-up), run (parallel), report |  |  |
| 386 | \[ \] | Objections (`raise_objection` / `drop_objection`) & simulation shutdown |  |  |
| 387 | \[ \] | `uvm_config_db` (`set`/`get` scoping rules & common wildcard mistakes) |  |  |
| 388 | \[ \] | UVM reporting macros (`uvm_info`, `uvm_warning`, `uvm_error`, verbosity) |  |  |
| 389 | \[ \] | Run *Art of Verification* Lesson 5 (UVM demo) on EDA Playground |  |  |
| 390 | \[ \] | Build `uvm_sequence_item` for your target DUT (e.g., AXI4-Lite or FIFO) |  |  |
| 391 | \[ \] | Build basic `uvm_sequence` & `uvm_sequencer` |  |  |
| 392 | \[ \] | Build `uvm_driver` (`seq_item_port.get_next_item` / `item_done`) |  |  |
| 393 | \[ \] | Build `uvm_monitor` with `uvm_analysis_port` |  |  |
| 394 | \[ \] | Build `uvm_agent` (active vs passive mode) |  |  |
| 395 | \[ \] | TLM basics: `analysis_port`, `analysis_export`, `uvm_tlm_analysis_fifo` |  |  |
| 396 | \[ \] | Build `uvm_scoreboard` connected to monitor analysis port |  |  |
| 397 | \[ \] | Build `uvm_subscriber` for functional coverage collection |  |  |
| 398 | \[ \] | Assemble `uvm_env` & `uvm_test`, wire everything cleanly |  |  |
| 399 | \[ \] | Run *Art of Verification* Lesson 6 on EDA Playground |  |  |
| 400 | \[ \] | First green UVM test running end-to-end! Commit code + log |  |  |
| 401 | \[ \] | Sequence library: directed, back-to-back, random, error-injection sequences |  |  |
| 402 | \[ \] | Virtual sequences & virtual sequencer (coordinating multiple agents) |  |  |
| 403 | \[ \] | Sequence locking/grabbing & arbitration basics |  |  |
| 404 | \[ \] | Factory override lab: inject error transaction without editing env |  |  |
| 405 | \[ \] | Callbacks vs Factory overrides (when to use each) |  |  |
| 406 | \[ \] | Run *Art of Verification* Lesson 7 on EDA Playground |  |  |
| 407 | \[ \] | Plant Bug #1 in DUT & catch with UVM scoreboard |  |  |
| 408 | \[ \] | Plant Bug #2 (subtle corner case) & catch with UVM sequence + SVA |  |  |
| 409 | \[ \] | Plant Bug #3 & document bug-catch matrix in README |  |  |
| 410 | \[ \] | UVM Register Abstraction Layer (RAL) concepts: reg model, adapter, predictor |  |  |
| 411 | \[ \] | Frontdoor vs backdoor register access |  |  |
| 412 | \[ \] | Sketch/implement minimal RAL model for AXI4-Lite CSRs |  |  |
| 413 | \[ \] | Built-in UVM reg sequences (`uvm_reg_hw_reset_seq`, `uvm_reg_bit_bash_seq`) |  |  |
| 414 | \[ \] | Scoreboard architecture patterns: in-order vs out-of-order checking |  |  |
| 415 | \[ \] | UVM command-line arguments (`+UVM_TESTNAME`, `+UVM_VERBOSITY`, seeds) |  |  |
| 416 | \[ \] | NotebookLM quiz: UVM phases, factory, TLM, `config_db`, RAL |  |  |
| 417 | \[ \] | UVM debugging drill: trace a hang (missing `drop_objection` / `item_done`) |  |  |
| 418 | \[ \] | UVM interview rapid-fire Q&A (15 questions with Antigravity DV Coach) |  |  |
| 419 | \[ \] | Clean up UVM directory & verify reproducibility on EDA Playground |  |  |
| 420 | \[ \] | Commit full UVM environment README & architecture diagram |  |  |
| 421 | \[ \] | Formal verification fundamentals: BMC vs k-induction vs cover |  |  |
| 422 | \[ \] | ZipCPU formal reading: `assume` vs `assert` vs `cover` (avoid over-constraining!) |  |  |
| 423 | \[ \] | Install/test **SymbiYosys** (`sby`) in WSL2 (or run *Art of Verification* Lesson 8) |  |  |
| 424 | \[ \] | Write formal properties for Round-Robin Arbiter & run BMC |  |  |
| 425 | \[ \] | Write formal properties for Skid Buffer (valid/ready protocol proof) |  |  |
| 426 | \[ \] | Write formal properties for Sync FIFO (overflow/underflow/data integrity) |  |  |
| 427 | \[ \] | Intentionally break FIFO pointer & inspect formal counterexample waveform |  |  |
| 428 | \[ \] | Formal verification of a 2-FF or pulse CDC assumption check |  |  |
| 429 | \[ \] | Compare simulation vs formal vs emulation/prototyping trade-offs |  |  |
| 430 | \[ \] | Regression automation: Python runner driving multi-seed Verilator/cocotb sims |  |  |
| 431 | \[ \] | Add log parser, pass/fail summary table, & seed replay command to script |  |  |
| 432 | \[ \] | Coverage closure mindset: analyzing uncovered bins & writing targeted tests |  |  |
| 433 | \[ \] | Debug methodology: binary search, waveform slicing, transaction logging |  |  |
| 434 | \[ \] | DV metrics for interviews: bug rate, coverage closure, regression runtime |  |  |
| 435 | \[ \] | Run *Art of Verification* Lesson 8 + verify all demos reviewed |  |  |
| 436 | \[ \] | Logicode practice sprint (2 hard RTL problems) |  |  |
| 437 | \[ \] | Phase 7 mock interview (Design Verification / UVM Engineer style) |  |  |
| 438 | \[ \] | Patch top 2 gaps from DV mock interview |  |  |
| 439 | \[ \] | Review CDC + SVA + UVM interactions |  |  |
| 440 | \[ \] | Update portfolio README with UVM & Formal highlights |  |  |
| 441 | \[ \] | Finalize **Capstone Track** choice for Phase 8 |  |  |
| 442 | \[ \] | Write 1-page Capstone Spec (interfaces, clock domains, metrics, sign-off) |  |  |
| 443 | \[ \] | Set up Capstone subfolder `capstone/` in Git repo |  |  |
| 444 | \[ \] | Phase 7 retrospective in `PROGRESS.md` |  |  |
| 445 | \[ \] | **Phase 7 Milestone Sign-Off** — push tag `phase-7-complete` |  |  |

### Phase 8: Year 2 Specialization, Capstone & Job-Ready Gate 2 (Sessions 446–500)

**Capstone Options (pick ONE):**

* **FPGA / Defense DSP Track:** Full **Digital Down Converter (DDC)** (NCO → CIC → FIR → Async FIFO → AXI4-Stream) closed at high `Fmax` in Vivado with `cocotb` + NumPy verification.
* **ASIC RTL Track:** **AXI4-Lite + RV32I SoC** (CPU + CSR + FIR/peripheral) pushed through OpenLane/Sky130 to clean GDSII with area/timing/power report.
* **DV / UVM Track:** **Full UVM 1.2 environment** for an AXI4-Lite + Async FIFO subsystem with verification plan, RAL, coverage report, planted-bug regression matrix, and SVA assertions.

| Session | Done | Task / Topic | Date | Notes / Commit |
| :--- | :---: | :--- | :--- | :--- |
| 446 | \[ \] | Capstone: finalize block diagram, register map, & clock/reset architecture |  |  |
| 447 | \[ \] | Capstone: define quantitative target metrics (Fmax, latency, area, coverage) |  |  |
| 448 | \[ \] | Capstone build sprint — Day 1 (core RTL or UVM skeleton) |  |  |
| 449 | \[ \] | Capstone build sprint — Day 2 |  |  |
| 450 | \[ \] | Capstone build sprint — Day 3 |  |  |
| 451 | \[ \] | Capstone build sprint — Day 4 |  |  |
| 452 | \[ \] | Capstone build sprint — Day 5 |  |  |
| 453 | \[ \] | Capstone build sprint — Day 6 (integrate interfaces/CSRs) |  |  |
| 454 | \[ \] | Capstone build sprint — Day 7 |  |  |
| 455 | \[ \] | Capstone build sprint — Day 8 |  |  |
| 456 | \[ \] | Capstone build sprint — Day 9 (verification / SVA / golden model) |  |  |
| 457 | \[ \] | Capstone build sprint — Day 10 |  |  |
| 458 | \[ \] | Capstone build sprint — Day 11 |  |  |
| 459 | \[ \] | Capstone build sprint — Day 12 (corner cases & stress tests) |  |  |
| 460 | \[ \] | Capstone build sprint — Day 13 |  |  |
| 461 | \[ \] | Capstone build sprint — Day 14 (debug & close failures) |  |  |
| 462 | \[ \] | Capstone build sprint — Day 15 (synthesis / Vivado / OpenLane run) |  |  |
| 463 | \[ \] | Capstone build sprint — Day 16 (timing closure / PPA tuning) |  |  |
| 464 | \[ \] | Capstone build sprint — Day 17 |  |  |
| 465 | \[ \] | Capstone build sprint — Day 18 (coverage / DRC / CDC sign-off) |  |  |
| 466 | \[ \] | Capstone build sprint — Day 19 (clean code, lint, comments) |  |  |
| 467 | \[ \] | Capstone build sprint — Day 20 (regression & reproducible Makefile) |  |  |
| 468 | \[ \] | Capstone docs: block diagram, timing/waveform screenshots, results table |  |  |
| 469 | \[ \] | Capstone docs: write "Design Trade-Offs & Bugs Solved" post-mortem |  |  |
| 470 | \[ \] | Capstone tag `capstone-v1.0` & top-level GitHub showcase update |  |  |
| 471 | \[ \] | **Resume Refresh #2:** Tailor 2 versions (FPGA/RTL vs DV/ASIC) with real numbers |  |  |
| 472 | \[ \] | LinkedIn profile & project links polish |  |  |
| 473 | \[ \] | Interview prep: Logicode timed whiteboard drill #1 (FSM + Arbiter) |  |  |
| 474 | \[ \] | Interview prep: Logicode timed whiteboard drill #2 (Sync/Async FIFO) |  |  |
| 475 | \[ \] | Interview prep: Logicode timed whiteboard drill #3 (FIR / MAC / Pipeline) |  |  |
| 476 | \[ \] | Interview prep: CDC & metastability whiteboard walkthrough |  |  |
| 477 | \[ \] | Interview prep: STA setup/hold/skew calculation drill |  |  |
| 478 | \[ \] | Interview prep: AXI4-Stream / AXI4-Lite timing diagram drill |  |  |
| 479 | \[ \] | Interview prep: SV OOP, SVA, coverage, and UVM deep-dive drill |  |  |
| 480 | \[ \] | Interview prep: Comp Arch (hazards, caches, virtual memory) drill |  |  |
| 481 | \[ \] | Interview prep: CMOS delay/power & RTL-to-GDSII basics drill |  |  |
| 482 | \[ \] | Interview prep: C/Python/Linux scripting coding question |  |  |
| 483 | \[ \] | Behavioral prep: craft 4 STAR stories (DSP pivot, hard bug, trade-off, ownership) |  |  |
| 484 | \[ \] | Mock Interview #2 (Technical Screen — 45 min with Antigravity) |  |  |
| 485 | \[ \] | Review & fix gaps from Mock Interview #2 |  |  |
| 486 | \[ \] | Mock Interview #3 (System Design — design an AXI DSP/DMA block on whiteboard) |  |  |
| 487 | \[ \] | Review & fix gaps from Mock Interview #3 |  |  |
| 488 | \[ \] | Build target company list (defense primes, semiconductor, startups, HFT) |  |  |
| 489 | \[ \] | Map each role's JD keywords against your capstone & Phase 1–7 repos |  |  |
| 490 | \[ \] | Prepare 5 smart questions to ask hiring managers/staff engineers |  |  |
| 491 | \[ \] | Final walkthrough of your GitHub repo from a recruiter/engineer perspective |  |  |
| 492 | \[ \] | Submit first wave of targeted applications / referrals |  |  |
| 493 | \[ \] | Keep skills sharp: 1 quick Logicode or NotebookLM quiz |  |  |
| 494 | \[ \] | Keep skills sharp: review one saved weak spot |  |  |
| 495 | \[ \] | Keep skills sharp: review Capstone metrics cold (no notes!) |  |  |
| 496 | \[ \] | Practice 2-minute Capstone walkthrough out loud |  |  |
| 497 | \[ \] | Practice explaining one RTL-to-GDSII or Vivado timing fix out loud |  |  |
| 498 | \[ \] | Final portfolio & tracker audit |  |  |
| 499 | \[ \] | Final 2-year retrospective & next-career-goal notes |  |  |
| 500 | \[ \] | **Job-Ready Gate 2 Complete!** Push tag `year-2-complete` |  |  |

## Session Log Template (Append as Needed)

Copy this block for deeper debugging sessions or breakthroughs:

```markdown
### Session ___ | Date: ____-__-__ | Duration: ___ min
- **Focus / Mentor Used:** (NotebookLM / RTL Coach / DV Coach / DSP-Timing Coach)
- **What I Built / Studied:**
- **Bug or Concept That Clicked:**
- **Next Session Note / Open Question:**
```