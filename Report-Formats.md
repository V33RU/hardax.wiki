# Report Formats

## TXT
Plain-text narrative including device info, certificate table (if enabled), and per-check result with status.

## CSV
Flat table with:
```
[timestamp, category, label, level, bucket, status, matched, command, result, description]
```

## HTML (Interactive)
- **Summary cards** (Critical, Warning, Verify, Safe, Info, Skipped, Total)
- **Search box** (filters across labels/descriptions and certificate CN/Issuer)
- **Severity toggles via big cards** with visible selected state
- **Per-category** collapsible sections
- **Doughnut** chart for counts
- **Certificate Audit** table participates in **the same** severity + search filters
