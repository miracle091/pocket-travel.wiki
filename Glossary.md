# Glossary

English · [[Italiano|Glossario]]

The technical terms used in the wiki, in alphabetical order. Each entry points to the page where the term is used most. The interface names (country, region, zone, content…) are in the "Terminologia" table of [`docs/STYLE.md`](https://github.com/miracle091/pocket-travel/blob/main/docs/STYLE.md).

## A

**actionlint**: program that checks the YAML files of GitHub Actions workflows and finds syntax and logic errors. See [[Workflow scripts|Publishing#workflow-scripts]].

**adaptive quota**: extra regions that a shard takes when it has finished the day's ones and the time estimate is still within the limit. See [[6-hour limit|Publishing#6-hour-limit]].

**AI Act**: European regulation on artificial intelligence; Article 50(4) requires declaring the texts published by an AI. See [[Machine translation notice|Translation#machine-translation-notice]].

**allowlist**: rule by which only what is in the list is published, here the points of interest with a specific category. See [[Categories: an allowlist|Data-and-packages#categories-an-allowlist]].

**ANR**: (Application Not Responding) app freeze, reported by Android when the main thread does not respond for a few seconds. See [[Report after an unexpected close|Privacy-and-security#report-after-the-app-closes-unexpectedly]].

**artifact**: file that a GitHub Actions job leaves to the run, so that the other jobs of the same run can read it. See [[Publishing|Publishing]].

**asset**: file attached to a GitHub release, which the app can download. See [[Asset cleanup|Publishing#asset-cleanup]].

## B

**baseline profile**: list of the classes and methods used at startup, which Android compiles ahead of time to open the app faster. See [[Baseline profile|Architecture#baseline-profile]].

**bergamot-translator**: C++ library by Mozilla, the engine of Firefox Translations, which translates on the device offline; in the app it is a submodule. See [[Why bergamot-translator|Translation#why-bergamot-translator]].

**BM25**: relevance formula of full-text search, which gives more weight to rare words and does not reward long texts just because they repeat a word. See [[Scoring|AI-assistant-context-search#scoring]].

**BRouter**: offline route calculation engine in Java, included in the app as a submodule, which computes on the downloaded road network. See [[Route calculation|Map#route-calculation]].

**BRouter profile**: `.brf` file that gives each road a cost according to the travel mode, for example it forbids stairs in a wheelchair. See [[Route calculation|Map#route-calculation]].

## C

**CAP**: (Common Alerting Protocol) standard format of alert messages, used by the NOAA tsunami centers and in the Meteoalarm feeds. See [[Worldwide sources|Data-and-packages#worldwide-sources]].

**CDN**: (Content Delivery Network) network of servers that distributes copies of a site, here GitHub Pages and the Hugging Face files. See [[Previous catalog and published signatures|Publishing#previous-catalog-and-published-signatures]].

**ChatML**: format of the turns of a conversation for Qwen models, with the markers `<|im_start|>` and `<|im_end|>`. See [[Prompt identical to the app|AI-assistant-context-search#same-prompt-as-the-app]].

**Compose**: (Jetpack Compose) Android library with which the app's interface is written in Kotlin, in place of XML layouts. See [[Main libraries|Architecture#main-libraries]].

**content description**: text that TalkBack reads in place of an icon without text. See [[TalkBack and semantics|Accessibility-and-voice#talkback-and-semantics]].

**continuation run**: new run of `publish-regions.yml` that the workflow launches by itself for the regions deferred by the shards. See [[6-hour limit|Publishing#6-hour-limit]].

## D

**DPO**: (Direct Preference Optimization) training on pairs of answers to the same question, one preferred and one rejected, so that the model prefers the first. See [[DPO|AI-assistant-models-and-training#dpo]].

## E

**ECCC**: (Environment and Climate Change Canada) Canada's weather service, one of the sources of alerts. See [[National services|Data-and-packages#national-services]].

**EMMA_ID**: code with which Meteoalarm identifies alert areas. See [[Meteoalarm in Europe|Data-and-packages#meteoalarm-in-europe]].

**ETag**: HTTP header that identifies a version of a file. With the ETag of the saved copy, the server answers 304 if the file has not changed, and the file is not downloaded again. See [[Saved copies and ETag|Privacy-and-security#saved-copies-and-etag]].

## F

**FCDO**: (Foreign, Commonwealth & Development Office) British foreign ministry, which publishes travel advice on the GOV.UK Content API. See [[Updated travel advice|Guide-screen#updated-travel-advice]].

**FLAG_SECURE**: option of an Android window that prevents screenshots, screen recordings and the thumbnail in recent apps. See [[No screenshots|Privacy-and-security#no-screenshots]].

**fragment**: piece of the catalog for a single region, saved in the `region-fragments` release as soon as the region is ready. See [[Independent regions|Publishing#independent-regions]].

**FTS**: (Full-Text Search) SQLite index of the words of a text, which allows full-text search sorted by relevance. See [[Full-text search|AI-assistant-context-search#full-text-search]].

## G

**Gated DeltaNet**: type of layer with a fixed-size recurrent memory, which in the Qwen3.5 models partly replaces attention. See [[RAM estimate for each model|AI-assistant-models-and-training#ram-estimate-for-each-model]].

**GBNF**: llama.cpp grammar format, which forces the model to write only text valid according to the grammar. See [[Grammar tried and rejected|AI-assistant#grammar-tried-and-rejected]].

**GDACS**: (Global Disaster Alert and Coordination System) system that reports disasters around the world, one of the sources of alerts. See [[Worldwide sources|Data-and-packages#worldwide-sources]].

**geocoding**: search for the coordinates of a place from its name; the Guide uses Open-Meteo's for cities. See [[City coordinates|Guide-screen#city-coordinates]].

**Geofabrik**: service that publishes OpenStreetMap extracts cut by country or region. See [[Points of interest from Geofabrik extracts|Publishing#points-of-interest-from-geofabrik-extracts]].

**GGUF**: file format of the models run by llama.cpp, with weights usually quantized (for example Q5_K_M). See [[llama.cpp and GGUF|AI-assistant-models-and-training#llamacpp-and-gguf]].

**greedy**: decoding that always picks the most probable token, so the same question always gives the same answer. See [[Greedy in tests, sampling in the app|AI-assistant-models-and-training#greedy-in-tests-sampling-in-the-app]].

**GTFS**: (General Transit Feed Specification) standard format of public transport timetables: stops, lines, trips and calendars. See [[Timetable format|Public-transport#timetable-format]].

**GTFS-RT**: (GTFS Realtime) format of the delays, cancellations and service alerts in progress, published by some agencies next to the GTFS. See [[Real time and alerts|Public-transport#real-time-and-alerts]].

## H

**Hilt**: dependency injection library for Android, which connects the parts of the app without passing objects by hand. See [[Main libraries|Architecture#main-libraries]].

**Holm-Bonferroni**: correction of p-values when several statistical tests are run together, to avoid finding differences by chance. See [[Comparing two models|AI-assistant-models-and-training#comparing-two-models]].

## I

**imatrix**: (importance matrix) statistics of the model's activations on sample texts, which tell quantization which weights to preserve better. See [[LoRA and GGUF conversion|AI-assistant-models-and-training#lora-and-gguf-conversion]].

## J

**JMA**: (Japan Meteorological Agency) Japan's weather service, the only source of Japanese weather alerts. See [[National services|Data-and-packages#national-services]].

## K

**KL divergence**: measure of how much the token probabilities of the quantized model differ from those of the full-precision model. See [[Mixed quantization|AI-assistant-models-and-training#mixed-quantization]].

**KSP**: (Kotlin Symbol Processing) build tool that generates code from annotations, here for Hilt and Room. See [[GitHub Actions cache|Publishing#github-actions-cache]].

**KTO**: (Kahneman-Tversky Optimization) training on single answers labeled as desired or undesired, with no need for pairs. See [[KTO on the model's mistakes|AI-assistant-models-and-training#kto-on-the-models-mistakes]].

## L

**LGPL**: (GNU Lesser General Public License) copyleft license for libraries: whoever distributes an LGPL library compiled into the app must allow it to be replaced. See [[Build|Translation#build]].

**live region**: element that TalkBack rereads on its own when its text changes. See [[Text that changes|Accessibility-and-voice#text-that-changes]].

**Live Update**: Android 16 notification that shows an ongoing activity with a chip in the status bar, here navigation. See [[GPS and background navigation|Map#gps-and-background-navigation]].

**llama.cpp**: C++ library that runs GGUF models on the device's CPU, compiled into the app as a submodule. See [[llama.cpp and GGUF|AI-assistant-models-and-training#llamacpp-and-gguf]].

**lookups**: BRouter table (`lookups.dat`) that translates OpenStreetMap tags into the codes of the road network's segments. See [[Road network, in Data and packages|Data-and-packages#road-network]].

**LoRA**: (Low-Rank Adaptation) training of a few additional weights on top of the base model, which stays fixed. See [[LoRA and GGUF conversion|AI-assistant-models-and-training#lora-and-gguf-conversion]].

## M

**MapLibre**: open source library that draws the vector map on the device and reads PMTiles files directly. See [[Offline map in PMTiles|Map#offline-map-in-pmtiles]].

**MapLibre style**: file that says how to draw each layer of the map: colors, widths, labels, filters. See [[Map style|Map#map-style]].

**Marian**: C++ framework for neural machine translation, on which bergamot-translator is built (the source is marian-dev). See [[Why bergamot-translator|Translation#why-bergamot-translator]].

**MarianMT**: Helsinki-NLP translation models built with Marian (`opus-mt`), used by the pipeline on the CPU. See [[MarianMT|Translation#marianmt]].

**McNemar**: statistical test that compares two models on the same questions, counting only the questions in which one answers correctly and the other does not. See [[Comparing two models|AI-assistant-models-and-training#comparing-two-models]].

**micro-cell**: small piece of a `.rd5` tile, the unit with which `Rd5Merger` merges the road networks of two regions. See [[Joining the segments|Map#joining-the-segments]].

**mmproj**: file that translates an image into a form the text model can read; in the app it is called "photo file". See [[Photo file|AI-assistant-models-and-training#photo-file]].

**Mobility Database**: public archive of GTFS feeds, from which the pipeline downloads most of the networks. See [[Publishing the data|Public-transport#publishing-the-data]].

**Morph-it!**: morphological lexicon of Italian, used to check the register of translations. See [[Translation checks|Translation#translation-checks]].

## N

**NAP**: (National Access Point) national portal of transport data; in the wiki it is the Spanish one, with its terms of use. See [[Where the data comes from|Data-and-packages#where-the-data-comes-from]].

**ngram speculative decoding**: technique that proposes as guesses tokens copied from sequences that already appeared in the text, and the model verifies them all in a single step. See [[Ngram speculative decoding|AI-assistant-models-and-training#ngram-speculative-decoding]].

**Nominatim**: OpenStreetMap's search service by name, used by the pipeline to find the border of countries and subdivisions. See [[Clipping at the country border|Publishing#clipping-at-the-country-border]].

**NUTS3**: level of the European statistical classification of regions that corresponds to provinces; Meteoalarm's French feed uses it instead of EMMA_ID. See [[Meteoalarm in Europe|Data-and-packages#meteoalarm-in-europe]].

**NWS**: (National Weather Service) weather service of the United States, one of the sources of alerts. See [[National services|Data-and-packages#national-services]].

## O

**OpenStreetMap (OSM)**: free map of the world, written by volunteers, the source of the map, the road network, the points of interest and part of the house numbers. See [[Where the data comes from|Data-and-packages#where-the-data-comes-from]].

**OSV**: (Open Source Vulnerabilities) database of known vulnerabilities of open source libraries, consulted by CI at every push. See [[Checked dependencies|Architecture#dependency-checks]].

**Overpass**: OpenStreetMap query API, used when the Geofabrik extracts cannot be used. See [[Geofabrik errors and fallback to Overpass|Publishing#geofabrik-errors-and-fallback-to-overpass]].

**Overture Maps**: foundation that publishes open geographic data merged from several sources, including official address registries. See [[Overture sources|Data-and-packages#overture-sources]].

## P

**PAGER**: USGS system that estimates the impact of an earthquake; a PAGER alert keeps the earthquake among the alerts. See [[Alerts selected on the device|Guide-screen#alert-selection-on-the-device]].

**pattern**: in `transit.db`, sequence of stops common to several trips, saved only once. See [[Content version|Public-transport#content-version]].

**PMTiles**: single-file format that contains all the vector tiles of a map, with an index to read them without a tile server. See [[Offline map in PMTiles|Map#offline-map-in-pmtiles]].

**PSS**: (Proportional Set Size) memory of a process, with shared pages divided among the processes that use them. See [[RAM estimate for each model|AI-assistant-models-and-training#ram-estimate-for-each-model]].

## Q

**QLoRA**: variant of LoRA that trains on top of the base model loaded at 4 bits, with less GPU memory. See [[QLoRA|AI-assistant-models-and-training#qlora]].

## R

**R8**: tool of Android's release build that removes unused code and resources and optimizes classes. See [[R8|Architecture#r8]].

**RAPTOR**: (Round-bAsed Public Transit Optimized Router) algorithm for public transport timetables that works in rounds, one for each number of transfers, and finds the itineraries that arrive earlier with fewer transfers. See [[Calculation with RAPTOR|Public-transport#routing-with-raptor]].

**.rd5**: file format of BRouter's road network, in 5×5 degree tiles with the network already ready for calculation. See [[Road network, in Map|Map#road-network]].

**redirect**: in Wikipedia, an alternative title that leads to the same entry. In HTTP, a server response that points to another address. See [[Where the terms come from|Data-and-packages#where-the-terms-come-from]].

**Room**: Android library for SQLite databases, with queries checked at compile time and migrations between versions. See [[Room|Architecture#room]].

## S

**semantics**: in Compose, the information each element passes to the accessibility services (text, role, state, heading), from which TalkBack reads. See [[TalkBack and semantics|Accessibility-and-voice#talkback-and-semantics]].

**SHA-256 hash**: code of 64 hexadecimal digits computed from the content of a file, which changes if even a single byte changes. See [[app-status.json and model fingerprints|Publishing#app-statusjson-and-model-fingerprints]].

**shard**: group of regions that a job of `publish-regions.yml` generates in parallel with the others. See [[6-hour limit|Publishing#6-hour-limit]].

**shellcheck**: program that checks shell scripts and finds common errors, such as variables without quotes. See [[Workflow scripts|Publishing#workflow-scripts]].

**sitelink**: link that Wikidata keeps between the entries on the same topic in the various Wikimedia sites (Wikipedia, Wikivoyage). See [[City history and climate|Data-and-packages#city-history-and-climate]].

**slug**: name of a page in its address, for example the country name in the FCDO pages of GOV.UK. See [[The check|Guide-screen#the-check]].

**SPARQL**: query language for Wikidata data. See [[In the pipeline|Data-and-packages#in-the-pipeline]].

**SSE**: (Server-Sent Events) HTTP stream of `data: {…}` lines, with which online services send the answer while the model writes it. See [[Streaming|AI-assistant-online-engine#streaming]].

**StrictMode**: Android tool that reports in the log disk reads and writes and network calls on the main thread, and unclosed resources; in the app it is on only in the debug APK. See [[StrictMode in the debug APK|Architecture#strictmode-in-the-debug-apk]].

## T

**TalkBack**: Android's screen reader, which reads aloud the element touched and is controlled with gestures. See [[TalkBack and semantics|Accessibility-and-voice#talkback-and-semantics]].

**transit.db / transit.json**: `transit.db` is the timetable database of a network, derived from its GTFS; `transit.json` is the signed index of the published networks, next to the catalog. See [[Timetable format|Public-transport#timetable-format]] and [[Publishing the data|Public-transport#publishing-the-data]].

**TTS**: (text-to-speech) speech synthesis, the Android engine that turns a text into voice. See [[Voice guidance|Accessibility-and-voice#voice-guidance]].

## U

**USGS**: (U.S. Geological Survey) geological survey of the United States, source of the earthquakes among the alerts. See [[Worldwide sources|Data-and-packages#worldwide-sources]].

## V

**vector tile**: square of the map that contains roads and buildings as shapes and not as images. See [[Offline map in PMTiles|Map#offline-map-in-pmtiles]].

## W

**WAL**: (Write-Ahead Log) SQLite file in which changes are written first, before passing to the database with the checkpoint. See [[Assistant history|Privacy-and-security#assistant-history]].

**WCAG**: (Web Content Accessibility Guidelines) W3C accessibility guidelines; level AA requires a contrast of at least 4.5:1 for text and 3:1 for graphical elements. See [[Contrast and colors|Accessibility-and-voice#contrast-and-colors]].

**Wikidata**: Wikimedia's free database, the source of embassies and consulates and of city coordinates and population. See [[Embassies & consulates from Wikidata|Data-and-packages#embassies--consulates-from-wikidata]].

**wikitext**: source text of wiki pages, with the syntax for headings, links and tables. See [[Cleaning the guide text|Data-and-packages#cleaning-the-guide-text]].

**Wikivoyage**: Wikimedia's free travel guide, from which come the guides of countries and cities. See [[Guides: one package for the whole world|Data-and-packages#guides-one-package-for-the-whole-world]].

**WorkManager**: Android library for background jobs that must finish even if the app is closed, such as downloads. See [[WorkManager|Architecture#workmanager]].

## X

**X-Linked-ETag**: HTTP header with which Hugging Face gives the sha256 hash of a large file without downloading it. See [[At release|Publishing#at-release]].

**xz**: compression format of the packages of guides, points of interest and house numbers. See [[Compression|Data-and-packages#compression]].

## Z

**ZDR**: (Zero Data Retention) providers that do not keep questions; OpenRouter routes the question only to them. See [[OpenRouter and ZDR|AI-assistant-online-engine#openrouter-and-zdr]].

**zstd**: (Zstandard) lossless compression format, used by Firefox for translation models. See [[zstd decompressor|Translation#zstd-decompressor]].
