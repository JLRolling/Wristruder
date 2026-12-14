<p align="center">
  <img src="docs/assets/banner.jpg" alt="Wristruder Banner" width="100%" />
</p>

<h1 align="center">Wristruder</h1>

<p align="center">
  <strong>Klipper & Moonraker command center on your wrist.</strong><br/>
  Standalone Wear OS controller built for single- and multi-toolhead (IDEX / TRIDEX) 3D printers.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Platform-Wear%20OS%20(Android)-00e676?style=for-the-badge&logo=wearos&logoColor=black" alt="Wear OS" />
  <img src="https://img.shields.io/badge/Firmware-Klipper%20%2F%20Moonraker-1a1a1a?style=for-the-badge&logo=klipper&logoColor=white" alt="Klipper" />
  <img src="https://img.shields.io/badge/Status-Closed%20Beta-ffab00?style=for-the-badge" alt="Status" />
  <img src="https://img.shields.io/badge/License-MIT-blue?style=for-the-badge" alt="License" />
</p>

---

## ✨ Features

* **Standalone, local-first Wear OS client:** Built with Kotlin, Jetpack Compose for Wear Material 3, and a native Rust core (`klipper-core` via UniFFI) for `arm64-v8a`, `armeabi-v7a`, and `x86_64`. Connects directly from your watch to your Moonraker server without any cloud backend.
* **Multi-extruder / IDEX / TRIDEX:** Active tool switching (`T0` / `T1`) and per-tool telemetry. **Chamber** support for both controllable (`heater_generic chamber`) and sensor-only (`temperature_sensor chamber`) setups.
* **Ergonomic temperature control:** Overview tiles, presets, and one-tap Cooldown, plus a dedicated heater editor with rotary bezel/crown support (`±1°` / `±5°`), `−` / `+` buttons, `0°C` quick clear, a `123` numeric keypad, and single-command `Set`.
* **Favorite Macros:** Dedicated `★ Favorite Macros` view with per-printer pinned favorites (one tap when idle, confirmation dialog when printing or paused), alongside the full `Macros & Host` screen with star pinning, power devices, and Klipper/Host actions.
* **Live HUD & control:** KNOMI-style status face, live thermal sensor chart (`T0` / `T1` / Bed), Print Details (`M117` message), Move/Jog & Home, Extruder & Filament (Load / Retract with cold-extrude guard), Tuning, 2D Bed Mesh heatmap, `G-code Files` with thumbnails and metadata, Spoolman, and Camera stream.
* **Hardware safety:**
  * `Hold 1.5 s E-STOP` (`M112`) on the Live HUD, Quick Actions, Move/Jog, Extruder, and Tuning screens.
  * `Back x2` on the main screen, physical `STEM_1..3` hardware buttons, and an optional `"Wristruder E-STOP"` launcher shortcut (compatible with Galaxy Watch `Home x2`).
  * `503` shutdown recovery overlay, `5 s` stale-telemetry lockout, and confirmation dialogs for every destructive action.
* **Background print monitoring:** Foreground print monitor service with local watch alerts for Filament Runout, Print Complete, Error Shutdown, and Pause, plus a Wear OS Glance tile widget and watch face Complication (`NO FIL!` / `ERR!`).
* **Onboarding & Demo Mode:** 4-slide interactive onboarding guide and an offline **Demo Mode** (`TRIDEX`) that lets you explore every screen without a printer.
* **10 languages:** English, Polish, German, Spanish, French, Italian, Czech, Portuguese (BR), Ukrainian, and Japanese.
* **Pairing & local security:** Web QR pairing portal, mDNS/`/24` LAN discovery, and credentials encrypted at rest using Tink AEAD (`AES256_GCM`) backed by the Android Keystore.

---

## 📸 Screenshots

Captured on a real Samsung Galaxy Watch6 Classic (`SM_R960`, 480x480) connected to a TRIDEX IDEX printer.

| Live HUD | Print Details | Quick Actions | Control Hub |
| :---: | :---: | :---: | :---: |
| <img src="docs/screenshots/01_live_hud.png" width="200"/> | <img src="docs/screenshots/02_job_details.png" width="200"/> | <img src="docs/screenshots/03_quick_actions.png" width="200"/> | <img src="docs/screenshots/04_control_hub.png" width="200"/> |

