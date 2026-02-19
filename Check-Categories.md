# Check Categories

HARDAX performs **537+ security checks** across **19 categories**. This page provides detailed information about each category.

## Category Overview

| Category | Checks | JSON File | Focus Area |
|----------|--------|-----------|------------|
| [SYSTEM](#system) | 89+ | `system.json` | Kernel hardening, TEE, memory protection |
| [NETWORK](#network) | 74+ | `network.json` | Ports, WiFi, VPN, protocols |
| [PRIVACY](#privacy) | 51+ | `privacy.json` | Biometrics, location, sensors |
| [APPS](#apps) | 50+ | `apps.json` | Permissions, overlays, packages |
| [BLUETOOTH](#bluetooth) | 29 | `bluetooth.json` | BLE/Classic security |
| [SELINUX](#selinux) | 25 | `selinux.json` | Policy enforcement |
| [POS_SECURITY](#pos_security) | 24+ | `pos_security.json` | PCI-DSS, payment security |
| [STORAGE](#storage) | 21 | `storage.json` | Encryption, partitions |
| [CIS_BENCHMARK](#cis_benchmark) | 20 | `cis_benchmark.json` | CIS Android v1.6.0 |
| [BOOT_SECURITY](#boot_security) | 19 | `boot_security.json` | Verified boot, AVB |
| [MALWARE](#malware) | 16+ | `malware.json` | Frida, Xposed, RATs |
| [USB_SECURITY](#usb_security) | 14 | `usb_security.json` | USB debugging, MTP |
| [DEVICE_MANAGEMENT](#device_management) | 13 | `device_management.json` | MDM, profiles |
| [CRYPTOGRAPHY](#cryptography) | 12 | `cryptography.json` | Algorithms, keystore |
| [CERTIFICATE_AUDIT](#certificate_audit) | 11 | `certificate_audit.json` | CA certificates |
| [INPUT](#input) | 9 | `input.json` | Keyboard, accessibility |
| [NFC_SECURITY](#nfc_security) | 7 | `nfc_security.json` | NFC, secure element |
| [ADB_SECURITY](#adb_security) | 4 | `adb_security.json` | Debug keys, network ADB |
| [FORENSIC_INDICATORS](#forensic_indicators) | 22 | `forensic_indicators.json` | Crash analysis, tampering |

---

## SYSTEM

**File:** `system.json` | **Checks:** 89+

Core system security configuration and kernel hardening.

### Key Checks

| Check | Level | Description |
|-------|-------|-------------|
| ASLR Status | critical | Address Space Layout Randomization |
| Kernel KASLR | critical | Kernel address randomization |
| SELinux Mode | critical | Enforcing vs Permissive |
| Developer Options | warning | Should be disabled in production |
| Emulator Detection | warning | Goldfish/Ranchu hardware detection |
| TEE Implementation | critical | Trusted Execution Environment |
| Memory Protection | critical | Stack canaries, NX bit |
| SIM State | info | SIM card presence and status |
| Build Properties | info | Fingerprint, tags, type |

### Example Output
```
[SYSTEM] ✓ ASLR Enabled: 2 (full randomization)
[SYSTEM] ✓ SELinux: Enforcing
[SYSTEM] ⚠ Developer Options: Enabled
[SYSTEM] ✗ USB Debugging: Enabled
```

---

## NETWORK

**File:** `network.json` | **Checks:** 74+

Network configuration, open ports, and protocol security.

### Key Checks

| Check | Level | Description |
|-------|-------|-------------|
| Open Listening Ports | info | All TCP/UDP listeners |
| Remote Desktop Ports | critical | RDP, VNC, SSH exposure |
| WiFi Security | warning | Open networks, WEP usage |
| VPN Configuration | info | Always-on VPN status |
| DNS Configuration | info | DNS servers in use |
| Active Connections | warning | External ESTABLISHED connections |
| MQTT/CoAP Ports | warning | IoT protocol exposure |
| ARP Table | info | Network neighbors |

### Protocol Coverage

- **Standard:** TCP, UDP, HTTP/HTTPS
- **IoT:** MQTT, CoAP, Zigbee
- **Industrial:** CAN bus, Modbus
- **Medical:** HL7, DICOM

---

## PRIVACY

**File:** `privacy.json` | **Checks:** 51+

Privacy-related settings and sensor access.

### Key Checks

| Check | Level | Description |
|-------|-------|-------------|
| Screen Lock | critical | Lock screen enabled |
| Biometric Enrolled | info | Fingerprint/Face registered |
| Location Services | warning | GPS, network location |
| Camera Access | warning | Apps with camera permission |
| Microphone Usage | critical | Active audio recording |
| Clipboard Access | warning | Notification listeners |
| Sensor Activity | info | Accelerometer, gyroscope usage |

---

## APPS

**File:** `apps.json` | **Checks:** 50+

Application security and permission analysis.

### Key Checks

| Check | Level | Description |
|-------|-------|-------------|
| Overlay Permission | critical | SYSTEM_ALERT_WINDOW grants |
| Unknown Sources | warning | Sideloading enabled |
| Debuggable Apps | critical | Debug-enabled packages |
| Backup Enabled | warning | allowBackup=true apps |
| Dangerous Permissions | warning | Combined permission analysis |
| Package Verification | info | Play Protect status |

### Permission Combinations Flagged

- CAMERA + INTERNET (potential skimming)
- SMS + INTERNET (premium SMS fraud)
- ACCESSIBILITY + INTERNET (remote control)

---

## BLUETOOTH

**File:** `bluetooth.json` | **Checks:** 29

Bluetooth Classic and BLE security.

### Key Checks

| Check | Level | Description |
|-------|-------|-------------|
| BR/EDR Secure Connections | critical | KNOB attack prevention |
| BLE Privacy | warning | MAC address randomization |
| Discoverable Mode | warning | Device visibility |
| Paired Devices | info | Bonded device count |
| SSP Mode | critical | Secure Simple Pairing |
| Bluetooth Stack | warning | BlueDroid vulnerabilities |

### Attack Detection

- **KNOB Attack:** Key Negotiation of Bluetooth
- **BIAS Attack:** Bluetooth Impersonation AttackS
- **BlueBorne:** Remote code execution vectors

---

## SELINUX

**File:** `selinux.json` | **Checks:** 25

SELinux/SEAndroid policy enforcement.

### Key Checks

| Check | Level | Description |
|-------|-------|-------------|
| Enforcement Mode | critical | Enforcing required |
| Policy Version | info | SEPolicy version |
| Denial Count | warning | AVC denial spike detection |
| Boot Enforcement | critical | Kernel enforcing flag |
| Context Verification | info | Security context labels |

---

## POS_SECURITY

**File:** `pos_security.json` | **Checks:** 24+

Point-of-Sale specific security and PCI-DSS compliance.

### Key Checks

| Check | Level | Description |
|-------|-------|-------------|
| TEE Implementation | critical | Hardware-backed security |
| Kiosk Mode | warning | Lock task mode |
| Payment Apps | info | Installed payment packages |
| PAN Data in Logs | critical | Card number detection |
| PAN Data in SQLite | critical | Database card storage |
| Screen Recording | critical | Active screen capture |
| Memory Scrapers | critical | RAM scraping malware |
| Remote Desktop | critical | RDP/VNC exposure |
| Hotspot Disabled | critical | WiFi AP status |
| PAX CVE-2023-42134 | critical | Unsigned partition access |

### PCI-DSS Mapping

| PCI-DSS | HARDAX Check |
|---------|--------------|
| 1.1.6 | Open Listening Ports |
| 2.2.7 | Remote Desktop Ports |
| 3.4 | PAN Data in Logs/SQLite |
| 4.1 | Encryption in Transit |

---

## MALWARE

**File:** `malware.json` | **Checks:** 16+

Malware, rootkits, and hooking framework detection.

### Key Checks

| Check | Level | Description |
|-------|-------|-------------|
| Frida Server | critical | Dynamic instrumentation |
| Frida Ports | critical | 27042/27043 listeners |
| Xposed Framework | critical | System-wide hooks |
| LSPosed Modules | critical | Modern Xposed replacement |
| Root Management | critical | SuperSU, Magisk apps |
| Root Cloaking | critical | Hide root apps |
| Memory Scrapers | critical | POS malware processes |
| Keyloggers | critical | Input capture processes |
| RATs | critical | Remote access tools |
| Hidden Icon Apps | warning | No launcher entry |
| Crypto Miners | critical | xmrig, coinhive |
| PixPirate | critical | Brazilian banking trojan |

### Known Malware Signatures

```
BlackPOS, Alina, vSkimmer, Dexter, TreasureHunt,
FastPOS, RawPOS, PoSeidon, Backoff, JackPOS,
Punkey, Multigrain, CenterPOS, MalumPOS
```

---

## BOOT_SECURITY

**File:** `boot_security.json` | **Checks:** 19

Verified boot, bootloader, and integrity verification.

### Key Checks

| Check | Level | Description |
|-------|-------|-------------|
| Bootloader Lock | critical | Locked status |
| Verified Boot | critical | AVB/dm-verity |
| Boot Mode | warning | Normal vs fastboot/recovery |
| OEM Unlock | critical | Unlock allowed status |
| Rollback Index | info | Anti-rollback protection |

---

## CERTIFICATE_AUDIT

**File:** `certificate_audit.json` + runtime scan | **Checks:** 11+

CA certificate analysis and pinning bypass detection.

### Scanned Locations

```
/system/etc/security/cacerts/
/system/etc/security/cacerts_google/
/apex/com.android.conscrypt/cacerts/
/vendor/etc/security/cacerts/
/product/etc/security/cacerts/
/data/misc/user/*/cacerts-added/
/data/misc/keychain/cacerts-added/
/data/misc/keystore/user_*/
```

### Analysis Performed

| Check | Description |
|-------|-------------|
| User Certificates | User-installed CAs (MITM risk) |
| Expired Certificates | Past validity date |
| Expiring Soon | < 30 days remaining |
| Self-Signed | Non-trusted issuers |
| Weak Algorithms | SHA1, MD5 signatures |

---

## FORENSIC_INDICATORS

**File:** `forensic_indicators.json` | **Checks:** 22

Crash analysis, tampering detection, and anomaly indicators.

### Key Checks

| Check | Level | Description |
|-------|-------|-------------|
| Reboot Count | info | Boot counter analysis |
| System Crashes | warning | Dropbox crash count |
| Kernel Panics | critical | Exploitation indicators |
| Native Tombstones | warning | Buffer overflow indicators |
| Clipboard Data | warning | Sensitive data in clipboard |
| Logcat Keywords | warning | Exploit-related strings |
| SELinux Denials | warning | Privilege escalation attempts |
| Temp Artifacts | critical | /data/local/tmp suspicious files |

---

## Other Categories

### USB_SECURITY
USB debugging, MTP, gadget mode, serial ports.

### DEVICE_MANAGEMENT
MDM enrollment, managed accounts, work profiles.

### CRYPTOGRAPHY
Encryption algorithms, keystore, StrongBox, credentials.

### INPUT
Keyboard security, accessibility services, input methods.

### NFC_SECURITY
NFC state, Android Beam, secure element access.

### ADB_SECURITY
ADB keys, network ADB, debugging state.

### CIS_BENCHMARK
CIS Android Benchmark v1.6.0 controls (89% coverage).

---

**Next:** [[Output Formats]] - Understanding HARDAX reports