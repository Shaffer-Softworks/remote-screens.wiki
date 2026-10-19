# Kiosk and enrollment

**Kiosk lock** keeps the tablet on Remote Screens (strongest as Android *device owner*; otherwise screen pinning). Set a **Kiosk PIN** to unlock locally.

![Enroll panel](https://raw.githubusercontent.com/Shaffer-Softworks/remote-screens/main/docs/screenshots/editor-enroll.png)

### QR enrollment

Factory-reset tablet, no Google account. In the editor: **Tablets** → **Enroll a tablet** → optional Wi‑Fi → **Show QR code**. On the Welcome screen, tap six times and scan.

### adb

```sh
./scripts/enroll-device-owner.sh --fresh remote-screens.apk
```

Details: [addon/DOCS.md](https://github.com/Shaffer-Softworks/remote-screens/blob/main/addon/DOCS.md#kiosk-lock).
