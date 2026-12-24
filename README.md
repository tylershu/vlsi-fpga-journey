# VLSI & FPGA Journey

Self-paced 2-year roadmap and 500-session engineering log transitioning from DSP algorithms to FPGA, ASIC RTL, and Design Verification (DV/UVM).

## Repository Contents

| File | Purpose |
| :--- | :--- |
| [`vlsi-fpga-500-session-tracker.md`](./vlsi-fpga-500-session-tracker.md) | Master 2-year roadmap & 500-session checklist |
| [`progress.md`](./progress.md) | Active status dashboard, phase summary, setup checklist & session journal |
| [`PROMPTS.md`](./PROMPTS.md) | Copy-paste mentor prompts (NotebookLM & Google Antigravity) and resource packs |
| [`.gitignore`](./.gitignore) | Ignores Verilator, Icarus, Yosys, Vivado, waveform, and Python build artifacts |

Planned layout as labs grow (see Session 58): `rtl/`, `tb/`, `scripts/`, `docs/`, `capstone/`.

## Quick Start — Install WSL2 + Ubuntu on Windows

Run the following in **PowerShell (Run as Administrator)** on Windows:

```powershell
# Install WSL2 with Ubuntu 24.04 (or omit -d to install the default Ubuntu release)
wsl --install -d Ubuntu-24.04
```

Restart Windows if prompted, then launch **Ubuntu 24.04** from the Start menu to create your Linux username and password.

Verify WSL2 is active back in PowerShell:

```powershell
wsl --list --verbose
```

Expected: `VERSION` column shows `2`. If it shows `1`, upgrade it with `wsl --set-version Ubuntu-24.04 2` and ensure WSL2 is the default with `wsl --set-default-version 2`.

Inside Ubuntu (Session 2 preview), update packages and clone this repository inside the Linux filesystem (`~/`) for best I/O performance:

```bash
sudo apt update && sudo apt upgrade -y
git clone https://github.com/tylershu/vlsi-fpga-journey.git ~/vlsi-fpga-journey
cd ~/vlsi-fpga-journey
```

## Session Cadence

- **30-minute session:** 10 min NotebookLM reading/quiz + 20 min one small RTL/testbench commit or Logicode problem.
- **60-minute session:** 15 min NotebookLM theory/spec reading + 35 min Antigravity lab or simulation/waveform debug + 10 min updating [`progress.md`](./progress.md) / [`vlsi-fpga-500-session-tracker.md`](./vlsi-fpga-500-session-tracker.md) and pushing to Git.
