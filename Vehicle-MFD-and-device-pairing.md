## Use the vehicle MFD

![Vehicle MFD with an Anvil Carrack and simulated readings](https://raw.githubusercontent.com/ianarsenault-tn/Starlemetry/v0.10/docs/screenshots/touch-mfd.jpg)

Press **V** or choose **Flight settings → Controls → Vehicle MFD**. The Action Deck also has a Vehicle MFD button. The display shows heading, speed, radar altitude, vertical speed, shields, hull and fuel when available. On ground vehicles it shows km/h, door and lock states and boost. A dash means the game has not supplied that reading.

For larger touch targets, press the four corners icon in the MFD header. **Cockpit mode** hides layout editing and uses full screen when the browser permits it. The lock indicator remains visible. Tap the inward corners to leave cockpit mode before editing. On a phone, the monitor and shield icons switch between the vehicle and combat views.

![Cockpit mode on a paired display with simulated readings](https://raw.githubusercontent.com/ianarsenault-tn/Starlemetry/v0.10/docs/screenshots/cockpit-mode.jpg)

1. Check the vehicle name and lock indicator. **Landing gear** toggles up and down. For separate buttons, assign **Deploy gear** and **Retract gear** when the seat offers them. The gear control waits for movement to finish.
2. Choose **Edit layout**. Editing locks live commands. **All vehicles** sets your default. When Star Citizen identifies your vehicle, choose its class under **Save layout for** to make an override for that model.
3. Tap a position. Search by action name or ID, then choose **Assigned action**. Change the label and accent color. For actions supporting a hold, choose a press duration up to 10 seconds. Connect to the game to see its full list.
4. To rearrange buttons, tap one, choose **Move button** and tap another position. They swap. **Clear** leaves a spare position. **Reset layout** restores defaults or returns the selected vehicle to the shared layout.
5. Choose **Save layout**. Reopen the MFD on another display to pick up changes saved there. The 12 positions wrap into three columns on narrower phones.

For live input, follow the [Action Deck setup](https://github.com/ianarsenault-tn/Starlemetry/wiki/Action-Deck-and-sharing). Check the active vehicle, choose **Unlock live**, then tap a button once. **A tap sends the command immediately.** Some commands, including eject and power off, require confirmation. Unavailable buttons cannot send anything. Only one control panel can have permission at a time. A menu, seat change or lost signal invalidates live controls. Check the game before repeating a command.

![Customizing the Carrack sensor ping button in the MFD editor](https://raw.githubusercontent.com/ianarsenault-tn/Starlemetry/v0.10/docs/screenshots/mfd-layout.jpg)

Press **C** or choose the shield icon for [[Combat and power]]. Select the sun on a paired device to cycle through 100%, 70% and 50% brightness during this session.

## Pair a phone or tablet

1. Leave Starlemetry running on the gaming PC. Connect both devices to the same trusted home network. Leave Star Citizen on **Local Only**. Keep the game passphrase on the PC.
2. On the PC, open **Flight settings → Pair device** and select your home network. Leave **Remember this device** checked to reconnect when Starlemetry starts. Leave **Allow game controls** off for telemetry and layout editing, or turn it on to allow live commands.
3. Choose **Start pairing**. If Windows asks for network permission, restrict it to your private home network. Scan the QR with your camera or open the displayed HTTPS address in your browser. The QR contains only the address.
4. The PC creates a local certificate. If Safari cannot verify the connection, stop. The certificate fingerprint is under **Local HTTPS certificate**. The public download site and this local display use different certificates.
5. Enter the eight-digit code within five minutes. Bookmark the page in your regular browser. One browser can pair at a time. Open the bookmark to reconnect. Controls start locked. Choose **Unlock live** only when ready to send commands.
6. On the PC, use **Flight settings → Sharing on → Pause sharing** to stop access without forgetting the device. **Resume** restores access. **Unpair** removes access and requires a new code next time.

**When to pair again.** The bookmark depends on the same PC address, port and browser data. A new address, a different browser, cleared site data or an expired cookie can require a fresh pairing. Choose **Unpair**, then pair again. The PC renews the browser cookie for a year on each successful reconnection. Your browser can clear it sooner. If you turn off **Remember this device**, the pairing is temporary and ends on exit, after two minutes without contact or after 12 hours. Reloading a temporary session requires pairing again.

If the page cannot load, check that the PC address is for your home network, both devices share the same subnet and the router allows devices to reach one another. Guest Wi-Fi often isolates devices. Keep the port private. Do not enable router port forwarding.

<img src="https://raw.githubusercontent.com/ianarsenault-tn/Starlemetry/v0.10/docs/screenshots/mfd-phone.jpg" width="300" alt="Anvil Carrack touchscreen MFD with simulated readings on a phone">

### If the device cannot connect

- **The phone cannot open the page.** Choose the physical Ethernet or Wi-Fi adapter on the PC. Avoid virtual machine adapters. Confirm that the PC and the phone share a subnet. If Windows flags a network as Public, use a trusted private network for this feature. Do not disable the firewall.
- **The certificate cannot be verified.** Stop pairing. The PC MFD works without sharing. Never install an unfamiliar root certificate to connect.
- **The code has expired.** Start a fresh pairing after five minutes or five incorrect attempts.
- **The keys are unavailable.** Check the permission on the PC, enable Game Telemetry Actions in the game and return to your character. Choose Unlock live on the intended control surface.
- **The phone has disconnected.** Check that the PC launcher is running. If sharing is paused, choose **Resume** on the PC. Reopen the bookmark in the paired browser. If the address changed or site data was cleared, unpair and pair again.

## Load an RSI profile

Open **Flight settings → Personalization → RSI profile**. Enter a public citizen handle or choose **Use my handle** while connected to your character. Check the name before selecting **Load profile**. Only this last step contacts the RSI website. You never need to enter your RSI password.

The PC saves a snapshot of the public display name, handle, citizen record, title, enlistment date and main organization when available. Load it again to refresh. **Remove profile** deletes the local copy. The saved identity appears on the PC MFD and stays separate from your portrait. It does not establish account ownership, access a private hangar or identify other players. The paired MFD and flight recorder receive no profile fields.
