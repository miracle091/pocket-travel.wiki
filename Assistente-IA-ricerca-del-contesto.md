# Ricerca del contesto dell'assistente

Italiano · [[English|AI-assistant-context-search]]

Questa pagina spiega come l'assistente sceglie le sezioni delle guide da dare al modello; la panoramica è in [[Assistente IA|Assistente-IA]].

## Ricerca a testo pieno

L'assistente cerca nella guida della nazione, nelle guide delle sue città e nelle note personali. La ricerca è a testo pieno (FTS di SQLite, un indice delle parole del testo), ordinata per pertinenza. Non usa vettori né un server. Il codice è in `TravelAssistant` e `FtsRanking`.

Nel contesto del modello sul dispositivo entrano fino a 3 sezioni, più una nota se pertinente. Una nota è pertinente quando ha almeno una parola di contenuto in comune con la domanda: "come", "dove", "per" e simili non bastano. Il limite del contesto sul dispositivo è 2.000 caratteri. Il motore Online riceve più sezioni (vedi [[Motore Online|Assistente-IA-motore-online]]).

### Punteggio

Il punteggio è BM25, una formula di pertinenza che dà più peso alle parole rare e non premia i testi lunghi solo perché ripetono una parola. Le statistiche sono sommate sulla guida della nazione e su quelle delle città. Il titolo della sezione conta tre volte. Il nome della regione non entra nella ricerca, perché comparirebbe ovunque.

Se la domanda nomina una città installata, si cerca solo fra le sue sezioni; altrimenti la guida della nazione viene prima. Le sezioni lunghe non vincono solo perché ripetono le parole della domanda.

Storia e Clima vengono da Wikipedia, citata come fonte. Pesano poco se la domanda non parla di storia o di clima. Le altre sezioni di Wikipedia delle guide (cucina, tradizioni, media, telecomunicazioni) pesano come quelle di Wikivoyage. Di una sezione troppo lunga per il contesto entrano i paragrafi che contengono le parole della domanda, non solo l'inizio.

La ricerca gira sul dispatcher di calcolo (`@DefaultDispatcher`), fuori dal thread principale.

### Parole della domanda

La query prende le parole della domanda di almeno 4 lettere. Escono il nome della regione e le parole interrogative e di servizio ("quali", "della", "posso", "what", "which": `questionStopwords`): compaiono in quasi ogni sezione e non dicono di cosa si parla. "Cosa", "dove" e "come" restano, perché sono nei titoli ("Cosa vedere", "Dove mangiare").

L'indice non ha radici. Le parole di almeno 5 lettere si cercano per prefisso: "mangia" diventa `mangi*` e trova "Dove mangiare". Dalle parole di 8 lettere il prefisso è di 6 lettere: "passaporto" diventa `passap*`, non `passa*`, che troverebbe "passare".

### Espressioni corte

Le parole sotto le 4 lettere non entrano nella query. Fanno eccezione "jet lag", "wi fi", "tip", "sim", "atm", "first aid" e "pronto soccorso", che si cercano come frase (`shortQueryTerms`).

### Taglio a frase intera

Quando una sezione o il contesto intero non entra nel limite, il testo si ferma all'ultima frase intera, o all'ultima riga, se ne resta più di metà. Altrimenti si ferma all'ultimo spazio (`truncateContext`, `cut_at_sentence` in `eval_retrieval.py`). Un taglio a metà parola fa ripetere al modello la frase spezzata: succedeva al 4B («…sono bassi; i»).

## Liste di parole

### Argomenti e titoli

Una parola della domanda, in italiano o in inglese, può indicare un argomento della guida ("pernottare", "souvenir", "Where to stay", "umbrella"). In quel caso la query cerca anche le parole dei titoli delle sezioni di quell'argomento, nella lingua della guida ("Dove alloggiare", "Sleep", "Clima"). Le radici dei paragrafi restano quelle della domanda.

Le liste riconoscono anche espressioni ("periodo migliore", "best time"). Quando la domanda dà una categoria, la query non ripiega sul nome della città: "Where to eat in Collesano?" cerca "eat" e "drink", non "Collesano".

### Un solo file per l'app e per gli script

