# Usage Guide

## Basic Usage

### Simple Audit (Auto-detect Device)

```bash
python3 hardax.py
```

HARDAX will automatically:
1. Detect connected Android device
2. Check for root access
3. Run all 537+ security checks
4. Generate reports in `hardax_output/` directory

### Specify Target Device

```bash
# List connected devices
adb devices

# Target specific device by serial
python3 hardax.py --serial XXXXXXXX
```

## Command-Line Options

| Option | Description | Example |
|--------|-------------|---------|
| `--serial` | Target specific device | `--serial R5CT1234ABC` |
| `--mode` | Connection mode (adb/ssh) | `--mode ssh` |
| `--host` | SSH host IP | `--host 192.168.1.100` |
| `--ssh-user` | SSH username | `--ssh-user admin` |
| `--ssh-pass` | SSH password | `--ssh-pass secret` |
| `--out` | Output directory | `--out ./my_reports` |
| `--skip-certs` | Skip certificate audit | `--skip-certs` |
| `--show-commands` | Show executed commands | `--show-commands` |

### Advanced Flags (Environment Variables)

| Flag | Description |
|------|-------------|
| `--net-debug` | Enable network command debugging |
| `--net-strict` | Strict network command validation |
| `--cert-debug` | Certificate parsing debug output |
| `--cert-limit N` | Limit certificate processing |

## Connection Modes

### Mode 1: USB ADB (Default)

```bash
# Standard USB connection
python3 hardax.py

# With specific serial
python3 hardax.py --serial R5CT1234ABC
```

### Mode 2: Network ADB

```bash
# First, enable network ADB on device
adb tcpip 5555

# Connect over WiFi
adb connect 192.168.1.50:5555

# Run HARDAX
python3 hardax.py
```

### Mode 3: SSH

For devices with SSH access (POS terminals, custom builds):

```bash
python3 hardax.py --mode ssh \
    --host 192.168.1.100 \
    --ssh-user root \
    --ssh-pass password123
```

## Usage Examples

### Example 1: Full Audit with Verbose Output

```bash
python3 hardax.py --show-commands
```

Shows each command being executed:
```
[CMD] getprop ro.build.version.release
[OUT] 14
[CMD] settings get global development_settings_enabled
[OUT] 1
...
```

### Example 2: Quick Audit (Skip Certificates)

```bash
python3 hardax.py --skip-certs
```

Faster audit by skipping the certificate analysis phase.

### Example 3: Custom Output Directory

```bash
python3 hardax.py --out /path/to/reports/device_name
```

### Example 4: Audit Multiple Devices

```bash
#!/bin/bash
# audit_all_devices.sh

for serial in $(adb devices | grep -v "List" | awk '{print $1}'); do
    echo "Auditing device: $serial"
    python3 hardax.py --serial "$serial" --out "./reports/$serial"
done
```

### Example 5: POS Terminal Audit (SSH)

```bash
python3 hardax.py --mode ssh \
    --host 10.0.0.50 \
    --ssh-user paxuser \
    --ssh-pass P@xSecure! \
    --out ./pos_audit_$(date +%Y%m%d)
```

## Understanding Output

### Progress Display

```
[====================================] 100% | 537/537 | ETA: 00:00
```

### Status Indicators

| Symbol | Status | Meaning |
|--------|--------|---------|
| ✓ | SAFE | Check passed - secure configuration |
| ⚠ | WARNING | Potential issue - review recommended |
| ✗ | CRITICAL | Security risk - action required |
| ? | VERIFY | Manual verification needed |
| ℹ | INFO | Informational - no action needed |
| ⊘ | SKIPPED | Check not applicable or failed |

### Sample Console Output

```
╔══════════════════════════════════════════════════════════════════╗
║                    HARDAX v2.0 - Security Audit                  ║
╠══════════════════════════════════════════════════════════════════╣
║  Device: Samsung Galaxy S23 (dm3q)                               ║
║  Android: 14 | API: 34 | Patch: 2024-02-01                       ║
║  Serial: R5CT1234ABC                                             ║
║  Root: none                                                      ║
╠══════════════════════════════════════════════════════════════════╣

[SYSTEM] Checking kernel hardening...
  ✓ ASLR Enabled: Full randomization active
  ✓ SELinux Mode: Enforcing
  ⚠ Developer Options: Enabled (should be disabled in production)
  ✗ USB Debugging: Enabled (CRITICAL for POS devices)

[NETWORK] Checking network security...
  ✓ WiFi Hotspot: Disabled
  ⚠ Open Ports: 5555 (ADB network mode detected)
  ℹ DNS Server: 8.8.8.8

[BLUETOOTH] Checking Bluetooth security...
  ✓ BR/EDR Secure Connections: Enforced
  ✓ BLE Privacy: Address randomization enabled
  ⚠ Bluetooth Discoverable: Device is discoverable

╠══════════════════════════════════════════════════════════════════╣
║  SUMMARY                                                         ║
╠══════════════════════════════════════════════════════════════════╣
║  ✓ SAFE: 312    ⚠ WARNING: 89    ✗ CRITICAL: 23                 ║
║  ? VERIFY: 45   ℹ INFO: 68       ⊘ SKIPPED: 0                   ║
╠══════════════════════════════════════════════════════════════════╣
║  Reports saved to: hardax_output/html_report_20240219_143022/    ║
╚══════════════════════════════════════════════════════════════════╝
```

## Output Files

After running HARDAX, find reports in:

```
hardax_output/
├── txt_report_YYYYMMDD_HHMMSS/
│   └── audit_report.txt
└── html_report_YYYYMMDD_HHMMSS/
    ├── audit_report.html
    └── audit_report.csv
```

| File | Purpose |
|------|---------|
| `audit_report.txt` | Plain text for terminal viewing |
| `audit_report.html` | Interactive dashboard with charts |
| `audit_report.csv` | Machine-parseable for SIEM import |

## Tips & Best Practices

### 1. Run with Root Access

Root access provides more comprehensive results:
```bash
# On rooted device
adb root
python3 hardax.py
```

### 2. Disconnect from WiFi During Audit

For accurate network port scanning, disconnect device from WiFi to see only device-originated connections.

### 3. Compare Against Baseline

```bash
# Create baseline for known-good device
python3 hardax.py --out ./baseline/pixel6_secure

# Compare production device
python3 hardax.py --out ./audit/pixel6_001
diff ./baseline/pixel6_secure/*.txt ./audit/pixel6_001/*.txt
```

### 4. Automate Regular Audits

```bash
# Cron job for daily audits
0 2 * * * /path/to/hardax/audit.sh >> /var/log/hardax.log 2>&1
```

---

**Next:** [[Check Categories]] - Understand what HARDAX checks