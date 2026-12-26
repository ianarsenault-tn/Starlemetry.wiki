## Paired display

- **Waiting for your PC.** Resume sharing, keep the PC dashboard open and reload the original bookmark. Tap **Try again**. Keep your saved site data. [See the recovery screen](https://starlemetry.com/guide/#reconnect-a-device).
- **An action was interrupted.** Check its result in the game before unlocking controls again. Only busy map downloads retry automatically.

- **View only appears on the phone.** Tap the badge for instructions. On the PC, choose **Flight settings → Sharing on → Allow game controls**. If sharing is paused, choose **Paired device → Resume**. Keep the existing pairing.
- **Controls are locked.** Turn on **Game Telemetry Actions** under **Options → Comms, FOIP, VR & Head Tracking** in Star Citizen. Close the game menu, return to your seat and choose **Refresh** if shown, then **Unlock live**. A reconnect or a visit to Flight or Star map locks commands again.
- **The Star map button is missing.** Expand the navigation bar. Verify that Flight settings shows 0.13.1 on the PC. Reload the display in the same paired browser. An older PC can still share its MFD but cannot supply the mobile map.
- **The map cannot load.** Keep the PC dashboard open. The hosted page needs internet access for the first map download. Check the local network connection and try again. You can still use the other views.

## Is the connection working?

Press **D** in the dashboard. **Fresh frames** should increase. Stream rate measures new telemetry updates over two seconds. The game normally provides about 20 updates per second. This is separate from rendering FPS.

| Signal | Meaning |
| --- | --- |
| Frame age | Time since a new update reached the launcher |
| Repeated | Duplicate sequence numbers skipped by the recorder. A jump in sequence numbers alone does not show a dropped update. |
| Gaps | Pauses of 250 ms through 2 s between fresh deliveries to the launcher |
| Viewer gap | An update reached the launcher but this dashboard tab missed it |
| Signal lost | No fresh sequence for over two seconds or an interrupted stream. Recovery logs once when readings return. |
| Unmatched | A named target could not be resolved in the atlas. Missing names, distance or ETA have separate explanations. |

## Common fixes

| Symptom | First thing to check |
| --- | --- |
| No tab or **Bridge offline** | Use the whole current address from the launcher window on the same PC. Restart the executable if the launcher has closed. |
| **Waiting** | Start the game and check **Local Services Access → Local Only** and **Game Telemetry → Yes**. The launcher retries automatically. |
| **Check key** | Copy the current Game Telemetry Passphrase. Regenerating it disconnects existing sessions. |
| Version mismatch | Compare your game build with the [release notes](https://github.com/ianarsenault-tn/Starlemetry/releases/tag/v0.13.1) and [SDK version](https://github.com/ianarsenault-tn/Starlemetry/blob/v0.13.1/sdk/SDK_VERSION.md). |
| No ship instruments | Exit any active replay, take a pilot or driver seat and check the selected profile with **I**. A crew seat can have fewer readings. |
| Empty readings | The seat, game version or debug settings may omit a channel. A dash may also mean an estimate needs a longer sample. |
| Blank 3D view | Extract the entire ZIP, keep Resources next to the executable and verify WebGL 2 and browser graphics acceleration. |
| Unexpected landing view | Check gear state and radar height. Select **Auto view** to clear a manual override. |
| Missing audio | Enable callouts in Flight settings, select **Play sample** and check the browser tab’s mute state. Replays stay silent. |
| A recording fails to save | Cancel exit, check disk space and folder access, then inspect Saved flights. Preserve any partial file. |

For a report, include the Starlemetry release, game build, browser, seat, vehicle, observed behavior and a short reproduction. Redact passphrases and identifying information. [Open an issue](https://github.com/ianarsenault-tn/Starlemetry/issues/new) for reproducible bugs or use [Discussions](https://github.com/ianarsenault-tn/Starlemetry/discussions) for questions.

## Missing Server FPS or Ping

If **Server FPS** and **Ping** are blank, enable **Game Telemetry Debug Info** in **Options → Comms, FOIP, VR & Head Tracking**. **Game Telemetry Actions** can stay off. When the whole performance feed is missing, the live dashboard shows a setup reminder outside landing and combat. It clears when the data arrives. Hover over a blank performance reading or press **I → Performance** to see the instructions again.


## Unlock live is unavailable

Exit any replay. Open **Connect locally** if prompted. Enable both **Game Telemetry** and **Game Telemetry Actions** in Star Citizen, close the menu and return to your character. Choose **Check again** if needed. Once the actions appear, choose **Unlock live** and select a tile. After you change seats, hide the tab or lose the feed, unlock again. **Accepted** means the game received your request. Check the game before trying again. See [[Action Deck and sharing]].


## Touchscreen controls

If the phone waits for the PC, keep the dashboard tab open and check internet access on both devices. Allow local network access and use your home Ethernet or Wi-Fi adapter. Guest networks can block direct connections. If Safari warns about mfd.starlemetry.com, stop. See [[Vehicle MFD and device pairing]] for offline instructions.

Press **V** for the Vehicle MFD. See [[Vehicle MFD and device pairing]] to pair a phone or tablet, change button positions and troubleshoot connections. Sharing is optional. Keep Star Citizen on **Local Only**.
