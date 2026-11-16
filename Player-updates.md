# Player updates

Tablets download the player APK from the add-on when a newer `versionCode` is available, signed with the same key as the installed app.

After an update the player must complete Hello → Welcome on a fresh WebSocket. If it sits on **Connecting**, force a reconnect (or restart the app). The startup watchdog replaces a socket that never answers Welcome.

More detail: [addon/DOCS.md](https://github.com/Shaffer-Softworks/remote-screens/blob/main/addon/DOCS.md) (Updating the tablets) and [[Troubleshooting]].
