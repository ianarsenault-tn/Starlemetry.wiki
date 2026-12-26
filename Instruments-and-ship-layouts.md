## Set up a ship or vehicle before connecting

1. Open **Fleet** in the atlas. Search by name or choose the **Ships**, **Ground** or **Gravlev** filter.
2. Select the model and choose **Edit layout**. Confirm the name under **Layout**. Ground vehicles open on the **Vehicle** readings.
3. Pin readings in the order you want them. Choose **Save layout** to make a separate copy of the shared layout without changing any pins.
4. Wait for the saved message and choose **Done**. Starlemetry loads your layout automatically when you pilot that class.

## Change a layout while flying

1. Take the pilot seat and press **I**, select a bottom reading or choose **Flight settings → Flight → Customize instruments**.
2. Use **Shared layout** for your defaults. Choose **Save for this ship** to copy the defaults into a separate profile before editing.
3. Select readings in the order you want them. Pinned readings start on the left. Unpinned slots adapt to the activity. All six slots can be pinned.
4. Remove a pin with **×**. Pin it again to put it last. Choose **Done** after the saved message appears.
5. Fly the ship again to restore its layout. To prepare another class in advance, choose it under **Layout** and use **Save layout**.

![Cutlass Black layout with four fixed and two adaptive slots](https://raw.githubusercontent.com/ianarsenault-tn/Starlemetry/v0.13.1/docs/screenshots/ship-layout.jpg)

**Reset to auto** clears the selected pins. **Use shared layout → Remove layout?** removes just that ship’s override. Variants can have separate layouts even when the hologram is shared. The reported class and aliases select the profile. Personal ship names do not create separate profiles.

## Reading groups in Starlemetry 0.13.1

| Group | Available information |
| --- | --- |
| Flight | Speed, G load and peak, boost, cruise, limiter, G-Safe, coupled state, hydrogen, estimated burn and endurance, quantum fuel, gear, VTOL, heading, radar, vertical speed, estimated closure and air density |
| Combat | Shields, weakest face, estimated recharge and time to full, ship health, two-second shield and health changes, ready weapons, individual slots, decoys and noise |
| Vehicle | Speed in km/h, door and lock state, exterior lights, seat mode and time in mode |
| Mission | Tracked contract, objective, progress, deadline, estimated time remaining after a jump, ETA and range |
| Vitals | Health, blood oxygen, pulse, temperature, hunger, hydration, radiation, atmosphere, exterior temperature, gravity and pressure |
| Performance | Client and server FPS, ping, packet loss, GPU frame time and VRAM use and budget. Enable optional debug statistics in the game. |

Try **Speed**, **Weakest face**, **Guns ready** and **Decoys** for a fighter. For hauling, try **Hydrogen**, **Est. H₂ time**, **Quantum fuel** and **Deadline in**. Leave two slots automatic in each layout.

A dash means a value is unavailable or an estimate needs more samples. Endurance assumes the current consumption rate. Weapon pins follow slot order, which can change with the loadout. Low countermeasure warnings remain available even with six pins.


## Touchscreen controls

Press **V** for the Vehicle MFD. See [[Vehicle MFD and device pairing]] to pair a phone or tablet, change button positions and troubleshoot connections. Sharing is optional. Keep Star Citizen on **Local Only**.
