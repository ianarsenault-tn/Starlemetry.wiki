## How Starlemetry works

The Windows launcher hosts the local dashboard and uses CIG’s generated gRPC client. The bridge filters incoming frames, the dashboard selects instruments and artwork, and the optional recorder writes a local series of samples. Live sessions and replays share the same display logic.

| Component | Source for Starlemetry 0.13 |
| --- | --- |
| Local Windows bridge | [Program.cs](https://github.com/ianarsenault-tn/Starlemetry/blob/v0.13/bridge/Program.cs) |
| Optional controls | [ActionDeck.cs](https://github.com/ianarsenault-tn/Starlemetry/blob/v0.13/bridge/ActionDeck.cs) and [actions.js](https://github.com/ianarsenault-tn/Starlemetry/blob/v0.13/studio/actions.js) |
| Sharing | [share.js](https://github.com/ianarsenault-tn/Starlemetry/blob/v0.13/studio/share.js) |
| Combat and power | [Power display](https://github.com/ianarsenault-tn/Starlemetry/blob/v0.13/studio/mfd.combat.js) · [Touchscreen scans](https://github.com/ianarsenault-tn/Starlemetry/blob/v0.13/studio/touch_previews.py) |
| Flight settings | [Tab controls](https://github.com/ianarsenault-tn/Starlemetry/blob/v0.13/studio/preferences.js) · [Display preferences](https://github.com/ianarsenault-tn/Starlemetry/blob/v0.13/bridge/DisplayStore.cs) |
| Vehicle MFD | [Touch controls](https://github.com/ianarsenault-tn/Starlemetry/blob/v0.13/studio/mfd.js) · [Pairing server](https://github.com/ianarsenault-tn/Starlemetry/blob/v0.13/bridge/TouchServer.cs) · [MFD checks](https://github.com/ianarsenault-tn/Starlemetry/blob/v0.13/checks/mfd.py) |
| HTTPS pairing | [Hosting and testing](https://github.com/ianarsenault-tn/Starlemetry/blob/v0.13/pairing/README.md) · [WebRTC](https://github.com/ianarsenault-tn/Starlemetry/blob/v0.13/studio/direct.js) |
| Animated MFD controls | [Icon bindings and effects](https://github.com/ianarsenault-tn/Starlemetry/blob/v0.13/studio/mfd.icons.js) · [Display states](https://github.com/ianarsenault-tn/Starlemetry/blob/v0.13/studio/mfd.icons.css) · [Motion checks](https://github.com/ianarsenault-tn/Starlemetry/blob/v0.13/checks/mfd_motion.py) |
| Public RSI profile | [Profile loader](https://github.com/ianarsenault-tn/Starlemetry/blob/v0.13/bridge/Pilot.cs) |
| Ground models | [Vehicle profiles](https://github.com/ianarsenault-tn/Starlemetry/blob/v0.13/studio/vehicle_profiles.py) and [reference register](https://github.com/ianarsenault-tn/Starlemetry/blob/v0.13/studio/vehicle-references.json) |
| Flight recorder | [FlightRecorder.cs](https://github.com/ianarsenault-tn/Starlemetry/blob/v0.13/bridge/FlightRecorder.cs) |
| Mode selection and destinations | [flight.js](https://github.com/ianarsenault-tn/Starlemetry/blob/v0.13/studio/flight.js) |
| Adaptive instrument strip | [instruments.js](https://github.com/ianarsenault-tn/Starlemetry/blob/v0.13/studio/instruments.js) |
| Replays and events | [recordings.js](https://github.com/ianarsenault-tn/Starlemetry/blob/v0.13/studio/recordings.js) |
| Model sources and scope | [SOURCES.md](https://github.com/ianarsenault-tn/Starlemetry/blob/v0.13/SOURCES.md) |

## Official SDK references

- [CIG SDK sc-5.0.4](https://github.com/cig-oss/starcitizen-sdk/releases/tag/sc-5.0.4) and [SDK releases](https://github.com/cig-oss/starcitizen-sdk/releases)
- [Alpha 5.0.0 telemetry setup](https://developers.robertsspaceindustries.com/sc/sdk/5.0.0/telemetry/) and [API reference](https://developers.robertsspaceindustries.com/sc/sdk/5.0.0/api/)
- [Actor state](https://developers.robertsspaceindustries.com/sc/sdk/5.0.0/api/sc-game-telemetry-v1/messages/actorstate/), [operator modes](https://developers.robertsspaceindustries.com/sc/sdk/5.0.0/api/sc-game-telemetry-v1/enums/actoroperatormode/) and [vehicle state](https://developers.robertsspaceindustries.com/sc/sdk/5.0.0/api/sc-game-telemetry-v1/messages/vehiclestate/)

## Reproduce the public build

Start with the [Starlemetry 0.13 build guide](https://github.com/ianarsenault-tn/Starlemetry/blob/v0.13/docs/BUILD.md). The matching release ZIP supplies 452 GLB models. The automated checks load synthetic samples from the source checkout. Work in a clean checkout at the same tag, restore those resources and use Python 3.11+ with Pillow, Node.js with npm, Chrome and .NET 10. The guide lists simulator, browser and packaging checks.

The **Version** field in the launcher project supplies the number in the launcher, dashboard tab and Flight settings. The matching release tag is `v0.13`.

Run [the renderer check](https://github.com/ianarsenault-tn/Starlemetry/blob/v0.13/checks/render_cost.py) with `python -B checks/render_cost.py` after building the offline browser cache. It checks orbital reuse, cancelled loads, texture disposal, altitude scale changes and the vertical speed history on manual approach.

For a contribution, explain the player task, list affected modes, document SDK fields and describe behavior when a reading is missing. Use synthetic samples. Keep real session files and secrets out of pull requests. Include before and after screenshots for visible changes.

[Technical reference](https://github.com/ianarsenault-tn/Starlemetry/blob/v0.13/REFERENCE.md) · [Notices](https://github.com/ianarsenault-tn/Starlemetry/blob/v0.13/docs/NOTICE.md) · [SDK terms](https://github.com/ianarsenault-tn/Starlemetry/blob/v0.13/sdk/LICENSE) · [Discussions](https://github.com/ianarsenault-tn/Starlemetry/discussions) · [Issues](https://github.com/ianarsenault-tn/Starlemetry/issues)

## Star map data

[Coordinate sources and coverage](https://github.com/ianarsenault-tn/Starlemetry/blob/v0.13/SOURCES.md#star-map-data) describe surface pins, station facilities and reference orbits. Run `python -B checks/navigation.py` after building the dashboard. [See the navigation checks](https://github.com/ianarsenault-tn/Starlemetry/blob/v0.13/checks/navigation.py).

The [supplemental position converter](https://github.com/ianarsenault-tn/Starlemetry/blob/v0.13/tools/map_positions.py) runs offline. The Action Deck reads the catalog without a control ticket. An explicit unlock refreshes available actions. Run `python -B checks/actions.py` with the SDK simulator to check both paths.

## Mobile map

Build the dashboard and [hosted MFD client](https://github.com/ianarsenault-tn/Starlemetry/blob/v0.13/pairing/README.md) from the same release. The desktop supplies the model index, compressed globes and station assets. Run `python -B checks/mobile_catalog.py` after building to check transfer sizes and animation data. The mobile map is available when the PC advertises navigation support.
