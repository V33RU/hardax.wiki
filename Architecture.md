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