Le liste (radici, parole dei titoli, stopword, previsioni, parole di storia e clima) sono in un solo file, `feature/ai/src/main/resources/pockettravel/word_lists.txt`, con un commento per ogni gruppo. Lo leggono l'app (`WordLists.kt`) e gli script Python (`word_lists.py`): `eval_retrieval.py --word-lists` e i generatori del dataset. Così la misura e il dataset usano le stesse liste dell'app.

### Parole intere e radici lunghe

Una voce che finisce con `=` vale solo come parola intera ("perso=", "card=", "past=", "euro="). Alcune radici sono più lunghe ("truffa", "restaurant", "salute"). Così "persone", "Cardiff", "pasta", "Europa" e "Campobasso" non indicano una categoria.

Altri casi:

- "Centro storico" e "in anticipo" non fanno una domanda di storia.
- "Dolci" e "costa" contano solo come parole intere (Dolceacqua, la costa).
- "Meteo" vale solo come parola intera, perché le Meteore non sono una domanda sul clima.
- "Night" e "around" contano solo in espressioni ("spend the night", "get around"): "Is it dangerous to walk around at night?" riguarda la sicurezza, non alloggio e trasporti.

Le liste comprendono anche taxi, trattorie e osterie, dolci, castelli, palazzi e chiese, ricordi e regali, costo della vita, acqua del rubinetto e i popoli che hanno abitato una città ("Ci sono taxi a X?", "C'è una trattoria tipica a X?", "How old is X?"). Le domande sulle distanze ("Quanto dista X da Y?", "How far is X?") portano a Come arrivare e Trasporti.

### Sinonimi da WordNet

Dopo le radici scritte a mano, ogni gruppo ha i sinonimi tratti da WordNet (Open English WordNet e MultiWordNet italiano). Un sinonimo resta solo se nelle guide compare quasi sempre nelle sezioni di quella categoria (parcheggi, agriturismi, battaglie, malattie, sole, vento). Le radici candidate dalle guide le propone `build_word_lists.py`.

Sulle domande di controllo i sinonimi fanno trovare la sezione giusta in 71 domande in più su 673 in italiano e in 32 in più su 731 in inglese. Non ne fanno perdere nessuna in nessuna serie di prova.

### Richieste di consigli, emergenze e periodi

Oltre alle categorie, le liste hanno tre gruppi di richieste:

- Con "Natale", "Capodanno", "Pasqua", "Ferragosto", "Christmas", "Easter" o "che tempo" la domanda chiede il clima di quel momento dell'anno, e la query cerca anche "Clima" o "Climate" (`PERIODI`). "Natal", città del Brasile, non conta.
- Con "combattere", "evitare", "deal with" la query cerca anche i titoli delle parti pratiche ("Prepararsi", "Recupero", "Prevenzione", "Prepare", "Recover").
- Con "perdo", "rubato", "lose", "stolen" la query cerca anche "In caso di emergenza" e "What if I lose it".

### Argomento scelto dal modello

A volte nessuna parola della domanda indica un argomento ("Ci sono voli interni?", "Dove trovo un B&B a Zara?", "Are there domestic flights?"). Con il motore sul dispositivo il modello sceglie allora l'argomento (`ModelQuestionCategory.kt`), e la ricerca lo usa come se lo indicasse una parola.

Sulle domande di prova con parole nuove, cioè non presenti nelle liste, la sezione giusta entra nel contesto più spesso:

| Domande | Italiano | Inglese |
|---|---|---|
| pratiche sulle città | dal 75% all'84% | dal 63% al 75% |
| storia e clima | dal 63% al 93% | dal 71% al 99% |

### Serie di controllo

La misura ha una serie di controllo (`--questions control`), con domande scritte dopo le liste e mai usate per costruirle. Le liste si correggono sugli errori delle altre serie, e una correzione si accetta solo se il controllo non peggiora. Per esempio, togliere "come", "cosa" e "dove" dalla query aiutava le domande generali ma faceva perdere 12 punti al controllo.

Quando un controllo è servito a correggere le liste, diventa una serie di sviluppo (`--questions dev`, poi `dev2`). Prima delle correzioni successive se ne scrive uno nuovo. Nelle correzioni non entrano parole delle domande del controllo, nemmeno come sinonimi.

