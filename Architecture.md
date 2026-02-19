# Architecture

- **Device interfaces**: `AdbDevice`, `SshDevice` implement `shell()` and `idString()`
- **Root detection**: tries adbd-root; probes `su`; detects Magisk context
- **Execution engine**: `executeWithFallback()` for net checks; `applyFilters()` emulates pipeline
- **Evaluation**: `runChecks()` computes statuses, counts; resilient progress output
- **Certificates**: `auditCertificates()` scans standard CA locations, reads DER/PEM, computes risk
- **Reports**: `writeTxtReport()`, `writeCsvReport()`, `writeHtmlReport()`

```mermaid
classDiagram
  class Device {+shell(cmd) +idString()}
  Device <|-- AdbDevice
  Device <|-- SshDevice
  class Executor {+executeWithFallback()}
  class Checks {+runChecks()}
  class Reports {+writeTxtReport()+writeCsvReport()+writeHtmlReport()}
  class Certs {+auditCertificates()}
```

## Tool Flow

```mermaid
flowchart TD
    A([Start HARDAX]) --> B{Mode?}
    B -->|ADB| C[USB/Network Connection]
    B -->|SSH| D[SSH Connection]
    C --> E[Detect Device]
    D --> E
    E --> F{Found?}
    F -->|No| G([Exit])
    F -->|Yes| H[Get Device Info]
    H --> I[Detect Root Status]
    I --> J[Load 18 JSON Files]
    J --> K[490 Security Checks]
    K --> L[For Each Check]
    L --> M{ADB Connected?}
    M -->|No| N[Auto-Reconnect]
    N -->|Fail| O[⚪ SKIPPED]
    M -->|Yes| P[Run Command]
    N -->|OK| P
    P --> Q[Capture Output]
    Q --> R{Evaluate}
    R -->|Empty + safe| S[✅ SAFE]
    R -->|Match pattern| S
    R -->|Null value| T[🟣 VERIFY]
    R -->|No match| U{Level?}
    U -->|critical| V[🔴 CRITICAL]
    U -->|warning| W[🟡 WARNING]
    U -->|info| X[🔵 INFO]
    S & T & V & W & X & O --> Y[Store Result]
    Y --> Z{More?}
    Z -->|Yes| L
    Z -->|No| AA[Certificate Audit]
    AA --> AB[Generate Reports]
    AB --> AC[TXT + CSV + HTML]
    AC --> AD([Done])
```

