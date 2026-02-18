# Getting Started

## Prerequisites
- Python 3
- For **ADB mode**: Android SDK Platform-Tools (`adb` in PATH) and device with **USB debugging** enabled.
- For **SSH mode**: reachable host, user and password (paramiko required; the tool prompts/uses provided creds).

## Install / Run
Clone the repo and run:
```bash
python3 hardax.py --json-dir ./commands --out ./hardax_output
```
This auto-detects a local `commands/` folder for checks JSON.

### Minimal Examples
```bash
# Single JSON
python3 hardax.py --json ./commands/basics.json

# Target specific ADB serial
python3 hardax.py --json-dir ./commands --serial <DEVICE_SERIAL>

# SSH mode
python3 hardax.py --mode ssh --host 192.168.1.50 --ssh-user root --ssh-pass <pass> --json-dir ./commands
```

## Output
Artifacts are written under `--out` (default: `hardax_output/`):
- `txt_report_<ts>/audit_report.txt`
- `html_report_<ts>/audit_report.html`
- `html_report_<ts>/audit_report.csv`

## Typical Workflow (Mermaid)
```mermaid
sequenceDiagram
  participant U as User
  participant H as HARDAX
  participant Dev as Device
  U->>H: run CLI (ADB/SSH)
  H->>Dev: shell probes
  H->>H: detect root / choose fallbacks
  H->>Dev: run checks
  H->>H: evaluate severity & aggregate
  H->>U: write TXT/CSV/HTML reports
```