### Effetto delle liste

Su domande di controllo scritte dopo le liste, la sezione giusta entra nel contesto molto più spesso che senza liste:

| Domande | Italiano | Inglese |
|---|---|---|
| pratiche sulle città | dal 71% al 97% | dal 58% al 90% |
| sul paese | dal 57% al 69% | dal 66% all'80% |
| generali (pagina della guida generale) | dal 72% al 67% | dal 77% al 66% |

Le domande generali trovano la pagina della guida generale un po' meno spesso, perché le sezioni della regione hanno punteggi più alti. I valori di partenza delle domande generali (72% e 77%) sono quelli misurati con le pagine della guida generale e senza liste (vedi «Guida generale»).

Questa misura è diversa da quella dell'argomento scelto dal modello: qui si confronta la ricerca con e senza liste, là la ricerca con le liste, con e senza la scelta del modello.

## Città e nazioni

### Città nominata

Il nome della città nominata esce dalla query. Le sezioni candidate sono già solo sue, e il nome, raro nella tabella, peserebbe più della domanda. Le sue sezioni vengono prima di quelle della nazione. Se nessuna sua sezione contiene le parole della domanda, si cerca di nuovo con il nome.

Una domanda sulla distanza tra due città ("quanto dista Siena da Firenze?") cerca nelle guide di entrambe (`namedCities`). Un nome compreso in uno più lungo già trovato non conta ("Porto" in "Porto Santo").

### Città omonime di parole comuni

Il nome di una città di una sola parola conta solo con l'iniziale maiuscola o dopo una preposizione di luogo ("a Forlì", "to Porto"). Così "mobile data", "a nice beach" o "mi sento male" non portano la ricerca su Mobile, Nice o Male.

### Città con l'articolo

In italiano un nome che comincia con l'articolo (La Valletta, L'Aquila, La Spezia) vale anche senza, dopo una preposizione articolata: "Storia della Valletta?", "Musei dell'Aquila". `eval_retrieval.py` fa lo stesso.

### Nazione nominata

Una domanda può nominare un'altra nazione senza nominare una città ("Serve il visto per il Giappone?" con aperta l'Italia, "Is it safe in Greece?"). In quel caso cerca nelle guide di quella nazione, al posto della regione aperta e delle sue città. Le guide di tutte le nazioni sono già sul dispositivo. Anche vaccinazioni e numeri di emergenza seguono la nazione nominata. Il collegamento "Verifica sempre sulla fonte ufficiale" porta alla pagina della nazione nominata.

I nomi in italiano e in inglese vengono dal JDK, come nell'elenco delle nazioni. Una tabella aggiunge i nomi d'uso che il JDK non dà o dà in forma poco usata ("Olanda", "Inghilterra", "USA", "Hong Kong", "Palestina", "Turkey", "Czech Republic": `countryAliases`). I nomi si riconoscono con le stesse regole delle città, e il nome esce dalla query.

Nei seguiti ("E in Giappone?" dopo "Cosa si mangia a Roma?") la nazione prende il posto della città o della nazione della domanda prima, come una città nuova.

Con `eval_retrieval.py --questions other-country` la sezione giusta arriva nel contesto nel 93% delle domande in italiano e nel 94% in inglese. Senza questa regola non ci arrivava mai.

### Nazioni divise in più regioni

Una nazione divisa (Stati Uniti, Francia, Canada, Cina, Russia) cerca in tutte le sue regioni. `guides.db` non dice di quale nazione è una regione, e senza rete il catalogo non c'è. Per questo la tabella codice ISO → regioni è nell'app (`CountryGuides.kt`), e `CountryGuidesTest` la confronta con `regions.sh`.

Una regione nominata per nome ("Bretagna", "New Mexico") fa cercare solo in quella regione. Se un nome può indicare anche un luogo della nazione aperta ("Georgia" con aperta la Florida, "Monaco" con aperta la Germania), la ricerca resta nella regione aperta.

I nomi delle regioni non sono parole comuni. Le regioni della Russia si chiamano con la nazione ("Russia centrale", "Estremo Oriente russo"), così "Dove parcheggiare in centro?" non cerca nella guida della Russia centrale.

### Termini locali

