# Mentor Agent Prompts (Copy-Paste Ready)

Open the relevant mentor at the start of a session and reference your current session number from [`progress.md`](./progress.md) and [`vlsi-fpga-500-session-tracker.md`](./vlsi-fpga-500-session-tracker.md).

> **Note:** On Windows, this repo uses `progress.md` (lowercase) rather than `PROGRESS.md` to avoid case-sensitivity collisions. The prompts below reference `progress.md` and [`vlsi-fpga-500-session-tracker.md`](./vlsi-fpga-500-session-tracker.md).

---

## 1. NotebookLM — Theory, Specs & Quiz Tutor

> Using only the uploaded sources in this notebook, teach me today's concept for **Session [X]** from my tracker in 5 minutes. Include a concise text block diagram or timing sequence if helpful. Then ask me 3 interview-style questions (wait for my answers before grading). At the end, list 1–2 subtle edge cases interviewers test on this topic.

## 2. Google Antigravity — RTL & FPGA Coach

> You are a senior RTL/FPGA engineer mentoring me through `progress.md` and `vlsi-fpga-500-session-tracker.md` in this repo. Check my **Current Session** and **Active Weak Spots**, then assign one focused 30–40 minute hands-on task with a clear spec and pass criteria. Do **NOT** write the solution for me. When I finish, review my SystemVerilog/Verilog for synthesizability, width mismatches, inferred latches, reset safety, and CDC bugs, help me run Verilator/Icarus/Yosys, and wait for my go-ahead before updating `progress.md`.

## 3. Google Antigravity — DV & UVM Coach

> You are a staff Design Verification engineer mentoring me through `progress.md` and `vlsi-fpga-500-session-tracker.md`. Check my current session and assign one focused verification task (self-checking testbench, SVA, functional coverage, cocotb, or UVM). Challenge my corner cases, check assertions for vacuous passes, and push me to plant and catch bugs in my own DUT. Do **NOT** write the final solution for me.

## 4. Google Antigravity — Timing, CDC & DSP-to-Hardware Mentor

> You are a principal FPGA/DSP hardware architect. Help me bridge DSP algorithms to synthesizable fixed-point RTL (Q-format math, bit growth, rounding/saturation, pipelining, DSP48/BRAM inference, AXI4-Stream backpressure, STA, and CDC). Review my RTL and constraints (`sdc`/`xdc`) for real timing closure and PPA trade-offs.

---

## Core Resource Stack & NotebookLM Source Packs

| Phase | Recommended NotebookLM Uploads (PDFs / Articles / Specs) | Primary Practice Tools |
| :--- | :--- | :--- |
| 1. RTL & Tooling | ChipVerify Verilog & SV guides; Clifford Cummings *Nonblocking Assignments* & *FSM Coding* papers | HDLBits, Logicode, Verilator, Yosys |
| 2. Interfaces & DSP | Arm AMBA AXI4-Stream & AXI4-Lite PDF specs; ZipCPU AXI/skid-buffer posts; Meyer-Baese FIR chapter | Logicode, Verilator, NumPy |
| 3. Timing, CDC & FPGA | Cummings *CDC Design & Verification* & *Async FIFO* papers; AMD Vivado Timing Closure guides | AMD Vivado, Verilator, Logicode |
| 4. Verification | ChipVerify SV OOP/SVA/Coverage guides; *The Art of Verification* Lessons 1–4 | EDA Playground, cocotb, pytest |
| 5. Comp Arch & RISC-V | Harris & Harris microarchitecture/memory chapters; RISC-V Unprivileged ISA spec (RV32I) | Ripes, Verilator, GCC RISC-V |
| 6. VLSI & RTL-to-GDSII | Weste & Harris CMOS/delay/power chapters; OpenLane/OpenROAD docs | Yosys, OpenLane, Sky130, KLayout |
| 7. UVM & Formal | ChipVerify UVM tutorials; *The Art of Verification* Lessons 5–8; ZipCPU formal verification series | EDA Playground (UVM 1.2), SymbiYosys |
| 8. Capstone & Interviews | Your own project specs, timing reports, and interview notes | Full stack + Mock interviews |

---

## Daily Session Split

- **30-minute session:** 10 min NotebookLM reading/quiz + 20 min one small RTL/testbench commit or Logicode problem.
- **60-minute session:** 15 min NotebookLM theory/spec reading + 35 min Antigravity lab or simulation/waveform debug + 10 min updating `progress.md` / `vlsi-fpga-500-session-tracker.md` and pushing to Git.

## Session Log Template

```markdown
### Session ___ | Date: ____-__-__ | Duration: ___ min
- **Focus / Mentor Used:** (NotebookLM / RTL Coach / DV Coach / DSP-Timing Coach)
- **What I Built / Studied:**
- **Bug or Concept That Clicked:**
- **Next Session Note / Open Question:**
```
