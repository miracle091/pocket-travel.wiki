# Public transport

English · [[Italiano|Mezzi-pubblici]]

Pocket Travel shows departures from stops, nearby stops and journeys with transfers, even without a connection. The timetables come with the region content and stay on the device. For some networks, when online, the app adds delays, cancellations and service alerts downloaded from the operator's website. This page explains where the data comes from, how the app uses it and what its limits are. The commands to build and test the networks are in the [developer guide](https://github.com/miracle091/pocket-travel/blob/main/docs/GUIDA.md) (Italian, file docs/GUIDA.md) and in the [pipeline README](https://github.com/miracle091/pocket-travel/blob/main/tools/data-pipeline/README.md).

## Timetable data

### Timetable format

The timetables come from the network's GTFS. GTFS (General Transit Feed Specification) is the open format in which operators publish lines, stops and timetables.

Each bus, tram, metro, train and ferry network of the region is a separate package. The operator's GTFS becomes a small database, `transit.db`, with 90 days of timetables. Trips with the same stops at the same intervals are stored only once. Frequency-based trips (`frequencies.txt`, such as the Seville metro) become one trip for each departure, every few minutes from the start to the end of the time band. As a result, the whole of Switzerland takes 45 MB instead of 248 (6.8 MB to download), and London 89 MB instead of 244.

### Networks included

Only networks with an open license confirmed by a text of the operator or its portal are included. If the dataset itself states no license, the open license set by a national law or by the terms of use of the official portal that publishes it applies (as for Croatia, Greece and Belgium), provided they were read and cited. The list comprises:

- Latvia, Milan, Rome and the Swedish national network (all operators);
- in Spain, Renfe suburban, high-speed, long-distance and medium-distance trains, Madrid, Barcelona and Catalonia, Valencia, Seville and, in the Canary Islands, the Fred. Olsen ferries;
- in France, SNCF trains and the networks of Marseille, Nice, Bordeaux, Toulouse, Strasbourg and the Corsican buses;
- the whole of Switzerland, and the buses and trams of the United Kingdom, area by area;
- 30 Italian networks, including Trenord, regional Trenitalia in Tuscany, Liguria and Sardinia, Autolinee Toscane, ACTV in Venice, Naples, Palermo, Genoa and Bologna;
- 60 networks in 25 other countries: most of central and northern Europe, Portugal, Turkey, the United States, Canada, Australia, New Zealand and Japan;
- 15 more networks: Eurostar trains, the buses of the Principality of Monaco, the Corsica Linea ferries (also to Algeria and Tunisia), in Spain Seville (buses), Granada, Palma and Mallorca, Zaragoza, Bilbao and Euskotren, and then Warsaw, Wallonia (TEC), Bogotá and Kuala Lumpur.
- 3 more networks: Croatian trains (HŽ Putnički prijevoz), Brussels (STIB-MIVB) and Flanders (De Lijn), plus Athens (OASA buses and trolleybuses, STASY metro, suburban railway and tram) as soon as the operators publish valid timetables.