Una domanda può nominare un termine locale della regione aperta, o della nazione nominata, come parole intere e senza badare ad accenti e maiuscole: «Cos'è il cebiche?» trova il ceviche per il suo redirect. In quel caso il contesto riceve in testa l'introduzione della voce di Wikipedia del termine, citata come «Fonte: Wikipedia, voce Ceviche».

Con più termini nella domanda entra quello col nome più lungo («ají de gallina» prima di «ají»). A parità di lunghezza il nome di un termine vince su un redirect di un altro: «Ruisleipä» prima di «Finnish rye bread», che ha Ruisleipä tra i redirect.

Il numero di sezioni non cambia: con il contesto già pieno il termine prende il posto dell'ultima sezione trovata dalla ricerca (`namedTerm` in `TravelAssistant.kt`, `named_term` in `eval_retrieval.py`). I termini sono nella tabella `guide_terms` (vedi [[Dati e pacchetti|Dati-e-pacchetti]]). Le guide pubblicate prima della tabella non ne hanno.

Nel testo della risposta sono sottolineati, alla prima occorrenza, i termini nominati nelle sezioni citate come fonti (`citedTerms`), sul dispositivo e online. Toccandone uno si apre lo stesso foglio della Guida. Le risposte riaperte dalla cronologia non hanno i termini sottolineati, perché i termini non si salvano con la risposta.

## Guida generale

### Quali domande

Alcune domande sono generali: jet lag, mal di montagna, assicurazione, passaporto smarrito, visti, borseggiatori, truffe, contanti e carte, telefono all'estero e, in inglese, le mance. Per queste si cerca anche nelle pagine tematiche di Wikivoyage. Le pagine stanno in `guides.db` come guida generale `_general`, in righe di `guide_sections` con le categorie esistenti. La lista delle pagine è `GENERAL_GUIDE_PAGES` in `build-guides.sh`. La guida della regione non mostra queste pagine.

L'introduzione di una pagina della guida generale apre la sua prima sottosezione. Come sezione a sé vinceva per brevità.

### Quando entra nel contesto

La migliore sezione della guida generale entra in testa al contesto, come sezione in più, in due casi:

- il suo punteggio supera la migliore sezione della regione (con le guide italiane) o la supera di 2 volte (con le guide inglesi, `GENERAL_GUIDE_FIRST_RATIO`), e la domanda non nomina una città;
- la regione non trova nessuna sezione: allora entra da sola.

Con "all'estero", "in viaggio", "abroad" o "travelling" (`isGeneralTravelQuestion`) la pagina va in testa appena supera la migliore della regione. Negli altri casi non entra.

La guida generale non entra mai in fondo come riempitivo. Una pagina generale debole porta il modello fuori tema: su "Quali piatti tipici devo assaggiare a San Marino?" la pagina Salute, trovata per "mangia", faceva rispondere con una frase sull'igiene. La sezione in più non toglie il posto a nessuna delle sezioni della regione. Non fa comparire "Verifica sempre sulla fonte ufficiale", che riguarda il paese.

### Spazio e ordine

Quando dopo la pagina vengono altre sezioni, la prima pagina della guida generale prende al più il 70% dei caratteri del contesto (`GENERAL_GUIDE_SHARE`, nei due motori). Entrano i paragrafi con più parole della domanda. Il 70% si conta su tutto lo spazio delle sezioni (2.000 caratteri sul dispositivo, 8.000 online, meno la nota), anche se prima ci sono previsioni, allerte, distanza, vaccinazioni, numeri di emergenza, punti di interesse o mezzi pubblici. Le sezioni prima della pagina restano intere. Senza il tetto, una pagina lunga riempirebbe da sola lo spazio rimasto, e la sezione della nazione trovata dalla ricerca resterebbe fuori.

Scelti i paragrafi, la prima pagina della guida generale va subito dopo la prima sezione della nazione o della città trovata dalla ricerca. Le altre pagine della guida generale vanno dopo le sezioni della ricerca. Le sezioni calcolate dall'app restano in testa (`withGeneralGuideAfterFirstSection`, anche in `eval_retrieval.py`).

