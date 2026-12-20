# Extra APIs: Europe and Bulgaria

Free APIs that are especially useful for apps and widgets in Bulgaria and the EU. Entries marked "already in the main list" are also in the upstream README and are repeated here so everything for this region is in one place.

Auth: `No` = no key, `apiKey` = free key or account, `OAuth` = free account with OAuth sign-in.

Note: Bulgaria has used the euro since 1 January 2026, so euro exchange rates come from the ECB (Frankfurter below).

## Bulgaria

| API | Description | Auth | HTTPS | CORS |
|---|---|---|---|---|
| [data.egov.bg](https://data.egov.bg/document) | Bulgaria's national open data portal: datasets from ministries, agencies and municipalities (REST API, mostly POST with JSON) | No | Yes | Unknown |
| [Sofia Traffic GTFS](https://www.sofiatraffic.bg/bg/info-center/gtfs-danni) | Sofia public transport timetables for bus, tram, trolleybus and metro; realtime feeds are also listed in the [Mobility Database](https://mobilitydatabase.org/feeds/gtfs/mdb-2848) | No | Yes | Unknown |
| [sensor.community](https://github.com/opendata-stuttgart/meta/wiki/EN-APIs) | Community air quality sensors, with a very dense network in Sofia and other Bulgarian cities (already in the main list) | `User-Agent` | Yes | Yes |

## Europe: money, business and statistics

| API | Description | Auth | HTTPS | CORS |
|---|---|---|---|---|
| [Frankfurter](https://frankfurter.dev) | ECB euro exchange rates, conversion and history (already in the main list) | No | Yes | Yes |
| [Eurostat](https://ec.europa.eu/eurostat/web/user-guides/data-browser/api-data-access/api-introduction) | Official EU statistics: prices, population, energy, transport and more, by country | No | Yes | Unknown |
| [OpenSanctions](https://www.opensanctions.org/docs/api/) | Sanctions lists and politically exposed persons (already in the main list) | No | Yes | Yes |

## Europe: energy, environment and space

| API | Description | Auth | HTTPS | CORS |
|---|---|---|---|---|
| [ENTSO-E Transparency Platform](https://transparency.entsoe.eu/) | European electricity prices, generation and load, including Bulgaria; free token after registration | `apiKey` | Yes | Unknown |
| [EEA Air Quality](https://aqportal.discomap.eea.europa.eu/download-data) | Official air quality measurements from EU monitoring stations | No | Yes | Unknown |
| [Copernicus Data Space](https://documentation.dataspace.copernicus.eu/Registration.html) | Free Sentinel satellite imagery and Earth observation data (Sentinel Hub, STAC, OData) | `OAuth` | Yes | Unknown |
| [Open-Meteo](https://open-meteo.com/) | Weather forecasts from European models (ECMWF, DWD and more), free for non-commercial use (already in the main list) | No | Yes | Yes |

## Europe: travel, transport and everyday

| API | Description | Auth | HTTPS | CORS |
|---|---|---|---|---|
| [Transitous](https://transitous.org/api/) | Free public transport routing across Europe and beyond; only for open-source, non-commercial apps, with attribution | No | Yes | Unknown |
| [Open Charge Map](https://openchargemap.org/site/develop/api) | EV charging stations, including Bulgaria (already in the main list) | `apiKey` | Yes | Yes |
| [Nager.Date](https://date.nager.at) | Public holidays for 90+ countries, including Bulgaria (already in the main list) | No | Yes | No |
| [PublicHolidaysEU](https://www.publicholidayseu.com/sources#api) | Public holidays for all 27 EU countries from government sources (already in the main list) | No | Yes | Yes |
| [Europeana](https://pro.europeana.eu/resources/apis/search) | Millions of items from European museums, libraries and archives (already in the main list) | `apiKey` | Yes | Unknown |
