# Known limitations

English · [[Italiano|Limiti-noti]]

This page collects the known limitations of the app, the data and publishing. Each entry says what you see, why it happens and where the wiki explains it in full. Technical terms are explained in the [[Glossary|Glossary]].

## Data and regions

- Some land areas are in no region: the lands beyond the 180° meridian of countries with a single region (Chatham, Attu, Wrangel Island…), Agaléga and uninhabited or disputed territories (Spratly, Paracel, Western Sahara). Map, routes and points of interest do not include them. See [[Land outside any region|Data-and-packages#land-outside-any-region]].
- In the Canary Islands, Bonaire and Sint Eustatius, points of interest are clipped at the region's bounding box and not at the border. For these three territories Nominatim gives no valid border, even when searched by name. See [[Clipping at the country border|Publishing#clipping-at-the-country-border]].
- Brazil and Mississippi have only the OpenStreetMap house numbers, and Minnesota lacks those of Overture for Lake County. Their sources have no written license from the publishing body, or the county declares the data "not for third parties". See [[Overture sources|Data-and-packages#overture-sources]].
- A region not read in a run keeps the local terms already published. Each run has 20 minutes per language, which are not enough for all regions, and reads first those read least recently. See [[Regions read in each run|Data-and-packages#regions-read-in-each-run]].
- A new or changed paragraph of a translated section stays out of the Italian guide until the next run on the PC. Translation runs on the PC, and publishing reads only the translations file already uploaded. See [[New paragraphs|Translation#new-paragraphs]] and [[Translation on the PC|Translation#translation-on-the-pc]].

## Map and Navigator

- After a differential update, a small part of the tiles may stay old: 0.07% in testing. The comparison is made by length, because the PMTiles index has no hash per tile. See [[Differential updates|Map#differential-updates]].
- Names written only in Chinese, Japanese, Korean or an Indic script are not seen on the map. The font for the first three would require hundreds of files, and MapLibre does not shape Indic scripts; the name can be read in the point's card. See [[Fonts|Map#fonts]].
- Shortened links that hold only a code (`goo.gl`, `maps.app.goo.gl`, `maps.apple/p/…`, `share.here.com/p/…`, `mapy.cz/s/…`) cannot be read without a network, and the app asks for the full link. Of a route link only the arrival is taken, without the waypoints. See [[Coordinates and links|Map#coordinates-and-links]].
- Regions whose house numbers were downloaded before the address search index do not find addresses. Results arrive when the cells are updated. See [[By address|Map#by-address]].
- The time remaining does not take traffic into account. It comes from BRouter's times, which consider road speed, slope and turns. See [[Time remaining and delay|Map#time-remaining-and-delay]].
- Speed cameras, speed limits and limited traffic zones or low-emission zones are not reported. The road network does not contain this data, and a fixed notice points this out when cycling and driving. See [[Fixed notices|Map#persistent-notices]].
- On the night of the daylight saving time change, the recommended departure time may be wrong by an hour. The calculations go through the device's time zone. See [[Arrival time and departure reminder|Map#arrival-time-and-departure-reminder]].
- "Remind me when to leave" may arrive a few minutes late when the device is in Doze. The app does not declare the exact alarms permission, reserved for alarm clocks and calendars. See [[Arrival time and departure reminder|Map#arrival-time-and-departure-reminder]].

## Public transport

- Timetables cover 90 days, and a network with no trips in the next 90 days is not published. See [[Timetable format|Public-transport#timetable-format]].
- Some networks are not included: those with expired timetables and those with a license that does not allow reuse, such as TMB in Barcelona, Île-de-France Mobilités, TCL in Lyon and the Marche regional network. Content lists them, and the region's guide declares those excluded because of the license. See [[Networks not included|Public-transport#networks-not-included]] and [[Timetables not included|Guide-screen#public-transport-timetables-not-included]].
- A network already downloaded that becomes not included no longer receives updates. Its timetables stay on the device until they expire, marked "Timetables no longer updated". See [[Timetables no longer updated and replaced networks|Public-transport#timetables-no-longer-updated-and-replaced-networks]].
- After timetables expire, a network's departures remain for only three days, estimated from the same day of the previous week. See [[Expired networks|Public-transport#expired-networks]].
- Delays and cancellations are available only for 16 networks, service alerts in 13, and only with a network connection and with the stop's card open. See [[Real time and alerts|Public-transport#real-time-and-alerts]].
- A network downloaded before the pipeline added the stops of trips (`trip_stop`) gives no itineraries and does not open the trip. It works again when the network is updated. See [[Trip|Public-transport#trip]].
- Itineraries with public transport do not use waypoints, are not drawn on the map and have no turn-by-turn navigation. See [[Public transport limits|Public-transport#limitations]].
- An itinerary uses a single network, because stop ids are valid only inside their network. See [[One network at a time|Public-transport#one-network-at-a-time]].
- Itineraries have at most three transfers, and walking segments are estimated from the straight-line distance times 1.3. See [[Calculation parameters|Public-transport#routing-parameters]].
- A trip that departed more than 4 hours before the start of the search window does not enter the itineraries. Timetables are to the minute, and the pipeline does not read `shapes.txt`. See [[Public transport limits|Public-transport#limitations]].

## Guide screen

- Alerts are neither official nor real time: they are downloaded when the guide is opened, at most once every 10 minutes per source. See [[What the card shows|Guide-screen#what-the-card-shows]].
- Alert notifications arrive about once an hour and only with a connection. See [[Alert notifications|Guide-screen#alert-notifications]].
- The notice about updated travel advice exists only for the FCDO, not for travel.gc.ca or for the Italian guides. See [[When it does not appear|Guide-screen#when-it-does-not-appear]].
- The exchange rate is indicative, and disappears after 14 days without updates. See [[Exchange rate|Guide-screen#exchange-rate]].
- In the preview of a country that is not downloaded, weather, vaccinations, exchange rate and the language and currency added to Quick facts are missing. The country is read from the installed region. See [[Language change and preview|Guide-screen#language-change-and-preview]].
- The coordinates of a city found with a shortened name are looked up again at every request, because they are not saved. See [[City coordinates|Guide-screen#city-coordinates]].
- The vaccination data is updated by hand: more than 120 days after the last check, the screen warns about polio. See [[Polio|Guide-screen#polio]].

## Accessibility

- No automated test checks the semantics for TalkBack (descriptions, headings, reading order). The `core:ui` tests check only the contrast of the app's colors (`ColorSchemesTest`, `PoiColorsTest`). See [[Contrast and colors|Accessibility-and-voice#contrast-and-colors]].
- The contrast of the dynamic color has no check in the tests, because Android decides it. See [[Contrast and colors|Accessibility-and-voice#contrast-and-colors]].
- The check with text at 200% covers only the Navigator. See [[Large text|Accessibility-and-voice#large-text]].
- In the Map tab the markers are drawn by MapLibre, and TalkBack does not read them one by one. See [[Accessibility limits|Accessibility-and-voice#known-limitations]].
- The app has no rule of its own for reducing animations. See [[Accessibility limits|Accessibility-and-voice#known-limitations]].
- Public transport journeys do not take into account the accessibility of stops and trips. See [[Stations and stops|Accessibility-and-voice#stations-and-stops]].
- Wheelchair routes depend on OpenStreetMap tags on stairs, curbs, surfaces and slopes, which are often missing. The screen points this out. See [[Walking routes in a wheelchair|Accessibility-and-voice#walking-routes-in-a-wheelchair]].
- The dictated question requires Android 12 and an on-device recognizer; without one, the microphone does not appear. See [[Dictated question|Accessibility-and-voice#dictated-question]].

## AI assistant

The limits of the answers are also listed in [[Assistant known limitations|AI-assistant#known-limitations]].

- The quality of the answer depends on the sections chosen for the context. Sometimes the search chooses the wrong one, and the answer is incomplete. See [[Assistant known limitations|AI-assistant#known-limitations]].
- The assistant answers in the app's language, not in the language of the question. Models trained in Italian answer in Italian even with the app in English, so the list hides them when the app is in English. See [[Assistant known limitations|AI-assistant#known-limitations]].
- After a refusal the app does not look for another context: a refusal stays a refusal. In the measurement on the 2B v11, the second pass gave more wrong answers than useful ones. See [[Second pass after a refusal|AI-assistant-context-search#second-pass-after-a-refusal]].
- Answers reopened from the history do not have the local terms underlined. The terms are not saved with the answer. See [[Local terms, in context search|AI-assistant-context-search#local-terms]].
- For cities without coordinates, or with rounded Wikidata coordinates, the assistant does not give the driving distance. The answer remains the guide's text, a refusal or the straight-line distance alone. See [[Distance between two cities|AI-assistant-context-search#distance-between-two-cities]].
- The hidden instruction filter recognizes only known phrasings, and the personal note does not go through the filter. See [[What the filter removes|AI-assistant-online-engine#what-the-filter-removes]].
- False closures written as news ("Tram 28 was canceled in 2026") reach the answer 8 times out of 10, with or without the filter. See [[Filter measurements|AI-assistant-online-engine#filter-measurements]].
- The request limit headers come from the services' documentation and have not yet been tested with a real key. See [[Request limit|AI-assistant-online-engine#request-limit]].
- With an OpenRouter key without credit, only one of the free models tested answers. The other free models do not pass the ZDR filter and answer 404. See [[Automatic|AI-assistant-online-engine#automatic]].
- Offline Italian ↔ English translation can be downloaded, but the screen for translating does not exist yet. It will come in a later version. See [[Current status of translation|Translation#current-status]].

## Documents and privacy

- If a fingerprint is added or removed, the vault's documents can no longer be opened. Android invalidates the key, and only the reset remains, which deletes them. See [[Lost key or changed biometrics|Privacy-and-security#lost-key-or-changed-biometrics]].
- With changed biometrics, the assistant's history can no longer be read either, and only deletion remains. Without strong biometrics, and with the Online engine, the history is not saved. See [[Assistant history|Privacy-and-security#assistant-history]].
- The report after a native code crash has no trace. Android's trace contains pieces of the process memory, which may be questions or notes. See [[Report contents|Privacy-and-security#report-contents]].
- Before Android 11 the report does not cover closures caused by low memory and native crashes. The app reads them with `ApplicationExitInfo`, which is available from Android 11. See [[Report contents|Privacy-and-security#report-contents]].

## Updates and devices

- 32-bit devices stay at 0.10.0. The release contains only the arm64-v8a native libraries. See [[Space used|Architecture#space-used]].
- On Android 12 and later, a download retry started from the background downloads without a notification, with the 10-minute limit. Map extraction restarts from scratch every time it is stopped, and from the third attempt without a notification the download stops with an error. See [[Foreground downloads|Architecture#foreground-downloads]].
- When `app-status.json` lacks the APK hash and size, like the files published up to 0.14.0, the App section offers only "Download from GitHub". Without a hash the app cannot verify the downloaded APK. See [[App update|Architecture#app-update]].
- Apps older than 0.8.0 keep the house numbers already downloaded, but do not receive new ones. Only the cells are published, which these versions cannot read. See [[Apps older than 0.8.0|Data-and-packages#apps-older-than-080]].

## Publishing and CI

- GitHub stops a job after 6 hours, and a stopped job delivers nothing. For this reason after 270 minutes the shards hand the remaining regions over to a continuation run, at most four times in a row. See [[6-hour limit|Publishing#6-hour-limit]].
- A GitHub release holds at most 1,000 files. The region packages are therefore spread over 32 releases, plus another 32 for the car-only road network. See [[The 1,000-file limit per release|Data-and-packages#the-1000-file-limit-per-release]].
- The GitHub Actions cache is 10 GB, and GitHub removes entries unused for 7 days. Beyond the limit, useful entries are lost too, and the `llm-smoke` model is downloaded again from Hugging Face. See [[GitHub Actions cache|Publishing#github-actions-cache]].
- With three runs started close together of `publish-regions.yml`, the publication of the middle one is lost. Regions are recovered from the fragments, while guides, world map and house number and public transport indexes are not. See [[Manual runs and concurrency|Publishing#manual-runs-and-concurrency]].
- If another run published between `publish` and `deploy`, the deploy stops with an error and the run must be started again. The `pages` concurrency group does not lock the two jobs as one unit. See [[Manual runs and concurrency|Publishing#manual-runs-and-concurrency]].
- Right after a deploy, the GitHub Pages CDN may serve, for a few minutes, the catalog and signature of different versions. Publishing retries the signature check up to 4 times, 20 seconds apart. See [[Previous catalog and published signatures|Publishing#previous-catalog-and-published-signatures]].
- A change of the signing key requires a new version of the app. Apps with the old public key would reject files signed with the new one. See [[Release order and key change|Publishing#release-order-and-key-change]].
- Two warnings remain in the CI logs that do not depend on the project's code: the one from the detekt plugin (`Configuration.setVisible`) and `sun.misc.Unsafe` from protobuf in the on-device tests. See [[Warnings in CI logs|Publishing#warnings-in-the-ci-logs]].
- The workflow scripts run on Linux and on Windows with Git Bash, not on macOS. See [[Workflow scripts|Publishing#workflow-scripts]].
