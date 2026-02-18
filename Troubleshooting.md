# Troubleshooting

## Common ADB transport errors
```
device offline | device not found | unauthorized | no devices/emulators found |
protocol fault | insufficient permissions | more than one device
```
**Fix:**
- `adb kill-server && adb start-server`
- Reconnect the cable; unlock device; accept RSA prompt.
- Use `--serial` if multiple devices.
- Try `adb reconnect` or `adb tcpip 5555` + `adb connect <ip>:5555`.

## No output / permission denied
- On user builds, privileged commands may be limited. Rooted devices get more signal.
- For network checks, the tool automatically retries variants (`netstat`/`ss`, without `-p`, with/without `su -c`).

## HTML looks cached / toggles not applying
- Hard refresh (`Ctrl+F5`).
- Ensure you opened the latest `html_report_<timestamp>/audit_report.html`.

## Cryptography warnings
- Some certs may have legacy fields; v6 prefers `_utc` time fields and suppresses deprecation warnings; parsing continues.