| Temperatures | Heater Edit | Bed Mesh | Extruder & Filament |
| :---: | :---: | :---: | :---: |
| <img src="docs/screenshots/05_temperatures.png" width="200"/> | <img src="docs/screenshots/06_heater_edit.png" width="200"/> | <img src="docs/screenshots/07_bed_mesh.png" width="200"/> | <img src="docs/screenshots/08_extruder.png" width="200"/> |

| Favorite Macros | Macros & Host | G-code Files |
| :---: | :---: | :---: |
| <img src="docs/screenshots/09_favorite_macros.png" width="200"/> | <img src="docs/screenshots/10_macros_host.png" width="200"/> | <img src="docs/screenshots/11_files.png" width="200"/> |

---

## 🚀 Requirements & Closed Beta

* **Watch:** Wear OS 3.0+ (Android 11 / API 30 or newer).
* **Printer:** Klipper + Moonraker reachable on your local network (or via HTTPS/WSS reverse proxy).
* **Try without a printer:** Enable **Demo Mode (Offline)** from the onboarding guide or **Printers & Settings** to evaluate the full interface with simulated `TRIDEX` telemetry.

---

## 📲 Installation (Closed Beta APK)

Download the latest signed `.apk` from the [**Releases**](https://github.com/JLRolling/Wristruder/releases/latest) page.

### Option A — From your Android phone (no PC required)
1. On your watch, open **Settings → About watch → Software information** and tap **Software version** (or **Build number**) 7 times to enable **Developer options**.
2. Go to **Settings → Developer options** and enable **ADB debugging** and **Debug over Wi-Fi** (or **Wireless debugging**). Note the watch's IP address and port.
3. On your phone, install **Wear Installer 2** (or **Bugjaeger**) from Google Play, select the downloaded `Wristruder-v1.0.0-beta.apk`, enter your watch IP/port, and install.

### Option B — From a PC via ADB
1. Enable **Developer options → ADB debugging → Wireless debugging** on your watch (keep the watch and PC on the same Wi-Fi network).
2. Pair and connect (use the pairing code & port shown under **Wireless debugging → Pair new device** on Wear OS 4+):
   ```powershell
   adb pair <WATCH_IP>:<PAIR_PORT>
   adb connect <WATCH_IP>:<CONNECT_PORT>
   adb install -r Wristruder-v1.0.0-beta.apk
   ```
3. *(Recommended)* Disable **ADB debugging** in Developer options once installation finishes.

---

## 🗺 Roadmap (Towards Google Play Beta)

- [x] Core Moonraker WebSocket connection & multi-printer support
- [x] IDEX / TRIDEX controls (`T0` / `T1`), Chamber support & Spoolman
- [x] Live camera feed & LED effects
- [x] **Zero-navigation E-STOP** (`Hold 1.5 s`, `Back x2`, `STEM_1..3`) & full hardware safety interlocks
- [x] **2D Bed Mesh (ABL) Heatmap** viewer
- [x] Rotary input (Digital Crown / Bezel) for temperature tuning
- [x] Favorite Macros & `Macros & Host`
- [x] Background print monitoring, Glance widget & Complication
- [x] Offline Demo Mode & 10 languages
- [ ] Google Play Store Closed Beta release

---

## ⚠ Safety Disclaimer

This software sends real-time motion, heating, and emergency commands to physical 3D printers. Always verify your Klipper safety limits (`max_temp`, `min_extrude_temp`, endstops) and never leave an unattended printer relying solely on remote software controls.

---

## 🔒 Privacy & Security

* [Privacy Policy](docs/PRIVACY_POLICY.md) — zero telemetry, no developer backend, local-only credential storage.
* [Security & Hardware Safety Policy](SECURITY.md) — how to privately report security or hardware safety issues.

---

## 🤝 Contributing & Bug Reports

Found a UI clipping issue on your watch or a Moonraker edge case?  
Check [CONTRIBUTING.md](CONTRIBUTING.md) and open an issue using the templates in the **Issues** tab.

## 📄 License

Distributed under the MIT License. See [LICENSE](LICENSE) for more information.
