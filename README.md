# VLSI & FPGA Journey

Self-paced 2-year roadmap and 500-session engineering log transitioning from DSP algorithms to FPGA, ASIC RTL, and Design Verification (DV/UVM).

## Repository Contents

| File | Purpose |
| :--- | :--- |
| [`progress.md`](./progress.md) | Single source of truth: status dashboard, setup checklist, full 500-session tracker & session log |
| [`PROMPTS.md`](./PROMPTS.md) | Copy-paste mentor prompts (NotebookLM & Google Antigravity), resource packs & daily session split |
| [`.gitignore`](./.gitignore) | Ignores Verilator, Icarus, Yosys, Vivado, waveform, and Python build artifacts |

Planned layout as labs grow (see Session 58 in [`progress.md`](./progress.md)): `rtl/`, `tb/`, `scripts/`, `docs/`, `capstone/`.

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
