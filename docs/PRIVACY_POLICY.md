# Privacy Policy - Wristruder

**Effective date:** 2026-12-14

Wristruder is a standalone, local-first Wear OS controller for 3D printers running Klipper and Moonraker. There is no developer backend: the app has no accounts, no cloud service and no server operated by the developer.

1. **Data collection:** Wristruder does **not** collect, transmit or sell personal data, analytics or telemetry to the developer or to any third party.
2. **Local storage:** Printer addresses, ports and optional Moonraker API keys or tokens are stored only on your watch. Credentials are encrypted with Tink AEAD (`AES256_GCM`) using a key held in the Android Keystore.
3. **Network access:** The app communicates only with the Moonraker server (and the printer-side services it exposes, such as camera streams) that you configure or pair on your local network. mDNS discovery and the local QR pairing web server operate on the local network only.
4. **Permissions:**
   * `POST_NOTIFICATIONS` - print alerts (Filament Runout, Print Complete, Error Shutdown, Pause).
   * `FOREGROUND_SERVICE_DATA_SYNC` - the `MonitorForegroundService` that keeps print monitoring alive in the background.
5. **Demo Mode:** The offline **Demo Mode** (`TRIDEX`) uses simulated data, needs no printer and makes no network connection. Enable it from the onboarding guide or printer setup to try the app without any data entered.
6. **Deleting your data:** Remove a printer in `Printers & Settings` to delete its stored address and credentials, or uninstall the app to remove all local data.
7. **Contact:** For questions regarding this policy, please open an issue in the official Wristruder GitHub repository.
