## What stays on the gaming PC

The Windows launcher serves the dashboard over **127.0.0.1** on a new port each launch. It uses the official telemetry stream on the same PC. It reads selected signals and sends no flight commands. Leave **Game Telemetry Actions** off. The passphrase stays in memory for the connection and is excluded from recordings and layouts.

Press **Win+R**, paste `%LOCALAPPDATA%\Starlemetry` and press **Enter**.

| Location | Contents |
| --- | --- |
| `instruments.json` | Shared and per-class layouts |
| `Flights\` | Opt-in, plain-text flight recordings in NDJSON format |
| `display.json` | Upcoming build only. Display preferences and optional cropped portrait |
| `%LOCALAPPDATA%\Downlink\Flights` | Legacy recordings shown as a read-only Downlink archive when present |

A flight can reveal a ship name, route, timestamps, mission title and objectives, fuel, weapons, character vitals, warnings and optional performance readings. Keep recordings private. Review any file or screenshot before sharing it. The recorder excludes the telemetry passphrase, session token, account details, chat, raw RPC data and portraits.

## Back up or reset

Close the launcher before copying settings. Back up the entire Starlemetry data directory before editing anything. To move layouts, copy `instruments.json` to the corresponding folder on the other PC. If a layout file stops loading, rename it with the launcher closed to preserve the old copy.

The standalone development HTML preview uses browser storage. The launcher reads the files above, so preview settings and launcher settings are independent. Removing the extracted app leaves your local data in place.
