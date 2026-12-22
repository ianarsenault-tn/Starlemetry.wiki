## Beta 3 Preview 5 for Windows

[Download the ZIP](https://github.com/ianarsenault-tn/Starlemetry/releases/download/v0.1.0-beta.3.preview.5/Starlemetry-Windows-x64.zip) · [Release notes and checksum](https://github.com/ianarsenault-tn/Starlemetry/releases/tag/v0.1.0-beta.3.preview.5) · [[Installation and updates]]

The images below show this build with simulated readings. On a desktop, move the pointer to the top of the dashboard for secondary controls or above the instrument strip for manual views. Press **I** to change the six readings.

![Quantum travel to Port Tressler with ETA, range and contract time](https://raw.githubusercontent.com/ianarsenault-tn/Starlemetry/v0.1.0-beta.3.preview.5/docs/screenshots/quantum.jpg)

## New in Preview 5

- **Planets and moons** keep their full-resolution artwork. The renderer uses a single channel for clouds and surface roughness and skips uniform textures.
- **Orbital travel** reuses the globe when you travel from microTech to Port Tressler and back. If you change destinations during loading, Starlemetry releases the unfinished model.
- **Landing instruments** move the altitude scale as a unit. The app keeps 20 seconds of vertical speed history during flight and draws the trend when the landing instruments open.

No changes to your game or graphics settings are required. For a side-by-side comparison, keep the same display resolution, quality and motion settings. Press **D** to confirm that the game is sending fresh frames.

### How we measured performance

| Measurement | Preview 4 | Preview 5 |
| --- | ---: | ---: |
| Estimated texture storage for microTech | 213 MiB | 149 MiB |
| Estimated texture storage for Wala | 120 MiB | 54 MiB |
| Median dashboard update time for 400 simulated descent samples | 74.4 ms | 21.1 ms |

Texture estimates include mipmaps and exclude the rest of the application. Across 32 worlds the estimated saving averaged 52 MiB per loaded world. In 96 frame comparisons on an RTX 5080, the largest difference was one color level out of 255 per channel.

The timing test used 11 rounds with changing readings. The compared instrument values and graph paths matched throughout the descent. These figures describe Starlemetry's display work. In-game frame rates vary with your hardware and scene.

## Fleet and controls

- **Fleet → Edit layout** opens the instruments for the selected ship or vehicle, even before you connect. Pin up to six readings. Your choices load when you take the controls.
- **Flyby** and **Fleet** are the two atlas shortcuts. Choose **Connect** in the header to follow your character in Star Citizen. The scripted flight and station comparison screens have been retired.
- **Action Deck Practice** is available offline and during replay. Press **A** to practice without sending game commands. See [[Action Deck and sharing]].

![Action Deck in Practice](https://raw.githubusercontent.com/ianarsenault-tn/Starlemetry/v0.1.0-beta.3.preview.5/docs/screenshots/action-deck.jpg)

![Share Starlemetry in Flight settings](https://raw.githubusercontent.com/ianarsenault-tn/Starlemetry/v0.1.0-beta.3.preview.5/docs/screenshots/share.jpg)

## Flight help

Hover or press **Tab** to learn what a setting or landing instrument means. The touchdown dial holds your last airborne vertical speed, which can differ from your speed at impact.

![Touchdown on Wala with the dial explanation](https://raw.githubusercontent.com/ianarsenault-tn/Starlemetry/v0.1.0-beta.3.preview.5/docs/screenshots/touchdown.jpg)

If **Server FPS** and **Ping** are blank, enable **Game Telemetry Debug Info** in **Options → Comms, FOIP, VR & Head Tracking**. **Game Telemetry Actions** can stay off. When the whole performance feed is missing, the live dashboard shows a setup reminder outside landing and combat. It clears when the data arrives. Hover over a blank performance reading or press **I → Performance** to see the instructions again.

![Rendering quality explained in Flight settings](https://raw.githubusercontent.com/ianarsenault-tn/Starlemetry/v0.1.0-beta.3.preview.5/docs/screenshots/settings.jpg)

## Flight and combat

- **Preflight** shows the reported door and lock states, exterior lights, power, engines, gear and fuel. **All systems** opens the detailed panel.
- **Damage monitor** compares current shield and vehicle health against readings from two seconds ago. Going from 71% to 16% is a loss of 55 percentage points. It shows changes on supported shield faces and clears history when the vehicle or feed changes. Incoming weapon type remains unknown.
- **Final approach** enlarges the descent dial at 100 m radar height, shows your margin to the descent alert and returns to the trend view above 115 m. Disable **Focus below 100 m** to keep the graph.
- **Flight debrief** in Diagnostics summarizes observed flight, quantum, combat, work and driving times, fuel use, shield and health losses, peak load and landings. Replays summarize the whole file.

![Combat damage on an RSI Perseus](https://raw.githubusercontent.com/ianarsenault-tn/Starlemetry/v0.1.0-beta.3.preview.5/docs/screenshots/combat.jpg)

![Landing instruments at Wiley Flats](https://raw.githubusercontent.com/ianarsenault-tn/Starlemetry/v0.1.0-beta.3.preview.5/docs/screenshots/approach.jpg)

## Vehicles and work modes

**Fleet** brings together ships, ground vehicles, suits and gravlev vehicles. Open **Fleet → Ships** to inspect the Origin M60. Choose **Ground** or **Gravlev** to explore 40 designs covering 53 entries. For mining or salvage, use **Edit layout** to prepare a MISC Prospector or Drake Vulture. The timer starts when Star Citizen reports the relevant mode.

![New Centurion hologram in the Ground filter](https://raw.githubusercontent.com/ianarsenault-tn/Starlemetry/v0.1.0-beta.3.preview.5/docs/screenshots/ground.jpg)

When the game reports mining or salvage mode, Starlemetry times that mode, including idle time. Work mode can appear for a crew seat with limited data. The SDK does not supply ore yield, rock charge, laser intensity or recovered material totals. Pin km/h, door or lock state, lights, seat mode or time in mode under **Vehicle**.

![MISC Prospector in mining mode](https://raw.githubusercontent.com/ianarsenault-tn/Starlemetry/v0.1.0-beta.3.preview.5/docs/screenshots/mining.jpg)

## Appearance and performance

- **Flight settings → Choose image** accepts JPG, PNG or WebP screenshots. You can also paste a screenshot with **Ctrl+V**. Drag or use arrow keys, adjust zoom and choose **Save portrait**. **Show character portrait** controls both the on-foot view and cockpit header. **Remove portrait** deletes the saved crop. The SDK supplies no headshot. A game `.chf` preset requires a separate renderer.
- **Economy**, **Balanced** and **High** control the 3D rendering budget separately from the animation preference. Telemetry continues independently.
- The updated atlas includes new surface relief, atmospheric lighting, station detailing, star twinkle and navigation beacons.

[Discuss the next release](https://github.com/ianarsenault-tn/Starlemetry/discussions/3) · [See published releases](https://github.com/ianarsenault-tn/Starlemetry/releases)
