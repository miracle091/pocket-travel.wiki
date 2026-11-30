# Assistant context search

English · [[Italiano|Assistente-IA-ricerca-del-contesto]]

This page explains how the assistant chooses the guide sections to give to the model; the overview is in [[AI assistant|AI-assistant]].

## Full-text search

The assistant searches the country guide, the guides of its cities and the personal notes. The search is full-text (SQLite FTS, an index of the words in the text), ranked by relevance. It uses neither vectors nor a server. The code is in `TravelAssistant` and `FtsRanking`.

The context of the on-device model gets up to 3 sections, plus a note if relevant. A note is relevant when it has at least one content word in common with the question: "come", "dove", "per" and similar words are not enough. The on-device context limit is 2,000 characters. The Online engine receives more sections (see [[Online engine|AI-assistant-online-engine]]).

### Scoring

The score is BM25, a relevance formula that gives more weight to rare words and does not reward long texts just because they repeat a word. The statistics are summed over the country guide and the guides of the cities. The section title counts three times. The region name does not enter the search, because it would appear everywhere.

If the question names an installed city, the search covers only its sections; otherwise the country guide comes first. Long sections do not win just because they repeat the words of the question.

History and Climate come from Wikipedia, which is cited as the source. They weigh little if the question is not about history or climate. The other Wikipedia sections of the guides (cuisine, traditions, media, telecommunications) weigh the same as those from Wikivoyage. When a section is too long for the context, the paragraphs that contain the words of the question go in, not only its beginning.

The search runs on the compute dispatcher (`@DefaultDispatcher`), off the main thread.

### Question words

The query takes the words of the question that have at least 4 letters. The region name and the question and function words ("quali", "della", "posso", "what", "which": `questionStopwords`) are left out: they appear in almost every section and do not say what the question is about. "Cosa", "dove" and "come" stay, because they are in the titles ("Cosa vedere", "Dove mangiare").

The index has no stems. Words of at least 5 letters are searched by prefix: "mangia" becomes `mangi*` and finds "Dove mangiare". From 8-letter words on, the prefix is 6 letters long: "passaporto" becomes `passap*`, not `passa*`, which would find "passare".

### Short expressions

Words under 4 letters do not enter the query. The exceptions are "jet lag", "wi fi", "tip", "sim", "atm", "first aid" and "pronto soccorso", which are searched as a phrase (`shortQueryTerms`).

### Cutting at a whole sentence

When a section or the whole context does not fit the limit, the text stops at the last whole sentence, or at the last line if more than half remains. Otherwise it stops at the last space (`truncateContext`, `cut_at_sentence` in `eval_retrieval.py`). A cut in the middle of a word makes the model repeat the broken sentence: this happened with the 4B ("…sono bassi; i").

## Word lists

### Topics and titles

A word in the question, in Italian or English, can point to a guide topic ("pernottare", "souvenir", "Where to stay", "umbrella"). In that case the query also searches the words of the titles of that topic's sections, in the language of the guide ("Dove alloggiare", "Sleep", "Clima"). The stems of the paragraphs stay those of the question.

The lists also recognize expressions ("periodo migliore", "best time"). When the question gives a category, the query does not fall back on the city name: "Where to eat in Collesano?" searches "eat" and "drink", not "Collesano".

### One file for the app and the scripts

The lists (stems, title words, stopwords, forecasts, history and climate words) are in a single file, `feature/ai/src/main/resources/pockettravel/word_lists.txt`, with a comment for each group. The app (`WordLists.kt`) and the Python scripts (`word_lists.py`) read it: `eval_retrieval.py --word-lists` and the dataset generators. This way the measurement and the dataset use the same lists as the app.

### Whole words and long stems

An entry ending in `=` counts only as a whole word ("perso=", "card=", "past=", "euro="). Some stems are longer ("truffa", "restaurant", "salute"). This way "persone", "Cardiff", "pasta", "Europa" and "Campobasso" do not indicate a category.

Other cases:

- "Centro storico" and "in anticipo" do not make a history question.
- "Dolci" and "costa" count only as whole words (Dolceacqua, the coast).
- "Meteo" counts only as a whole word, because the Meteora monasteries ("Meteore") are not a climate question.
- "Night" and "around" count only in expressions ("spend the night", "get around"): "Is it dangerous to walk around at night?" is about Safety, not Where to stay and Transport.