Questo riordino cambia solo l'ordine, non il testo: in testa, la pagina lunga fa rispondere il modello solo con lei. Con il modello 2B, a parità di rifiuti, nelle domande di controllo in italiano la sezione della nazione è usata in 16 risposte su 33 invece di 9. A "Dove posso fare escursioni in montagna?" con aperta la Corsica, la risposta comincia dalla sezione dell'isola in 6 casi su 10 invece di 2.

### Misura

Con le pagine della guida generale, e senza le liste di parole, le domande generali trovano la pagina giusta nel 72% dei casi in italiano e nel 77% in inglese. Le altre serie non perdono più di un punto. Con le liste di parole i valori scendono al 67% e al 66% (vedi «Effetto delle liste»).

## Clima, distanze e dati calcolati dall'app

### Clima in testa

In una domanda solo di clima, di periodo o di previsione (gruppi `CLIMA`, `PERIODI`, `METEO`, nessun altro) la sezione Clima trovata va in testa al contesto (`climateFirst`, anche in `eval_retrieval.py`). Terza, dopo una sezione lunga come "Do", resterebbe fuori dai 2.000 caratteri. Con altri gruppi la sezione resta dov'è: in testa toglierebbe il primo posto alla sezione attesa in qualche domanda inglese, senza cambiare quante sezioni entrano nel contesto.

### Clima della capitale

Una domanda di clima può non nominare una città, e fra le sezioni trovate può mancare il clima. In quel caso va in testa la sezione Clima della capitale della regione, anche quando ha meno abitanti di altre città. Se la capitale manca, va in testa quella della città con più abitanti (`withClimateFirst`, `CityRepository.capitalFor`, la stessa città delle previsioni). Serve alle nazioni la cui guida non ha "Clima" né "Quando andare", come Malta per "Quando conviene andare a Malta?".

"Conviene" non entra nella query: in "conviene acquistare il giornaliero" farebbe vincere "Come spostarsi".

### Distanza tra due città

Una domanda può nominare due città della regione e chiedere la distanza ("quanto dista", "è distante", "quanti km", "how far") o il tempo del viaggio ("quanto ci vuole", "quanto tempo serve per andare", "how long does it take"). In quel caso il contesto si apre con la distanza calcolata sul dispositivo:

- in linea d'aria, dalle coordinate delle città (Wikidata, in `cities.db`);
- con la rete stradale della regione scaricata, anche lunghezza e tempo del percorso in auto, calcolati da BRouter come nel Navigatore.

Un esempio: "Torino e Milano distano 126 km in linea d'aria. In auto il percorso è di 142 km, circa 1 h 35 min.". Il calcolo del percorso ha al massimo 30 secondi. Dopo, o se BRouter non trova il percorso, resta la sola linea d'aria con "Su strada la distanza è maggiore.".

Per il solo tempo del viaggio senza percorso in auto il blocco non c'è. Quanto restare in un posto ("quanto tempo serve per visitare") non conta come viaggio.

Le guide riportano i km solo per alcune coppie, spesso non fra le grandi città. Senza coordinate (città pubblicate prima che la pipeline le aggiungesse) la risposta resta quella della guida, o il rifiuto. Le coordinate di Wikidata sono a volte arrotondate al primo d'arco. BRouter aggancia allora il punto a una strada che l'auto non collega al resto (a Balzers, nel Liechtenstein), e l'assistente dà la sola linea d'aria.

`feature:ai` non vede `feature:map`. Il percorso passa dall'interfaccia `CarRouteCalculator` di `core:data`, implementata in `feature:map` con BRouter. BRouter calcola un percorso alla volta. Chi aspetta il proprio turno smette di aspettare quando viene annullato, così il tempo massimo vale anche mentre il Navigatore sta calcolando.

### Vaccini

Quando la domanda parla di vaccini, il contesto contiene l'esito del calcolo delle vaccinazioni. Con Hajj o Umrah il viaggio si calcola con quello scopo, perché il vaccino contro il meningococco è obbligatorio. Il riassunto usa le forme della schermata Vaccinazioni ("Nei dati dell'app", il nome del paese tra parentesi, "WHO" in inglese). Il dataset di addestramento prende il riassunto dall'app stessa (`VaccinationSummaryExport`), con lo stesso testo.

### "Qui vicino" e mezzi pubblici

