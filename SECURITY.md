# Security & Hardware Safety Policy

## Reporting a Vulnerability
If you discover a security vulnerability (e.g., API key exposure, insecure network handling) or a **hardware safety bug** (e.g., unintended heater activation, bypassed cold-extrusion interlock, or non-responsive E-STOP), please do **not** open a public issue.

Instead, report it privately via GitHub Security Advisories (**Security → Advisories → Report a vulnerability**).

## Scope
- Moonraker API key / token storage on Wear OS
- Local network communication (`HTTP`/`WS`)
- Destructive G-code execution guards (`M112`, `FIRMWARE_RESTART`, extrusion & homing interlocks)
