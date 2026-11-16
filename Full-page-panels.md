# Full-page panels

**Other tiles** in the library includes pages that fill the tablet on their own. Drop one onto an empty page. The editor refuses it on a page that already has tiles ("A full-page tile needs a page of its own").

Panels that follow an entity — alarm, weather, thermostat, music, calendar, and vacuum — use the first entity of that domain until you pick another in the tile settings. Home, lights, blinds, security, cameras, intercom, energy, the energy dashboard, and the bedside clock do not need an entity.

The Supervisor add-on panel keeps the same text in [addon/DOCS.md](https://github.com/Shaffer-Softworks/remote-screens/blob/main/addon/DOCS.md#full-page-panels).

## Panels

- **Home** — first weather entity, next calendar event, who is home.
- **Lights** — areas with lights, switches, and covers; room list and per-device controls.
- **Blinds** — areas that have covers only; open-count under each room.
- **Cameras** — cameras you list in the tile settings; live HLS on the right when a row is tapped.
- **Alarm** — status, zones, and keypad. Separate from Security.
- **Security** — locks plus door/window/garage/opening sensors. Does not arm or disarm.
- **Weather** — conditions and forecast for its weather entity.
- **Thermostat** — climate setpoints, mode, and fan.
- **Music** — Music Assistant now playing, browse, search, and queue.
- **Calendar** — upcoming events; add/delete on a current player when the calendar allows it.
- **Vacuum** — list of vacuums with start / pause / dock / locate / fan speed. **Rooms** opens selective clean (`vacuum.clean_area` or `app_segment_clean`).
- **Energy now** — live solar / grid / battery flow from Home Assistant energy settings.
- **Energy dashboard** — history charts (electricity, devices, low-carbon gauge, Sankey). Drawn by the player app.
- **Intercom** — see [[Intercom]].

![Vacuum on the tablet](https://raw.githubusercontent.com/Shaffer-Softworks/remote-screens/main/docs/screenshots/player-vacuum.png)

| | |
| --- | --- |
| ![Lights](https://raw.githubusercontent.com/Shaffer-Softworks/remote-screens/main/docs/screenshots/player-lights.png) | ![Energy dashboard](https://raw.githubusercontent.com/Shaffer-Softworks/remote-screens/main/docs/screenshots/player-energy-dashboard.png) |
| Lights | Energy dashboard |

Grid domain tiles (including humidifier and others) stay on [[Tiles-and-domains|Tiles and domains]].
