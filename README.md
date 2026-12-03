<p align="center">
  <img src="docs/assets/banner.jpg" alt="Wristruder Banner" width="100%" />
</p>

<h1 align="center">Wristruder</h1>

<p align="center">
  <strong>Klipper & Moonraker command center on your wrist.</strong><br/>
  Wear OS smartwatch controller built for single- and multi-toolhead (IDEX / Toolchanger) 3D printers.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Platform-Wear%20OS%20(Android)-00e676?style=for-the-badge&logo=wearos&logoColor=black" alt="Wear OS" />
  <img src="https://img.shields.io/badge/Firmware-Klipper%20%2F%20Moonraker-1a1a1a?style=for-the-badge&logo=klipper&logoColor=white" alt="Klipper" />
  <img src="https://img.shields.io/badge/Status-Beta%20Development-ffab00?style=for-the-badge" alt="Status" />
  <img src="https://img.shields.io/badge/License-MIT-blue?style=for-the-badge" alt="License" />
</p>

---

## ✨ Features

* **Multi-Toolhead Ready:** Native support for **IDEX** (`Single` / `Copy` / `Mirror`, `T0`/`T1`) and multi-extruder setups.
* **Animated Standby Face:** Expressive status face with live nozzle and bed telemetry at a glance.
* **Live Telemetry & Charts:** Real-time temperature graphs (`T0`, `T1`, `Bed`, and host/MCU sensors like RPi).
* **Full Machine Control:**
  * Independent axis jogging (`X`, `Y`, `Z`), homing (`G28`, `Z-TILT`, `ABL`), and `Motors Off (M84)`.
  * Live tuning: `Z-Offset`, `Speed`, `Flow`, `Fans`, and `Chamber LED` / `LED Effects`.
  * `G-code Files`, `Spoolman` integration, `Macros`, and live `Chamber Cam` preview.
* **Hardware Safety First:** Cold-extrusion and motion interlocks and protected emergency stop (`M112`).

---

## 📸 Screenshots

| Standby & Telemetry | Thermal Sensors | Motion & Homing | Chamber Cam |
| :---: | :---: | :---: | :---: |
| <img src="docs/assets/screen_standby.png" width="160"/> | <img src="docs/assets/screen_temps.png" width="160"/> | <img src="docs/assets/screen_motion.png" width="160"/> | <img src="docs/assets/screen_cam.png" width="160"/> |

---

## 🗺️ Roadmap (Towards Google Play Beta)

- [x] Core Moonraker WebSocket connection & multi-printer support
- [x] IDEX controls (`T0`/`T1`, `Single`/`Copy`/`Mirror`) & Spoolman
- [x] Live camera feed & LED effects
- [ ] **Global Zero-Navigation E-STOP** & full hardware safety interlocks
- [ ] **2D Bed Mesh (ABL) Heatmap** viewer
- [ ] Rotary input (Digital Crown / Bezel) support for precise tuning
- [ ] Wear OS Tiles, Complications & Ongoing Activity notifications
- [ ] Google Play Store Closed Beta release

---

## ⚠️ Safety Disclaimer

This software sends real-time motion, heating, and emergency commands to physical 3D printers. Always verify your Klipper safety limits (`max_temp`, `min_extrude_temp`, endstops) and never leave an unattended printer relying solely on remote software controls.

---

## 🤝 Contributing & Bug Reports

Found a UI issue on your watch or a Moonraker edge case?  
Check [CONTRIBUTING.md](CONTRIBUTING.md) and open an issue using the templates in the **Issues** tab.

## 📄 License

Distributed under the MIT License. See [LICENSE](LICENSE) for more information.
