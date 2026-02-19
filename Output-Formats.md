# Output Formats

HARDAX generates reports in three formats: **TXT**, **HTML**, and **CSV**. Each format serves different use cases.

## Output Directory Structure

```
hardax_output/
├── txt_report_20240219_143022/
│   └── audit_report.txt
└── html_report_20240219_143022/
    ├── audit_report.html
    └── audit_report.csv
```

---

## TXT Report

**Purpose:** Quick terminal review, text-based documentation

### Location
```
hardax_output/txt_report_YYYYMMDD_HHMMSS/audit_report.txt
```

### Sample Content

```
================================================================================
                         HARDAX v2.0 - SECURITY AUDIT REPORT
================================================================================

DEVICE INFORMATION
------------------
Device Model:      Pixel 6 Pro
Android Version:   14
API Level:         34
Security Patch:    2024-02-01
Build ID:          UQ1A.240205.004
Serial:            XXXXXXXX
Root Status:       magisk (v26.4)

================================================================================
                              AUDIT FINDINGS
================================================================================

[SYSTEM]
--------
✓ SAFE     | ASLR Enabled              | 2 (full randomization)
✓ SAFE     | SELinux Mode              | Enforcing
⚠ WARNING  | Developer Options         | 1 (enabled)
✗ CRITICAL | USB Debugging             | 1 (enabled)

[NETWORK]
---------
✓ SAFE     | WiFi Hotspot              | 0 (disabled)
⚠ WARNING  | Open Ports                | 5555
ℹ INFO     | DNS Server                | 8.8.8.8

[BLUETOOTH]
-----------
✓ SAFE     | BR/EDR Secure Connections | Enforced
✓ SAFE     | BLE Privacy               | Enabled

================================================================================
                           CERTIFICATE AUDIT
================================================================================

Total Certificates Scanned: 156

| Status   | Subject                              | Expiry Date | Location      |
|----------|--------------------------------------|-------------|---------------|
| VALID    | DigiCert Global Root CA              | 2031-11-10  | /system/etc/  |
| VALID    | Google Trust Services LLC            | 2036-01-13  | /apex/        |
| WARNING  | Let's Encrypt R3                     | 2025-09-15  | /system/etc/  |
| CRITICAL | User-Installed: Burp Suite           | 2034-01-01  | /data/misc/   |

================================================================================
                              SUMMARY
================================================================================

✓ SAFE:     312
⚠ WARNING:  89
✗ CRITICAL: 23
? VERIFY:   45
ℹ INFO:     68
⊘ SKIPPED:  0

TOTAL CHECKS: 537

Report Generated: 2024-02-19 14:30:22
================================================================================
```

### Use Cases

- Quick terminal review
- Email attachments
- Diff comparison between audits
- Text-based archiving

---

## HTML Report

**Purpose:** Interactive dashboard with visualizations

### Location
```
hardax_output/html_report_YYYYMMDD_HHMMSS/audit_report.html
```

### Features

| Feature | Description |
|---------|-------------|
| **Doughnut Chart** | Visual status distribution |
| **Collapsible Sections** | Category-wise grouping |
| **Search & Filter** | Find specific checks |
| **Color Coding** | Instant severity recognition |
| **Certificate Table** | Sortable certificate list |
| **Export Ready** | Print-friendly layout |

### Visual Design

```
┌─────────────────────────────────────────────────────────────────┐
│                    HARDAX SECURITY AUDIT                        │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   Device: Pixel 6 Pro          ┌──────────────────┐            │
│   Android: 14                  │   [DOUGHNUT]     │            │
│   Patch: 2024-02-01            │   ✓ 312  ⚠ 89   │            │
│                                │   ✗ 23   ? 45   │            │
│                                └──────────────────┘            │
│                                                                 │
├─────────────────────────────────────────────────────────────────┤
│  [🔍 Search checks...]                    [Filter: All ▼]      │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ▼ SYSTEM (89 checks)                           ✓78 ⚠8 ✗3     │
│  ├─ ✓ ASLR Enabled                                             │
│  ├─ ✓ SELinux Mode                                             │
│  ├─ ⚠ Developer Options                                        │
│  └─ ✗ USB Debugging                                            │
│                                                                 │
│  ▶ NETWORK (74 checks)                          ✓65 ⚠6 ✗3     │
│  ▶ PRIVACY (51 checks)                          ✓42 ⚠7 ✗2     │
│  ...                                                            │
│                                                                 │
├─────────────────────────────────────────────────────────────────┤
│                    CERTIFICATE AUDIT                            │
│  ┌────────────────────────────────────────────────────────────┐│
│  │ Subject          │ Issuer    │ Expiry     │ Status        ││
│  ├──────────────────┼───────────┼────────────┼───────────────┤│
│  │ DigiCert Root    │ DigiCert  │ 2031-11-10 │ ✓ VALID       ││
│  │ Burp Suite CA    │ PortSwigr │ 2034-01-01 │ ✗ USER-INST   ││
│  └────────────────────────────────────────────────────────────┘│
└─────────────────────────────────────────────────────────────────┘
```

