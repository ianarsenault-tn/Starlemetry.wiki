Press **M** in Starlemetry or click the orbit icon next to the Action Deck. The map works offline. Connect to Star Citizen to use **Follow**. Screenshots here use simulated readings.

![Simulated flight from microTech to Wiley Flats with a separate waypoint at Lorville](https://raw.githubusercontent.com/ianarsenault-tn/Starlemetry/v0.6/docs/screenshots/star-map.jpg)

## Plan a stop while you fly

1. Press **/** and enter **Lorville**. Select the city, then **Set waypoint**. Its gold route is a reminder for your next stop. Select the actual destination in Star Citizen.
2. Choose **Stanton** to zoom out. In the example above, the cyan arc shows the current jump toward Wiley Flats on Wala, a moon of ArcCorp. The gold arc points toward Hurston, where Lorville is located.
3. Select **Follow** to open the reported quantum destination during flight and return to the reported area afterwards. Browsing, searching or leaving the map turns Follow off. Select the location, quantum target or waypoint at the bottom to revisit it.
4. Press **Escape** to return to your instruments. Reopen the map with **M**. Your personal waypoint stays until you clear it, reload or close the tab.

## Search for a surface site

Select a planet or moon and choose **POIs**. A **Mapped** entry rotates the globe to its approximate latitude and longitude. Search **Wiley Flats** for an example. For a shared name, check the parent world and system. The directory contains 531 surface locations, including 139 with approximate coordinates.

![Follow mode centered on Wiley Flats on Wala](https://raw.githubusercontent.com/ianarsenault-tn/Starlemetry/v0.6/docs/screenshots/surface-map.jpg)

## Explore an orbit

Use **Nearby** for moons and stations. Select **Markers** for OM-1 through OM-6. OM-1 and OM-2 mark the poles, while OM-3 through OM-6 surround the equator.

Choose **Lagrange** to inspect L1 through L5. Select a point, then its station in the list. The map links 27 indexed stations. **Reference only** means there is no station linked to that point. The diagrams, including those for moons, illustrate geometry. A reference point may be unavailable as an in-game jump target.

![Lagrange diagram and named stations around microTech](https://raw.githubusercontent.com/ianarsenault-tn/Starlemetry/v0.6/docs/screenshots/lagrange.jpg)

## Find a station facility

Search for **Port Tressler** and select **POIs**. Pick the clinic, Cargo Center or another facility to set a reminder. The directory covers 50 facilities across 41 stations. **Area only** opens the station or world without assigning a room or a surface coordinate.

![Port Tressler model with its facility directory](https://raw.githubusercontent.com/ianarsenault-tn/Starlemetry/v0.6/docs/screenshots/station-map.jpg)

## Controls and accuracy

| Control | Result |
| --- | --- |
| Drag or arrow keys | Rotate the view |
| Scroll, pinch, **+** or **−** | Zoom |
| **R** | Reset the camera |
| Path at the top or back arrow | Return to a wider view |
| **M** or **Escape** | Return to the dashboard |

The [SDK location hierarchy](https://developers.robertsspaceindustries.com/sc/sdk/5.0.0/api/sc-game-telemetry-v1/messages/actorlocation/) identifies an area. Orbit spacing and route lines are schematic. Times and remaining distances come from the [quantum travel stream](https://developers.robertsspaceindustries.com/sc/sdk/5.0.0/api/sc-game-telemetry-v1/messages/vehiclequantumtravel/) when available. The map does not calculate a precise player position or share it with other players.

See [[Connecting to Star Citizen]], [[Diagnostics and troubleshooting]] and [map sources](https://github.com/ianarsenault-tn/Starlemetry/blob/v0.6/SOURCES.md#star-map-data-in-06).
