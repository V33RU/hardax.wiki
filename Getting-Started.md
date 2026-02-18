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

## Tool Flow

```mermaid
flowchart TD
    A([Start HARDAX]) --> B{Mode?}
    B -->|ADB| C[USB/Network Connection]
    B -->|SSH| D[SSH Connection]
    C --> E[Detect Device]
    D --> E
    E --> F{Found?}
    F -->|No| G([Exit])
    F -->|Yes| H[Get Device Info]
    H --> I[Detect Root Status]
    I --> J[Load 18 JSON Files]
    J --> K[490 Security Checks]
    K --> L[For Each Check]
    L --> M{ADB Connected?}
    M -->|No| N[Auto-Reconnect]
    N -->|Fail| O[⚪ SKIPPED]
    M -->|Yes| P[Run Command]
    N -->|OK| P
    P --> Q[Capture Output]
    Q --> R{Evaluate}
    R -->|Empty + safe| S[✅ SAFE]
    R -->|Match pattern| S
    R -->|Null value| T[🟣 VERIFY]
    R -->|No match| U{Level?}
    U -->|critical| V[🔴 CRITICAL]
    U -->|warning| W[🟡 WARNING]
    U -->|info| X[🔵 INFO]
    S & T & V & W & X & O --> Y[Store Result]
    Y --> Z{More?}
    Z -->|Yes| L
    Z -->|No| AA[Certificate Audit]
    AA --> AB[Generate Reports]
    AB --> AC[TXT + CSV + HTML]
    AC --> AD([Done])
```
