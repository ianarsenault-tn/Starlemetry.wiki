Press **M** for [[Star map and navigation]]. Select **Follow** to track your current jump. Press **Escape** to return to the flight deck.

## What changes while you play

Starlemetry chooses a view from the signals the game reports. Live data and saved recordings use the same display logic.

| Situation | What to look for |
| --- | --- |
| Walking or EVA | Local temperature, gravity, atmosphere, pressure and character vitals, as available |
| On the pad | Preflight checks for doors, locks, lights, power, gear and fuel |
| Climbing or cruising | Current location, speed, radar height, fuel and the adaptive instrument strip |
| Gunnery, missile mode or threat | Two-second shield and health changes with shield faces where available. Hit and missile alerts hold the view briefly. |
| Quantum alignment | Target, drive spool and calibration |
| Quantum travel | Destination, model, ETA, distance and estimated contract time at arrival when available |
| Arrival | A location change confirms arrival. An aborted jump can also trigger cooldown. |
| Gear deploying or sustained low descent | Radar height, descent rate, trend, gear and estimated time to terrain |
| At or below 100 m on approach | Enlarged descent dial, gear and margin to the configured descent alert. The graph returns above 115 m. |
| Driving, mining or salvaging | Vehicle condition and speed or time in the reported work mode. See [[Release notes]]. |
| Touchdown | The final airborne sample stays visible for 12 seconds before on-pad instruments return. |

On desktop, move the pointer to the top edge for Diagnostics and display controls. The connection status, settings and Exit stay in view. **Live** indicates a game connection. **Replay** indicates a saved flight. Screenshots marked **Simulator** use sample readings. Move the pointer over the row above the six readings for manual views. Keyboard focus reveals controls too.

![Origin M60 preflight checks on the pad](https://raw.githubusercontent.com/ianarsenault-tn/Starlemetry/v0.13.1/docs/screenshots/preflight.jpg)

Use **Ship systems** or **Landing instruments** to select a panel and **Auto view** to release it. Landing and quantum transitions take priority over the systems view. Select **Inspect** to rotate a known ship model. A single shield bubble cannot show which side was hit.

![A projectile hit on an RSI Perseus with separate shield and health changes](https://raw.githubusercontent.com/ianarsenault-tn/Starlemetry/v0.13.1/docs/screenshots/combat.jpg)

Select the compact power strip during takeoff, cruise or arrival to open [[Combat and power]]. Connection notices clear automatically. Choose [[Flight settings]] to adjust the display.

### Landing setup

![Origin M60 approaching Wiley Flats with gear down at 86 m](https://raw.githubusercontent.com/ianarsenault-tn/Starlemetry/v0.13.1/docs/screenshots/approach.jpg)

Set **Descent alert** between 1 and 10 m/s in **Flight settings**. The default is 4 m/s. The alert uses radar height and descent rate. It cannot predict damage or identify an assigned hangar. **Est. to surface** needs consistent radar and vertical speed samples. No radar return is common in space.

Optional voice or tone callouts sound at 500, 200, 100, 50, 20, 10 and 5 m during descent. Choose **Play sample** in Flight settings to hear the selected tone or voice. Replays stay silent.

### Instrument help

Hover over a reading or focus it with **Tab** to see how to interpret it. Try the approach dial, the touchdown summary, recent landings or a control in **Flight settings**.

![Last airborne sample in the touchdown summary](https://raw.githubusercontent.com/ianarsenault-tn/Starlemetry/v0.13.1/docs/screenshots/touchdown.jpg)

### Controls

| Key or gesture | Action |
| --- | --- |
| **F** | Toggle full screen |
| **C** | Open [[Combat and power]] |
| **V** | Open the vehicle MFD |
| **A** | Open the Action Deck |
| **I** | Configure the six instrument slots |
| **D** | Open Diagnostics |
| **Shift+R** | Start recording or stop and save |
| **L** | Open Saved flights |
| **Space** | Pause or resume motion or playback |
| **R** | Reset the camera |
| **Esc** | Close a panel or leave a flyby |
| Drag or arrow keys | Rotate a model |
| Wheel, pinch or + / − | Zoom |

Focus the Starlemetry tab before using shortcuts. **Minimal**, **Immersive** (default) and **Cinematic** control motion. Reduced motion takes priority. Pausing animation leaves live telemetry running.
