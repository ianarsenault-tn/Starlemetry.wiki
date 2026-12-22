## Use the action deck

![The Action Deck shows how to connect to Star Citizen before your first command](https://raw.githubusercontent.com/ianarsenault-tn/Starlemetry/v0.8/docs/screenshots/action-setup.jpg)

1. In Star Citizen, open **Options → Comms, FOIP, VR & Head Tracking**. Set **Local Services Access** to **Local Only** and both **Game Telemetry** and **Game Telemetry Actions** to **Yes**. Close the game menu and return to your character.
2. Press **A** in Starlemetry or select the four-square icon. If prompted, choose **Connect locally** and enter the game telemetry passphrase. Use **Check again** after correcting a setting. When connected, the locked deck shows the non-combat actions reported by the [official SDK](https://developers.robertsspaceindustries.com/sc/sdk/5.0.0/telemetry/#game-actions). Opening it sends no command.
3. Search by name or action ID, or filter by category. Select the star to save up to nine **Favorites** on this PC. Favorites missing from the current list appear under **Unavailable favorites**, where you can remove them.
4. Choose **Unlock live**. The deck refreshes the list and clears your selection. Select a tile to see its name, ID and available readings. The slider appears only for actions that support a hold. The left end sends a tap. A timed press lasts up to 10 seconds and the game handles release.
5. Choose **Send to game** once. For actions such as ejecting or switching off power, check the warning and choose **Confirm** or **Cancel**. An unanswered confirmation expires. **Accepted** means the game received the request. Check the reported state or the game to verify the result. If a request is blocked, check your seat and mode. There is no automatic retry.

**Lock deck** stops live input and lets you keep browsing. Closing the deck, hiding the tab, changing seats, opening a game menu or losing telemetry also locks control. A command already sent may still take effect. To disable actions for all telemetry clients, turn off **Game Telemetry Actions** in Star Citizen.

For a walkthrough, choose **Practice**, select **Sensor ping**, adjust its duration and press **Try action**. These examples send nothing to Star Citizen. Choose **Live controls** to return to the locked game list. Replay always stays in Practice.

![Practice with Sensor ping selected and a hold of 2.5 seconds](https://raw.githubusercontent.com/ianarsenault-tn/Starlemetry/v0.8/docs/screenshots/action-deck.jpg)

## Share Starlemetry

![The sharing panel in Flight settings with the public download link](https://raw.githubusercontent.com/ianarsenault-tn/Starlemetry/v0.8/docs/screenshots/share.jpg)

Open **Flight settings → Share Starlemetry** beside the user guide. Choose **Preview** to see the download and setup page, **Copy link** to paste it into a chat, or **Share via…** to choose a sharing app if your browser supports it. If clipboard access is blocked, press **Ctrl+C** on the selected link. Sharing uses the public website. Your local dashboard address, passphrase, portrait, layouts and recordings stay private.


## Quick checks

- Choose **Live controls** to leave Practice. Exit any replay first. If the deck stays locked, see [[Diagnostics and troubleshooting]].
- If a favorite disappears, check **Unavailable favorites**. The list changes with the game version and available actions.
- **Game Telemetry Debug Info** supplies performance readings independently of the Action Deck.
- If a friend needs help getting started, send the [download and setup page](https://ianarsenault-tn.github.io/Starlemetry/) or point them to [[Installation and updates]].


## Touchscreen controls

Press **V** for the Vehicle MFD. See [[Vehicle MFD and device pairing]] to pair a phone or tablet, change button positions and troubleshoot connections. Sharing is optional. Keep Star Citizen on **Local Only**.
