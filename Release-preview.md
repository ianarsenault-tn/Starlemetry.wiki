## Beta 3 Preview 3 for Windows

[Download the ZIP](https://github.com/ianarsenault-tn/Starlemetry/releases/download/v0.1.0-beta.3.preview.3/Starlemetry-Windows-x64.zip) · [Release notes and checksum](https://github.com/ianarsenault-tn/Starlemetry/releases/tag/v0.1.0-beta.3.preview.3) · [[Installation and updates]]

The images below show this build with simulated readings. On a desktop, move the pointer to the top of the dashboard for secondary controls or above the instrument strip for manual views. Press **I** to change the six readings.

![Quantum travel to Port Tressler with ETA, range and contract time](https://raw.githubusercontent.com/ianarsenault-tn/Starlemetry/v0.1.0-beta.3.preview.3/docs/screenshots/quantum.jpg)

## New in Preview 3

- **Game Telemetry Action Deck** opens with **A** in Practice. Try a timed sensor ping, save up to nine favorites or unlock the live game list when connected.
- **Vehicle holograms** include 31 refined designs covering 42 vehicle entries. Look for the second ROC-DS seat, the Cyclone variants and the different X1 tails.
- **Share Starlemetry** puts a public download and setup link in Flight settings. See [[Action Deck and sharing]].

![Action Deck in Practice](https://raw.githubusercontent.com/ianarsenault-tn/Starlemetry/v0.1.0-beta.3.preview.3/docs/screenshots/action-deck.jpg)

![Share Starlemetry in Flight settings](https://raw.githubusercontent.com/ianarsenault-tn/Starlemetry/v0.1.0-beta.3.preview.3/docs/screenshots/share.jpg)

## Flight help

Hover or press **Tab** to learn what a setting or landing instrument means. The touchdown dial holds your last airborne vertical speed, which can differ from your speed at impact.

![Touchdown on Wala with the dial explanation](https://raw.githubusercontent.com/ianarsenault-tn/Starlemetry/v0.1.0-beta.3.preview.3/docs/screenshots/touchdown.jpg)

If **Server FPS** and **Ping** are blank, enable **Game Telemetry Debug Info** in **Options → Comms, FOIP, VR & Head Tracking**. **Game Telemetry Actions** can stay off. When the whole performance feed is missing, the live dashboard shows a setup reminder outside landing and combat. It clears when the data arrives. Hover over a blank performance reading or press **I → Performance** to see the instructions again.

![Rendering quality explained in Flight settings](https://raw.githubusercontent.com/ianarsenault-tn/Starlemetry/v0.1.0-beta.3.preview.3/docs/screenshots/settings.jpg)

## Flight and combat

- **Preflight** shows the reported door and lock states, exterior lights, power, engines, gear and fuel. **All systems** opens the detailed panel.
- **Damage monitor** compares current shield and vehicle health against readings from two seconds ago. Going from 71% to 16% is a loss of 55 percentage points. It shows changes on supported shield faces and clears history when the vehicle or feed changes. Incoming weapon type remains unknown.
- **Final approach** enlarges the descent dial at 100 m radar height, shows your margin to the descent alert and returns to the trend view above 115 m. Disable **Focus below 100 m** to keep the graph.
- **Flight debrief** in Diagnostics summarizes observed flight, quantum, combat, work and driving times, fuel use, shield and health losses, peak load and landings. Replays summarize the whole file.

![Combat damage on an RSI Perseus](https://raw.githubusercontent.com/ianarsenault-tn/Starlemetry/v0.1.0-beta.3.preview.3/docs/screenshots/combat.jpg)

![Landing instruments at Wiley Flats](https://raw.githubusercontent.com/ianarsenault-tn/Starlemetry/v0.1.0-beta.3.preview.3/docs/screenshots/approach.jpg)

## Vehicles and work modes

**Fleet** brings together ships, ground vehicles, suits and gravlev vehicles. The library includes 40 holograms for 53 ground, suit and gravlev entries. Inspect the mining arm, running gear and variant equipment in 3D. Some editions share artwork. Open **Fleet → Ships** to inspect the Origin M60. Select the **MISC Prospector → Test this ship** and press **Next phase** twice to reach mining. Try a Drake Vulture for salvage. Use the **Ground** or **Gravlev** filter for a test drive.

![New Centurion hologram in the Ground filter](https://raw.githubusercontent.com/ianarsenault-tn/Starlemetry/v0.1.0-beta.3.preview.3/docs/screenshots/ground.jpg)

When the game reports mining or salvage mode, Starlemetry times that mode, including idle time. Work mode can appear for a crew seat with limited data. The SDK does not supply ore yield, rock charge, laser intensity or recovered material totals. Pin km/h, door or lock state, lights, seat mode or time in mode under **Vehicle**.

![MISC Prospector in mining mode](https://raw.githubusercontent.com/ianarsenault-tn/Starlemetry/v0.1.0-beta.3.preview.3/docs/screenshots/mining.jpg)

## Appearance and performance

- **Flight settings → Choose image** accepts JPG, PNG or WebP screenshots. You can also paste a screenshot with **Ctrl+V**. Drag or use arrow keys, adjust zoom and choose **Save portrait**. **Show character portrait** controls both the on-foot view and cockpit header. **Remove portrait** deletes the saved crop. The SDK supplies no headshot. A game `.chf` preset requires a separate renderer.
- **Economy**, **Balanced** and **High** control the 3D rendering budget separately from the animation preference. Telemetry continues independently.
- The updated atlas includes new surface relief, atmospheric lighting, station detailing, star twinkle and navigation beacons.

[Discuss the next release](https://github.com/ianarsenault-tn/Starlemetry/discussions/3) · [See published releases](https://github.com/ianarsenault-tn/Starlemetry/releases)
