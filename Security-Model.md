# Security Model

- Commands are executed on the target via **ADB shell** or **SSH**.
- Root detection probes minimal identity information (`id`, `id -u`, potential Magisk context) and uses root only to enhance coverage.
- Outputs are **locally** processed for matching and filtering; sensitive data is not exfiltrated.
- Reports are stored locally under `--out`.
- Certificate audit reads system CA directories and user CA stores; DER/PEM parsing is in-memory.
