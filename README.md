# Web Basemaps for ArcGIS Pro

![Web Basemaps](docs/thumbnail.png)

Add Google, Esri, OpenStreetMap, CARTO, Bing imagery (via Azure Maps), Mapbox or your own XYZ tile basemaps to any ArcGIS Pro map with one click.

![Version](https://img.shields.io/badge/version-1.0.0-blue) ![ArcGIS Pro](https://img.shields.io/badge/ArcGIS%20Pro-3.4%2B-green) ![License](https://img.shields.io/badge/license-freeware-lightgrey)

## Install (end users)
1. Download **WebBasemaps.esriAddinX** from the [latest release](https://github.com/arslannk/WebBaseMaps/releases/latest).
2. Double-click the file, then click **Install Add-In** in the Esri ArcGIS Add-In Installation Utility.
3. Restart ArcGIS Pro if it was open.
4. Open the **Web Basemaps** tab and click **Basemap Manager**.

Requires **ArcGIS Pro 3.4 or later** (Windows). Earlier releases (3.3 and older) are not supported.

> If your organization only allows digitally signed add-ins, ask your ArcGIS administrator to allow this add-in, or to change the setting under **Settings > Add-In Manager > Options**.

## Using it
- Pick a provider or search, select a basemap, then click **Add to map** (or double-click it).
- **Basemap** layers go to the bottom of the Contents pane. **Overlay** layers (roads and labels) go to the top.
- **Replace previous web basemap of same type**: adding a new basemap removes the earlier one. Basemaps and overlays are replaced separately.
- **Hide ArcGIS Pro's own basemap layers**: hides the default Topographic or other basemap so the new one is visible.
- **Transparency**: from 0 to 90%.
- **Remove Web Basemaps** (ribbon button): removes every layer the add-in created and shows Pro's own basemap again.
- **Custom XYZ**: enter a name and a URL such as `https://{s}.tile.example.com/{z}/{x}/{y}.png`. Custom sources are saved for your Windows user.

### Coordinate systems
Web tiles are in Web Mercator (WKID 3857). ArcGIS Pro reprojects them on the fly, so they also line up in maps that use another coordinate system, such as GCS WGS 1984 (4326) or a UTM zone. Your data and the map's coordinate system are not changed.

## Included sources
| Provider | Layers | Needs |
|---|---|---|
| Google | Roadmap, Satellite, Hybrid, Terrain, Roads & Labels (overlay) | – (see terms below) |
| Esri | World Imagery, Street Map, Topographic, Light Gray, Dark Gray, Hillshade, Boundaries & Places (overlay) | – |
| OpenStreetMap | Standard, Humanitarian, OpenTopoMap | – |
| CARTO | Positron, Dark Matter, Voyager | – |
| Azure Maps (Bing imagery) | Imagery, Road, Dark Gray, Hybrid labels (overlay) | Azure Maps subscription key |
| Mapbox | Satellite, Satellite Streets, Streets | Mapbox access token (`pk.*`) |
| Custom | Any XYZ tile URL | – |

API keys are entered under **API keys** in the pane. They are stored encrypted with Windows DPAPI in `%APPDATA%\WebBasemapsAddin\settings.json`. Note that once you add a keyed layer to a map, the key is saved as part of that layer's URL in the `.aprx`. Keep this in mind before sharing a project.

## Data providers and terms
This add-in is a viewer only: it does not host, cache or redistribute any tiles. **You are responsible for following each provider's terms.**

- **Google:** these layers use Google's public tile URLs, which are **not an official Google API**, and Google's Terms of Service do not permit this kind of access. A notice appears the first time you add a Google layer. Use these layers only for your own viewing. Do not use them for publishing, printing, commercial products or offline caching. For licensed work, use Esri World Imagery or the official [Google Map Tiles API](https://developers.google.com/maps/documentation/tile).
- **Bing:** Microsoft has retired Bing Maps for Enterprise. Free and basic keys stopped working on 30 June 2025, and enterprise keys work until 30 June 2028. Direct Bing tile URLs use quadkey addressing, which ArcGIS Pro web tile layers cannot read. For this reason, Bing imagery is provided through [Azure Maps](https://azure.microsoft.com/products/azure-maps), which serves the same Microsoft imagery.
- **Esri:** use is subject to your ArcGIS licence terms.
- **OpenStreetMap:** follow the [OSM Tile Usage Policy](https://operations.osmfoundation.org/policies/tiles/): light interactive use only, no bulk downloading, no offline caching or tile packages. Include the attribution "© OpenStreetMap contributors" on any map you share.
- **OpenTopoMap:** CC-BY-SA, light use only.
- **CARTO:** free for non-commercial use with attribution ("© OpenStreetMap contributors © CARTO"). Commercial use requires a CARTO licence.
- **Azure Maps / Mapbox:** billed to your own account under the provider's terms.

## Network requirements
The computer must be able to reach the tile servers. Behind a corporate proxy or firewall, allow:
`mt1.google.com`, `services.arcgisonline.com`, `tile.openstreetmap.org`, `a.tile.openstreetmap.fr`, `a.tile.opentopomap.org`, `a.basemaps.cartocdn.com`, `atlas.microsoft.com`, `api.mapbox.com`.

## User guide
A PDF user guide is available in [docs/WebBasemaps_User_Guide.pdf](docs/WebBasemaps_User_Guide.pdf).

## Uninstall
In ArcGIS Pro, go to **Settings > Add-In Manager**, right-click **Web Basemaps**, choose **Delete this Add-In**, then restart Pro.

## Issues and contributions
Please report bugs or request new providers on the [Issues](https://github.com/arslannk/WebBaseMaps/issues) page. Include your ArcGIS Pro version and the message shown in the pane.

## License
Web Basemaps is free to use under the [freeware licence](LICENSE). The source code is not public. The licence does not cover map tiles or imagery; each provider's terms apply to its content.

This project is not affiliated with or endorsed by Esri, Google, Microsoft, Mapbox, CARTO or the OpenStreetMap Foundation.
