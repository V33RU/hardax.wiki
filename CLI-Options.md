# CLI Options

```text
--version                       Show version and exit
--mode {adb,ssh}                Connection mode (default: adb)
--json PATH                     Single checks JSON file
--json-dir DIR                  Folder with *.json checks (merged)
--serial SERIAL                 ADB device serial (falls back to single healthy device)
--host HOST                     SSH hostname/IP
--port INT                      SSH port (default: 22)
--ssh-user USER                 SSH username
--ssh-pass PASS                 SSH password
--out DIR                       Output directory (default: hardax_output)
--progress-numbers              Compact numeric progress only
--show-commands                 Echo each check command as it runs
--skip-certs                    Skip certificate audit
```

### Notes
- If both `--json` and `--json-dir` are omitted, the tool auto-uses `./commands` when present.
- ADB: If multiple healthy devices are attached, specify `--serial`.
- SSH: `paramiko` is required; the script exits with a friendly error if missing.
