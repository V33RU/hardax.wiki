# Installation

## Requirements

### System Requirements

| Requirement | Version | Notes |
|-------------|---------|-------|
| Python | 3.6+ | Python 3.8+ recommended |
| ADB | Latest | Android Debug Bridge |
| OS | Linux/macOS/Windows | WSL supported on Windows |

### Python Dependencies

| Package | Purpose | Required |
|---------|---------|----------|
| `cryptography` | Certificate parsing and analysis | Optional* |
| `paramiko` | SSH connection support | Optional* |

*Required only if using specific features (certificate audit / SSH mode)

## Installation Methods

### Method 1: Clone from GitHub (Recommended)

```bash
# Clone the repository
git clone https://github.com/iotsrg/hardax.git
cd hardax

# Install optional dependencies
pip3 install cryptography paramiko
```

### Method 2: Download Release

1. Go to [Releases](https://github.com/iotsrg/hardax/releases)
2. Download the latest `hardax-v2.0.zip`
3. Extract and navigate to the directory

```bash
unzip hardax-v2.0.zip
cd hardax
```

## ADB Setup

### Linux

```bash
# Ubuntu/Debian
sudo apt update
sudo apt install android-tools-adb

# Fedora
sudo dnf install android-tools

# Arch Linux
sudo pacman -S android-tools
```

### macOS

```bash
# Using Homebrew
brew install android-platform-tools
```

### Windows

1. Download [Android SDK Platform Tools](https://developer.android.com/studio/releases/platform-tools)
2. Extract to `C:\adb\`
3. Add to PATH: `C:\adb\platform-tools`

## Device Preparation

### Enable USB Debugging

1. Go to **Settings** → **About Phone**
2. Tap **Build Number** 7 times to enable Developer Options
3. Go to **Settings** → **Developer Options**
4. Enable **USB Debugging**

### Connect Device

```bash
# Verify device connection
adb devices

# Expected output:
# List of devices attached
# XXXXXXXX    device
```

### Root Access (Optional)

HARDAX works on both rooted and non-rooted devices. Root access enables:
- Full network port scanning with process names
- Access to protected system files
- Complete certificate store auditing
- Enhanced malware detection

Supported root methods:
- Magisk (recommended)
- SuperSU
- adbd root (engineering builds)

## Network ADB Setup (Optional)

For wireless connections:

```bash
# On device (requires initial USB connection)
adb tcpip 5555

# Connect over network
adb connect <device-ip>:5555

# Verify
adb devices
```

## SSH Mode Setup (Optional)

For devices with SSH access (some POS terminals, custom builds):

```bash
# Install paramiko
pip3 install paramiko

# Use SSH mode
python3 hardax.py --mode ssh --host 192.168.1.100 --ssh-user admin --ssh-pass password
```

## Verify Installation

```bash
# Check Python version
python3 --version

# Check ADB
adb version

# Run HARDAX help
python3 hardax.py --help
```

Expected output:
```
HARDAX v2.0 - Android Security Configuration Auditor

Usage: hardax.py [OPTIONS]

Options:
  --serial SERIAL     Target specific device by serial number
  --mode MODE         Connection mode: adb (default) or ssh
  --host HOST         SSH host IP address
  --ssh-user USER     SSH username
  --ssh-pass PASS     SSH password
  --out DIR           Output directory for reports
  --skip-certs        Skip certificate audit
  --show-commands     Display commands being executed
  --help              Show this help message
```

## Troubleshooting

### "device unauthorized"

```bash
# Revoke USB debugging authorizations on device
# Settings → Developer Options → Revoke USB debugging authorizations
# Reconnect and accept the prompt on device

adb kill-server
adb start-server
adb devices
```

### "no devices found"

```bash
# Check USB connection and drivers
# Linux: Add udev rules
echo 'SUBSYSTEM=="usb", ATTR{idVendor}=="XXXX", MODE="0666", GROUP="plugdev"' | sudo tee /etc/udev/rules.d/51-android.rules
sudo udevadm control --reload-rules

# Restart ADB
adb kill-server
adb start-server
```

### Permission Denied (pip)

```bash
# Use user installation
pip3 install --user cryptography paramiko

# Or use virtual environment
python3 -m venv venv
source venv/bin/activate
pip install cryptography paramiko
```

---

**Next:** [[Usage]] - Learn how to run HARDAX