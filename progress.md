# Progress Log — VLSI & FPGA 2-Year Roadmap

> **Note:** On Windows (case-insensitive filesystem), this repo uses lowercase `progress.md` instead of `PROGRESS.md` to avoid filename collisions. The full 500-session checklist lives in [`vlsi-fpga-500-session-tracker.md`](./vlsi-fpga-500-session-tracker.md) — treat that file as the master syllabus and check off individual sessions there.

## Status Dashboard

- **Current Session:** `1` / `500` *(repo scaffolded; pending WSL2 + Ubuntu install on Windows)*
- **Current Phase:** `Phase 1: RTL, Verilog-2001, SystemVerilog & Dev Workflow`
- **Last Completed Date:** `____-__-__`
- **Target Job-Ready Gate 1 (Defense FPGA / DSP-on-FPGA / Junior DV):** Session `250`
- **Target Job-Ready Gate 2 (ASIC RTL / Full UVM / Senior Pivot):** Session `500`
- **Selected Year 2 Capstone Track:** `[ ] FPGA/DSP DDC` | `[ ] ASIC RTL RV32I SoC` | `[ ] Full UVM Verification`
- **Active Weak Spots to Revisit:** *(log tricky topics here so mentor agents quiz you on them)*
  - `[ ]` ______________________________

## Phase Overview

| Phase | Focus Area | Sessions | Completed | Exit Tag |
| :--- | :--- | :---: | :---: | :--- |
| 1 | RTL, Verilog-2001, SystemVerilog & Dev Workflow | 1–60 | 0 / 60 | `phase-1-complete` |
| 2 | Standard Interfaces & DSP-to-Hardware Edge | 61–125 | 0 / 65 | `phase-2-complete` |
| 3 | Static Timing Analysis (STA), CDC & FPGA Implementation | 126–190 | 0 / 65 | `phase-3-complete` |
| 4 | Verification Foundations & Job-Ready Gate 1 | 191–250 | 0 / 60 | `year-1-complete` |
| 5 | Computer Architecture & RISC-V (RV32I) | 251–315 | 0 / 65 | `phase-5-complete` |
| 6 | VLSI Fundamentals, CMOS & RTL-to-GDSII (OpenLane/Sky130) | 316–380 | 0 / 65 | `phase-6-complete` |
| 7 | Full UVM & Formal Verification | 381–445 | 0 / 65 | `phase-7-complete` |
| 8 | Year 2 Specialization, Capstone & Job-Ready Gate 2 | 446–500 | 0 / 55 | `year-2-complete` |

## Windows & Open-Source Toolchain Setup Checklist

- [ ] Install WSL2 + Ubuntu (22.04 or 24.04) on Windows *(see [`README.md`](./README.md) for commands)*
- [ ] Install Git, Python 3, `pip`, and `make` inside WSL2
- [ ] Install `verilator`, `iverilog` (Icarus Verilog), `yosys`, and `gtkwave` (or Surfer) inside WSL2
- [ ] Install `cocotb`, `pytest`, `numpy`, and `scipy` in a Python virtual environment
- [ ] Install **AMD Vivado ML Standard Edition** (free) on Windows for FPGA synthesis/timing reports
- [ ] Create a free **EDA Playground** account (for running UVM 1.2 simulations)
- [x] Initialize Git repo `vlsi-fpga-journey/` and add tracker, `progress.md`, and `PROMPTS.md`
- [ ] *(Year 2, Phase 6)* Install Docker + **OpenLane / OpenROAD** with the **Sky130 PDK** + **KLayout** or **Magic**

## Session Log

### Session 1 (In Progress) | Date: 2026-12-23 | Duration: ___ min
- **Focus / Mentor Used:** Setup (Repo initialization)
- **What I Built / Studied:**
  - Created `vlsi-fpga-journey/` repository structure with [`vlsi-fpga-500-session-tracker.md`](./vlsi-fpga-500-session-tracker.md), `progress.md`, [`PROMPTS.md`](./PROMPTS.md), [`README.md`](./README.md), and [`.gitignore`](./.gitignore).
- **Bug or Concept That Clicked:** —
- **Next Session Note / Open Question:** Install WSL2 + Ubuntu on Windows to finish Session 1, clone this repo inside WSL2, then proceed to Session 2 (`verilator`, `iverilog`, `yosys`, `gtkwave`, Python, `cocotb` smoke test).

## Session Log Template (Copy for New Entries)

```markdown
### Session ___ | Date: ____-__-__ | Duration: ___ min
- **Focus / Mentor Used:** (NotebookLM / RTL Coach / DV Coach / DSP-Timing Coach)
- **What I Built / Studied:**
- **Bug or Concept That Clicked:**
- **Next Session Note / Open Question:**
```
