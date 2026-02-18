# Device Connectivity

## ADB
- Ensure `adb` is in PATH; run `adb start-server` if needed.
- Enable **Developer options** and **USB debugging** on device.
- Accept the RSA fingerprint prompt on device.
- Tip: For flaky USB, consider `adb tcpip 5555` + `adb connect <ip>:5555`.

### Detecting Devices
The tool lists devices and picks a single healthy `device` automatically if you omit `--serial`.

### Reconnects & Preflight
If transport errors occur, HARDAX triggers `adb reconnect`, waits for device, and re-runs a preflight echo check.

## SSH
- Provide `--host`, `--ssh-user`, `--ssh-pass` (and `--port` if non‑default).
- The tool opens an SSH session (paramiko) and runs shell commands similarly to ADB mode.
