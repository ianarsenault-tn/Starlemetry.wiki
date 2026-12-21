## Beta 3 Preview 1 for Windows

[Download the ZIP](https://github.com/ianarsenault-tn/Starlemetry/releases/download/v0.1.0-beta.3.preview.1/Starlemetry-Windows-x64.zip) · [Release notes and checksum](https://github.com/ianarsenault-tn/Starlemetry/releases/tag/v0.1.0-beta.3.preview.1) · [[Installation and updates]]

The images below show this build with simulated readings. On a desktop, move the pointer to the top of the dashboard for secondary controls or above the instrument strip for manual views. Press **I** to change the six readings.

![Quantum travel to Port Tressler with ETA, range and contract time](https://raw.githubusercontent.com/ianarsenault-tn/Starlemetry/v0.1.0-beta.3.preview.1/docs/screenshots/quantum.jpg)

## Flight and combat

- **Preflight** shows the reported door and lock states, exterior lights, power, engines, gear and fuel. **All systems** opens the detailed panel.
- **Damage monitor** compares current shield and vehicle health against readings from two seconds ago. Going from 71% to 16% is a loss of 55 percentage points. It shows changes on supported shield faces and clears history when the vehicle or feed changes. Incoming weapon type remains unknown.
- **Final approach** enlarges the descent dial at 100 m radar height, shows your margin to the descent alert and returns to the trend view above 115 m. Disable **Focus below 100 m** to keep the graph.
- **Flight debrief** in Diagnostics summarizes observed flight, quantum, combat, work and driving times, fuel use, shield and health losses, peak load and landings. Replays summarize the whole file.

![Combat damage on an RSI Perseus](https://raw.githubusercontent.com/ianarsenault-tn/Starlemetry/v0.1.0-beta.3.preview.1/docs/screenshots/combat.jpg)

![Landing instruments at Wiley Flats](https://raw.githubusercontent.com/ianarsenault-tn/Starlemetry/v0.1.0-beta.3.preview.1/docs/screenshots/approach.jpg)

## Vehicles and work modes

**Fleet** brings together ships, ground vehicles, suits and gravlev vehicles. The Beta 3 catalog adds 53 vehicle entries using 40 original hologram designs. Some editions share artwork. Open **Fleet → Ships** to inspect the Origin M60. Select the **MISC Prospector → Test this ship** and press **Next phase** twice to reach mining. Try a Drake Vulture for salvage. Use the **Ground** or **Gravlev** filter for a test drive.

When the game reports mining or salvage mode, Starlemetry times that mode, including idle time. Work mode can appear for a crew seat with limited data. The SDK does not supply ore yield, rock charge, laser intensity or recovered material totals. Pin km/h, door or lock state, lights, seat mode or time in mode under **Vehicle**.

![MISC Prospector in mining mode](https://raw.githubusercontent.com/ianarsenault-tn/Starlemetry/v0.1.0-beta.3.preview.1/docs/screenshots/mining.jpg)

## Appearance and performance

- **Flight settings → Choose image** accepts JPG, PNG or WebP screenshots. You can also paste a screenshot with **Ctrl+V**. Drag or use arrow keys, adjust zoom and choose **Save portrait**. **Show character portrait** controls both the on-foot view and cockpit header. **Remove portrait** deletes the saved crop. The SDK supplies no headshot. A game `.chf` preset requires a separate renderer.
- **Economy**, **Balanced** and **High** control the 3D rendering budget separately from the animation preference. Telemetry continues independently.
- The updated atlas includes new surface relief, atmospheric lighting, station detailing, star twinkle and navigation beacons.

[Discuss the next release](https://github.com/ianarsenault-tn/Starlemetry/discussions/3) · [See published releases](https://github.com/ianarsenault-tn/Starlemetry/releases)