The lists also cover taxis, trattorias and osterias, sweets, castles, palaces and churches, souvenirs and gifts, cost of living, tap water and the peoples who have lived in a city ("Ci sono taxi a X?", "C'è una trattoria tipica a X?", "How old is X?"). Questions about distances ("Quanto dista X da Y?", "How far is X?") lead to Get in and Transport.

### Synonyms from WordNet

After the hand-written stems, each group has the synonyms taken from WordNet (Open English WordNet and the Italian MultiWordNet). A synonym stays only if in the guides it appears almost always in the sections of that category (parking, farm stays, battles, diseases, sun, wind). `build_word_lists.py` proposes the candidate stems from the guides.

On the control questions the synonyms let the search find the right section for 71 more questions out of 673 in Italian and 32 more out of 731 in English. No question is lost in any test set.

### Requests for advice, emergencies and periods

Besides the categories, the lists have three groups of requests:

- With "Natale", "Capodanno", "Pasqua", "Ferragosto", "Christmas", "Easter" or "che tempo" the question asks about the climate at that time of year, and the query also searches "Clima" or "Climate" (`PERIODI`). "Natal", a city in Brazil, does not count.
- With "combattere", "evitare", "deal with" the query also searches the titles of the practical parts ("Prepararsi", "Recupero", "Prevenzione", "Prepare", "Recover").
- With "perdo", "rubato", "lose", "stolen" the query also searches "In caso di emergenza" and "What if I lose it".

### Topic chosen by the model

Sometimes no word in the question indicates a topic ("Ci sono voli interni?", "Dove trovo un B&B a Zara?", "Are there domestic flights?"). With the on-device engine the model then chooses the topic (`ModelQuestionCategory.kt`), and the search uses it as if a word indicated it.

On the test questions with new words, that is, words not in the lists, the right section enters the context more often:

| Questions | Italian | English |
|---|---|---|
| practical, about cities | from 75% to 84% | from 63% to 75% |
| history and climate | from 63% to 93% | from 71% to 99% |

### Control set

The measurement has a control set (`--questions control`), with questions written after the lists and never used to build them. The lists are corrected on the errors of the other sets, and a correction is accepted only if the control does not get worse. For example, removing "come", "cosa" and "dove" from the query helped the general questions but made the control lose 12 points.

When a control set has been used to correct the lists, it becomes a development set (`--questions dev`, then `dev2`). Before the next corrections a new one is written. Words from the control questions do not enter the corrections, not even as synonyms.

### Effect of the lists

On control questions written after the lists, the right section enters the context much more often than without lists:

| Questions | Italian | English |
|---|---|---|
| practical, about cities | from 71% to 97% | from 58% to 90% |
| about the country | from 57% to 69% | from 66% to 80% |
| general (general guide page) | from 72% to 67% | from 77% to 66% |

The general questions find the general guide page a little less often, because the region's sections have higher scores. The starting values for the general questions (72% and 77%) are those measured with the general guide pages and without lists (see "General guide").

This measurement is different from the one for the topic chosen by the model: here the search is compared with and without lists, there the search with the lists, with and without the model's choice.

## Cities and countries

### Named city

The name of the named city is removed from the query. The candidate sections are already only its own, and the name, rare in the table, would weigh more than the question. Its sections come before those of the country. If none of its sections contains the words of the question, the search runs again with the name.

A question about the distance between two cities ("quanto dista Siena da Firenze?") searches the guides of both (`namedCities`). A name contained in a longer one already found does not count ("Porto" in "Porto Santo").

### City names that are common words

The name of a one-word city counts only with a capital initial or after a preposition of place ("a Forlì", "to Porto"). This way "mobile data", "a nice beach" or "mi sento male" do not send the search to Mobile, Nice or Male.

### Cities with an article

