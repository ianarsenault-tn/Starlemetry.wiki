## What stays on the gaming PC

The Windows launcher serves the dashboard over **127.0.0.1** on a new port each launch. It uses the official telemetry stream on the same PC. The Action Deck starts locked. To send a command, enable **Game Telemetry Actions**, unlock the deck and choose a supported action. Closing the deck locks it again. The passphrase stays in memory for the connection and is excluded from recordings and layouts.

**Optional device pairing.** Only the PC dashboard can start sharing. The separate HTTPS display receives selected vehicle data, button layouts and, if allowed, access to the game action interface. The paired device can edit layouts. The PC keeps the passphrase, portrait, public profile, recording library and mission details. Choose **Pause sharing** to suspend access or **Unpair** to revoke it. Exiting stops the server. A remembered display can reconnect after restart unless sharing is paused. Do not share a screenshot of a live pairing code.

**Starlemetry.com pairing.** Cloudflare hosts the MFD and passes encrypted WebRTC connection details between browsers. The service sees connection metadata such as IP addresses, timing and a random room identifier. The private invitation is in the QR fragment. Keep it private. The browsers close the signaling sockets after establishing a direct channel. The PIN, vehicle data, layout edits and game commands go over that encrypted channel.

**Remembered display.** The PC protects your device settings and keys under your Windows account. The web MFD uses browser site storage. The offline method uses a PC certificate and a secure HTTP-only cookie. Both start locked on reconnection. Clearing site data, changing the PC address or switching browsers may require a fresh pairing. See [[Vehicle MFD and device pairing]].

**Public profile lookup.** Choosing **Load profile** sends the entered citizen handle to the RSI website. The lookup does not use login credentials. Choose **Remove profile** to clear the saved snapshot.

Press **Win+R**, paste `%LOCALAPPDATA%\Starlemetry` and press **Enter**.

| Location | Contents |
| --- | --- |
| `instruments.json` | Shared and per-class layouts |
| `Flights\` | Opt-in, plain-text flight recordings in NDJSON format |
| `action-pins.json` | Up to nine favorite action IDs |
| `mfd.json` | Shared and per-vehicle MFD button layouts |
| `touch-device.bin` and `touch-keys` | Remembered device settings and keys protected by Windows DPAPI. Keep these files private. |
| `pilot.json` | Optional public RSI profile snapshot |
| `display.json` | Rendering quality, approach focus, day and night brightness, active display mode and optional cropped portrait |
| `%LOCALAPPDATA%\Downlink\Flights` | Legacy recordings shown as a read-only Downlink archive when present |

A flight can reveal a ship name, route, timestamps, mission title and objectives, fuel, weapons, character vitals, warnings and optional performance readings. Keep recordings private. Review any file or screenshot before sharing it. The recorder excludes the telemetry passphrase, session token, account details, chat, raw RPC data and portraits.

## Back up or reset

Close the launcher before copying settings. Back up the entire Starlemetry data directory before editing anything. To move layouts, copy `instruments.json` to the corresponding folder on the other PC. If a layout file stops loading, rename it with the launcher closed to preserve the old copy.

The standalone development HTML preview uses browser storage. The launcher reads the files above, so preview settings and launcher settings are independent. Removing the extracted app leaves your local data in place.


## Sharing a download

**Share Starlemetry** copies or shares the public website link. It leaves your passphrase, local dashboard URL, portrait, layouts and recordings on this PC. If you use **Share via…**, your system opens its share menu for you to choose a destination. See [[Action Deck and sharing]].

## Paired navigation

The hosted display downloads the map viewer and public directory on first use. The PC sends models directly to the paired browser. While the map is open, the display receives recognized locations and quantum targets with available travel estimates. Your device waypoint belongs to this session. Reloading clears it. The phone cannot grant itself game controls. Use **Flight settings → Sharing on** on the PC to change permission.

### Saved pairing and public map files

On the Starlemetry.com waiting screen, **Forget this PC** clears this browser’s saved pairing. To revoke access on the PC, use **Unpair**. The browser can cache the public viewer and thumbnail directory. The directory is the same for every visitor. Selected models, routes and flight readings travel directly over the paired connection.
