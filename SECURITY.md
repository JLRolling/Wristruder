# Security & Hardware Safety Policy

## Reporting a Vulnerability
If you discover a security vulnerability (e.g., API key exposure, insecure network handling) or a **hardware safety bug** (e.g., unintended heater activation, bypassed cold-extrusion interlock, or non-responsive E-STOP), please do **not** open a public issue.

Instead, report it privately via GitHub Security Advisories (**Security > Advisories > Report a vulnerability**).

## Scope
- Moonraker API key / token storage on Wear OS (Tink AEAD `AES256_GCM` with Android Keystore)
- Local network communication (`HTTP` / `WS`), mDNS discovery and the `LocalPairingWebServer` used for Web QR pairing
- Rust core `rust/klipper-core` (UniFFI boundary) and the Kotlin modules `core/*`, `feature/*`, `wear-surfaces`, `app`
- Safety paths: `Hold 1.5 s E-STOP` (`M112`), `Back x2` / `STEM_1..3` / `"Wristruder E-STOP"` shortcut, `503` shutdown recovery overlay, `5 s` stale-telemetry lockout, `SafetyConfirmDialog`
- Destructive G-code execution guards (`M112`, `FIRMWARE_RESTART`, extrusion & homing interlocks)
- Background monitoring (`MonitorForegroundService`) and notification content
