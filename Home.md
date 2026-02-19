<html><head></head><body><h1>HARDAX - Hardening Audit eXaminer</h1>
&lt;p align="center"&gt;
  &lt;img src="https://img.shields.io/badge/version-2.0-blue.svg" alt="Version 2.0"&gt;
  &lt;img src="https://img.shields.io/badge/python-3.6+-green.svg" alt="Python 3.6+"&gt;
  &lt;img src="https://img.shields.io/badge/platform-Android-brightgreen.svg" alt="Android"&gt;
  &lt;img src="https://img.shields.io/badge/checks-537+-orange.svg" alt="537+ Checks"&gt;
  &lt;img src="https://img.shields.io/badge/license-MIT-blue.svg" alt="MIT License"&gt;
&lt;/p&gt;
<h2>Overview</h2>
<p><strong>HARDAX</strong> (Hardening Audit eXaminer) is a comprehensive Android security configuration auditor designed for penetration testers, security researchers, and compliance auditors. It performs <strong>537+ security checks</strong> across <strong>19 categories</strong> to assess the security posture of Android devices.</p>
<h2>Key Features</h2>

Feature | Description
-- | --
🔍 537+ Security Checks | Comprehensive coverage across 19 security categories
📱 Multi-Device Support | POS terminals, smartphones, IoT, automotive, medical devices
🔌 Dual Connection Modes | ADB (USB/Network) and SSH support
📊 Multiple Report Formats | TXT, CSV, and interactive HTML reports
🔐 Root Detection | Auto-detects and leverages root access when available
📜 Certificate Auditing | Full CA certificate analysis with expiry tracking
🧩 Extensible | Add custom checks via simple JSON files
🎯 PCI-DSS Ready | Includes POS-specific compliance checks


<h2>Sample Output</h2>
<pre><code>╔══════════════════════════════════════════════════════════════╗
║                    HARDAX v2.0 - Security Audit              ║
╠══════════════════════════════════════════════════════════════╣
║  Device: Pixel 6 Pro (raven)                                 ║
║  Android: 14 | API: 34 | Build: UQ1A.240205.004              ║
║  Root: magisk (v26.4)                                        ║
╠══════════════════════════════════════════════════════════════╣
║  ✓ SAFE: 312    ⚠ WARNING: 89    ✗ CRITICAL: 23             ║
║  ? VERIFY: 45   ℹ INFO: 68                                   ║
╚══════════════════════════════════════════════════════════════╝
</code></pre>
<h2>Documentation</h2>
<ul>
<li>[[Installation]] - Setup and requirements</li>
<li>[[Usage]] - Command-line options and examples</li>
<li>[[Check Categories]] - Detailed breakdown of all checks</li>
<li>[[Output Formats]] - Report types and interpretation</li>
<li>[[Extending HARDAX]] - Adding custom security checks</li>
<li>[[FAQ]] - Frequently asked questions</li>
</ul>
<h2>Author</h2>
<p><strong>Mr-IoT</strong> | <a href="https://github.com/iotsrg">IOTSRG</a> (IoT Security Research Group)</p>
<h2>License</h2>
<p>MIT License - See <a href="https://claude.ai/blob/main/LICENSE">LICENSE</a> for details.</p>
<hr>
&lt;p align="center"&gt;
  &lt;b&gt;Made with ❤️ for the Security Research Community&lt;/b&gt;
&lt;/p&gt;</body></html># HARDAX - Hardening Audit eXaminer

<p align="center">
  <img src="https://img.shields.io/badge/version-2.0-blue.svg" alt="Version 2.0">
  <img src="https://img.shields.io/badge/python-3.6+-green.svg" alt="Python 3.6+">
  <img src="https://img.shields.io/badge/platform-Android-brightgreen.svg" alt="Android">
  <img src="https://img.shields.io/badge/checks-537+-orange.svg" alt="537+ Checks">
  <img src="https://img.shields.io/badge/license-MIT-blue.svg" alt="MIT License">
