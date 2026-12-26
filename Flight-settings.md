The instrument bar switches directly between **Flight**, **MFD**, **Combat**, **Star map** and **Deck**. The chevron collapses or expands it. When a display is paired, choose **Sharing on** to change its control permission. See [[Vehicle MFD and device pairing]].

Open **Flight settings** with the sliders icon. Select a section or focus its tab and use the arrow keys. Pairing, sharing and the guide are reachable from any section.

- **Flight** includes instrument layouts, descent alerts, altitude callouts, automatic combat view and recent touchdowns. Select **Play sample** to check the local voice or tone.
- **Display** includes animation, rendering quality and brightness. Choose **Minimal**, **Immersive** (default) or **Cinematic**. System reduced motion takes priority.
- **Controls** opens the Vehicle MFD, Combat & power or Action Deck.
- **Devices** manages the game connection and your paired display.
- **Personalization** manages your public RSI profile and optional local portrait.

![Flight settings and touchdown controls](https://raw.githubusercontent.com/ianarsenault-tn/Starlemetry/v0.13.1/docs/screenshots/settings.jpg)

**Night mode** starts at 65% brightness, with a darker palette. Day starts at 100%. Set either brightness between 40% and 100%. Starlemetry remembers both levels and which mode you used on this PC. Monitor settings stay unchanged.

**Rendering quality** controls the 3D display. **Economy** reduces GPU use, **Balanced** is the default and **High** allows more detail on larger screens. This setting leaves telemetry and recording rates unchanged.

![Display settings with brightness, animation and rendering quality](https://raw.githubusercontent.com/ianarsenault-tn/Starlemetry/v0.13.1/docs/screenshots/display-settings.jpg)

With Starlemetry focused, **F** toggles full screen, **R** resets the camera, **Space** pauses animation, **I** opens instruments, **V** opens the Vehicle MFD, **C** opens Combat & power and **D** opens diagnostics. **Escape** closes a panel. Pausing motion leaves live telemetry running. Drag a model to rotate and scroll to zoom.

## Add a character portrait

1. In the game, frame your character’s face. Use **Windows+Shift+S** to capture a snip or use a screenshot you already have.
2. Open **Flight settings → Personalization** (labeled **Profile** on narrow screens). Press **Ctrl+V** or select **Choose image**. Choose a JPG, PNG or WebP up to 32 MB and 40 megapixels.
3. Drag the image or use the arrow keys to center the face. Adjust **Zoom** and select **Save portrait**. **Cancel** discards the preview.
4. Check the larger portrait beside **On foot** and the small image in the vehicle header. **Show character portrait** hides or restores both. **Replace image** changes the crop. **Remove portrait** deletes the saved image and leaves the original screenshot alone.

The launcher stores the 320 × 320 crop, visibility, rendering quality and final approach preference in `%LOCALAPPDATA%\Starlemetry\display.json`. The original screenshot stays in the browser during editing. Portraits stay out of flight recordings. The offline HTML preview has its own browser storage. A saved game character preset (`.chf`) contains customization settings and requires a separate renderer. Starlemetry accepts a picture of your character.

See [[Instruments and ship layouts]] to pin readings or [[Vehicle MFD and device pairing]] to customize buttons and load a public RSI profile.
