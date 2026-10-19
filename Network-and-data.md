# Network and data

| Port | What |
| ---- | ---- |
| 8100 | Player WebSocket + integration API (host network / mDNS `_remotescreens._tcp`) |
| ingress | Editor only (Supervisor picks a free port) |

Layouts live in `/data/layouts.json` (included in HA backups). Forget tablets in the editor to clear pairing.