</p>

## Overview

**HARDAX** (Hardening Audit eXaminer) is a comprehensive Android security configuration auditor designed for penetration testers, security researchers, and compliance auditors. It performs **537+ security checks** across **19 categories** to assess the security posture of Android devices.

## Key Features

| Feature | Description |
|---------|-------------|
| 🔍 **537+ Security Checks** | Comprehensive coverage across 19 security categories |
| 📱 **Multi-Device Support** | POS terminals, smartphones, IoT, automotive, medical devices |
| 🔌 **Dual Connection Modes** | ADB (USB/Network) and SSH support |
| 📊 **Multiple Report Formats** | TXT, CSV, and interactive HTML reports |
| 🔐 **Root Detection** | Auto-detects and leverages root access when available |
| 📜 **Certificate Auditing** | Full CA certificate analysis with expiry tracking |
| 🧩 **Extensible** | Add custom checks via simple JSON files |
| 🎯 **PCI-DSS Ready** | Includes POS-specific compliance checks |

## Quick Start

```bash
# Clone the repository
git clone https://github.com/iotsrg/hardax.git
cd hardax

# Connect your Android device via USB
adb devices

# Run the audit
python3 hardax.py
```

## Supported Devices

| Category | Examples |
|----------|----------|
| **POS Terminals** | PAX, Verifone, Ingenico, Sunmi, Newland, Clover, Square |
| **Smartphones** | Samsung, Pixel, OnePlus, Xiaomi, Huawei, etc. |
| **IoT Devices** | Android Things, AOSP-based smart devices |
| **Automotive** | Android Auto head units, infotainment systems |
| **Medical** | Android-based clinical devices |
| **Enterprise** | Collaboration panels (Poly, Neat, Webex) |
| **Wearables** | Wear OS devices |

## Check Categories

HARDAX performs checks across **19 security categories**:

| Category | Checks | Focus Area |
|----------|--------|------------|
| SYSTEM | 89+ | Kernel hardening, TEE, memory protection |
| NETWORK | 74+ | Open ports, WiFi, VPN, protocols |
| PRIVACY | 51+ | Biometrics, location, sensors |
| APPS | 50+ | Permissions, overlays, package security |
| BLUETOOTH | 29 | BLE/Classic security, KNOB prevention |
| SELINUX | 25 | Policy enforcement, audit logs |
| POS_SECURITY | 24+ | PCI-DSS, payment apps, kiosk mode |
| BOOT_SECURITY | 19 | Verified boot, AVB, dm-verity |
| MALWARE | 16+ | Frida, Xposed, RATs, root cloaking |
| [[See all categories →](https://claude.ai/chat/Check-Categories)](Check-Categories) | | |

## Sample Output

```
╔══════════════════════════════════════════════════════════════╗
║                    HARDAX v2.0 - Security Audit              ║
╠══════════════════════════════════════════════════════════════╣
║  Device: Pixel 6 Pro (raven)                                 ║
║  Android: 14 | API: 34 | Build: UQ1A.240205.004              ║
║  Root: magisk (v26.4)                                        ║
╠══════════════════════════════════════════════════════════════╣
║  ✓ SAFE: 312    ⚠ WARNING: 89    ✗ CRITICAL: 23             ║
║  ? VERIFY: 45   ℹ INFO: 68                                   ║
╚══════════════════════════════════════════════════════════════╝
```

## Documentation

- [[Installation]] - Setup and requirements
- [[Usage]] - Command-line options and examples
- [[Check Categories]] - Detailed breakdown of all checks
- [[Output Formats]] - Report types and interpretation
- [[Extending HARDAX]] - Adding custom security checks
- [[FAQ]] - Frequently asked questions

## Author

**Mr-IoT** | [[IOTSRG](https://github.com/iotsrg)](https://github.com/iotsrg) (IoT Security Research Group)