Per le domande su cosa c'è vicino o sui mezzi, il contesto ha anche i punti di interesse e le prossime partenze attorno all'ultima posizione recente. "La farmacia più vicina a Roma" o "nearest pharmacy to the station" **non** sono "vicino a me": non aggiungono i punti attorno alla posizione dell'utente. "Vicino a me" e "near me" li aggiungono.

## Emergenze, allerte e previsioni

### Numeri di emergenza nel contesto

Quando la domanda riguarda un'emergenza (`isEmergencyQuestion`), il contesto si apre con i numeri di emergenza della regione, citati come "numeri di emergenza (Travel.gc.ca, Wikipedia, Wikidata, gov.uk)".

### Riquadro di emergenza

Una domanda può parlare di un pericolo per la vita ("non respira", "incosciente", "infarto", "not breathing", "car accident": `isLifeThreatening` in `EmergencyCardWords.kt`, parole intere in italiano e in inglese). In quel caso compare subito il riquadro "Emergenza? Chiama subito", con i numeri di emergenza della nazione della regione e un pulsante per chiamarli. Il riquadro arriva prima della ricerca e del modello, senza aspettare le allerte. Vale con tutti e due i motori e senza rete. Il modello non viene interrogato: compare solo il riquadro, senza risposta. Finché una domanda è in corso non se ne può avviare un'altra.

Una domanda su una catastrofe o un'allerta meteo ("terremoto", "alluvione", "allerta meteo", "hurricane", "wildfire": `isDisasterQuestion`) mostra il riquadro "Allerte in corso" della guida, con le allerte della regione (`EmergencyCardProvider`, `AlertsRepository`). Il riquadro compare solo se ci sono allerte. Compare da solo, o sotto i numeri se la domanda parla anche di un pericolo per la vita.

### Allerte nel contesto

Alle stesse domande su una catastrofe il contesto riceve anche il blocco "Allerte in corso nella regione (<fonti>, aggiornate alle <ora>):". Il blocco ha un'allerta per riga (titolo nella lingua dell'app, area, livello, fine della validità) e in fondo la frase che non sono informazioni ufficiali (`AlertsSections`).

Se la domanda nomina l'area di qualche allerta ("in Puglia"), il blocco elenca solo quelle e conta le altre ("e altre 3 nel resto della regione"): un elenco di aree diverse confonde i modelli piccoli. Altrimenti elenca le prime 6, dalla più grave. Senza allerte in corso il blocco lo dice, così il modello non ne inventa. Se nessuna fonte ha mai risposto, il blocco manca.

Le allerte vengono dalla stessa cache del riquadro, con lo stesso limite di 15 secondi delle previsioni. Il blocco vale per tutti e due i motori. Con i modelli online precede la domanda, e le fonti ("Fonte: allerte di GDACS, USGS, Meteoalarm") compaiono tra le citazioni.

### Previsioni del tempo

Le domande di previsione ("Che tempo fa domani?", "Pioverà sabato?") sono il gruppo `METEO` delle liste di parole, diverso dal clima. Ricevono nel contesto il blocco "Previsioni per <città> (Open-Meteo, aggiornate alle <ora>):", con un giorno per riga: "oggi", "domani", "dopodomani" seguito da giorno e data, poi giorno e data (`ForecastSections`).

La città delle previsioni (`forecastCity`) è, in quest'ordine:

1. quella nominata;
2. la più vicina all'ultima posizione nota, se è nella regione ed entro 50 km;
3. quella dell'ultima guida di città aperta nella regione (`LastOpenedCityGuide`, solo in memoria);
4. la capitale della regione;
5. quella della domanda precedente.

La seconda e la terza valgono solo con il motore sul dispositivo o con l'interruttore **Invia dati personali al servizio** acceso, perché con i modelli online il nome della città arriverebbe al servizio.

Le previsioni sono quelle del riquadro meteo della guida, con la stessa cache e lo stesso limite di una richiesta ogni 10 minuti per luogo. Senza rete vale l'ultima previsione ancora valida.

### Previsioni senza rete

