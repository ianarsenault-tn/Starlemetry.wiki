## How Starlemetry works

The Windows launcher hosts the local dashboard and uses CIG’s generated gRPC client. The bridge filters incoming frames, the dashboard selects instruments and artwork, and the optional recorder writes a local series of samples. Live sessions and replays share the same display logic.

| Component | Source for Starlemetry 0.11 |
| --- | --- |
| Local Windows bridge | [Program.cs](https://github.com/ianarsenault-tn/Starlemetry/blob/v0.11/bridge/Program.cs) |
| Optional controls | [ActionDeck.cs](https://github.com/ianarsenault-tn/Starlemetry/blob/v0.11/bridge/ActionDeck.cs) and [actions.js](https://github.com/ianarsenault-tn/Starlemetry/blob/v0.11/studio/actions.js) |
| Sharing | [share.js](https://github.com/ianarsenault-tn/Starlemetry/blob/v0.11/studio/share.js) |
| Combat and power | [Power display](https://github.com/ianarsenault-tn/Starlemetry/blob/v0.11/studio/mfd.combat.js) · [Touchscreen scans](https://github.com/ianarsenault-tn/Starlemetry/blob/v0.11/studio/touch_previews.py) |
| Flight settings | [Tab controls](https://github.com/ianarsenault-tn/Starlemetry/blob/v0.11/studio/preferences.js) · [Display preferences](https://github.com/ianarsenault-tn/Starlemetry/blob/v0.11/bridge/DisplayStore.cs) |
| Vehicle MFD | [Touch controls](https://github.com/ianarsenault-tn/Starlemetry/blob/v0.11/studio/mfd.js) · [Pairing server](https://github.com/ianarsenault-tn/Starlemetry/blob/v0.11/bridge/TouchServer.cs) · [MFD checks](https://github.com/ianarsenault-tn/Starlemetry/blob/v0.11/checks/mfd.py) |
| Animated MFD controls | [Icon bindings and effects](https://github.com/ianarsenault-tn/Starlemetry/blob/v0.11/studio/mfd.icons.js) · [Display states](https://github.com/ianarsenault-tn/Starlemetry/blob/v0.11/studio/mfd.icons.css) · [Motion checks](https://github.com/ianarsenault-tn/Starlemetry/blob/v0.11/checks/mfd_motion.py) |
| Public RSI profile | [Profile loader](https://github.com/ianarsenault-tn/Starlemetry/blob/v0.11/bridge/Pilot.cs) |
| Ground models | [Vehicle profiles](https://github.com/ianarsenault-tn/Starlemetry/blob/v0.11/studio/vehicle_profiles.py) and [reference register](https://github.com/ianarsenault-tn/Starlemetry/blob/v0.11/studio/vehicle-references.json) |
| Flight recorder | [FlightRecorder.cs](https://github.com/ianarsenault-tn/Starlemetry/blob/v0.11/bridge/FlightRecorder.cs) |
| Mode selection and destinations | [flight.js](https://github.com/ianarsenault-tn/Starlemetry/blob/v0.11/studio/flight.js) |
| Adaptive instrument strip | [instruments.js](https://github.com/ianarsenault-tn/Starlemetry/blob/v0.11/studio/instruments.js) |
| Replays and events | [recordings.js](https://github.com/ianarsenault-tn/Starlemetry/blob/v0.11/studio/recordings.js) |
| Model sources and scope | [SOURCES.md](https://github.com/ianarsenault-tn/Starlemetry/blob/v0.11/SOURCES.md) |

## Official SDK references

- [CIG SDK sc-5.0.4](https://github.com/cig-oss/starcitizen-sdk/releases/tag/sc-5.0.4) and [SDK releases](https://github.com/cig-oss/starcitizen-sdk/releases)
- [Alpha 5.0.0 telemetry setup](https://developers.robertsspaceindustries.com/sc/sdk/5.0.0/telemetry/) and [API reference](https://developers.robertsspaceindustries.com/sc/sdk/5.0.0/api/)
- [Actor state](https://developers.robertsspaceindustries.com/sc/sdk/5.0.0/api/sc-game-telemetry-v1/messages/actorstate/), [operator modes](https://developers.robertsspaceindustries.com/sc/sdk/5.0.0/api/sc-game-telemetry-v1/enums/actoroperatormode/) and [vehicle state](https://developers.robertsspaceindustries.com/sc/sdk/5.0.0/api/sc-game-telemetry-v1/messages/vehiclestate/)

## Reproduce the public build

Start with the [Starlemetry 0.11 build guide](https://github.com/ianarsenault-tn/Starlemetry/blob/v0.11/docs/BUILD.md). The matching release ZIP supplies 452 GLB models. The automated checks load synthetic samples from the source checkout. Work in a clean checkout at the same tag, restore those resources and use Python 3.11+, Node.js with npm, Chrome and .NET 10. The guide lists simulator, browser and packaging checks.

The **Version** field in the launcher project supplies the number in the launcher, dashboard tab and Flight settings. The matching release tag is `v0.11`.

Run [the renderer check](https://github.com/ianarsenault-tn/Starlemetry/blob/v0.11/checks/render_cost.py) with `python -B checks/render_cost.py` after building the offline browser cache. It checks orbital reuse, cancelled loads, texture disposal, altitude scale changes and the vertical speed history on manual approach.

For a contribution, explain the player task, list affected modes, document SDK fields and describe behavior when a reading is missing. Use synthetic samples. Keep real session files and secrets out of pull requests. Include before and after screenshots for visible changes.

[Technical reference](https://github.com/ianarsenault-tn/Starlemetry/blob/v0.11/REFERENCE.md) · [Notices](https://github.com/ianarsenault-tn/Starlemetry/blob/v0.11/docs/NOTICE.md) · [SDK terms](https://github.com/ianarsenault-tn/Starlemetry/blob/v0.11/sdk/LICENSE) · [Discussions](https://github.com/ianarsenault-tn/Starlemetry/discussions) · [Issues](https://github.com/ianarsenault-tn/Starlemetry/issues)

## Star map data

[Coordinate sources and coverage](https://github.com/ianarsenault-tn/Starlemetry/blob/v0.11/SOURCES.md#star-map-data) describe surface pins, station facilities and reference orbits. Run `python -B checks/navigation.py` after building the dashboard. [See the navigation checks](https://github.com/ianarsenault-tn/Starlemetry/blob/v0.11/checks/navigation.py).

The [supplemental position converter](https://github.com/ianarsenault-tn/Starlemetry/blob/v0.11/tools/map_positions.py) runs offline. The Action Deck reads the catalog without a control ticket. An explicit unlock refreshes available actions. Run `python -B checks/actions.py` with the SDK simulator to check both paths.
