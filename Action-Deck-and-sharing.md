## Use the action deck

![Practice with Sensor ping selected and a hold of 2.5 seconds](https://raw.githubusercontent.com/ianarsenault-tn/Starlemetry/v0.1.0-beta.3.preview.3/docs/screenshots/action-deck.jpg)

1. Press **A** in the Starlemetry tab or select the four-square icon next to Flight settings. The deck opens in **Practice**. Try **Sensor ping**, adjust the duration slider and press **Try action**. Practice uses examples and sends nothing to Star Citizen.
2. Search by name or action ID, or filter by category. Select the star to save up to nine **Favorites** on this PC. Favorites missing from the current list appear under **Unavailable favorites**, where you can remove them.
3. To control the game, enable **Game Telemetry Actions** in **Options → Comms, FOIP, VR & Head Tracking** in Star Citizen. Connect locally, close the game menu and return to your character. Select **Unlock live** to load the non-combat actions reported by the [official SDK](https://developers.robertsspaceindustries.com/sc/sdk/5.0.0/telemetry/#game-actions).
4. Select a tile to inspect its name, ID and available readings. The slider appears only for actions that support a hold. The left end sends a tap. A timed press lasts up to 10 seconds and the game handles release.
5. Choose **Send to game** once. For actions such as ejecting or switching off power, check the warning and choose **Confirm** or **Cancel**. An unanswered confirmation expires. **Accepted** means the game received the request. Check the reported state or the game to verify the result. If a request is blocked, check your seat and mode. There is no automatic retry.

**Lock deck** returns to Practice. Closing the deck, hiding the tab, changing seats, opening a game menu or losing telemetry also locks control. A command already sent may still take effect. Test flights and recordings cannot operate the game. To disable actions for all telemetry clients, turn off **Game Telemetry Actions** in Star Citizen.

## Share Starlemetry

![The sharing panel in Flight settings with the public download link](https://raw.githubusercontent.com/ianarsenault-tn/Starlemetry/v0.1.0-beta.3.preview.3/docs/screenshots/share.jpg)

Open **Flight settings → Share Starlemetry** beside the user guide. Choose **Preview** to see the download and setup page, **Copy link** to paste it into a chat, or **Share via…** to choose a sharing app if your browser supports it. If clipboard access is blocked, press **Ctrl+C** on the selected link. Sharing uses the public website. Your local dashboard address, passphrase, portrait, layouts and recordings stay private.


## Quick checks

- If you see **Practice**, you can try controls without changing the game. Screenshots here use a simulator. When connected to Star Citizen the button reads **Unlock live**.
- If a favorite disappears, check **Unavailable favorites**. The list changes with the game version and available actions.
- **Game Telemetry Debug Info** supplies performance readings independently of the Action Deck.
- If a friend needs help getting started, send the [download and setup page](https://ianarsenault-tn.github.io/Starlemetry/) or point them to [[Installation and updates]].