Senza nemmeno una previsione valida, il blocco dice che le previsioni mancano e dà le medie del mese della città dalla tabella climatica di Wikipedia (`offlineWeatherSection`, "Medie di ottobre a Roma (Wikipedia): massima 22 °C, ..."), citata come "Wikipedia, tabella climatica". Senza tabella resta la frase, e la sezione Clima trovata dalla ricerca fa il resto. In questo caso sotto la risposta non c'è il riquadro meteo.

### Riquadro meteo sotto la risposta

Con le previsioni, sotto la risposta compare lo stesso riquadro meteo della guida (`WeatherCard` di `core/ui`), così i numeri non dipendono dal testo del modello. Quando le previsioni della risposta hanno più di 10 minuti compare "Aggiorna le previsioni". Il pulsante rifà la domanda, e la risposta nuova prende il posto di quella vecchia, anche nella cronologia (`ConversationRepository.replaceLast`). Con i modelli online il blocco precede la domanda, Open-Meteo compare tra le citazioni e la schermata vuota lo dice.

## Fonti

### Fonti citate

Si citano solo le fonti delle sezioni entrate davvero nel contesto. Se lo spazio finisce, le ultime sezioni restano fuori e non si citano.

### Dalla fonte alla guida

Una fonte di una sezione della guida della regione si tocca e apre la scheda Guida su quella sezione, della nazione o della città. Le frasi usate dalla risposta sono evidenziate.

Nella cronologia le fonti sono testo. `GuideCitationResolver` ricostruisce le fonti delle sezioni installate con le stesse funzioni che le scrivono (`GuideSection.citation`, `CitySection.citation`, in italiano e in inglese) e cerca quella uguale. Delle città legge solo quelle nominate dalla fonte.

Le frasi si trovano senza modello (`answerHighlights`): prima la risposta intera, poi le sue frasi dalla più lunga, ignorando maiuscole, accenti, spazi, apici, virgolette e trattini. Restano testo le fonti di altro tipo (vaccinazioni, numeri di emergenza, punti di interesse, previsioni, allerte), quelle della guida generale e quelle di una regione non installata.

### "Verifica sempre sulla fonte ufficiale"

Il collegamento compare per dogane e salute. Compare anche quando il contesto contiene una sezione `SICUREZZA`, perché le guide hanno le sezioni di sicurezza di travel.gc.ca e FCDO. Apre i consigli di viaggio del paese di chi viaggia. Per gli italiani apre la pagina del paese di destinazione su Viaggiare Sicuri, indirizzata dal codice ISO alpha-3 (Kosovo: `KSV`). Apre la pagina iniziale per i territori senza pagina, per Italia e Vaticano e per le Canarie. La regola cambia solo il collegamento, non il prompt.

Con la ricerca di `eval_retrieval.py` su cinque paesi, il collegamento compare:

| Domande | Italiano | Inglese |
|---|---|---|
| sulla sicurezza | 84% invece del 18% | 88% invece del 25% |
| altre | 16% invece del 10% | 20% invece del 7% |

## Seguito di una domanda

Una domanda è un seguito quando comincia con "E", "Ma", "Anche" o "Invece" ("And", "But", "Also", "What about" in inglese). È un seguito anche quando non nomina città e le guide non hanno niente con le sue parole.

Un seguito si cerca e va al modello unito alla domanda prima: "E per quanto tempo posso restare?" dopo "Serve il visto per il Giappone?". "E a Porto?" dopo "Cosa vedere a Lisbona?" diventa "Cosa vedere a Porto?". L'unione serve perché i modelli del catalogo sono addestrati sul formato a turno singolo e rispondono a un turno alla volta.

Per i modelli addestrati sul dataset v12 (`LlmModelDefinition.historyInContext`, nessuno nel catalogo di oggi) la ricerca usa ancora la domanda unita. Il modello riceve invece la domanda come scritta e, prima, i turni sul dispositivo senza foto della stessa conversazione. I turni sono compattati: solo domanda e risposta, senza contesto della guida, come nelle righe a più turni del dataset. I turni più vecchi dopo il primo escono quando la cronologia supererebbe il 75% del contesto. La diagnostica dei modelli di debug mostra turni e token della cronologia nel contesto.

Cambiare motore, modello o servizio, o un errore, fa ripartire da una domanda nuova. Con il motore Online un seguito si unisce solo a una domanda fatta online: le domande fatte sul dispositivo o riprese dalla cronologia non escono dal telefono.

