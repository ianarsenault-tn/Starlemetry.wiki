## Use the vehicle MFD

[Enable controls](#enable-or-disable-phone-controls) · [Mobile Star Map](#navigate-on-a-phone-or-tablet) · [First pairing](#pair-a-phone-or-tablet) · [Safari](#safari-on-iphone)

![Vehicle MFD with an Anvil Carrack and simulated readings](https://raw.githubusercontent.com/ianarsenault-tn/Starlemetry/v0.13.1/docs/screenshots/touch-mfd.jpg)

Press **V** or choose **Flight settings → Controls → Vehicle MFD**. The Action Deck also has a Vehicle MFD button. The display shows heading, speed, radar altitude, vertical speed, shields, hull and fuel when available. On ground vehicles it shows km/h, door and lock states and boost. A dash means the game has not supplied that reading.

### Reading the animated controls

![Landscape MFD with the gear down and lights on, using simulated telemetry](https://raw.githubusercontent.com/ianarsenault-tn/Starlemetry/v0.13.1/docs/screenshots/mfd-lights.jpg)

The gear and lights follow the game while the MFD is locked. You can check them with the in-game controls before enabling commands on your phone.

- **Watch the landing gear move.** The strut folds and extends as the game reports gear travel. The button waits for movement to finish before accepting another tap.
- **Check the lights at a glance.** The icon glows when the exterior lights are on. The door panels, lock and speed limiter also follow telemetry, including changes made from the cockpit.
- **See when a command is accepted.** A radar sweep, docking clamps or a radio pulse acknowledge the request. Check the game for the outcome.
- **Keep your layout.** The 26 built-in actions have distinct icons that follow your button assignments on the PC and paired displays. For static indicators, choose **Minimal** on the PC or turn on reduced motion on your phone.

If the icons still look like the previous version, check that Flight settings shows **0.13.1** on the PC. Reload the MFD in the paired browser and check your motion settings. Keep the browser's site data so it remembers your pairing.

### Cockpit mode and button layout

For larger touch targets, press the four corners icon in the MFD header. **Cockpit mode** hides layout editing and uses full screen when the browser permits it. The lock indicator remains visible. Tap the inward corners to leave cockpit mode before editing. Use the top bar to move between Flight, MFD, Combat and Star map. Tap the chevron to collapse it.

![Cockpit mode on a paired display with simulated readings](https://raw.githubusercontent.com/ianarsenault-tn/Starlemetry/v0.13.1/docs/screenshots/cockpit-mode.jpg)

1. Check the vehicle name and lock indicator. **Landing gear** toggles up and down. For separate buttons, assign **Deploy gear** and **Retract gear** when the seat offers them. The gear control waits for movement to finish.
2. Choose **Edit layout**. Editing locks live commands. **All vehicles** sets your default. When Star Citizen identifies your vehicle, choose its class under **Save layout for** to make an override for that model.
3. Tap a position. Search by action name or ID, then choose **Assigned action**. Change the label and accent color. For actions supporting a hold, choose a press duration up to 10 seconds. Connect to the game to see its full list.
4. To rearrange buttons, tap one, choose **Move button** and tap another position. They swap. **Clear** leaves a spare position. **Reset layout** restores defaults or returns the selected vehicle to the shared layout.
5. Choose **Save layout**. Reopen the MFD on another display to pick up changes saved there. The 12 positions wrap into three columns on narrower phones.

For live input, follow the [Action Deck setup](https://github.com/ianarsenault-tn/Starlemetry/wiki/Action-Deck-and-sharing). Check the active vehicle, choose **Unlock live**, then tap a button once. **A tap sends the command immediately.** Some commands, including eject and power off, require confirmation. Unavailable buttons cannot send anything. Only one control panel can have permission at a time. A menu, seat change or lost signal invalidates live controls. Check the game before repeating a command.

![Customizing the Carrack sensor ping button in the MFD editor](https://raw.githubusercontent.com/ianarsenault-tn/Starlemetry/v0.13.1/docs/screenshots/mfd-layout.jpg)

Press **C** or choose the shield icon for [[Combat and power]]. Select the sun on a paired device to cycle through 100%, 70% and 50% brightness during this session.

## Pair a phone or tablet

![New pairing settings in the simulator. Select your own Ethernet or Wi-Fi adapter.](https://raw.githubusercontent.com/ianarsenault-tn/Starlemetry/v0.13.1/docs/screenshots/mfd-pairing.jpg)

1. Leave Starlemetry running on the gaming PC. Connect both devices to the same trusted home network. Leave Star Citizen on **Local Only**. Keep the game passphrase on the PC.
2. Open **Flight settings → Pair device** on the PC. Choose **Starlemetry.com** and the PC adapter connected to your home router. Leave **Remember this device** checked to reconnect later. **Allow game controls** is optional and off by default. If you already paired with an IP address, select **Sharing on → Unpair** first. Your button layouts stay on the PC.
3. Choose **Start pairing**. Scan the QR code directly from the PC with your phone camera. It contains a private invitation. Keep the code and any screenshots private.
4. Open **https://mfd.starlemetry.com/** in your regular Safari tab. Keep the PC dashboard tab open. Allow local network access if prompted. No extra software or certificate profiles are required. **Stop if you see a certificate warning on this domain.**
5. Enter the eight-digit code within five minutes. Bookmark the page in your regular browser. One browser can pair at a time. Open the bookmark to reconnect. Controls start locked. Choose **Unlock live** only when ready to send commands.
6. On the PC, use **Flight settings → Sharing on → Pause sharing** to stop access without forgetting the device. **Resume** restores access. **Unpair** removes access and requires a new code next time.

### Enable or disable phone controls

Tap **View only** on the phone for instructions. Pairing gives you instruments, layout editing and map access. The PC decides whether the phone can send commands.

1. On the PC, choose **Flight settings → Sharing on**. Turn on **Allow game controls**. If sharing is paused, open **Paired device** and choose **Resume**. No new pairing code is needed.
2. In Star Citizen, go to **Options → Comms, FOIP, VR & Head Tracking** and set **Game Telemetry Actions** to **Yes**. Close the game menu and return to your seat.
3. On the phone, choose **MFD** or **Combat**. Tap **Refresh** if shown, then **Unlock live**. Unlocking transfers command access from the previous display. Opening Flight or the map locks phone controls again.
4. To stop commands, turn off **Allow game controls** on the PC. A remembered device keeps this permission setting between sessions. It always reconnects locked.

### Navigate on a phone or tablet

![Wiley Flats on the paired Star Map with the device waypoint highlighted](https://raw.githubusercontent.com/ianarsenault-tn/Starlemetry/v0.13.1/docs/screenshots/mobile-map-wide.jpg)

Choose **Flight** for larger instruments or **Star map** for the interactive map. Drag to rotate, pinch to zoom and tap a world or station to inspect it. In portrait orientation, use **Browse** or tap the search field to open the directory. Select **POIs** to read about a site. **Set waypoint** places a pin on this device until you clear it or reload. It does not change the PC waypoint or your in-game route. Use the arrow icon to follow a recognized location or quantum target.

**How it connects.** Starting or reconnecting needs internet access. Cloudflare serves the interface and passes encrypted connection details between browsers. It can see connection metadata such as IP addresses, timing and a random room identifier. The pairing code, vehicle readings, layouts, models and commands travel directly over the encrypted WebRTC connection. While the map is open, the PC shares recognized map locations and quantum targets with available travel estimates. The first time you open the web map it downloads the viewer and directory. Reloading the page requires internet access again.

**Reconnecting.** Open [mfd.starlemetry.com](https://mfd.starlemetry.com/) in the same browser. The PC stores the pairing under your Windows account and the phone uses site storage. Clearing website data, using Private Browsing or changing the PC address can require pairing again. If the phone waits for the PC, check that the dashboard is open, sharing is enabled and both devices are on the same home network. Guest networks, VPNs and firewalls can block direct connections. Never forward ports.

### Reconnect a saved display

If the screen says **Waiting for your PC**, open the dashboard, resume sharing if paused and check that both devices are on the same home network. Open your original bookmark in regular Safari or Chrome. Select **Try again** to reconnect immediately or let the browser retry. A Wi-Fi interruption keeps the pairing. If you were using game controls, check the game before repeating the last action. Controls start locked again.

![The paired browser waiting for the PC, with Try again and Forget this PC](https://raw.githubusercontent.com/ianarsenault-tn/Starlemetry/v0.13.1/docs/screenshots/paired-recovery.png)

**Forget this PC** removes the saved pairing from this browser after you confirm. Use it when retiring or replacing the PC. To revoke access on the original PC, choose **Flight settings → Sharing on → Unpair**. If the browser says **Pair again**, start pairing on the PC and scan a fresh invitation.

### Safari on iPhone

**Starlemetry.com** uses trusted HTTPS. A local network permission prompt allows a direct connection to your PC. It does not ask you to install or trust a certificate. If Safari displays a certificate warning at mfd.starlemetry.com, stop and check the address, network and device clock. Only enter the eight-digit pairing code on the MFD.

### Offline pairing

Select **Offline · Local certificate** before starting pairing to use the original PC-hosted page without internet access. Only this option uses the local IP address and PC certificate. Safari may warn that it cannot verify the certificate.

1. Start pairing yourself on the PC. Keep both devices on your trusted home network. Scan the QR code directly from your PC.
2. Check the full HTTPS address on the iPhone against the one beside the QR code, including the numbers after the colon.
3. On the PC, expand **Local HTTPS certificate**. If Safari offers certificate details, compare its full **SHA-256 fingerprint** with the one on the PC. Ignore spaces, colons and letter case. Every digit and letter must match.
4. If the only warning is about trust and both the address and fingerprint match, you have verified the PC's certificate. You can continue to that page if Safari offers the option. Enter only the eight-digit pairing code. Keep the game passphrase on the PC.
5. If the fingerprint is missing, anything differs, or Safari blocks access, stop and use **V** on the PC. A local address alone cannot verify the server. Leave Safari's security settings enabled and never install a certificate profile to pair.

[How Safari checks certificates](https://support.apple.com/guide/iphone/iph1b914c6d4/ios)

**Offline bookmarks** depend on the same PC address, port and browser cookie. The PC renews the cookie for a year on each successful reconnection. Your browser can clear it sooner. For either method, turning off **Remember this device** makes the pairing temporary. It ends on exit, after two minutes without contact or after 12 hours at most. A disconnected temporary display can require a new scan.

If the page cannot load, check that the PC address is for your home network, both devices share the same subnet and the router allows devices to reach one another. Guest Wi-Fi often isolates devices. Keep the port private. Do not enable router port forwarding.

<img src="https://raw.githubusercontent.com/ianarsenault-tn/Starlemetry/v0.13.1/docs/screenshots/mfd-phone.jpg" width="300" alt="Anvil Carrack touchscreen MFD with simulated readings on a phone">

### If the device cannot connect

- **The phone cannot open the page.** Choose the physical Ethernet or Wi-Fi adapter on the PC. Avoid virtual machine adapters. Confirm that the PC and the phone share a subnet. If Windows flags a network as Public, use a trusted private network for this feature. Do not disable the firewall.
- **You cannot verify the offline certificate.** Stop pairing and press **V** on the PC to use the MFD without sharing. See [Safari on iPhone](#safari-on-iphone) for what to check.
- **The code has expired.** Start a fresh pairing after five minutes or five incorrect attempts.
- **The keys are unavailable.** Check the permission on the PC, enable Game Telemetry Actions in the game and return to your character. Choose Unlock live on the intended control surface.
- **The phone has disconnected.** Check that the dashboard tab and the PC launcher are open. Internet access is required to reconnect. If sharing is paused, choose **Resume** on the PC. Reopen the bookmark in the paired browser. If the address changed or site data was cleared, unpair and pair again.

## Load an RSI profile

Open **Flight settings → Personalization → RSI profile**. Enter a public citizen handle or choose **Use my handle** while connected to your character. Check the name before selecting **Load profile**. Only this last step contacts the RSI website. You never need to enter your RSI password.

The PC saves a snapshot of the public display name, handle, citizen record, title, enlistment date and main organization when available. Load it again to refresh. **Remove profile** deletes the local copy. The saved identity appears on the PC MFD and stays separate from your portrait. It does not establish account ownership, access a private hangar or identify other players. The paired MFD and flight recorder receive no profile fields.