### Color Scheme

| Status | Color | Hex |
|--------|-------|-----|
| SAFE | Green | `#4CAF50` |
| WARNING | Yellow/Orange | `#FFC107` |
| CRITICAL | Red | `#F44336` |
| VERIFY | Purple | `#9C27B0` |
| INFO | Blue | `#2196F3` |
| SKIPPED | Gray | `#9E9E9E` |

### Styling

The HTML report uses a "hacker aesthetic" with:
- **Font:** Fira Code (monospace)
- **Background:** Dark theme
- **Charts:** Chart.js doughnut visualization

---

## CSV Report

**Purpose:** Machine-parseable data for SIEM/analysis tools

### Location
```
hardax_output/html_report_YYYYMMDD_HHMMSS/audit_report.csv
```

### Schema

| Column | Description | Example |
|--------|-------------|---------|
| `timestamp` | Audit time | `2024-02-19T14:30:22` |
| `device_serial` | Device identifier | `R5CT1234ABC` |
| `category` | Check category | `SYSTEM` |
| `label` | Check name | `ASLR Enabled` |
| `status` | Result status | `SAFE` |
| `value` | Actual value | `2` |
| `expected` | Expected pattern | `^2$` |
| `level` | Severity level | `critical` |
| `description` | Check description | `Address Space Layout...` |
| `command` | Executed command | `cat /proc/sys/kernel/randomize_va_space` |

### Sample CSV

```csv
timestamp,device_serial,category,label,status,value,expected,level,description,command
2024-02-19T14:30:22,R5CT1234ABC,SYSTEM,ASLR Enabled,SAFE,2,^2$,critical,Address Space Layout Randomization,cat /proc/sys/kernel/randomize_va_space
2024-02-19T14:30:22,R5CT1234ABC,SYSTEM,SELinux Mode,SAFE,Enforcing,Enforcing,critical,SELinux enforcement mode,getenforce
2024-02-19T14:30:22,R5CT1234ABC,SYSTEM,Developer Options,WARNING,1,^0$,warning,Developer options should be disabled,settings get global development_settings_enabled
```

### SIEM Integration

#### Splunk

```spl
| inputlookup hardax_audit.csv
| where status="CRITICAL"
| stats count by category, label
| sort -count
```

#### Elastic/ELK

```json
{
  "query": {
    "bool": {
      "must": [
        { "match": { "status": "CRITICAL" } },
        { "range": { "timestamp": { "gte": "now-7d" } } }
      ]
    }
  }
}
```

#### Python Analysis

```python
import pandas as pd

df = pd.read_csv('audit_report.csv')

# Critical findings by category
critical = df[df['status'] == 'CRITICAL']
print(critical.groupby('category')['label'].count())

# Compare two audits
df1 = pd.read_csv('audit_baseline.csv')
df2 = pd.read_csv('audit_current.csv')
diff = df2[~df2['label'].isin(df1[df1['status'] == 'SAFE']['label'])]
```

---

## Status Definitions

| Status | Code | Meaning | Action |
|--------|------|---------|--------|
| `SAFE` | ✓ | Check passed | None required |
| `WARNING` | ⚠ | Potential issue | Review recommended |
| `CRITICAL` | ✗ | Security risk | Immediate action |
| `VERIFY` | ? | Needs manual check | Human verification |
| `INFO` | ℹ | Informational | For awareness |
| `SKIPPED` | ⊘ | Not applicable | N/A |

### Status Logic

```
IF output matches safe_pattern:
    status = SAFE
ELIF output is empty AND empty_is_safe:
    status = SAFE
ELIF output is null AND null_is_safe:
    status = SAFE
ELIF level == "critical":
    status = CRITICAL
ELIF level == "warning":
    status = WARNING
ELSE:
    status = VERIFY
```

---

## Customizing Output

### Change Output Directory

```bash
python3 hardax.py --out /custom/path/device_audit
```

### Disable Certificate Section

```bash
python3 hardax.py --skip-certs
```

### Generate Only Specific Format

Currently not supported via CLI - all formats are generated together.

---

**Next:** [[Extending HARDAX]] - Add custom security checks