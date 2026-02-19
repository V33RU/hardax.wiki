# Extending HARDAX

HARDAX is designed to be easily extensible. Add custom security checks by creating JSON files in the `commands/` directory.

## Check Definition Structure

Each check is defined as a JSON object with the following fields:

### Required Fields

| Field | Type | Description |
|-------|------|-------------|
| `category` | string | Category name (e.g., "CUSTOM") |
| `label` | string | Human-readable check name |
| `command` | string | Shell command to execute |
| `safe_pattern` | string | Regex pattern for SAFE status |
| `level` | string | Severity: "critical", "warning", "info" |
| `description` | string | Explanation of the check |

### Optional Fields

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `empty_is_safe` | boolean | false | Treat empty output as SAFE |
| `null_is_safe` | boolean | false | Treat null/missing as SAFE |
| `requires_output` | boolean | false | Require non-empty output |
| `platforms` | array | all | Target platforms |

## Basic Example

Create a new file `commands/custom.json`:

```json
{
  "checks": [
    {
      "category": "CUSTOM",
      "label": "My Custom Check",
      "command": "getprop ro.my.property 2>/dev/null",
      "safe_pattern": "^enabled$",
      "level": "warning",
      "description": "Checks if my custom property is enabled"
    }
  ]
}
```

## Complete Examples

### Example 1: Simple Property Check

```json
{
  "category": "SYSTEM",
  "label": "Secure Boot Verified",
  "command": "getprop ro.boot.verifiedbootstate 2>/dev/null",
  "safe_pattern": "^green$",
  "level": "critical",
  "description": "Verified boot should be in 'green' state"
}
```

### Example 2: Process Detection

```json
{
  "category": "MALWARE",
  "label": "Suspicious Process Detection",
  "command": "ps -A -o cmd 2>/dev/null | grep -iE 'malware|backdoor|rootkit' | grep -v grep",
  "safe_pattern": "^$",
  "level": "critical",
  "description": "Detects known malicious process names",
  "empty_is_safe": true
}
```

### Example 3: File Existence Check

```json
{
  "category": "ROOT_DETECTION",
  "label": "Custom SU Location",
  "command": "test -f /custom/path/su && echo 'found' || echo ''",
  "safe_pattern": "^$",
  "level": "critical",
  "description": "Checks for su binary in custom location",
  "empty_is_safe": true
}
```

### Example 4: Package Detection

```json
{
  "category": "APPS",
  "label": "Prohibited Apps Installed",
  "command": "pm list packages 2>/dev/null | grep -iE 'tiktok|snapchat|instagram'",
  "safe_pattern": "^$",
  "level": "warning",
  "description": "Social media apps not allowed on corporate devices",
  "empty_is_safe": true
}
```

### Example 5: Numeric Threshold

```json
{
  "category": "SYSTEM",
  "label": "Open File Descriptors",
  "command": "ls /proc/self/fd 2>/dev/null | wc -l",
  "safe_pattern": "^[0-9]{1,2}$",
  "level": "warning",
  "description": "Normal process should have < 100 open FDs"
}
```

### Example 6: Combined Conditions

```json
{
  "category": "NETWORK",
  "label": "Tor Network Detection",
  "command": "(netstat -tnp 2>/dev/null || ss -tnp 2>/dev/null) | grep -E ':9050|:9150' | wc -l",
  "safe_pattern": "^0$",
  "level": "warning",
  "description": "Tor SOCKS ports should not be active on corporate devices"
}
```

### Example 7: With Fallback Commands

```json
{
  "category": "NETWORK",
  "label": "Active Connections Count",
  "command": "netstat -tn 2>/dev/null | grep ESTABLISHED | wc -l || ss -tn 2>/dev/null | grep ESTAB | wc -l || echo 0",
  "safe_pattern": "^[0-9]{1,2}$",
  "level": "info",
  "description": "Number of established TCP connections"
}
```

## Pattern Matching Guide

### Regex Patterns

| Pattern | Matches | Use Case |
|---------|---------|----------|
| `^$` | Empty string | No output = safe |
| `^1$` | Exactly "1" | Boolean enabled |
| `^0$` | Exactly "0" | Boolean disabled |
| `^enabled$` | "enabled" | Status string |
| `^(0\|null)$` | "0" or "null" | Multiple safe values |
| `^[0-9]+$` | Any number | Numeric output |
| `^[0-9]{1,2}$` | 1-99 | Threshold check |
| `^(?!CRITICAL).*` | Not "CRITICAL" | Negative match |
| `.*` | Anything | Always match (INFO) |