## Misura della ricerca

### `eval_retrieval.py`

`eval_retrieval.py` replica in Python la scelta del contesto e la misura sulle guide pubblicate, in italiano e in inglese. Va aggiornato insieme alla scelta del contesto dell'app. Lascia fuori le sezioni per una sola nazionalità (`#for-nationality=`), come l'app senza nazionalità scelta. Come nell'app, la tabella delle guide contiene tutte le regioni, quindi le statistiche di BM25 valgono per tutta la tabella. Le parole escluse dalla query sono le stesse in `generate_sft_dataset.py`, così il contesto degli esempi di addestramento coincide con quello dell'app.

Le serie di domande servono a decidere su dati misurati: la serie `reworded` decide se servono gli embedding, cioè una ricerca per vettori di significato. Ha le stesse richieste della serie principale con altre parole. Un'altra serie ha le domande nell'altra lingua sulle stesse guide, con le stesse città nei tre casi.

Le domande generali si misurano con aperta ognuna delle cinque regioni. Le domande di distanza tra due città della stessa regione sono una serie anche loro. Il contesto dei modelli online si misura a parte: 6 sezioni, 8.000 caratteri con i marcatori dei blocchi, senza la nota personale e senza le sezioni calcolate dall'app. Si misurano anche un `guides.db` locale, prima di pubblicarlo, e la ricerca senza guida generale e senza nazione nominata, per confronto (comandi e opzioni in [`docs/GUIDA.md`, «Ricerca del contesto»](https://github.com/miracle091/pocket-travel/blob/main/docs/GUIDA.md#ricerca-del-contesto)).

### Ricerca e modello insieme

Lo script può scrivere in JSONL, per ogni domanda (distanze escluse), il contesto che l'app mette nel prompt e se la sezione attesa vi è entrata. Ogni riga ha anche le sezioni entrate nel contesto, con i loro paragrafi.

`eval_gguf.py` fa rispondere il GGUF con il prompt dell'app su quei contesti. Conta i rifiuti con la sezione nel contesto (errori del modello) e senza (errori della ricerca). Conta anche quante risposte usano la sezione attesa o la pagina della guida generale: una risposta la usa quando almeno il 30% delle sue parole di 6 o più lettere sta in quella sezione. Confronta poi la prima ricerca dei file con le altre sulle stesse domande, e il conto si rifà anche sulle risposte salvate (comandi in [`docs/GUIDA.md`, «Ricerca del contesto»](https://github.com/miracle091/pocket-travel/blob/main/docs/GUIDA.md#ricerca-del-contesto)).

È una misura lessicale: serve a confrontare due ricerche, non come valore assoluto.

### Prompt identico all'app

`test_eval_common.py` controlla che il prompt dello script coincida con `PromptTemplates.kt`. Controlla anche il testo ChatML (il formato dei turni con `<|im_start|>` e `<|im_end|>`) scritto da valutazione, calibrazione dell'imatrix e controlli del training. La fonte unica per tutti gli script sono `chatml_prompt` e `chatml_answer` di `eval_common.py`. Il testo deve coincidere con il formatter CHATML di llama.cpp e con il blocco `<think>` vuoto di `ai_chat.cpp`.

### Seconda passata dopo un rifiuto

La serie `unanswerable` ha 60 domande per lingua a cui le guide non rispondono (parcheggio in aeroporto, veterinari, colonnine di ricarica), che il modello deve rifiutare. La seconda passata costruisce un secondo contesto con quello che il primo lascia fuori, cioè paragrafi tagliati e sezioni dalla 4ª alla 6ª, e fa rispondere di nuovo il modello alle domande rifiutate (comandi in [`docs/GUIDA.md`, «Ricerca del contesto»](https://github.com/miracle091/pocket-travel/blob/main/docs/GUIDA.md#ricerca-del-contesto)).

Sul 2B v11 (17 nov 2026), su 561 rifiuti sbagliati, la seconda risposta era utile in circa 27 casi e sbagliata o fuori tema in circa 106. Le domande senza risposta rifiutate scendevano dall'80,0% al 73,3% in italiano. Per questo l'app non fa una seconda passata: un rifiuto resta un rifiuto.
