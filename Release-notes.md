## Starlemetry 0.13.1 for Windows

[Download the ZIP](https://github.com/ianarsenault-tn/Starlemetry/releases/download/v0.13.1/Starlemetry-Windows-x64.zip) · [Release notes and checksum](https://github.com/ianarsenault-tn/Starlemetry/releases/tag/v0.13.1) · [[Installation and updates]]

The images below show the corresponding releases with simulated readings. On a desktop, move the pointer to the top of the dashboard for secondary controls or above the instrument strip for manual views. Press **I** to change the six readings.

## Version 0.13.1 · Faster mobile maps and pairing recovery

**Reconnect from the same browser.** A brief interruption keeps the saved pairing. Open your bookmark and select **Try again** to reconnect sooner. Use **Forget this PC** to clear this browser’s record. To revoke access, use **Unpair** on the PC.

**Faster mobile map.** The viewer and thumbnail directory load separately. Compressed transfers for all 205 stations were 30% smaller in local tests. All 452 original models and the animation tracks for all 32 mobile globes are unchanged. The phone clears its compressed model cache after a minute with the map closed.

**Controls and reliability.** Reconnecting locks commands. A busy model request gets one retry. Game commands never retry automatically. The offline map viewer requires a paired session and malformed requests return a client error. RSI profile requests now identify the installed version.

**Update from 0.13.** Use **Save & exit** if recording, or **Exit** otherwise. Extract the new Windows ZIP into a fresh folder, start **Starlemetry.exe** and keep the dashboard open. Reload [mfd.starlemetry.com](https://mfd.starlemetry.com/) in the same browser without clearing its site data.

[Reconnect your phone](https://starlemetry.com/guide/#reconnect-a-device) · [Patch history](https://starlemetry.com/patch-notes/) · [[Installation and updates]]

**Version 0.13.1 ZIP SHA-256** `f1ce79fe64edcd37d376a80ba0c22f4236f74cb60d8e981d420015cc62b5b225`

## Version 0.13 · Mobile Star Map

![Wiley Flats on the paired Star Map with a gold device waypoint and simulated telemetry](https://raw.githubusercontent.com/ianarsenault-tn/Starlemetry/v0.13/docs/screenshots/mobile-map-wide.jpg)

**Explore the Star Map from your phone or tablet.** Tap **Star map** from Combat or the MFD. Search for **Wiley Flats** on Wala, follow a quantum target or set a separate waypoint on your display. Drag to rotate and pinch to zoom. The map works in View only.

**Switch views in one tap.** Choose Flight for larger gauges or jump directly to MFD, Combat or Star map. The PC also has a Deck shortcut. The chevron collapses the bar and your browser remembers the setting.

**Change permissions without pairing again.** Tap **View only** for setup help. On the PC, choose **Flight settings → Sharing on → Allow game controls**. Enable **Game Telemetry Actions** in Star Citizen and tap **Unlock live** when ready. Turning permission off locks the phone immediately.

**Already paired through Starlemetry.com?** Launch 0.13 on your PC and keep its dashboard open. Reload [mfd.starlemetry.com](https://mfd.starlemetry.com/) in the same browser. Keep your saved site data.

**Recording toolbar.** The recording clock and navigation shortcuts leave room for Exit on narrower desktop displays.

See [[Star map and navigation]] and [[Vehicle MFD and device pairing]].

**Version 0.13 ZIP SHA-256** `7a19283a117fe92af14fc273ccdb14a68805c96a8035d4534d67baef0ad35f15`

## Version 0.12 · Direct MFD pairing

![New pairing settings in the simulator. Select your own Ethernet or Wi-Fi adapter.](https://raw.githubusercontent.com/ianarsenault-tn/Starlemetry/v0.12/docs/screenshots/mfd-pairing.jpg)

**Pair an iPhone or tablet without installing a certificate.** In **Flight settings → Pair device**, choose **Starlemetry.com**, then select the Ethernet or Wi-Fi adapter connected to your home router. Choose **Start pairing** and scan the private QR code. Open [mfd.starlemetry.com](https://mfd.starlemetry.com/) in your regular browser, allow local network access if prompted and enter the eight digits from your PC.

Leave the PC dashboard tab open. Internet access is needed to load the display and introduce the browsers. Once connected, vehicle readings and commands travel directly over your home network. Game controls are optional and start locked.

**Switching from 0.11 or earlier?** Your existing IP-address bookmark still uses the offline method. To switch, choose **Unpair** on the PC and scan the new invitation once. Leave **Remember this device** selected and bookmark the new MFD address in the same browser. Your button layouts stay saved.

The **Share Starlemetry** button now opens [starlemetry.com](https://starlemetry.com/). See [[Vehicle MFD and device pairing]] and [[Privacy and storage]] for connection details.

**Version 0.12 ZIP SHA-256** `bfb77452c2d0a6f4e95210f8f189e02a02ece1166f2c81784c93187320051b0a`

## Version 0.11 · Animated MFD controls

![Landscape MFD with the gear down and lights on, using simulated telemetry](https://raw.githubusercontent.com/ianarsenault-tn/Starlemetry/v0.11/docs/screenshots/mfd-lights.jpg)

- **Watch the landing gear move.** The strut folds and extends as the game reports gear travel. The button waits for movement to finish before accepting another tap.
- **Check the lights at a glance.** The icon glows when the exterior lights are on. The door panels, lock and speed limiter also follow telemetry, including changes made from the cockpit.
- **See when a command is accepted.** A radar sweep, docking clamps or a radio pulse acknowledge the request. Check the game for the outcome.
- **Keep your layout.** The 26 built-in actions have distinct icons that follow your button assignments on the PC and paired displays. For static indicators, choose **Minimal** on the PC or turn on reduced motion on your phone.

**Updating from 0.10.** Choose **Exit** or **Save & exit** in your old dashboard. Extract the new ZIP into a fresh folder, run **Starlemetry.exe** beside **Resources** and connect locally on the PC. Your existing vehicle layouts and saved flights stay on this PC.

**On a paired phone**, reload the MFD bookmark in the same browser. If you need to pair, open **Flight settings → Pair device** and leave **Remember this device** selected. To send commands, enable **Game Telemetry Actions** in the game and **Allow game controls** on the PC before pairing. Safari may warn about the local certificate. [Verify the connection](https://github.com/ianarsenault-tn/Starlemetry/wiki/Vehicle-MFD-and-device-pairing#safari-on-iphone) before entering a code. Choose **Unlock live** when ready.

See [[Vehicle MFD and device pairing]] for setup and troubleshooting.

## Version 0.10 · Remembered displays, landing gear and flight recording

![Landing gear selected in the locked Action Deck](https://raw.githubusercontent.com/ianarsenault-tn/Starlemetry/v0.10/docs/screenshots/action-deck.jpg)

- **Remember a display.** Pair your phone or tablet once and bookmark the MFD. **Pause sharing** keeps the pairing. **Unpair** removes it. See [[Vehicle MFD and device pairing]].
- **Landing gear.** Tap to lower the gear, wait for it to finish moving and tap again to raise it. Check the game before repeating a command. See [[Action Deck and sharing]].
- **Record and replay.** Choose **Record** in the header or press **Shift+R**. Use the same shortcut to stop and save. Press **L** to open [Saved flights](https://github.com/ianarsenault-tn/Starlemetry/wiki/Recording-and-replay).
- **Live controls only.** Commands start locked and replay is read-only.

**Updating from 0.9.** Exit the old launcher and extract the new ZIP into a fresh folder. Pair your device once with **Remember this device** selected. The PC creates a local HTTPS certificate. Stop if your browser cannot verify it.

## Version 0.9 · Combat and power

![Simulated RSI Perseus shield faces, power switches and weapon readiness](https://raw.githubusercontent.com/ianarsenault-tn/Starlemetry/v0.9/docs/screenshots/combat-power.jpg)

- Press **C** to check power switches, system faults, shield faces and weapon groups. Select the compact strip in flight for the same view. See [[Combat and power]].
- Enter cockpit mode for larger touch controls on the MFD. The paired display has its own brightness control. See [[Vehicle MFD and device pairing]].
- Use the five sections in [[Flight settings]]. Choose **Display** for separate day and night brightness.
- Find matching POI icons on the globe and in the directory. Zoom in for more labels. See [[Star map and navigation]].
- Watch the shield ring and heading move between readings. Connection alerts and successful save confirmations clear automatically.

**Version 0.9 ZIP SHA-256** `4b7a589068224dcdd728de1fb53dc6eb9a7c1fae46fd352285ce3299f5a68bcc`

## Version 0.8 · Vehicle MFD and device pairing

![Anvil Carrack instrument panel and Practice controls with simulator readings](https://raw.githubusercontent.com/ianarsenault-tn/Starlemetry/v0.8/docs/screenshots/touch-mfd.jpg)

- **Vehicle MFD.** Press **V** or open the display from Flight settings or the Action Deck. Ground vehicles get driving speed, locks and door states.
- **Custom buttons.** Assign commands, move or swap positions and choose labels, colors and supported press times. Keep one default or separate layouts for your vehicles.
- **Phone and tablet pairing.** Scan a QR code and enter a one-time code on your trusted private network. The game passphrase stays on the PC. Game control permission is optional.
- **Public RSI profile.** Load a saved snapshot on the PC from a citizen handle. Refresh or delete it in Flight settings.

Follow [[Vehicle MFD and device pairing]] for setup and troubleshooting.

**Version 0.8 ZIP SHA-256** `5a2da18dafb6034a2c119a0690bf1a92688c775a06c3e8d03eb3b605a267b53c`

## Version 0.7 · Live Action Deck and surface navigation

Press **A** to see which controls Star Citizen makes available for your session. The deck starts locked. Open **Practice** to try examples offline or during replay.

1. In Star Citizen, go to **Options → Comms, FOIP, VR & Head Tracking**. Choose **Local Only** for Local Services Access. Set **Game Telemetry** and **Game Telemetry Actions** to **Yes**.
2. Return to your character. Choose **Connect locally** in the deck if prompted. Use **Check again** after changing a setting.
3. Choose **Unlock live** and select an action. Check its details, then choose **Send to game**. Opening the deck or selecting a tile sends no command. Changing seats, opening a game menu or losing the feed locks controls again.

[Action Deck guide](https://github.com/ianarsenault-tn/Starlemetry/wiki/Action-Deck-and-sharing) · [Official SDK game actions](https://developers.robertsspaceindustries.com/sc/sdk/5.0.0/telemetry/#game-actions)

### More locations on the star map

![Area18 on ArcCorp with the All POIs switch, using simulated telemetry](https://raw.githubusercontent.com/ianarsenault-tn/Starlemetry/v0.8/docs/screenshots/area18.jpg)

- Press **M** and open a planet or moon. **All POIs** shows or hides surface pins without clearing your selection or personal waypoint.
- **350 additional positions** bring the total to **489 mapped sites** across 25 bodies. Twelve security centers previously listed under Calliope now appear on microTech.
- Select a pin or a directory entry to see site information. Where available, the map shows coordinates and an approximate surface distance to a nearby landmark. Rotate to see the far side or zoom in on crowded locations.
- All 531 surface entries and 50 station facilities have details. The 42 surface entries without a reliable position remain searchable as **Area only**. Terrain is illustrative and positions may vary by game patch.

[Map guide](https://github.com/ianarsenault-tn/Starlemetry/wiki/Star-map-and-navigation) · [Coordinate sources](https://github.com/ianarsenault-tn/Starlemetry/blob/v0.8/SOURCES.md#star-map-data)

**Version 0.7 ZIP SHA-256** `df8006de7cbe729de240928fd18129e0de770430fce896b5eeb59b3bc4bc1e59`

## Version 0.6 · Star map and personal navigation

![Simulated flight from microTech to Wiley Flats with a separate waypoint at Lorville](https://raw.githubusercontent.com/ianarsenault-tn/Starlemetry/v0.8/docs/screenshots/star-map.jpg)

Press **M** to explore Stanton, Pyro and Nyx. Select **Follow** to see your reported area and your next quantum destination. Set a gold waypoint to plan a separate stop. Press **/** and search for **Wiley Flats** to see how the map centers on a surface site. See [[Star map and navigation]] for controls, POI coverage and examples.

- Navigate 237 destination models, six orbital markers per supported planet or moon and 27 indexed Lagrange stations.
- Browse 531 surface locations and 50 POIs at 41 stations. Version 0.6 introduced 139 approximate surface pins. Area-only entries open the parent model.
- Choose a map waypoint without changing the game route. Follow switches between the reported area and the current named quantum target.
- The map loads smaller overview textures and respects your motion preferences.

## Version 0.5 · Rendering and instrument performance

Starlemetry now uses numbered releases. To check your installed version, look at the top of **Flight settings**, the browser tab or the launcher window.

- **Planets and moons** keep their full-resolution artwork. The renderer uses a single channel for clouds and surface roughness and skips uniform textures.
- **Orbital travel** reuses the globe when you travel from microTech to Port Tressler and back. If you change destinations during loading, Starlemetry releases the unfinished model.
- **Landing instruments** move the altitude scale as a unit. The app keeps 20 seconds of vertical speed history during flight and draws the trend when the landing instruments open.

No changes to your game or graphics settings are required. For a side-by-side comparison, keep the same display resolution, quality and motion settings. Press **D** to confirm that the game is sending fresh frames.

### How we measured performance

| Measurement | Preview 4 | Version 0.5 |
| --- | ---: | ---: |
| Estimated texture storage for microTech | 213 MiB | 149 MiB |
| Estimated texture storage for Wala | 120 MiB | 54 MiB |
| Median dashboard update time for 400 simulated descent samples | 74.4 ms | 21.1 ms |

Texture estimates include mipmaps and exclude the rest of the application. Across 32 worlds the estimated saving averaged 52 MiB per loaded world. In 96 frame comparisons on an RTX 5080, the largest difference was one color level out of 255 per channel.

The timing test used 11 rounds with changing readings. The compared instrument values and graph paths matched throughout the descent. These figures describe Starlemetry's display work. In-game frame rates vary with your hardware and scene.

## Fleet and controls

- **Fleet → Edit layout** opens the instruments for the selected ship or vehicle, even before you connect. Pin up to six readings. Your choices load when you take the controls.
- **Flyby** and **Fleet** are the two atlas shortcuts. Choose **Connect** in the header to follow your character in Star Citizen. The scripted flight and station comparison screens have been retired.
- **Action Deck Practice** is available offline and during replay. Press **A** and select **Practice** to try controls without sending game commands. See [[Action Deck and sharing]].

![Action Deck in Practice](https://raw.githubusercontent.com/ianarsenault-tn/Starlemetry/v0.8/docs/screenshots/action-deck.jpg)

![Share Starlemetry in Flight settings](https://raw.githubusercontent.com/ianarsenault-tn/Starlemetry/v0.8/docs/screenshots/share.jpg)

## Flight help

Hover or press **Tab** to learn what a setting or landing instrument means. The touchdown dial holds your last airborne vertical speed, which can differ from your speed at impact.

![Touchdown on Wala with the dial explanation](https://raw.githubusercontent.com/ianarsenault-tn/Starlemetry/v0.8/docs/screenshots/touchdown.jpg)

If **Server FPS** and **Ping** are blank, enable **Game Telemetry Debug Info** in **Options → Comms, FOIP, VR & Head Tracking**. **Game Telemetry Actions** can stay off. When the whole performance feed is missing, the live dashboard shows a setup reminder outside landing and combat. It clears when the data arrives. Hover over a blank performance reading or press **I → Performance** to see the instructions again.

![Rendering quality explained in Flight settings](https://raw.githubusercontent.com/ianarsenault-tn/Starlemetry/v0.8/docs/screenshots/settings.jpg)

## Flight and combat

- **Preflight** shows the reported door and lock states, exterior lights, power, engines, gear and fuel. **All systems** opens the detailed panel.
- **Damage monitor** compares current shield and vehicle health against readings from two seconds ago. Going from 71% to 16% is a loss of 55 percentage points. It shows changes on supported shield faces and clears history when the vehicle or feed changes. Incoming weapon type remains unknown.
- **Final approach** enlarges the descent dial at 100 m radar height, shows your margin to the descent alert and returns to the trend view above 115 m. Disable **Focus below 100 m** to keep the graph.
- **Flight debrief** in Diagnostics summarizes observed flight, quantum, combat, work and driving times, fuel use, shield and health losses, peak load and landings. Replays summarize the whole file.

![Combat damage on an RSI Perseus](https://raw.githubusercontent.com/ianarsenault-tn/Starlemetry/v0.8/docs/screenshots/combat.jpg)

![Landing instruments at Wiley Flats](https://raw.githubusercontent.com/ianarsenault-tn/Starlemetry/v0.8/docs/screenshots/approach.jpg)

## Vehicles and work modes

**Fleet** brings together ships, ground vehicles, suits and gravlev vehicles. Open **Fleet → Ships** to inspect the Origin M60. Choose **Ground** or **Gravlev** to explore 40 designs covering 53 entries. For mining or salvage, use **Edit layout** to prepare a MISC Prospector or Drake Vulture. The timer starts when Star Citizen reports the relevant mode.

![New Centurion hologram in the Ground filter](https://raw.githubusercontent.com/ianarsenault-tn/Starlemetry/v0.8/docs/screenshots/ground.jpg)

When the game reports mining or salvage mode, Starlemetry times that mode, including idle time. Work mode can appear for a crew seat with limited data. The SDK does not supply ore yield, rock charge, laser intensity or recovered material totals. Pin km/h, door or lock state, lights, seat mode or time in mode under **Vehicle**.

![MISC Prospector in mining mode](https://raw.githubusercontent.com/ianarsenault-tn/Starlemetry/v0.8/docs/screenshots/mining.jpg)

## Appearance and performance

- **Flight settings → Choose image** accepts JPG, PNG or WebP screenshots. You can also paste a screenshot with **Ctrl+V**. Drag or use arrow keys, adjust zoom and choose **Save portrait**. **Show character portrait** controls both the on-foot view and cockpit header. **Remove portrait** deletes the saved crop. The SDK supplies no headshot. A game `.chf` preset requires a separate renderer.
- **Economy**, **Balanced** and **High** control the 3D rendering budget separately from the animation preference. Telemetry continues independently.
- The updated atlas includes new surface relief, atmospheric lighting, station detailing, star twinkle and navigation beacons.

[Discuss the next release](https://github.com/ianarsenault-tn/Starlemetry/discussions/3) · [See published releases](https://github.com/ianarsenault-tn/Starlemetry/releases)
