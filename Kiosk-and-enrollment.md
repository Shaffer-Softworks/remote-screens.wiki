# Kiosk and enrollment

- **Kiosk lock** keeps the tablet on Remote Screens (lock task when device owner, otherwise screen pinning). Optional **Kiosk PIN** unlocks locally.
- **QR enroll** (factory-reset tablet, tap Welcome six times) or **adb** (`scripts/enroll-device-owner.sh`). Details and screenshot: [addon/DOCS.md](https://github.com/Shaffer-Softworks/remote-screens/blob/main/addon/DOCS.md#kiosk-lock).
- **Tablets → ADB** in the editor is wireless debugging / install / logcat for a paired tablet — separate from the enroll script.

![Enroll](https://raw.githubusercontent.com/Shaffer-Softworks/remote-screens/main/docs/screenshots/editor-enroll.png)
