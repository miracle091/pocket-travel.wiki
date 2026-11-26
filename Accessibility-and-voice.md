# Accessibility and voice

English · [[Italiano|Accessibilita-e-voce]]

This page explains the choices made for people who use the app with TalkBack, with large text or in a wheelchair, and the voice features: voice guidance in the Navigator, vibration when walking, dictated question and reading aloud. The privacy choices for microphone and voices are in [[Privacy and security|Privacy-and-security#microphone]].

## App accessibility

### TalkBack and semantics

TalkBack is Android's screen reader: it reads aloud the element touched and is controlled with gestures. In Compose, what TalkBack reads comes from the semantics, that is, the information each element passes to the accessibility services: text, role, state, heading.

An icon without text has a content description, the text that TalkBack reads in its place. Icons next to a text that already says the same thing have an empty description (`contentDescription = null`), so that TalkBack does not repeat it.

The titles of screens and sections are marked as headings (`semantics { heading() }`). With TalkBack this makes it possible to jump from one section to the next without scrolling through every row.

Some elements are read as a single sentence (`clearAndSetSemantics`). A weather day says day, conditions, high, low and chance of rain. A row of the climate table says the month with its values, and the table header, which is only visual, is skipped. The first-launch indicator says "Step X of Y".

Rows that expand (continents in the list of countries, regions of a country, groups in Storage) say their state, expanded or collapsed (`stateDescription`), and the action of the tap.

In the map filters, the text "Show all" or "Hide all" stays as the description, for TalkBack, of the eye icons. The later departures of a stop ("10:50 +3") are read in full ("10:50, 3 minutes late"), as described in [[Delays in the card|Public-transport#delays-on-the-card]].

### Text that changes

A live region is an element that TalkBack rereads on its own when its text changes. The app uses them where a result appears far from the point touched: model download and import errors, missing road network, the result of a route calculation, the search for other routes.

The assistant's answer is a live region only when it is complete. While the text is being written, TalkBack would reread every update (see [[Partial texts|AI-assistant-models-and-training#partial-text]]).

### Maps hidden from TalkBack

In the planner and in turn-by-turn navigation the map is only visual: the route is also in the text of the turns. The MapLibre View is excluded from TalkBack (`IMPORTANT_FOR_ACCESSIBILITY_NO_HIDE_DESCENDANTS`). With Compose's `clearAndSetSemantics` alone, TalkBack would read it anyway, and first, before the start and destination fields.

### Button size

Material 3 components already have a touch area of at least 48×48 dp. The rows and buttons drawn by the app (alert and weather cards, suggested questions, vaccination links, emergency numbers, source of the climate table) have the same minimum size (`heightIn(min = 48.dp)` or `size(48.dp)`).

### Contrast and colors

WCAG (Web Content Accessibility Guidelines) are the W3C guidelines on content accessibility. Level AA requires a contrast of at least 4.5:1 for normal text and 3:1 for graphical elements.

The app's theme has six color schemes: light and dark, each with standard, medium and high contrast. From Android 14 the app chooses the scheme according to the contrast of the system settings (`UiModeManager.contrast`): high from 0.66, medium from 0.33. The system colors (dynamic color, from Android 12) already follow that setting on their own.

The `core:ui` tests check the app's colors at every build:

- in all six schemes, the color and text pairs above have at least 4.5:1 (`ColorSchemesTest`);
- in the high-contrast schemes, text and surface, and text and background, have at least 7:1;
- the white glyph of the markers has at least 3:1 on every category color (`PoiColorsTest`).

Check of Oct 2, 2026: all the colors of the Navigator and of the badges pass the WCAG AA contrast. The dark blue badge has 6.6:1 on the light background of the map and 5.1:1 on water.

### Dark theme

The app follows the device's theme. The "Dark theme" switch (Settings → Appearance) keeps it always dark, even with the device in light theme. The maps use the dark style when the theme is dark, with the same rule on every screen (the brightness of the theme's surface).

### Large text

Texts use the Material 3 type scale, in `sp`, and grow with Android's font size. The app has no rule of its own for large text.

<img src="https://raw.githubusercontent.com/wiki/miracle091/pocket-travel/images/en-testo-grande.png" width="270" alt="Guide for Monaco with text at 200%: the cards for Emergency numbers and embassies wrap without cutting the text, and the phone, website and email icons stay next to the address" />

Check of Oct 2, 2026: with text at 200% the Navigator (search, planner, route sheet, turn-by-turn navigation) cuts nothing essential. Only long names in Recent end with "…".

## In a wheelchair

The "In a wheelchair" checkbox is chosen at first launch or in Settings → How you travel. It applies to every travel mode, not only walking.

### Map and filters

With the checkbox on:

- the map hides the places that OpenStreetMap marks as not accessible in a wheelchair (tag `wheelchair=no`);
- accessible places have a badge on the marker: filled if accessible, empty if only partly (`wheelchair=limited`);
- the filters include "Accessible places only"; with the toilets category it becomes "accessible toilets";
- accessible parking appears (spaces with `parking_space=disabled` or `capacity:disabled`); without the checkbox they stay hidden like the other single spaces.

The badge is drawn inside the marker's icon. This way, if MapLibre hides an overlapping marker, the badge disappears too.

The choices about accessible places are applied in the query, before choosing the markers to show (see [[Markers|Map#markers]]). For the same reason, accessible parking does not take up cells.

### Stations and stops

In the card of a station (train, metro, bus, ferry), accessibility has two rows, each with its own source:

- "Station", from the OSM tag `wheelchair`;
- "Public transport stop", from the network's GTFS (`wheelchair_boarding`).

GTFS is the format in which transit agencies publish the lines, stops and timetables of public transport. The two sources describe different things and may not match. At Milano Sant'Ambrogio the station is accessible and the network marks the stop as not accessible. The other places have a single row.

The stop row and that of each departure (`wheelchair_accessible` of the trip) appear only with "In a wheelchair", and only if the network provides them. Networks published before the pipeline added these columns do not have them.

### Walking routes in a wheelchair

A BRouter profile (`.brf` file) is the script that gives each road a cost according to the travel mode. Walking with "In a wheelchair", the route uses a dedicated profile, `wheelchair.brf`, derived from the shortest-distance walking one:

- no stairs, except with a wheelchair ramp (`ramp:wheelchair=yes`);
- no roads and nodes with `wheelchair=no`;
- no turnstiles, stiles and kissing gates;
- cobblestones, gravel, damaged surfaces, paths without a compact surface, slopes over 6% and high curbs cost more.

The slope comes from the OSM tag `incline`, not from elevation data.

With "Allow a few steps" stairs are heavily penalized instead of forbidden: a 15 m staircase counts as a 300 m detour. It is the profile variable `allow_steps`, passed to BRouter as `profile:allow_steps=1`.

The OSM data on stairs, curbs and surfaces is incomplete, and the route may still have obstacles. Under the switch the screen reminds users that, with stairs excluded, routes may be incomplete.

With the car-only road network, in a wheelchair the Navigator says so and offers to download the full one (see [[Road network|Map#road-network]]).

## Turn-by-turn navigation

Voice guidance, vibration and TalkBack announcements let you follow navigation without looking at the screen. The rest of navigation is in [[Turn-by-turn navigation|Map#turn-by-turn-navigation]].

### Voice guidance

Voice guidance is turned on in Settings and with the button with the speaker next to "End"; it is on by default. Speech synthesis (TTS, text-to-speech) is the Android engine that turns a text into voice. The system voice installed on the phone says the directions in the app's language, offline, even with the screen off. While it speaks, it lowers the music.

The synthesis engine stays on for the whole navigation, because turning it on at every sentence would cost time. At the end of navigation it shuts down after the sentence in progress, so the arrival is heard even if the navigation closes right away.

For each turn there are at most two sentences:

| Sentence | Example | Walking | Bike | Car |
|---|---|---|---|---|
| Advance notice | "In 200 meters, turn left onto Via Roma" | 50 m | 100 m | about 20 seconds before, at least 150 m |
| Turn | "Turn left" | 10 m | 20 m | about 4 seconds before |

If the next turn is closer than the advance-notice distance, the two are said together ("Turn left, then turn right") and the second has no advance notice of its own. If it is within the turn distance, it does not even have its own sentence.

After a turn, with the next one far away, the voice says "Continue for 2 kilometers". On arrival it says "You have arrived at your destination". Off route it stays silent.

When navigation starts, the installed voices are tried, from the best, by synthesizing a syllable into a file. The first one that speaks is used. Without this test, a voice that Android reports as installed but that does not open would leave the navigation mute: on the emulator this happens with the best English voice.

Navigation uses only installed voices, never online voices. Without an installed voice that speaks in the app's language, a notice appears under the turn. Voices are added in Android's speech synthesis settings.

### Vibration when walking

Vibration when walking (Settings, on by default) lets you follow navigation with the device in hand without looking at it. At a turn it gives:

- one long pulse for left;
- two short ones for right;
- one short one for straight, U-turn and roundabout;
- three short ones on arrival and at every waypoint reached.

The roundabout has the short pulse because its exit is not a side. On a bike and in a car there is no vibration: there it cannot be felt or it distracts.

Vibration uses the audio attributes of navigation. Without them, Android would treat the short pulse as a response to touch and silence it with touch vibrations turned off.

### TalkBack in navigation

The next turn, with the street name, is a heading and a live region: TalkBack reads it when it changes.

The distance to the turn is announced only when a threshold is passed: every 100 m, then 50, 40, 30, 20 and 10 m. Under 10 m "Now" is announced. The thresholds widen with the actual speed (×2 on a bike, ×5 in a car in town, ×10 on a fast road), so that the announcement arrives with a similar lead time in seconds.

The delay cards are announced only when they change state, not every minute.

## Dictated question

The microphone in the assistant's field ("Dictate the question") uses on-device voice recognition (`SpeechRecognizer.createOnDeviceSpeechRecognizer`), from Android 12, with both engines. On-device recognition works without internet, and the audio stays with the system service: the app receives only the text.

The microphone appears only if the phone has an on-device recognizer (`isOnDeviceRecognitionAvailable`). The recognized text is added to the field and sent by hand.

The microphone permission is requested at the first tap. The details of permission, language pack and question length are in [[Dictated question|AI-assistant#dictated-question]]; those about privacy are in [[Microphone|Privacy-and-security#microphone]].

## Reading aloud

"Listen" under each assistant answer reads it with the device's system voice, in the language of the guides, with both engines. The `core:speech` module gives the same speech synthesis to the assistant (`ReadAloud`) and to the Navigator (`NavigationVoice`). The two voices are chosen with the same syllable test.

The "Online voices for Listen" option (Settings) is off at the start. When off, reading uses only installed voices: it works offline and the text stays on the phone. When on, the voice is chosen by the synthesis engine, and an online voice receives the text of the answer.

Before reading, the app removes the marks that the voice would pronounce (asterisks, heading hash signs, list dashes, Markdown links). It puts a period at the end of lines that lack one, so that the voice pauses between the items of a list.

How "Listen" works (interruption, engine limit, missing voices) is in [[Reading aloud|AI-assistant#reading-aloud]]. What an online voice receives is in [[Logs and reading aloud|Privacy-and-security#logs-and-reading-aloud]].

## Known limitations

- No automated test checks the semantics for TalkBack (descriptions, headings, reading order): automated tests check only the contrast of the app's colors.
- The system colors have no contrast check in the tests, because Android decides them.
- The Oct 2, 2026 check with text at 200% covers only the Navigator.
- In the Map tab the markers are drawn by MapLibre: TalkBack does not read them one by one.
- The app has no rule of its own for reducing animations.
- Journeys by public transport do not take the accessibility of stops and individual trips into account.
- The wheelchair route depends on OSM tags on stairs, curbs, surfaces and slopes, which are often missing.
- The dictated question requires Android 12 and an on-device recognizer; below that, the microphone does not appear.
