Press **M** in Starlemetry or click the orbit icon next to the Action Deck. The map works offline. Connect to Star Citizen to use **Follow**. Screenshots here use simulated readings.

![Simulated flight from microTech to Wiley Flats with a separate waypoint at Lorville](https://raw.githubusercontent.com/ianarsenault-tn/Starlemetry/v0.13.1/docs/screenshots/star-map.jpg)

## Plan a stop while you fly

1. Press **/** and enter **Lorville**. Select the city, then **Set waypoint**. Its gold route is a reminder for your next stop. Select the actual destination in Star Citizen.
2. Choose **Stanton** to zoom out. In the example above, the cyan arc shows the current jump toward Wiley Flats on Wala, a moon of ArcCorp. The gold arc points toward Hurston, where Lorville is located.
3. Select **Follow** to open the reported quantum destination during flight and return to the reported area afterwards. Browsing, searching or leaving the map turns Follow off. Select the location, quantum target or waypoint at the bottom to revisit it.
4. Press **Escape** to return to your instruments. Reopen the map with **M**. Your personal waypoint stays until you clear it, reload or close the tab.

## Search for a surface site

The directory and globe use matching icons for locations such as mines, clinics and security sites. These categories come from location names. Check the game for current services. Selecting a site prioritizes its label and highlights the directory entry. Zoom in to reveal more names. The pins stay at their mapped coordinates.

Open a planet or moon and use **All POIs** in the top right. The counter shows the number of mapped locations on that body. Switch pins off for a clear view. The POI list, selection and personal waypoint stay available. The switch applies to other worlds until you reload or close this tab.

Select a pin or choose **POIs** and select a name. The panel below the globe shows details about the location. **Mapped** sites rotate into view. When available, the map shows approximate latitude, longitude and surface distance to a nearby landmark. This distance is measured between sites, independently of your ship. Rotate for the far side and zoom in to separate nearby labels.

Try **Area18** on ArcCorp, then **Wiley Flats** on its moon Wala. Choose **All POIs** to compare each view with the pins hidden. For shared names, check the parent world and system.

![ArcCorp showing Area18 and the All POIs switch](https://raw.githubusercontent.com/ianarsenault-tn/Starlemetry/v0.13.1/docs/screenshots/area18.jpg)

The surface directory contains **531 sites** across 25 bodies. **489** have approximate positions. The remaining 42 are **Area only**. Some locations are hidden on the in-game map and may be unavailable for travel. In 0.7, twelve security centers moved from Calliope to microTech after checking their positions against each body's radius.

![Follow mode centered on Wiley Flats on Wala](https://raw.githubusercontent.com/ianarsenault-tn/Starlemetry/v0.13.1/docs/screenshots/surface-map.jpg)

## Explore an orbit

Use **Nearby** for moons and stations. Select **Markers** for OM-1 through OM-6. OM-1 and OM-2 mark the poles, while OM-3 through OM-6 surround the equator.

Choose **Lagrange** to inspect L1 through L5. Select a point, then its station in the list. The map links 27 indexed stations. **Reference only** means there is no station linked to that point. The diagrams, including those for moons, illustrate geometry. A reference point may be unavailable as an in-game jump target.

![Lagrange diagram and named stations around microTech](https://raw.githubusercontent.com/ianarsenault-tn/Starlemetry/v0.13.1/docs/screenshots/lagrange.jpg)

## Find a station facility

Search for **Port Tressler** and select **POIs**. Pick the clinic, Cargo Center or another facility to set a reminder. The directory covers 50 facilities across 41 stations. **Area only** opens the station or world without assigning a room or a surface coordinate.

![Port Tressler model with its facility directory](https://raw.githubusercontent.com/ianarsenault-tn/Starlemetry/v0.13.1/docs/screenshots/station-map.jpg)

## Use the map on a phone or tablet

![Wiley Flats on the paired Star Map with a gold device waypoint and simulated telemetry](https://raw.githubusercontent.com/ianarsenault-tn/Starlemetry/v0.13.1/docs/screenshots/mobile-map-wide.jpg)

1. Launch Starlemetry 0.13.1 on your PC and keep the dashboard open. If the device is new, follow [[Vehicle MFD and device pairing]]. You can leave game commands disabled.
2. Tap **Star map** in the instrument bar. If the bar is collapsed, tap the chevron first. Use **Browse** or the search field. Choose a system, world or station. Drag to rotate and pinch to zoom.
3. Search for **Wiley Flats** and choose the result on Wala. Tap **All POIs** to switch the surface pins on or off. Select a pin to see location notes. A site without mapped coordinates opens its parent world.
4. Tap **Set waypoint** to pin the site on this display. The waypoint stays until you clear it or reload the page. It leaves the PC waypoint and your in-game route unchanged.
5. Use the follow arrow to return to a recognized location or quantum target. Switch back to **MFD** or **Combat** from the bar. Tap **Unlock live** again before sending a command.

The first visit downloads the map viewer and directory. Your PC supplies the models on demand. If a download fails, check the network connection and tap Star map again.

## Controls and accuracy

| Control | Result |
| --- | --- |
| Drag or arrow keys | Rotate the view |
| Scroll, pinch, **+** or **−** | Zoom |
| **All POIs** | Show or hide surface pins |
| **R** | Reset the camera |
| Path at the top or back arrow | Return to a wider view |
| **M** or **Escape** | Return to the dashboard |

The [SDK location hierarchy](https://developers.robertsspaceindustries.com/sc/sdk/5.0.0/api/sc-game-telemetry-v1/messages/actorlocation/) identifies an area. Orbit spacing and route lines are schematic. Times and remaining distances come from the [quantum travel stream](https://developers.robertsspaceindustries.com/sc/sdk/5.0.0/api/sc-game-telemetry-v1/messages/vehiclequantumtravel/) when available. The map does not calculate a precise player position or share it with other players.

See [[Connecting to Star Citizen]], [[Diagnostics and troubleshooting]] and [map sources](https://github.com/ianarsenault-tn/Starlemetry/blob/v0.13.1/SOURCES.md#star-map-data).

### How mobile map loading works

The browser loads the viewer first and fetches one shared thumbnail directory when you browse. Your PC sends the requested models over the paired connection. If a model is busy, the phone retries once unless you close the map or move elsewhere. The phone retains up to 8 MiB of compressed models for quick return visits. It clears that cache after a minute with the map closed.
