# Toolbox: master list

Every repo, AI skill, plugin, API and library looked at so far, with a note on when each one helps. This is the first file to open when a new project starts: read the "Use it when" column and pick what fits.

The last column shows how far each one got: **used** (already in one of my projects), **planned** (chosen, not built yet) or **idea** (saved for later). The date is when it was last checked at its source. "Not re-tested" means the note comes from the project that uses it.

**Contents:** [Video](#video-and-animation) · [App design](#app-design) · [Cars and OBD](#cars-and-obd) · [Car screen and CarPlay](#car-screen-and-carplay) · [Booking apps](#booking-apps) · [Web APIs](#web-apis-in-my-projects) · [API collections](#api-collections) · [Claude skills and plugins](#claude-skills-and-plugins) · [Building and hosting](#building-and-hosting) · [My repos](#my-repos) · [Not needed now](#looked-at-not-needed-now)

## Video and animation

| Tool | What it does | Type | Use it when | Needs | License | Checked |
|---|---|---|---|---|---|---|
| [Lemo Opuscar](https://github.com/lemomo-ai/lemo-opuscar) | 99 film styles that Claude follows to make a whole film in code, with music and voice | Claude Code plugin | Making a short film, a YouTube video or an explainer that needs a strong visual style | Computer with Node 20+, ffmpeg 7+, Python 3.11+; 30-60 minutes per film | Code MIT, guides CC BY-NC 4.0; your films are yours, commercial use included | idea, 2026-12-25, [video](https://www.youtube.com/watch?v=TxjjdO4gG_M) |
| [librosa](https://github.com/librosa/librosa) | Finds the beat and tempo in music | Python library | Any video with music, so the cuts land on the beat; any app that analyses sound | Python | ISC | idea, 2026-12-25, [video](https://www.youtube.com/watch?v=TxjjdO4gG_M) |
| [MCP for Blender](https://github.com/ahujasid/mcp-for-blender) | Lets Claude build and change 3D scenes in Blender | MCP server and Blender addon | A video or picture needs realistic 3D: planets, ships, cars, products | Computer with Blender and uv | GPL-3.0 | idea, 2026-12-25, [video](https://www.youtube.com/watch?v=TxjjdO4gG_M) |
| [Manim](https://github.com/ManimCommunity/manim) | Precise math and physics animations | Python library | Explaining orbits, gravity, graphs, formulas or how something works | Python | MIT | idea, 2026-12-25, [video](https://www.youtube.com/watch?v=TxjjdO4gG_M) |
| [Video ShotCraft](https://github.com/Vincentwei1021/video-shotcraft) | 150 ready shots for product promo videos, made from your own screenshots | Claude Code skill | Making a promo or launch video for an app or a website | Computer with Claude Code; uses Remotion | Apache-2.0 | idea, 2026-12-25, [video](https://www.youtube.com/watch?v=TxjjdO4gG_M) |
| [Remotion](https://github.com/remotion-dev/remotion) | Makes videos from React code | JavaScript library | Videos built from data or templates, or many versions of one video | Node | Own license: free for individuals and companies with up to 3 employees | idea, 2026-12-25, [video](https://www.youtube.com/watch?v=TxjjdO4gG_M) |

## App design

| Tool | What it does | Type | Use it when | Needs | License | Checked |
|---|---|---|---|---|---|---|
| [awesome-design-md](https://github.com/VoltAgent/awesome-design-md) | Collection of DESIGN.md files that describe the look of well-known websites, so an AI can build screens in a clear, steady style | Design guides for AI | Designing or restyling any app screen or web page. Look here first, before drawing screens. Take the principles, not another brand's logo or name | Nothing | MIT | planned, 2026-12-25 |
| [Sofia Sans](https://fontsource.org/fonts/sofia-sans) | Free font with full Cyrillic; the Semi Condensed version is good for large numbers | Font | An app in Bulgarian, or a dashboard with big numbers | npm package from Fontsource | OFL | used, not re-tested |

## Cars and OBD

| Tool | What it does | Type | Use it when | Needs | License | Checked |
|---|---|---|---|---|---|---|
| [OBDb](https://github.com/OBDb) | Open database of OBD signals by car model. Used so far: [Lexus-RX](https://github.com/OBDb/Lexus-RX), [Toyota](https://github.com/OBDb/Toyota) and [SAEJ1979](https://github.com/OBDb/SAEJ1979) | Open data | Reading more than the standard values from a car: gearbox oil temperature, each wheel, fuel trims | An ELM327-type adapter | CC BY-SA 4.0: name the source and share changes under the same license. They ask to be contacted before a product with their data is launched | used, 2026-12-25 |
| [Capacitor Bluetooth LE](https://github.com/capacitor-community/bluetooth-le) | Bluetooth LE for iPhone and Android apps, with an interface close to Web Bluetooth | Capacitor plugin | Turning a Bluetooth web app into a real phone app that also works in the background | Capacitor app | MIT | planned, 2026-12-25 |
| [obd2-mcp-server](https://github.com/petrpatek/obd2-mcp-server) | Lets Claude read a car through an OBD adapter | MCP server | Only for ideas: it needs a laptop or a Raspberry Pi in the car, and the author calls it an early alpha | Computer in the car, Python | MIT | idea, 2026-12-25 |
| [Bluefy](https://apps.apple.com/app/id1492822055) | iPhone browser that supports Web Bluetooth, which Safari does not | iPhone app | A web app on iPhone must talk to a Bluetooth device | iPhone | App Store app | used, not re-tested |
| [OBD BLE Debug](https://apps.apple.com/us/app/obd-ble-debug/id6757809976), nRF Connect, Car Scanner | Send test commands to an adapter, see its Bluetooth services, and compare values | Phone apps | Testing a new adapter or a new car signal before writing code | iPhone | App Store apps | planned, not re-tested |

## Car screen and CarPlay

| Tool | What it does | Type | Use it when | Needs | License | Checked |
|---|---|---|---|---|---|---|
| [DiPlay](https://github.com/shihabal3amri/DiPlay) | Turns an Android screen into a wired or wireless CarPlay receiver | Android app | An old Android phone or tablet should work as a CarPlay screen in the car | Android 7.0+; official support is only for BYD cars | GPL-3.0. Not certified by Apple, so a future iOS update may stop it | used, 2026-12-25 |
| [xcertplay](https://github.com/shilapi/xcertplay) | The CarPlay receiver that DiPlay is built on | Android project | DiPlay stops working or its code must be understood | Android; an MFi chip or certificate files | GPL-3.0 | idea, 2026-12-25 |

## Booking apps

| Tool | What it does | Type | Use it when | Needs | License | Checked |
|---|---|---|---|---|---|---|
| [Pronto](https://github.com/SGrappelli/pronto) | Booking and management app for salons, studios, garages and small shops; clients book by themselves | Full web app | Any app where clients book a time: salon, garage, studio, clinic | Next.js, Supabase, Docker for self-hosting | MIT, commercial use allowed | planned, 2026-12-25 |
| [OpenSalon](https://github.com/clawnify/OpenSalon) | Booking app with a good day calendar and blocked time slots | Full web app | Ideas for a day calendar or blocked hours; a small booking app without cloud services | Node, SQLite | MIT | idea, 2026-12-25 |
| [BudgetSMS](https://www.budgetsms.net/sms-gateway-pricing/bg/bulgaria/) | Sends SMS to Bulgarian numbers | Paid SMS API | An app must send SMS reminders or confirmations in Bulgaria | Paid account | Paid per message; one Cyrillic SMS holds 70 characters | idea, prices from 2026-12-03 |

## Web APIs in my projects

### Weather, transport and music

| API | What it gives | Use it when | Key or account | Good to know | Checked |
|---|---|---|---|---|---|
| [Open-Meteo](https://open-meteo.com/) | Weather now and forecast: temperature, rain, wind, UV, sunrise and sunset | Any weather widget or app | No | Free for non-commercial use; check the terms before using it in a paid app | used, not re-tested |
| [Open-Meteo Air Quality](https://open-meteo.com/en/docs/air-quality-api) | Air quality by location | Showing how clean the air is right now | No | Same terms as Open-Meteo | used, not re-tested |
| [Sofia Traffic GTFS](https://www.sofiatraffic.bg/bg/info-center/gtfs-danni) | Official timetables for metro, bus, tram and trolleybus in Sofia | Next departure, or whether a change can be made in time | No | The timetable used so far is valid until 2027-10-31, then it must be updated | used, not re-tested |
| [Spotify Web API](https://developer.spotify.com/documentation/web-api) | Current song and playback control | Showing or controlling music in an app | Free developer account and user sign-in | Playback control needs Spotify Premium | used, not re-tested |
| [Waze links](https://developers.google.com/waze/deeplinks/) and live map | Open Waze with a destination, or show its live map in a page | Starting navigation from an app | No | The map inside a page has no voice navigation; the Waze app does | used, not re-tested |
| [Google Maps URLs](https://developers.google.com/maps/documentation/urls/get-started) | Open Google Maps with a route | Starting navigation from an app | No | Opens the app; it does not return data | used, not re-tested |

### Cars in Bulgaria and the US

| API | What it gives | Use it when | Key or account | Good to know | Checked |
|---|---|---|---|---|---|
| [BGTOLL vignette check](https://check.bgtoll.bg/) | Is there a valid Bulgarian vignette, and until when | Vignette reminders in a car app | No | Public page, not a documented API, so it can change without notice. Ask only when the user presses a button | used, 2026-10-26 |
| [Technical inspection check](https://rta.government.bg/services/check-inspection/index.html) | Until when the technical inspection (GTP) is valid | Inspection reminders in a car app | No | The user must type the code from the picture; do not automate it | used, 2026-09-10 |
| [Guarantee Fund check](https://www.guaranteefund.org/) | Is the third-party liability insurance valid, and until when | Insurance reminders in a car app | No | Public page, not a documented API. Ask only when the user presses a button | used, 2026-09-12 |
| [NHTSA vPIC](https://vpic.nhtsa.dot.gov/api/) | Car details from a VIN | VIN lookup for cars made for the US market | No | US data; cars made for Europe are often missing | idea, not re-tested |

### AI models and cloud

| API | What it gives | Use it when | Key or account | Good to know | Checked |
|---|---|---|---|---|---|
| [Claude API](https://docs.claude.com) | Text, picture and document analysis | Explaining data to the user, reading documents | Key, paid | Call it from a server so that the key never sits in the phone | planned |
| [Gemini API](https://ai.google.dev/) | Text and picture analysis | A second option for AI features | Key; free and paid use | Same rule for the key | idea |
| Floot AI | AI models inside a Floot app, without a key of your own | Reading receipts, insurance policies and car documents; making car pictures | Floot credits | Works only inside Floot | used, not re-tested |
| [Firebase](https://firebase.google.com/) | Database, file storage and sign-in | Saving data from a web app without a server of your own | Google account; free tier |  | planned |
| [Cloudflare Workers and D1](https://developers.cloudflare.com/d1/) | Small server functions with a database | Passing small data between two devices, for example a destination from iPhone to Android | Account; free tier |  | planned |

## API collections

Full tables with links, keys and notes are in the files below. All names are listed here so that one search in this file finds them.

| Collection | APIs |
|---|---|
| [Europe and Bulgaria](europe-bulgaria.md) (15) | data.egov.bg, Sofia Traffic GTFS, sensor.community, Frankfurter, Eurostat, OpenSanctions, ENTSO-E Transparency Platform, EEA Air Quality, Copernicus Data Space, Open-Meteo, Transitous, Open Charge Map, Nager.Date, PublicHolidaysEU, Europeana |
| [God's Eye View data](gods-eye-view.md) (25): flights, ships, space, weather, maps, traffic | adsb.lol, OpenSky Network, AISStream, CelesTrak, Launch Library 2, USGS Earthquake Hazards Program, NASA FIRMS, NIFC Open Data (WFIGS), ECCC MSC GeoMet, NOAA NOMADS (GFS), ECMWF Open Data, NOAA nowCOAST, NOAA National Hurricane Center, Cesium ion, Esri World Imagery, Overpass API, Photon, Nominatim, OSRM (FOSSGIS), TomTom, Mapillary, KartaView, Panoramax, Radio Browser, Mobility Database |
| [Main list](../README.md) | The large general catalog of free APIs, by category, from [public-apis](https://github.com/public-apis/public-apis) |

Where the second collection comes from: [God's Eye View](https://github.com/bilawalsidhu/gods-eye-view) (MIT), a live 3D globe with flights, ships, satellites and cameras. Look at it for map and live-data ideas.

## Claude skills and plugins

| Skill or plugin | What it does | Use it when | Needs |
|---|---|---|---|
| tool-library (my own) | Saves tools from videos into this file and checks this file when a project starts | A new video about tools, or a new project | Nothing |
| YouTube Transcriber | Takes the transcript of a YouTube video or playlist | A video must be read, summarized or searched | Claude in Chrome on a computer |
| YouTube Analytics (10 skills) | Views, retention, thumbnails, titles, Shorts, traffic sources, audience | The channel has videos and it is time to see what works | Data from YouTube Studio |
| Windsor.ai (65 skills) | Reports and changes for ads, social media, shops and CRM | Running ads, or tracking a channel or a shop | Windsor.ai account |
| Simon assets and shares analyzer | Analysis of shares, gold, crypto and other assets with a contrarian method | Looking at an asset from the other side. Information only, not financial advice | Nothing |
| [Floot](https://floot.com) | Builds and hosts web and mobile apps | A full app with a database, sign-in and store publishing | Floot account |
| TinyFish | Works on websites by itself: reads pages, fills forms, collects data | Collecting data from sites without an API | TinyFish account |
| GitHub plugin | Works with repos, issues and pull requests | Work on code in GitHub | GitHub account |
| v0 | Builds web apps from a description | A quick first version of a web screen | v0 account |
| iPhone and Android widget builders | Make Home Screen widgets for the Claude app | Any small widget: weather, metro, countdown | Claude app on a phone |
| Video making | Makes short videos | A new film or clip | Nothing |
| Skill creator | Makes and improves skills | A repeated task should become a skill | Nothing |
| Docs, xlsx, docx, pptx, pdf | Make and edit documents, spreadsheets and presentations | A file or a document is needed | Nothing |

## Building and hosting

| Tool | What it does | Use it when | Needs |
|---|---|---|---|
| React, TypeScript, Vite, Vitest | The base of a web app and its tests | A web app outside Floot | Node |
| [idb](https://github.com/jakearchibald/idb) | Easier storage in the browser (IndexedDB), ISC license | Saving a lot of data on the phone. Safari can delete it after 7 days without use, so keep a copy elsewhere | Nothing |
| GitHub Pages and GitHub Actions | Free hosting and automatic publishing | A web app without a server | GitHub account |
| [Vercel](https://vercel.com) | Hosting with server functions | A web app that must hide an API key | Account; free tier |
| [Capacitor](https://capacitorjs.com) | Turns a web app into an iPhone or Android app | A web app must go to the App Store or use phone features | Xcode or a build service for iPhone |
| [Codemagic](https://codemagic.io) | Builds iPhone apps in the cloud | There is no Mac | Account |

## My repos

| Repo | What it is |
|---|---|
| [avto-dnevnik](https://github.com/yordantonev97/avto-dnevnik) | Live car data and history over a Bluetooth OBD adapter |
| [ClaudeCarPlay](https://github.com/yordantonev97/ClaudeCarPlay) | Car screen for an old iPhone: Waze, Spotify and weather |
| [DriveDashApp](https://github.com/yordantonev97/DriveDashApp) | iPhone version of a driving dashboard |
| [DriveDashAndroid](https://github.com/yordantonev97/DriveDashAndroid) | Android version with a floating music panel |
| [public-apis](https://github.com/yordantonev97/public-apis) | This library |

## Looked at, not needed now

Kept here so the same tool is not checked twice.

| Tool | What it does | Why not now | Look again when | Checked |
|---|---|---|---|---|
| [pixelfx](https://github.com/patch-gg/pixelfx) | 244 pixel art effects | Made for browser games | Making a game, or a video in pixel style | 2026-12-25 |
| [React Three Rapier](https://github.com/pmndrs/react-three-rapier) | Physics for 3D scenes in React | Too special for the current projects | Making a 3D web page or game where objects fall and collide | 2026-12-25 |