In Italian, a name that begins with the article (La Valletta, L'Aquila, La Spezia) also counts without it, after a contracted preposition: "Storia della Valletta?", "Musei dell'Aquila". `eval_retrieval.py` does the same.

### Named country

A question can name another country without naming a city ("Serve il visto per il Giappone?" with Italy open, "Is it safe in Greece?"). In that case it searches the guides of that country, in place of the open region and its cities. The guides of all countries are already on the device. Vaccinations and emergency numbers also follow the named country. The "Always verify with the official source" link leads to the page of the named country.

The names in Italian and English come from the JDK, as in the country list. A table adds the common names that the JDK does not give or gives in a little-used form ("Olanda", "Inghilterra", "USA", "Hong Kong", "Palestina", "Turkey", "Czech Republic": `countryAliases`). The names are recognized with the same rules as for cities, and the name is removed from the query.

In follow-ups ("E in Giappone?" after "Cosa si mangia a Roma?") the country takes the place of the city or country of the previous question, like a new city.

With `eval_retrieval.py --questions other-country` the right section reaches the context in 93% of the questions in Italian and 94% in English. Without this rule it never got there.

### Countries divided into several regions

A divided country (United States, France, Canada, China, Russia) searches all its regions. `guides.db` does not say which country a region belongs to, and offline the catalog is not there. For this reason the ISO code → regions table is in the app (`CountryGuides.kt`), and `CountryGuidesTest` compares it with `regions.sh`.

A region named in the question ("Bretagna", "New Mexico") makes the search cover only that region. If a name can also indicate a place in the open country ("Georgia" with Florida open, "Monaco" with Germany open), the search stays in the open region.

The region names are not common words. Russia's regions are named after the country ("Russia centrale", "Estremo Oriente russo"), so "Dove parcheggiare in centro?" does not search the guide of central Russia.

### Local terms

A question can name a local term of the open region, or of the named country, as whole words and ignoring accents and capitals: «Cos'è il cebiche?» finds ceviche through its redirect. In that case the context receives at the top the introduction of the term's Wikipedia entry, cited as «Source: Wikipedia, article Ceviche».

With several terms in the question, the one with the longest name goes in («ají de gallina» before «ají»). At equal length, the name of a term wins over a redirect of another: «Ruisleipä» before «Finnish rye bread», which has Ruisleipä among its redirects.

The number of sections does not change: with the context already full, the term takes the place of the last section found by the search (`namedTerm` in `TravelAssistant.kt`, `named_term` in `eval_retrieval.py`). The terms are in the `guide_terms` table (see [[Data and packages|Data-and-packages]]). Guides published before the table do not have them.

In the text of the answer, the terms named in the sections cited as sources are underlined at the first occurrence (`citedTerms`), on the device and online. Tapping one opens the same sheet as the Guide. Answers reopened from the history do not have the terms underlined, because the terms are not saved with the answer.

## General guide

### Which questions

Some questions are general: jet lag, altitude sickness, insurance, lost passport, visas, pickpockets, scams, cash and cards, phone abroad and, in English, tipping. For these the search also covers the thematic pages of Wikivoyage. The pages are in `guides.db` as the general guide `_general`, in rows of `guide_sections` with the existing categories. The list of pages is `GENERAL_GUIDE_PAGES` in `build-guides.sh`. The region guide does not show these pages.

The introduction of a general guide page opens its first subsection. As a section on its own it won by brevity.

### When it enters the context

The best section of the general guide goes at the top of the context, as an additional section, in two cases:

- its score exceeds the best section of the region (with the Italian guides) or is more than twice its score (with the English guides, `GENERAL_GUIDE_FIRST_RATIO`), and the question does not name a city;
- the region finds no section: then it enters alone.

With "all'estero", "in viaggio", "abroad" or "travelling" (`isGeneralTravelQuestion`) the page goes to the top as soon as it exceeds the best of the region. In the other cases it does not enter.

The general guide never enters at the bottom as filler. A weak general page takes the model off topic: on "Quali piatti tipici devo assaggiare a San Marino?" the Health page, found for "mangia", made the model answer with a sentence about hygiene. The additional section does not take the place of any of the region's sections. It does not make "Always verify with the official source" appear, which concerns the country.

### Space and order

When other sections follow the page, the first general guide page takes at most 70% of the characters of the context (`GENERAL_GUIDE_SHARE`, in both engines). The paragraphs with the most words of the question go in. The 70% is counted over the whole space of the sections (2,000 characters on the device, 8,000 online, minus the note), even if forecasts, alerts, distance, vaccinations, emergency numbers, points of interest or public transport come before. The sections before the page stay whole. Without the cap, a long page would fill all the remaining space by itself, and the country section found by the search would stay out.

Once the paragraphs are chosen, the first general guide page goes right after the first country or city section found by the search. The other general guide pages go after the search sections. The sections calculated by the app stay at the top (`withGeneralGuideAfterFirstSection`, also in `eval_retrieval.py`).

This reordering changes only the order, not the text: at the top, the long page makes the model answer with it alone. With the 2B model, at equal refusals, in the control questions in Italian the country section is used in 16 answers out of 33 instead of 9. For "Dove posso fare escursioni in montagna?" with Corsica open, the answer starts from the island section in 6 cases out of 10 instead of 2.

### Measurement

With the general guide pages, and without the word lists, the general questions find the right page in 72% of cases in Italian and 77% in English. The other sets lose no more than one point. With the word lists the values drop to 67% and 66% (see "Effect of the lists").

## Climate, distances and data calculated by the app

### Climate first

In a question only about climate, period or forecast (groups `CLIMA`, `PERIODI`, `METEO`, no other) the Climate section found goes at the top of the context (`climateFirst`, also in `eval_retrieval.py`). Third, after a long section like "Do", it would stay out of the 2,000 characters. With other groups the section stays where it is: at the top it would take first place from the expected section in some English questions, without changing how many sections enter the context.

### Climate of the capital

A climate question may not name a city, and the climate may be missing among the sections found. In that case the Climate section of the region's capital goes at the top, even when it has fewer inhabitants than other cities. If the capital is missing, that of the city with the most inhabitants goes at the top (`withClimateFirst`, `CityRepository.capitalFor`, the same city as the forecasts). This serves the countries whose guide has neither "Clima" nor "Quando andare", like Malta for "Quando conviene andare a Malta?".

"Conviene" does not enter the query: in "conviene acquistare il giornaliero" it would make "Come spostarsi" win.

### Distance between two cities

A question can name two cities of the region and ask for the distance ("quanto dista", "è distante", "quanti km", "how far") or the travel time ("quanto ci vuole", "quanto tempo serve per andare", "how long does it take"). In that case the context opens with the distance calculated on the device:

- in a straight line, from the coordinates of the cities (Wikidata, in `cities.db`);
- with the region's road network downloaded, also the length and time of the route by car, calculated by BRouter as in the Navigator.

An example: "Turin and Milan are 126 km apart in a straight line. By car the route is 142 km, about 1 h 35 min.". The route calculation takes at most 30 seconds. After that, or if BRouter finds no route, only the straight-line distance remains, with "By road the distance is longer.".

For the travel time alone without a car route, the block is not there. How long to stay in a place ("quanto tempo serve per visitare") does not count as travel.

The guides give km only for some pairs, often not between the big cities. Without coordinates (cities published before the pipeline added them) the answer stays that of the guide, or the refusal. The Wikidata coordinates are sometimes rounded to the arcminute. BRouter then snaps the point to a road that the car cannot connect to the rest (in Balzers, Liechtenstein), and the assistant gives only the straight-line distance.

`feature:ai` does not see `feature:map`. The route goes through the `CarRouteCalculator` interface of `core:data`, implemented in `feature:map` with BRouter. BRouter calculates one route at a time. A caller waiting for its turn stops waiting when it is canceled, so the maximum time also holds while the Navigator is calculating.

### Vaccines

When the question is about vaccines, the context contains the result of the vaccination calculation. With Hajj or Umrah the trip is calculated with that purpose, because the meningococcal vaccine is mandatory. The summary uses the wording of the Vaccinations screen ("In the app's data", the country name in parentheses, "WHO"). The training dataset takes the summary from the app itself (`VaccinationSummaryExport`), with the same text.

### "Nearby" and public transport

For questions about what is nearby or about public transport, the context also has the points of interest and the next departures around the last recent location. "La farmacia più vicina a Roma" or "nearest pharmacy to the station" are **not** "near me": they do not add the points around the user's location. "Vicino a me" and "near me" add them.

## Emergencies, alerts and forecasts

### Emergency numbers in the context

When the question is about an emergency (`isEmergencyQuestion`), the context opens with the emergency numbers of the region, cited as "emergency numbers (Travel.gc.ca, Wikipedia, Wikidata, gov.uk)".

### Emergency card

A question can be about a danger to life ("non respira", "incosciente", "infarto", "not breathing", "car accident": `isLifeThreatening` in `EmergencyCardWords.kt`, whole words in Italian and English). In that case the "Emergency? Call now" card appears immediately, with the emergency numbers of the region's country and a button to call them. The card arrives before the search and the model, without waiting for the alerts. It holds with both engines and offline. The model is not queried: only the card appears, with no answer. While a question is in progress, another cannot be started.

A question about a catastrophe or a weather alert ("terremoto", "alluvione", "allerta meteo", "hurricane", "wildfire": `isDisasterQuestion`) shows the "Active alerts" card of the guide, with the region's alerts (`EmergencyCardProvider`, `AlertsRepository`). The card appears only if there are alerts. It appears alone, or under the numbers if the question is also about a danger to life.

### Alerts in the context

For the same catastrophe questions the context also receives the block "Active alerts in this region (<sources>, updated at <time>):". The block has one alert per line (title in the app's language, area, level, end of validity) and at the bottom the sentence that they are not official information (`AlertsSections`).

If the question names the area of some alert ("in Puglia"), the block lists only those and counts the others ("and 3 more elsewhere in the region"): a list of different areas confuses small models. Otherwise it lists the first 6, from the most severe. With no active alerts the block says so, so the model does not invent any. If no source has ever answered, the block is missing.

The alerts come from the same cache as the card, with the same 15-second limit as the forecasts. The block holds for both engines. With the online models it comes before the question, and the sources ("Source: alerts from GDACS, USGS, Meteoalarm") appear among the citations.

### Weather forecasts

Forecast questions ("Che tempo fa domani?", "Pioverà sabato?") are the `METEO` group of the word lists, different from climate. They receive in the context the block "Forecast for <city> (Open-Meteo, updated at <time>):", with one day per line: "today", "tomorrow", "day after tomorrow" followed by weekday and date, then weekday and date (`ForecastSections`).

The forecast city (`forecastCity`) is, in this order:

1. the named one;
2. the one nearest to the last known location, if it is in the region and within 50 km;
3. that of the last city guide opened in the region (`LastOpenedCityGuide`, in memory only);
4. the region's capital;
5. that of the previous question.

The second and the third hold only with the on-device engine or with the **Send personal data to the service** switch on, because with the online models the city name would reach the service.

The forecasts are those of the weather card of the guide, with the same cache and the same limit of one request every 10 minutes per place. Offline, the last forecast that is still valid is used.

### Offline forecasts

Without even a valid forecast, the block says the forecasts are missing and gives the city's monthly averages from the Wikipedia climate table (`offlineWeatherSection`, "Average for October in Rome (Wikipedia): high 22 °C, ..."), cited as "Wikipedia, climate table". Without the table the sentence remains, and the Climate section found by the search does the rest. In this case there is no weather card under the answer.

### Weather card under the answer

With forecasts, the same weather card of the guide appears under the answer (`WeatherCard` in `core/ui`), so the numbers do not depend on the model's text. When the forecasts of the answer are more than 10 minutes old, "Refresh the forecast" appears. The button asks the question again, and the new answer takes the place of the old one, also in the history (`ConversationRepository.replaceLast`). With the online models the block comes before the question, Open-Meteo appears among the citations and the empty screen says so.

## Sources

### Cited sources

Only the sources of the sections that actually entered the context are cited. If space runs out, the last sections stay out and are not cited.

### From the source to the guide

A source of a section of the region guide can be tapped and opens the Guide tab on that section, of the country or the city. The sentences used by the answer are highlighted.

In the history the sources are text. `GuideCitationResolver` rebuilds the sources of the installed sections with the same functions that write them (`GuideSection.citation`, `CitySection.citation`, in Italian and English) and looks for the one that matches. Of the cities it reads only those named by the source.

The sentences are found without a model (`answerHighlights`): first the whole answer, then its sentences from the longest, ignoring capitals, accents, spaces, apostrophes, quotation marks and hyphens. Sources of other kinds (vaccinations, emergency numbers, points of interest, forecasts, alerts), those of the general guide and those of a region that is not installed remain text.

### "Always verify with the official source"

The link appears for customs and health. It also appears when the context contains a `SICUREZZA` section, because the guides have the safety sections of travel.gc.ca and FCDO. It opens the travel advice of the traveler's country. For Italians it opens the page of the destination country on Viaggiare Sicuri, addressed by the ISO alpha-3 code (Kosovo: `KSV`). It opens the home page for territories without a page, for Italy and the Vatican and for the Canary Islands. The rule changes only the link, not the prompt.

With the `eval_retrieval.py` search on five countries, the link appears:

| Questions | Italian | English |
|---|---|---|
| about safety | 84% instead of 18% | 88% instead of 25% |
| others | 16% instead of 10% | 20% instead of 7% |

## Follow-up questions

A question is a follow-up when it begins with "E", "Ma", "Anche" or "Invece" ("And", "But", "Also", "What about" in English). It is also a follow-up when it names no city and the guides have nothing with its words.

A follow-up is searched and goes to the model joined with the previous question: "E per quanto tempo posso restare?" after "Serve il visto per il Giappone?". "E a Porto?" after "Cosa vedere a Lisbona?" becomes "Cosa vedere a Porto?". The joining is needed because the models of the catalog are trained on the single-turn format and answer one turn at a time.

For the models trained on the v12 dataset (`LlmModelDefinition.historyInContext`, none in the catalog today) the search still uses the joined question. The model instead receives the question as written and, before it, the on-device turns without photos of the same conversation. The turns are compacted: only question and answer, without the guide context, as in the multi-turn rows of the dataset. The older turns after the first drop out when the history would exceed 75% of the context. The debug model diagnostics shows the turns and tokens of the history in the context.

Changing engine, model or service, or an error, starts again from a new question. With the Online engine a follow-up is joined only to a question asked online: questions asked on the device or taken from the history do not leave the phone.

## Measuring the search

### `eval_retrieval.py`

`eval_retrieval.py` replicates the context choice in Python and measures it on the published guides, in Italian and English. It must be updated together with the app's context choice. It leaves out the sections for a single nationality (`#for-nationality=`), like the app with no nationality chosen. As in the app, the guides table contains all the regions, so the BM25 statistics hold for the whole table. The words excluded from the query are the same in `generate_sft_dataset.py`, so the context of the training examples matches that of the app.

The question sets serve to decide on measured data: the `reworded` set decides whether embeddings are needed, that is, a search by meaning vectors. It has the same requests as the main set with other words. Another set has the questions in the other language on the same guides, with the same cities in the three cases.

The general questions are measured with each of the five regions open. The distance questions between two cities of the same region are also a set. The context of the online models is measured separately: 6 sections, 8,000 characters with the block markers, without the personal note and without the sections calculated by the app. A local `guides.db` is also measured, before publishing it, along with the search without the general guide and without the named country, for comparison (commands and options in the [developer guide `docs/GUIDA.md` (Italian), section "Ricerca del contesto"](https://github.com/miracle091/pocket-travel/blob/main/docs/GUIDA.md#ricerca-del-contesto)).

### Search and model together

The script can write in JSONL, for each question (distances excluded), the context that the app puts in the prompt and whether the expected section entered it. Each row also has the sections that entered the context, with their paragraphs.

`eval_gguf.py` makes the GGUF answer with the app's prompt on those contexts. It counts the refusals with the section in the context (model errors) and without it (search errors). It also counts how many answers use the expected section or the general guide page: an answer uses it when at least 30% of its words of 6 or more letters are in that section. It then compares the first search of the files with the others on the same questions, and the count is also redone on the saved answers (commands in the [developer guide `docs/GUIDA.md` (Italian), section "Ricerca del contesto"](https://github.com/miracle091/pocket-travel/blob/main/docs/GUIDA.md#ricerca-del-contesto)).

It is a lexical measurement: it serves to compare two searches, not as an absolute value.

### Same prompt as the app

`test_eval_common.py` checks that the script's prompt matches `PromptTemplates.kt`. It also checks the ChatML text (the turn format with `<|im_start|>` and `<|im_end|>`) written by evaluation, imatrix calibration and training checks. The single source for all the scripts is `chatml_prompt` and `chatml_answer` of `eval_common.py`. The text must match the CHATML formatter of llama.cpp and the empty `<think>` block of `ai_chat.cpp`.

### Second pass after a refusal

The `unanswerable` set has 60 questions per language that the guides do not answer (airport parking, vets, charging stations), which the model must refuse. The second pass builds a second context with what the first leaves out, that is, truncated paragraphs and sections 4 to 6, and has the model answer the refused questions again (commands in the [developer guide `docs/GUIDA.md` (Italian), section "Ricerca del contesto"](https://github.com/miracle091/pocket-travel/blob/main/docs/GUIDA.md#ricerca-del-contesto)).

On the 2B v11 (Nov 17, 2026), out of 561 wrong refusals, the second answer was useful in about 27 cases and wrong or off topic in about 106. The refused unanswerable questions dropped from 80.0% to 73.3% in Italian. For this reason the app does not do a second pass: a refusal stays a refusal.
