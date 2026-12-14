# Contributing to Wristruder

Bug reports, Wear OS device ergonomics feedback, translation fixes, and documentation improvements are welcome.

> **Note:** This public repository hosts Wristruder's documentation, screenshots, privacy/security policies, and issue tracker for the Google Play Closed Beta.

## How to Report a UI or Moonraker Bug

Because Wear OS watches vary in screen diameter, DPI, and hardware buttons, please include:
1. **Watch model & Wear OS version** (e.g., Galaxy Watch6 Classic `SM_R960`, Pixel Watch 2/3).
2. **Wristruder version / build** (visible in **Printers & Settings → About Wristruder**).
3. **Screenshot or short video** of the clipping, overlap, or error state.
4. **Printer kinematics & connection mode** (Cartesian, CoreXY, IDEX / TRIDEX, Toolchanger; LAN HTTP/WS, HTTPS/WSS, or Demo Mode) and whether a Chamber heater or sensor is configured.

## Safety & Ergonomics Guidelines

When proposing UI changes, feature requests, or translation edits:
1. Keep all interactive elements inside the circular Wear OS safe area on the `#000000` OLED theme.
2. Never propose bypassing hardware safety interlocks: `Hold 1.5 s E-STOP`, confirmation dialogs for destructive actions, the `5 s` stale-telemetry lockout, and cold-extrude guards are mandatory.
3. Keep strings concise across all 10 supported languages (`en`, `pl`, `de`, `es`, `fr`, `it`, `cs`, `pt-rBR`, `uk`, `ja`) to avoid truncation on 450–480 px round screens.

## Reporting Security or Hardware Safety Issues

Do not open a public issue for security vulnerabilities or hardware safety bugs (such as bypassed heating/extrusion interlocks or non-responsive E-STOP). Follow [SECURITY.md](SECURITY.md) to report them privately.
