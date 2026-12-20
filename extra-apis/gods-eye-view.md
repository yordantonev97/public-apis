# Extra APIs: God's Eye View data sources

APIs and open data feeds used by [God's Eye View](https://github.com/bilawalsidhu/gods-eye-view), a live 3D globe of flights, ships, satellites, weather and cameras. Kept in this separate folder so that syncing the fork with the upstream list does not conflict with the main README.

Auth: `No` = no key, `apiKey` = free key, `apiKey (paid)` = metered or billed key.

## Flights and navigation

| API | Description | Auth | HTTPS | CORS |
|---|---|---|---|---|
| [adsb.lol](https://api.adsb.lol/docs) | Free, unfiltered real-time ADS-B aircraft positions, including military traffic | No | Yes | Unknown |
| [OpenSky Network](https://openskynetwork.github.io/opensky-api/) | Real-time ADS-B flight data; a free account raises the request allowance (already in the main list) | No | Yes | Unknown |

## Ships

| API | Description | Auth | HTTPS | CORS |
|---|---|---|---|---|
| [AISStream](https://aisstream.io/documentation) | Global real-time AIS vessel positions over WebSocket | `apiKey` | Yes | Unknown |

## Space

| API | Description | Auth | HTTPS | CORS |
|---|---|---|---|---|
| [CelesTrak](https://celestrak.org/NORAD/documentation/gp-data-formats.php) | Satellite orbital elements (GP / TLE) for tracking any satellite | No | Yes | Unknown |
| [Launch Library 2](https://thespacedevs.com/llapi) | Rocket launches and space events; an optional token raises the allowance (already in the main list) | No | Yes | Yes |

## Earth, fires and environment

| API | Description | Auth | HTTPS | CORS |
|---|---|---|---|---|
| [USGS Earthquake Hazards Program](https://earthquake.usgs.gov/fdsnws/event/1/) | Real-time earthquake feed (already in the main list) | No | Yes | No |
| [NASA FIRMS](https://firms.modaps.eosdis.nasa.gov/api/) | Active fire hotspots from satellites, near real time | `apiKey` | Yes | Unknown |
| [NIFC Open Data (WFIGS)](https://data-nifc.opendata.arcgis.com/) | US wildfire perimeters and incident locations | No | Yes | Unknown |
| [ECCC MSC GeoMet](https://eccc-msc.github.io/open-data/msc-geomet/readme_en/) | Environment Canada weather, climate and air quality layers (WMS / OGC API) | No | Yes | Unknown |

## Weather

| API | Description | Auth | HTTPS | CORS |
|---|---|---|---|---|
| [NOAA NOMADS (GFS)](https://nomads.ncep.noaa.gov/) | Global Forecast System model output, including wind | No | Yes | Unknown |
| [ECMWF Open Data](https://www.ecmwf.int/en/forecasts/datasets/open-data) | Free ECMWF IFS forecast data | No | Yes | Unknown |
| [NOAA nowCOAST](https://nowcoast.noaa.gov/) | Observed radar, satellite clouds, lightning and coastal weather as map services | No | Yes | Unknown |
| [NOAA National Hurricane Center](https://www.nhc.noaa.gov/gis/) | Tropical cyclone tracks and forecast cones (NHC / CPHC) | No | Yes | Unknown |

## Maps, places and routing

| API | Description | Auth | HTTPS | CORS |
|---|---|---|---|---|
| [Cesium ion](https://cesium.com/ion) | Photorealistic 3D tiles and world terrain; free for eligible personal, non-commercial use | `apiKey` | Yes | Yes |
| [Esri World Imagery](https://www.arcgis.com/home/item.html?id=10df2279f9684e4a9f6a7f08febac2a9) | Global satellite imagery basemap tiles | No | Yes | Yes |
| [Overpass API](https://wiki.openstreetmap.org/wiki/Overpass_API) | Query OpenStreetMap data, for example cameras, roads or installations | No | Yes | Yes |
| [Photon](https://photon.komoot.io/) | Free geocoder built on OpenStreetMap data | No | Yes | Yes |
| [Nominatim](https://nominatim.org/release-docs/latest/api/Overview/) | Forward and reverse geocoding (already in the main list) | No | Yes | Yes |
| [OSRM (FOSSGIS)](https://routing.openstreetmap.de/) | Driving, cycling and walking routes on OpenStreetMap | No | Yes | Unknown |
| [TomTom](https://developer.tomtom.com/) | Live traffic flow speeds (already in the main list) | `apiKey` | Yes | Yes |

## Street-level imagery

| API | Description | Auth | HTTPS | CORS |
|---|---|---|---|---|
| [Mapillary](https://www.mapillary.com/developer/api-documentation) | Crowd-sourced street-level photos worldwide | `apiKey` | Yes | Yes |
| [KartaView](https://kartaview.org/) | Open street-level imagery (formerly OpenStreetCam) | No | Yes | Unknown |
| [Panoramax](https://panoramax.fr/) | Open, federated street-level imagery | No | Yes | Unknown |

## Radio and transit

| API | Description | Auth | HTTPS | CORS |
|---|---|---|---|---|
| [Radio Browser](https://api.radio-browser.info/) | Internet radio stations worldwide (already in the main list) | No | Yes | Yes |
| [Mobility Database](https://mobilitydatabase.org/) | Catalog of public transit GTFS / GTFS-Realtime and bikeshare GBFS feeds | No | Yes | Unknown |
