# Standby and wake

Screens dim after the standby time (and at night). Optionally **Turn the screen off in standby** (needs device-admin permission on the tablet).

Wake sources:

1. **Home Assistant** — `remote_screens.wake` / event `remote_screens_wake` (best for room sensors).
2. **Proximity** — opt-in; short range on many tablets.
3. **Face** — opt-in front camera + on-device detection; uses a black standby instead of panel-off while active.

See [addon/DOCS.md](https://github.com/Shaffer-Softworks/remote-screens/blob/main/addon/DOCS.md#waking-from-standby).