### Special Cases

```json
// Empty output is safe
{
  "safe_pattern": "^$",
  "empty_is_safe": true
}

// Null/missing is safe
{
  "safe_pattern": "^$",
  "null_is_safe": true
}

// Must have output
{
  "safe_pattern": ".*",
  "requires_output": true
}
```

## Creating a New Category

1. Create a new JSON file in `commands/`:

```bash
touch commands/my_category.json
```

2. Define your checks:

```json
{
  "checks": [
    {
      "category": "MY_CATEGORY",
      "label": "Check 1",
      "command": "...",
      "safe_pattern": "...",
      "level": "warning",
      "description": "..."
    },
    {
      "category": "MY_CATEGORY",
      "label": "Check 2",
      "command": "...",
      "safe_pattern": "...",
      "level": "critical",
      "description": "..."
    }
  ]
}
```

3. Run HARDAX - your new category will appear automatically!

## Best Practices

### 1. Use Defensive Commands

```json
// Good: Handles missing command gracefully
"command": "getprop ro.property 2>/dev/null || echo ''"

// Bad: May produce errors
"command": "getprop ro.property"
```

### 2. Limit Output

```json
// Good: Controlled output size
"command": "pm list packages 2>/dev/null | head -20"

// Bad: Could produce huge output
"command": "pm list packages"
```

### 3. Use Portable Commands

```json
// Good: Works on most Android versions
"command": "getprop ro.build.version.release"

// Risky: May not exist on all devices
"command": "cmd wifi status"
```

### 4. Handle Root vs Non-Root

```json
// Good: Fallback for non-root
"command": "su -c 'cat /data/system/packages.xml' 2>/dev/null || echo 'requires_root'"
```

### 5. Clear Descriptions

```json
// Good: Explains the risk
"description": "USB debugging allows ADB access which can extract data and install apps - CRITICAL for POS devices"

// Bad: Too vague
"description": "Checks USB"
```

## Validation

Validate your JSON before running:

```bash
# Check JSON syntax
python3 -c "import json; json.load(open('commands/custom.json'))"

# Count checks
python3 -c "import json; d=json.load(open('commands/custom.json')); print(f'Checks: {len(d[\"checks\"])}')"
```

## Testing Custom Checks

```bash
# Test with verbose output
python3 hardax.py --show-commands 2>&1 | grep -A2 "MY_CATEGORY"
```

## Real-World Templates

### Corporate Device Compliance

```json
{
  "checks": [
    {
      "category": "CORPORATE_POLICY",
      "label": "MDM Enrolled",
      "command": "dumpsys device_policy 2>/dev/null | grep -c 'Device Owner'",
      "safe_pattern": "^[1-9]",
      "level": "critical",
      "description": "Device must be enrolled in corporate MDM"
    },
    {
      "category": "CORPORATE_POLICY",
      "label": "Encryption Enabled",
      "command": "getprop ro.crypto.state 2>/dev/null",
      "safe_pattern": "^encrypted$",
      "level": "critical",
      "description": "Device encryption is mandatory"
    },
    {
      "category": "CORPORATE_POLICY",
      "label": "No Personal Google Account",
      "command": "dumpsys account 2>/dev/null | grep -c '@gmail.com'",
      "safe_pattern": "^0$",
      "level": "warning",
      "description": "Personal Gmail accounts not allowed on corporate devices"
    }
  ]
}
```

### Healthcare Device Checks

```json
{
  "checks": [
    {
      "category": "HIPAA_COMPLIANCE",
      "label": "Auto-Lock Timeout",
      "command": "settings get system screen_off_timeout 2>/dev/null",
      "safe_pattern": "^[0-9]{1,5}$",
      "level": "warning",
      "description": "Screen timeout should be <= 5 minutes (300000ms) for HIPAA"
    },
    {
      "category": "HIPAA_COMPLIANCE",
      "label": "No Screenshot Apps",
      "command": "pm list packages 2>/dev/null | grep -iE 'screenshot|screencap|recorder'",
      "safe_pattern": "^$",
      "level": "warning",
      "description": "Screenshot apps may capture PHI",
      "empty_is_safe": true
    }
  ]
}
```

---

**Next:** [[FAQ]] - Frequently asked questions