The Baleària ferries are left out. Their only source is the Spanish NAP (National Access Point, the national portal of transport data), which has timetables only up to March 2025. The complete list, with the licenses and the excluded networks, is in the file [`transit-feeds.tsv`](https://github.com/miracle091/pocket-travel/blob/main/tools/data-pipeline/transit-feeds.tsv).

### Networks not included

In Content, under "Public transport", one row per reason lists the networks of the region not yet included, even when the network list is closed. There are two reasons:

- "timetables expired": in Italy the Genoa intercity buses, the buses of La Spezia, Imperia and Savona, the Tirrenia, Grimaldi, Corsica Ferries and Moby ferries to Sardinia;
- "license that does not allow reuse of the data": the regional network of Marche.

The list is in the `missing` field of `transit.json`. It combines the networks excluded by hand in the file [`transit-missing.tsv`](https://github.com/miracle091/pocket-travel/blob/main/tools/data-pipeline/transit-missing.tsv) and those that `publish-regions` removes on its own when the timetables expire. The latter are published again when the timetables become valid again.

The networks excluded because of the license (TMB in Barcelona, Île-de-France Mobilités, TCL in Lyon) are declared in a card of the region guide. The same notice is at the top of the guide of Barcelona, Paris and Lyon.

### Timetables no longer updated and replaced networks

An already downloaded network can move to the networks not included. In that case Content and the card of its stops show "Timetables no longer updated" in red, with the name of the network. The timetables stay on the device until they expire, even when the other networks of the region are updated, but no updates arrive.

A network removed entirely from `transit.json` is also removed from the device, at the first update. Usually another network replaces it, as Sverige 2 does for the Swedish regional networks. Without the removal, the departures of the old network would be repeated next to those of the new one.

### Excluded lines

The networks do not have school, on-demand or taxi lines (`route_type` 712, 715 and 1500 to 1599). Lines and agencies excluded by hand are also missing, as are the stops served only by those lines. How the pipeline recognizes these lines is explained in [[Publishing|Publishing#excluded-lines]].

### Choosing networks

Where there are several networks (the United Kingdom has 12, one per area), Content has a checkbox for each. Only the networks that are needed are downloaded. With more than three networks, these are checked by default:

- the networks within 50 km of the last known location of the device, only if the location is in the same country (from Como, the Swiss networks do not count);
- otherwise the nearest network;
- all the networks, if the location is not known.

A row under the checkboxes says which rule was used. The choice is remembered from the first download.

### Regions and stops without timetables

In Content, a region without networks shows "Not available for this country" under "Public transport". A region of a divided country, such as "France - Brittany", shows "for this region". The same applies to the other packages that the catalog does not offer. The card of a stop says when there are no timetables for that stop.

### Content version

`transit.db` stays `format` 2, with three additions. The `trip_stop` table holds all the stops of every trip, one BLOB per pattern (the sequence of stops shared by several trips), for the trip view. The other two are the `trip.full_pattern` column and the `gtfs_route` table.

Every entry of `transit.json` also has `generator`, the content version of `transit.db` (`GENERATOR_VERSION` in `build-transit.sh`, currently 3). With a different version the entry is not reused. The first run of `publish-regions` after the change therefore rebuilds every network.

## Departures and stops

### Departures on a stop card

The card of a stop or station shows the departures of the next three hours, in the time zone of the network. Next to it is the date until which the timetables are valid. Near the source is the day on which the timetables were taken.

<img src="https://raw.githubusercontent.com/wiki/miracle091/pocket-travel/images/en-partenze-fermata.png" width="270" alt="Card of the Princesse Florestine stop in Monaco: the favorites star, the chips of lines 3, 2, 1 and 6 with All lines, and for each line the direction, the time of the next departure, in how many minutes it leaves, the later departures and the button to walk to the stop" />

### One row per line

Each row is a line with its vehicle type and direction, with the next departure and the two after it ("Then at …"), with no limit on rows. The first 10 departures would not be enough. At the Riga bus station (291 departures in three hours) they cover a few minutes of trams and city buses, and the coaches to Liepāja, Ventspils or Rēzekne would not appear.

The card scrolls down to the sources and to "Directions". The assistant's context stays at 10 departures at most, with at most 3 per line and direction.

Lines with the extended GTFS types (100 and above) have their own vehicle type (ferry, suburban train, metro) instead of "other". An invalid line color in the GTFS does not produce a random color.

### Large stations

The GTFS stop can be far from the OSM point of the station: Riga Central 228 m, Rome Termini 156 m. In a station, bus station or port, one more rule therefore applies. A network without stops within 150 meters gives the departures of its nearest stop within 400 meters served by the station's vehicle type: trains or metro, buses, ferries. The vehicle type prevents a railway station from taking the tram or bus of another network.

### Expired networks

With several networks on the same stop, when the timetables of one expire the board says which network has expired, with "Update". The departures of the other networks stay.

In the first three days after the expiry, the departures of the expired network stay as well. They are estimated from the same day of the previous week and marked as "estimated time". The assistant receives the same information in the departures context.

### Trip

Tapping a departure row opens its trip: all the stops in order, from the first to the last, with the scheduled time. With real time, the delay, how early it is or "canceled" also appear. The stop of the card is highlighted ("This stop"). Intermediate stops can have "Pickup only" or "Drop-off only". The "Later departures:" are buttons, and each opens its own trip.

The stops come from the `trip_stop` table of `transit.db`. A network downloaded without this table does not open the trip until it is updated. If the trip is not found, the card says "Trip not found: the timetable has changed".

### Walk to the stop

In the trip, the **Walk to the stop** button opens the Navigator on foot to the stop of the card. Above the route time appear the line, the direction and the departure time. That time becomes the arrival time.

The trip carries with it the later departures of the same line and direction from the board, without the canceled ones. They are counted from the phone time at which the board was read, plus the minutes still to go (with the delay, if there is real time).

When a departure can no longer be reached on foot, the arrival time moves to the first later one that can be caught in time. This happens in the route just calculated and then at every location update during navigation. The voice says so ("You won't make the 14:05 departure: the next one leaves at 14:15"). If no departure can be caught, the last choice stays and the Navigator shows the delay.

The "walking" icon at the bottom of every departure on the board does the same without opening the trip. It therefore also works in networks without the stops of the trips. The line and the later departures are saved while navigation is active and come back when navigation resumes after the process was closed. The Navigator is described in the page [[Map|Map#navigator]].

### Update and Download

"Update" and "Download" show the download in progress until the queued work ends. If the catalog has the same version as the installed timetables, nothing is downloaded, and the card says "No newer timetables available". If the catalog cannot be read or the download fails, the card shows an error.

### Nearby stops

With the timetables of the country installed, the **Nearby stops** button at the bottom center of the map opens the list of stops and stations within 500 meters. The button is in the center, like "Show the list" on the country map. At the bottom left it would cover the MapLibre logo and attribution.

<img src="https://raw.githubusercontent.com/wiki/miracle091/pocket-travel/images/en-fermate-vicine.png" width="270" alt="Map of Monaco with the Nearby stops list, near the center of the map: for each stop the distance, the bus lines with their direction and in how many minutes they leave" />

- The list starts from the location of the phone, if it has one from the last 5 minutes inside the map of the country, otherwise from the center of the map. Under the title appears "Near you" or "Near the center of the map".
- The platforms of a GTFS station (`parent`) are a single entry, with the name and location of the station. Different networks with the same name within 100 meters are also a single entry.
- Each entry has the distance, the vehicle types of the lines that pass there (even without departures in the three hours) and the next two departures, from the timetable only. Real time is in the card of the stop.
- With several vehicle types among the entries, one chip per vehicle type appears, plus "All".
- The list is read again every minute while it is open and closes when the tab is changed. Rotating the screen keeps it open.
- Tapping an entry opens the card of the stop, with the departures searched around the location of the entry.

For each network the list makes three queries: the stops in the bounding box of the radius, their vehicle types, the departures of all the stops found. The rules of the card apply: three-hour window, days after the expiry, real time. Networks expired for more than three days give no entries.

### Favorite lines and stops

In the card of a public transport stop, with several lines one chip per line appears, plus "All lines". A line that disappears after an update goes back to "All lines".

The star adds the stop to the favorites, saved per country in the preferences (`PreferencesFavoriteStopsRepository`, name and coordinates). The favorites are at the top of the list even beyond the 500 meters. The app looks for them within 150 meters of their coordinates and recalculates the distance from the starting point. A stop is the same favorite if it has the same name, ignoring case, within 150 meters.

### Stop accessibility

The card of a station has two rows about accessibility. "Station" comes from the OSM tag `wheelchair`, "Public transport stop" from the network's GTFS (`wheelchair_boarding`). The two rows are explained in [[Stations and stops|Accessibility-and-voice#stations-and-stops]].

## Real time and alerts

### Real-time feeds in the catalog

Some networks have a GTFS-RT feed from the operator. GTFS-RT (GTFS Realtime) is the format of ongoing delays and cancellations; the TripUpdates feed is the file with the state of the trips at that moment. The app uses it for networks with a feed that needs no key and has an open license: 16 networks, including Renfe Cercanías, SNCF, Autolinee Toscane, Nice, Berlin and Brandenburg, Boston and South Tyrol.

These are the networks with the `url_rt` column of `transit-feeds.tsv`, filled in only with the real-time license read on the operator's page. These networks keep the original GTFS `trip_id` and `stop_id` in `transit.db` (tables `gtfs_trip` and `gtfs_stop`). They cost from a few KB to about half an MB more, compressed. In `transit.json` their entry has `realtimeUrl` and `realtimeSizeBytes`, the size of one download measured by the pipeline.

The optional `url_sa` column indicates the GTFS-RT Alerts feed, that is, the service alerts. The entry then has `alertsUrl` and `alertsSizeBytes`, and the network keeps the same ids.

### Delays on the card

When online, the delay ("+3 min"), how early it is ("2 min early") or "Canceled" appear next to the time. "On time" is not shown. Under the departures are "Real time, updated at …" and the **Refresh delays** button.

The later departures ("Then at …") show the scheduled time, like the first one, with "+3", "−2" or "canceled" next to it. TalkBack reads it in full ("10:50, 3 minutes late"). A delayed trip that left up to an hour earlier according to the timetable stays among the departures.

### Reading the feed

The app downloads the feed directly from the operator's website (`TransitRealtimeClient`), without a project server and without a disk cache. It reads it with a minimal protobuf decoder (`GtfsRealtimeDecoder`). It matches it to the trips with the GTFS `trip_id` and `stop_id`, which the pipeline keeps for these networks.

A feed is valid for 10 minutes. If its internal time (`header.timestamp`) is older than the download, the 10 minutes are counted from that time, and "updated at" shows that time. This way an operator that has stalled and serves an old feed is not taken for real time.

Two networks have feeds different from the others:

- the Helsinki feed (HSL) has no `trip_id`: trips are matched by line, direction, date and departure time (`aggancio_rt` = `linea_ora`, with `tripKeys` in the catalog entry and `direction_id` and `start_time` in `gtfs_trip`);
- the Adelaide Metro one responds in base64-encoded protobuf, which the app decodes.

### When the feed is downloaded again

The feed is downloaded again by itself only with the card open, never in the background:

- the wait is one minute for every half MB of the last download, between 1 and 7 minutes (Berlin, 2.25 MB compressed: every 4 and a half minutes);
- on a metered connection the wait doubles, and feeds over 1 MB are downloaded only with "Refresh delays";
- only the feeds of networks with a departure in the next hour are downloaded on their own;
- after a quarter of an hour with the card open and no taps, automatic updating is **paused** until a card is next opened or "Refresh delays" is tapped.

Conditional requests (ETag) do not help, because the feeds change every 15–30 seconds.

### When delays are unavailable

Without a connection, or if the feed does not arrive, the departures are those of the timetable. Below, a row says why the delays are missing (`classifyRealtimeFailure`):

- offline;
- "the operator's service is not responding": HTTP error response, unreadable feed or failed connection;
- only after a connection error, Data Saver on a metered connection or Battery Saver, with a button to the settings screen.

The "modified" notes of the attribution follow the language of the app.

### Service alerts

For networks with a GTFS-RT Alerts feed (`alertsUrl` in the catalog entry), the "N service alerts" banner appears above the departures. The banner is collapsed at first and shows the number and the title of the first alert. A tap opens the title, text and link of each alert.

The feed is downloaded with the rules of the delays (`TransitRealtimeLoader`): only when online, with the limits of the metered connection, paused after a quarter of an hour, never in the background.

The text is in the language of the app, otherwise in English, otherwise in that of the feed. Texts in HTML (Toulouse, Calgary) are shown as plain text.

The alerts shown are the ongoing ones that concern the stops of the card, the lines that pass there or the listed trips. An alert for the whole network applies everywhere.

There are 13 networks with alerts (licenses read on Nov 11, 2026): Renfe Cercanías, SNCF, Bordeaux TBM, Toulouse Tisséo, BART, Boston MBTA, Sofia, Calgary, Autolinee Toscane, South Tyrol, Eurostar, Helsinki HSL and Adelaide Metro. Rome RSM, Metro Bilbao, Carris Metropolitana and Prague PID are excluded, because the real-time license is unclear. Marseille RTM is excluded because it has no official GTFS-RT.

### Feed privacy

The feed addresses come from `transit.json`, which is signed, and are HTTPS only. The operator sees the IP address of the device, as for any web page. The details are in [[Privacy and security|Privacy-and-security#public-transport-feeds]].

## Journeys by public transport

### Routing with RAPTOR

The "By public transport" mode of the route preview calculates itineraries with RAPTOR (Round-bAsed Public Transit Optimized Router, `core:transit-routing`). RAPTOR is an algorithm for public transport timetables: it proceeds by number of transfers and finds the itineraries that arrive earlier with fewer transfers. The app calculates on the network of the region with the stop nearest to the start (`TransitRepository.journeys`).

The itineraries go from the one with the fewest transfers to the fastest, each with times, duration, lines and legs.

### Routing parameters

- From `transit.db`, the trips from one hour before to three hours after are read, including those that left the day before and are still traveling after midnight.
- Valid stops are within 800 m of the start and the arrival.
- Walking transfers are allowed within 300 m or in the same station, at 4.5 km/h over a distance 1.3 times the straight line.
- At the arrival, walking from the alighting stop to another stop within 300 m is also allowed.
- Each transfer costs one extra minute, and there are at most three transfers.

### Why a pure Kotlin module

`core:transit-routing` does not depend on Android. The app uses it with the same code, where `core:data` reads `transit.db`, and so does the pipeline, which tests it on a real feed. Its tests run on the JVM in CI.

The walking legs of the search are estimated from the straight line times 1.3, without calculating them with the road network. The GTFS does not give walking transfers, because the pipeline does not read `transfers.txt`. The transfers are therefore derived from the coordinates of the stops and from the common station (`parent`).

### One network at a time

Each network has its own `transit.db`, with stop ids valid only inside that network. For this reason an itinerary uses a single network. Joining several networks requires ids that are unique per network and stop, and walking transfers between stops of different networks.

## Publishing the data

A job of the `publish-regions` workflow publishes the timetables of about 160 networks. It downloads each feed from the copy of the Mobility Database (the public archive of GTFS feeds) or from the operator's website, converts it to `transit.db` and writes the `transit.json` index next to the catalog. A network is rebuilt only if the feed has changed or after 7 days; download limits, excluded lines, expired timetables and validation are described in [[Publishing|Publishing#public-transport]].

## Limitations

- The timetables cover 90 days; a network with no trips in the next 90 days is not published.
- Only networks with a confirmed open license are included: TMB in Barcelona, Île-de-France Mobilités, TCL in Lyon and the network of Marche stay out (see [Networks not included](#networks-not-included)).
- Real time is available only on 16 networks, service alerts in 13, and only when online and with the card open (see [Real time and alerts](#real-time-and-alerts)).
- In the first three days after the expiry, the timetables are estimated from the previous week; afterwards, the expired network gives no departures (see [Expired networks](#expired-networks)).
- A network downloaded without the `trip_stop` table does not open the trip and gives no itineraries until it is updated (see [Trip](#trip)).
- Itineraries do not use waypoints, are not drawn on the map and have no turn-by-turn navigation.
- An itinerary uses a single network (see [One network at a time](#one-network-at-a-time)).
- Itineraries have at most three transfers, and the walking legs are estimated from the straight line (see [Routing parameters](#routing-parameters)).
- A trip that left more than 4 hours before the start of the search window is not read: the longest trips, which are rare, do not enter the itineraries.
- The timetables are to the minute, and the pipeline does not read `shapes.txt`.
