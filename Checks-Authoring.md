# Checks Authoring (JSON)

Each check is an object with the following **required keys**:

```json
{
  "category": "Network",
  "label": "ADB over TCP disabled",
  "command": "getprop service.adb.tcp.port",
  "safe_pattern": "^(?:(-1)|)$",
  "level": "warning",
  "description": "ADB over TCP should be disabled on production builds"
}
```

### Optional keys
- `empty_is_safe` (bool): treat empty output as SAFE
- `requires_output` (bool): if true, empty output on risky buckets -> VERIFY
- `null_is_safe` (bool): treat literal `null` as SAFE

### Matching logic
- Command output is **normalized** (`\r\n`→`\n`) and matched against `safe_pattern` (case-insensitive, multiline, dotall). If regex fails to compile, a fallback substring match is used.
- Status derivation:
  - If **ADB error** → `SKIPPED`
  - Else if `null` and `null_is_safe` → `SAFE`, else `VERIFY`
  - Else if `safe_pattern` matches → `SAFE`
  - Else if empty output:
    - `empty_is_safe` → `SAFE`
    - `requires_output` on `critical|warning` bucket → `VERIFY`
    - otherwise `INFO`
  - Else → map by bucket: `CRITICAL`/`WARNING`/`INFO`

### Buckets
`level` → bucket mapping:
- `critical|high` → **CRITICAL**
- `warning|medium` → **WARNING**
- otherwise → **INFO**

### Pipelines (grep/head/tail)
HARDAX re-applies simple pipelines **locally** using `applyFilters()` so you can preview exactly what the check intended:
- supports `grep` (`-i`, `-v`, `-F`), `head -N`, `tail -N` semantics

### Network command fallback helper
For `netstat`/`ss` style checks, `executeWithFallback()` tries variants:
- with/without `su -c`
- dropping `-p` (PIDs) when permission denied
- swapping `netstat` ↔ `ss`
- rooted and non-rooted attempts


## Authoring patterns – tips
- Favor **regex** that tolerates whitespace and variants across Android builds.
- Include meaningful `description`—it is shown in reports and helps triage.
