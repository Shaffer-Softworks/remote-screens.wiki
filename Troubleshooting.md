# Troubleshooting

- **Pairing code never appears** — tablet must reach the player port (Supervisor **8100**, or your mapped port). Check firewall and tablet Wi‑Fi.
- **Notification “offline” / never arrives later** — offline paired tablets are **queued** in the add-on and flushed on reconnect (in-memory queue). Confirm add-on, integration, and player versions together; see [[Device-notifications]].
- **Stuck on Connecting after APK update** — force reconnect or restart the player; see [[Player-updates]].
- **Red triangle on a black screen** — Remote Compose failed to paint (often `ConcurrentModificationException` on a very large multi-page document). Shrink the screen’s page count or update the player; accessibility may still show content.
- **Editor ADB / wireless install** — see [docs/ADB.md](https://github.com/Shaffer-Softworks/remote-screens/blob/main/docs/ADB.md) and [[Network-and-data]].
- **Intercom / browser mic** — [[Intercom]] and [docs/INTERCOM.md](https://github.com/Shaffer-Softworks/remote-screens/blob/main/docs/INTERCOM.md).
