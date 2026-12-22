## Enable read-only telemetry

1. Start Star Citizen. Open **Options → Comms, FOIP, VR & Head Tracking**.
2. Set **Local Services Access** to **Local Only** and **Game Telemetry** to **Yes**. Leave **Game Telemetry Actions** off for instruments alone. Debug statistics are optional.
3. Copy the **Game Telemetry Passphrase**. Keep it private. Never enter your RSI account password.
4. Run **Starlemetry.exe** on the gaming PC. Choose **Connect**, paste the passphrase into **Game telemetry passphrase** and choose **Connect locally**.
5. Look for **Live**. Press **D** to open Diagnostics and confirm **Fresh frames** increases. A connection can be healthy while the game is in a menu or loading.
6. Enter the game world. Check local conditions on foot, then take a pilot seat to see flight instruments. Use [[Diagnostics and troubleshooting]] if the display stays on standby.

![The local connection dialog with the passphrase field empty](https://raw.githubusercontent.com/ianarsenault-tn/Starlemetry/v0.8/docs/screenshots/connect-locally.jpg)

The [official telemetry guide](https://developers.robertsspaceindustries.com/sc/sdk/5.0.0/telemetry/) describes the game settings. Starlemetry needs no inbound firewall rule, public port or game controls.

## Finish a session

| Goal | Action |
| --- | --- |
| Finish the flight file and keep playing | **D → Stop & save** and wait for **Flight saved** |
| Disconnect and leave the dashboard available | **Live → Disconnect and return to atlas** |
| Shut down Starlemetry completely | Choose the **Exit** power button and confirm **Exit Starlemetry** or **Save & exit** |
| Recover a closed tab | Copy the address from the still-running launcher window |
| Stop the launcher from its window | Save your flight first, then press **Ctrl+C** in the launcher |

![Exit with a recording in progress](https://raw.githubusercontent.com/ianarsenault-tn/Starlemetry/v0.8/docs/screenshots/save-and-exit.jpg)

Exiting disconnects all tabs using that launcher. The game stays open. If you see **Launcher closed**, close the remaining tab. Closing only a tab can leave the launcher and recorder running. If a save fails, choose **Cancel** and check Saved flights before deciding whether to exit.

Next time, run the launcher again, use the new tab and enter the current telemetry passphrase.

## Optional controls

To use live actions, enable **Game Telemetry Actions** in the same settings, return to your character and open Starlemetry. Press **A**, connect from the deck if needed and choose **Unlock live** once the action list appears. The game decides which actions your seat can use. See [[Action Deck and sharing]] for practice, confirmations and automatic locking.

## Performance data

If **Server FPS** and **Ping** are blank, enable **Game Telemetry Debug Info** in **Options → Comms, FOIP, VR & Head Tracking**. **Game Telemetry Actions** can stay off. When the whole performance feed is missing, the live dashboard shows a setup reminder outside landing and combat. It clears when the data arrives. Hover over a blank performance reading or press **I → Performance** to see the instructions again.


## Touchscreen controls

Press **V** for the Vehicle MFD. See [[Vehicle MFD and device pairing]] to pair a phone or tablet, change button positions and troubleshoot connections. Sharing is optional. Keep Star Citizen on **Local Only**.
