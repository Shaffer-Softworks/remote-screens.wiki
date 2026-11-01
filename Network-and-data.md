# Network and data

| Port | What |
| ---- | ---- |
| 8100 | Player WebSocket + integration API (host network / mDNS `_remotescreens._tcp`) |
| 8766 | Remote Screens tablet intercom signaling (standalone signaling add-on: 8765) |
| ingress | Editor only (Supervisor picks a free port) |

Layouts live in `/data/layouts.json` (included in HA backups). Forget tablets in the editor to clear pairing.

Intercom audio travels directly between callers on the local network, with no relay. Browser calls require
HTTPS or localhost for microphone access. See [[Intercom]] for ingress and dashboard signaling details.
