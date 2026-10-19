# Troubleshooting

* **App cannot find add-on** — mDNS blocked; enter `host:8100` manually.
* **Emulator cannot reach demo** — try `adb reverse tcp:18100 tcp:18100` and server `127.0.0.1:18100`.
* **Old app id** — uninstall `dev.remotescreens.player` / factory-reset kiosk tablets.
* **OSM tile use** — set `map_tiles` to your provider if you have many tablets.
* **Wake unreliable** — prefer HA automations on occupancy sensors over tablet proximity.
