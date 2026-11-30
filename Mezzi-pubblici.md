# Mezzi pubblici

Italiano · [[English|Public-transport]]

Pocket Travel mostra le partenze dalle fermate, le fermate vicine e i viaggi con i cambi anche senza connessione. Gli orari arrivano con i contenuti della regione e restano sul dispositivo. Per alcune reti, con la rete, l'app aggiunge ritardi, soppressioni e avvisi di servizio scaricati dal sito dell'ente. Questa pagina spiega da dove vengono i dati, come li usa l'app e quali limiti ha. I comandi per costruire e provare le reti sono nella [guida per sviluppatori](https://github.com/miracle091/pocket-travel/blob/main/docs/GUIDA.md) e nel [README della pipeline](https://github.com/miracle091/pocket-travel/blob/main/tools/data-pipeline/README.md).

## Dati degli orari

### Formato degli orari

Gli orari vengono dal GTFS della rete. GTFS (General Transit Feed Specification) è il formato aperto in cui gli enti pubblicano linee, fermate e orari.

Ogni rete di autobus, tram, metro, treni e traghetti della regione è un pacchetto a parte. Il GTFS dell'ente diventa un piccolo database, `transit.db`, con 90 giorni di orari. Le corse con le stesse fermate agli stessi intervalli si salvano una volta sola. Le corse a frequenza (`frequencies.txt`, come il metro di Siviglia) diventano una corsa per ogni partenza, ogni tanti minuti dall'inizio alla fine della fascia. Così la Svizzera intera occupa 45 MB invece di 248 (6,8 MB da scaricare), e Londra 89 MB invece di 244.

### Reti incluse

Entrano solo reti con una licenza aperta confermata da un testo dell'ente o del suo portale. Se il dataset non dichiara nessuna licenza, vale quella fissata da una legge nazionale o dai termini d'uso del portale ufficiale che lo pubblica (è il caso della Croazia, della Grecia e del Belgio), purché letti e citati. L'elenco comprende:

- Lettonia, Milano, Roma e la rete nazionale svedese (tutti gli operatori);
- in Spagna i treni suburbani e quelli ad alta velocità, lunga e media distanza di Renfe, Madrid, Barcellona e Catalogna, Valencia, Siviglia e, nelle Canarie, i traghetti Fred. Olsen;
- in Francia i treni SNCF e le reti di Marsiglia, Nizza, Bordeaux, Tolosa, Strasburgo e degli autobus corsi;
- la Svizzera intera, e gli autobus e tram del Regno Unito, area per area;
- 30 reti italiane, tra cui Trenord, Trenitalia regionale in Toscana, Liguria e Sardegna, Autolinee Toscane, ACTV a Venezia, Napoli, Palermo, Genova e Bologna;
- 60 reti in altri 25 paesi: gran parte dell'Europa centrale e settentrionale, Portogallo, Turchia, Stati Uniti, Canada, Australia, Nuova Zelanda e Giappone;
- altre 15 reti: i treni Eurostar, gli autobus del Principato di Monaco, i traghetti Corsica Linea (anche per Algeria e Tunisia), in Spagna Siviglia (autobus), Granada, Palma e Maiorca, Saragozza, Bilbao ed Euskotren, e poi Varsavia, la Vallonia (TEC), Bogotá e Kuala Lumpur.
- altre 3 reti: i treni croati (HŽ Putnički prijevoz), Bruxelles (STIB-MIVB) e le Fiandre (De Lijn), più Atene (autobus e filobus OASA, metro, ferrovia suburbana e tram STASY) appena gli enti pubblicano orari validi.

I traghetti Baleària restano fuori. La loro unica fonte è il NAP spagnolo (National Access Point, il portale nazionale dei dati sui trasporti), che ha orari solo fino a marzo 2025. L'elenco completo, con le licenze e le reti escluse, è nel file [`transit-feeds.tsv`](https://github.com/miracle091/pocket-travel/blob/main/tools/data-pipeline/transit-feeds.tsv).

### Reti non incluse

Nei Contenuti, sotto "Mezzi pubblici", una riga per motivo elenca le reti della regione non ancora incluse, anche con l'elenco delle reti chiuso. I motivi sono due:

- "orari scaduti": in Italia gli autobus extraurbani di Genova, gli autobus di La Spezia, Imperia e Savona, i traghetti Tirrenia, Grimaldi, Corsica Ferries e Moby per la Sardegna;
- "licenza che non consente il riuso dei dati": la rete regionale delle Marche.

L'elenco sta nel campo `missing` di `transit.json`. Unisce le reti escluse a mano nel file [`transit-missing.tsv`](https://github.com/miracle091/pocket-travel/blob/main/tools/data-pipeline/transit-missing.tsv) e quelle che `publish-regions` toglie da sola quando gli orari scadono. Queste ultime si ripubblicano quando gli orari tornano validi.

Le reti escluse per la licenza (TMB a Barcellona, Île-de-France Mobilités, TCL a Lione) sono dichiarate in un riquadro della guida della regione. Lo stesso avviso sta in cima alla guida di Barcellona, Parigi e Lione.

### Orari non più aggiornati e reti sostituite

Una rete già scaricata può passare tra le non incluse. In quel caso i Contenuti e il riquadro delle sue fermate mostrano in rosso "Orari non più aggiornati", con il nome della rete. Gli orari restano sul dispositivo finché scadono, anche quando si aggiornano le altre reti della regione, ma non arrivano aggiornamenti.

Una rete tolta del tutto da `transit.json` si toglie anche dal dispositivo, al primo aggiornamento. Di solito un'altra rete la sostituisce, come Sverige 2 per le reti regionali svedesi. Senza la rimozione, le partenze della rete vecchia si ripeterebbero accanto a quelle della rete nuova.

### Linee escluse

Le reti non hanno le linee scolastiche, a chiamata o di taxi (`route_type` 712, 715 e da 1500 a 1599). Mancano anche le linee e le agenzie escluse a mano e le fermate servite solo da quelle linee. Come la pipeline riconosce queste linee è spiegato in [[Pubblicazione|Pubblicazione#linee-escluse]].

### Scelta delle reti

Dove ci sono più reti (il Regno Unito ne ha 12, una per area), nei Contenuti c'è una casella per ciascuna. Si scaricano solo le reti che servono. Con più di tre reti sono spuntate di default:

- le reti entro 50 km dall'ultima posizione nota del dispositivo, solo se la posizione è nella stessa nazione (da Como le reti svizzere non contano);
- altrimenti la rete più vicina;
- tutte le reti, se la posizione non è nota.

Una riga sotto le caselle dice quale regola è stata usata. La scelta si ricorda dal primo download.

### Regioni e fermate senza orari

Nei Contenuti una regione senza reti mostra "Non disponibile per questa nazione" sotto "Mezzi pubblici". Una regione di una nazione divisa, come "Francia - Bretagna", mostra "per questa regione". Lo stesso vale per gli altri pacchetti che il catalogo non offre. Il riquadro di una fermata dice quando per quella fermata non ci sono orari.

### Versione del contenuto

`transit.db` resta `format` 2, con tre aggiunte. La tabella `trip_stop` tiene tutte le fermate di ogni corsa, un BLOB per pattern (la sequenza di fermate comune a più corse), per la vista della corsa. Le altre due sono la colonna `trip.full_pattern` e la tabella `gtfs_route`.

Ogni voce di `transit.json` ha anche `generator`, la versione del contenuto di `transit.db` (`GENERATOR_VERSION` in `build-transit.sh`, oggi 3). Con un'altra versione la voce non si riusa. La prima esecuzione di `publish-regions` dopo il cambio ricostruisce quindi ogni rete.

## Partenze e fermate

### Partenze nel riquadro di una fermata

Il riquadro di una fermata o di una stazione mostra le partenze delle tre ore successive, nel fuso orario della rete. Accanto c'è la data fino a cui valgono gli orari. Vicino alla fonte c'è il giorno in cui gli orari sono stati presi.

<img src="https://raw.githubusercontent.com/wiki/miracle091/pocket-travel/images/partenze-fermata.png" width="270" alt="Riquadro della fermata Princesse Florestine a Monaco: la stella dei preferiti, le chip delle linee 3, 2, 1 e 6 con Tutte le linee, e per ogni linea direzione, ora della prossima partenza, tra quanti minuti, le partenze successive e il pulsante per raggiungere la fermata a piedi" />

### Una riga per linea

Ogni riga è una linea con mezzo e direzione, con la prossima partenza e le due dopo ("Poi alle …"), senza limite di righe. Le prime 10 partenze non basterebbero. All'autostazione di Riga (291 partenze in tre ore) coprono pochi minuti di tram e autobus urbani, e le corriere per Liepāja, Ventspils o Rēzekne non comparirebbero.

Il riquadro scorre fino alle fonti e a "Percorso". Il contesto dell'assistente resta di al massimo 10 partenze, al massimo 3 per linea e direzione.

Le linee con i tipi estesi del GTFS (da 100 in su) hanno il loro mezzo (traghetto, treno suburbano, metropolitana) invece di "altro". Un colore di linea non valido nel GTFS non dà un colore a caso.

### Stazioni grandi

La fermata GTFS può essere lontana dal punto OSM della stazione: Riga Centrale 228 m, Roma Termini 156 m. In una stazione, un'autostazione o un porto vale quindi una regola in più. Una rete senza fermate entro 150 metri dà le partenze della sua fermata più vicina entro 400 metri servita dal mezzo della stazione: treni o metropolitana, autobus, traghetti. Il mezzo evita che una stazione ferroviaria prenda il tram o l'autobus di un'altra rete.

### Reti scadute

Con più reti sulla stessa fermata, quando gli orari di una scadono il tabellone dice quale rete è scaduta, con "Aggiorna". Le partenze delle altre reti restano.

Nei primi tre giorni dopo la scadenza le partenze della rete scaduta restano anch'esse. Sono stimate dallo stesso giorno della settimana precedente e segnate come "orario stimato". L'assistente riceve le stesse informazioni nel contesto delle partenze.

### Corsa

Toccando una riga di partenza si apre la sua corsa: tutte le fermate in ordine, dalla prima all'ultima, con l'orario programmato. Con il tempo reale compaiono anche il ritardo, l'anticipo o «soppressa». La fermata del riquadro è evidenziata («Questa fermata»). Le fermate intermedie possono avere «Solo salita» o «Solo discesa». Le «Partenze successive:» sono pulsanti, e ognuno apre la propria corsa.

Le fermate vengono dalla tabella `trip_stop` di `transit.db`. Una rete scaricata senza questa tabella non apre la corsa finché non si aggiorna. Se la corsa non si trova, il riquadro dice «Corsa non trovata: gli orari sono cambiati».

### Raggiungi la fermata

Nella corsa, il pulsante **Raggiungi la fermata** apre il Navigatore a piedi verso la fermata del riquadro. Sopra il tempo del percorso compaiono la linea, la direzione e l'ora della partenza. Quell'ora diventa l'ora di arrivo.

La corsa porta con sé le partenze successive della stessa linea e direzione dal tabellone, senza le soppresse. Si contano dall'ora del telefono in cui è stato letto il tabellone, più i minuti che mancano (con il ritardo, se c'è il tempo reale).

Quando a piedi una partenza non si prende più, l'ora di arrivo passa alla prima successiva che si fa in tempo a prendere. Succede nel percorso appena calcolato e poi a ogni posizione durante la navigazione. La voce lo dice («Non fai in tempo per la corsa delle 14:05: la prossima parte alle 14:15»). Se nessuna partenza si prende, resta l'ultima scelta e il Navigatore mostra il ritardo.

L'icona «a piedi» in fondo a ogni partenza del tabellone fa lo stesso senza aprire la corsa. Funziona quindi anche nelle reti senza le fermate delle corse. La linea e le partenze successive si salvano con la navigazione attiva e tornano quando la navigazione riprende dopo la chiusura del processo. Il Navigatore è descritto nella pagina [[Mappa|Mappa#navigatore]].

### Aggiorna e Scarica

"Aggiorna" e "Scarica" mostrano il download in corso finché il lavoro accodato non finisce. Se il catalogo ha la stessa versione degli orari installati non si scarica nulla, e il riquadro dice "Nessun orario più recente disponibile". Se il catalogo non si legge o il download non riesce, il riquadro mostra un errore.

### Fermate vicine

Con gli orari della nazione installati, il pulsante **Fermate vicine** in basso al centro della mappa apre l'elenco delle fermate e delle stazioni entro 500 metri. Il pulsante sta al centro, come "Mostra l'elenco" sulla mappa delle nazioni. In basso a sinistra coprirebbe logo e attribuzione di MapLibre.

<img src="https://raw.githubusercontent.com/wiki/miracle091/pocket-travel/images/fermate-vicine.png" width="270" alt="Mappa di Monaco con l'elenco Fermate vicine, vicino al centro della mappa: per ogni fermata la distanza, le linee di autobus con la direzione e tra quanti minuti partono" />

- L'elenco parte dalla posizione del telefono, se ne ha una degli ultimi 5 minuti dentro la mappa della nazione, altrimenti dal centro della mappa. Sotto il titolo compare "Nelle vicinanze" o "Vicino al centro della mappa".
- Le banchine di una stazione GTFS (`parent`) sono una voce sola, con il nome e la posizione della stazione. Anche reti diverse con lo stesso nome entro 100 metri sono una voce sola.
- Ogni voce ha la distanza, i mezzi delle linee che ci passano (anche senza partenze nelle tre ore) e le prossime due partenze, solo dall'orario. Il tempo reale è nel riquadro della fermata.
- Con più mezzi tra le voci compare una chip per mezzo, più "Tutti".
- L'elenco si rilegge ogni minuto finché è aperto e si chiude cambiando scheda. Ruotando lo schermo resta aperto.
- Toccando una voce si apre il riquadro della fermata, con le partenze cercate attorno alla posizione della voce.

Per ogni rete l'elenco fa tre query: le fermate nel rettangolo del raggio, i loro mezzi, le partenze di tutte le fermate trovate. Valgono le regole del riquadro: finestra di tre ore, giorni dopo la scadenza, tempo reale. Le reti scadute da più di tre giorni non danno voci.

### Linee e fermate preferite

Nel riquadro di una fermata dei mezzi, con più linee compare una chip per linea, più "Tutte le linee". Una linea che sparisce dopo un aggiornamento torna a "Tutte le linee".

La stella aggiunge la fermata alle preferite, salvate per nazione nelle preferenze (`PreferencesFavoriteStopsRepository`, nome e coordinate). Le preferite stanno in cima all'elenco anche fuori dai 500 metri. L'app le cerca entro 150 metri dalle loro coordinate e ricalcola la distanza dal punto di partenza. Una fermata è la stessa preferita se ha lo stesso nome, senza badare alle maiuscole, entro 150 metri.

### Accessibilità delle fermate

Il riquadro di una stazione ha due righe sull'accessibilità. "Stazione" viene dal tag OSM `wheelchair`, "Fermata dei mezzi" dal GTFS della rete (`wheelchair_boarding`). Le due righe sono spiegate in [[Stazioni e fermate|Accessibilita-e-voce#stazioni-e-fermate]].

## Tempo reale e avvisi

### Feed del tempo reale nel catalogo

Alcune reti hanno un feed GTFS-RT dell'ente. GTFS-RT (GTFS Realtime) è il formato dei ritardi e delle soppressioni in corso; il feed TripUpdates è il file con lo stato delle corse in quel momento. L'app lo usa per le reti con un feed senza chiave e con una licenza aperta: 16 reti, tra cui Renfe Cercanías, SNCF, Autolinee Toscane, Nizza, Berlino e Brandeburgo, Boston e l'Alto Adige.

Sono le reti con la colonna `url_rt` di `transit-feeds.tsv`, compilata solo con la licenza del tempo reale letta sulla pagina dell'ente. Queste reti tengono nel `transit.db` i `trip_id` e gli `stop_id` originali del GTFS (tabelle `gtfs_trip` e `gtfs_stop`). Costano da pochi KB a circa mezzo MB in più, compressi. In `transit.json` la loro voce ha `realtimeUrl` e `realtimeSizeBytes`, il peso di un download misurato dalla pipeline.

La colonna facoltativa `url_sa` indica il feed GTFS-RT Alerts, cioè gli avvisi di servizio. La voce ha allora `alertsUrl` e `alertsSizeBytes`, e la rete tiene gli stessi id.

### Ritardi nel riquadro

Con la rete, accanto all'orario compaiono il ritardo ("+3 min"), l'anticipo ("2 min in anticipo") o "Soppressa". "In orario" non si mostra. Sotto le partenze ci sono "In tempo reale, aggiornato alle …" e il pulsante **Aggiorna i ritardi**.

Le partenze successive ("Poi alle …") mostrano l'orario programmato, come la prima, con accanto "+3", "−2" o "soppressa". TalkBack lo dice per esteso ("10:50 in ritardo di 3 minuti"). Una corsa in ritardo partita fino a un'ora prima secondo l'orario resta tra le partenze.

### Lettura del feed

L'app scarica il feed direttamente dal sito dell'ente (`TransitRealtimeClient`), senza un server del progetto e senza cache su disco. Lo legge con un decoder protobuf minimo (`GtfsRealtimeDecoder`). Lo aggancia alle corse con i `trip_id` e gli `stop_id` del GTFS, che la pipeline conserva per queste reti.

Un feed vale 10 minuti. Se la sua ora interna (`header.timestamp`) è più vecchia del download, i 10 minuti si contano da quella, e "aggiornato alle" mostra quell'ora. Così un ente fermo che serve un feed vecchio non passa per tempo reale.

Due reti hanno feed diversi dagli altri:

- il feed di Helsinki (HSL) non ha il `trip_id`: le corse si agganciano per linea, direzione, data e ora di partenza (`aggancio_rt` = `linea_ora`, con `tripKeys` nella voce del catalogo e `direction_id` e `start_time` in `gtfs_trip`);
- quello di Adelaide Metro risponde in protobuf codificato in base64, che l'app decodifica.

### Quando si riscarica

Il feed si riscarica da solo solo con il riquadro aperto, mai in background:

- l'attesa è di un minuto ogni mezzo MB dell'ultimo download, tra 1 e 7 minuti (Berlino, 2,25 MB compressi: ogni 4 minuti e mezzo);
- su rete a consumo l'attesa raddoppia, e i feed oltre 1 MB si scaricano solo con "Aggiorna i ritardi";
- da soli si scaricano solo i feed delle reti con una partenza nell'ora successiva;
- dopo un quarto d'ora con il riquadro aperto senza tocchi, l'aggiornamento automatico va **in pausa** fino alla prossima apertura di un riquadro o a "Aggiorna i ritardi".

Le richieste condizionali (ETag) non aiutano, perché i feed cambiano ogni 15–30 secondi.

### Senza ritardi

Senza rete, o se il feed non arriva, le partenze sono quelle dell'orario. Sotto, una riga dice perché mancano i ritardi (`classifyRealtimeFailure`):

- senza rete;
- "il servizio dell'ente non risponde": risposta HTTP d'errore, feed illeggibile o connessione non riuscita;
- solo dopo un errore di connessione, il risparmio dati su rete a consumo o il risparmio energetico, con un pulsante alla schermata delle impostazioni.

Le note "modificato" dell'attribuzione seguono la lingua dell'app.

### Avvisi di servizio

Per le reti con un feed GTFS-RT Alerts (`alertsUrl` nella voce del catalogo), sopra le partenze compare la fascia «N avvisi di servizio». La fascia è chiusa all'inizio e mostra il numero e il titolo del primo avviso. Con un tocco si aprono titolo, testo e link di ogni avviso.

Il feed si scarica con le regole dei ritardi (`TransitRealtimeLoader`): solo con la rete, con i limiti della rete a consumo, in pausa dopo un quarto d'ora, mai in background.

Il testo è nella lingua dell'app, altrimenti in inglese, altrimenti in quella del feed. I testi in HTML (Tolosa, Calgary) si mostrano come testo semplice.

Compaiono gli avvisi in corso che riguardano le fermate del riquadro, le linee che ci passano o le corse elencate. Un avviso per l'intera rete vale ovunque.

Le reti con gli avvisi sono 13 (licenze lette l'11 nov 2026): Renfe Cercanías, SNCF, Bordeaux TBM, Tolosa Tisséo, BART, Boston MBTA, Sofia, Calgary, Autolinee Toscane, Alto Adige, Eurostar, Helsinki HSL e Adelaide Metro. Roma RSM, Metro Bilbao, Carris Metropolitana e Praga PID sono escluse, perché la licenza del tempo reale non è chiara. Marsiglia RTM è esclusa perché non ha un GTFS-RT ufficiale.

### Privacy dei feed

Gli indirizzi dei feed arrivano da `transit.json`, firmato, e sono solo HTTPS. L'ente vede l'indirizzo IP del dispositivo, come per ogni pagina web. I dettagli sono in [[Privacy e sicurezza|Privacy-e-sicurezza#feed-dei-mezzi-pubblici]].

## Viaggi con i mezzi pubblici

### Calcolo con RAPTOR

Il modo "Con i mezzi pubblici" dell'anteprima del percorso calcola gli itinerari con RAPTOR (Round-bAsed Public Transit Optimized Router, `core:transit-routing`). RAPTOR è un algoritmo per gli orari dei mezzi pubblici: procede per numero di cambi e trova gli itinerari che arrivano prima con meno cambi. L'app calcola sulla rete della regione con la fermata più vicina alla partenza (`TransitRepository.journeys`).

Gli itinerari vanno da quello con meno cambi al più veloce, ognuno con orari, durata, linee e tratte.

### Parametri del calcolo

- Da `transit.db` si leggono le corse da un'ora prima a tre dopo, anche quelle partite il giorno prima e ancora in viaggio dopo mezzanotte.
- Le fermate valide stanno entro 800 m da partenza e arrivo.
- I cambi a piedi valgono entro 300 m o nella stessa stazione, a 4,5 km/h su una distanza 1,3 volte la linea d'aria.
- All'arrivo vale anche il passaggio a piedi dalla fermata di discesa a un'altra fermata entro 300 m.
- Ogni cambio costa un minuto in più, e i cambi sono al più tre.

### Perché un modulo in Kotlin puro

`core:transit-routing` non dipende da Android. Lo usano con lo stesso codice l'app, dove `core:data` legge `transit.db`, e la pipeline, che lo prova su un feed vero. I suoi test girano su JVM nella CI.

Le tratte a piedi della ricerca si stimano dalla linea d'aria per 1,3, senza calcolarle con la rete stradale. Il GTFS non dà i passaggi a piedi, perché la pipeline non legge `transfers.txt`. I passaggi si ricavano quindi dalle coordinate delle fermate e dalla stazione comune (`parent`).

### Una rete alla volta

Ogni rete ha il suo `transit.db`, con gli id delle fermate validi solo dentro quella rete. Per questo un itinerario usa una rete sola. Unire più reti richiede id univoci per rete e fermata e i passaggi a piedi tra le fermate di reti diverse.

## Pubblicazione dei dati

Un job del workflow `publish-regions` pubblica gli orari di circa 160 reti. Scarica ogni feed dalla copia del Mobility Database (l'archivio pubblico dei feed GTFS) o dal sito dell'ente, lo converte in `transit.db` e scrive l'indice `transit.json` accanto al catalogo. Una rete si ricostruisce solo se il feed è cambiato o dopo 7 giorni; limiti dei download, linee escluse, orari scaduti e validazione sono descritti in [[Pubblicazione|Pubblicazione#mezzi-pubblici]].

## Limiti

- Gli orari coprono 90 giorni; una rete senza corse nei prossimi 90 giorni non si pubblica.
- Entrano solo reti con una licenza aperta confermata: TMB a Barcellona, Île-de-France Mobilités, TCL a Lione e la rete delle Marche restano fuori (vedi [Reti non incluse](#reti-non-incluse)).
- Il tempo reale c'è solo in 16 reti, gli avvisi di servizio in 13, e solo con la rete e con il riquadro aperto (vedi [Tempo reale e avvisi](#tempo-reale-e-avvisi)).
- Nei primi tre giorni dopo la scadenza gli orari sono stimati dalla settimana precedente; dopo, la rete scaduta non dà partenze (vedi [Reti scadute](#reti-scadute)).
- Una rete scaricata senza la tabella `trip_stop` non apre la corsa e non dà itinerari finché non si aggiorna (vedi [Corsa](#corsa)).
- Gli itinerari non usano le tappe, non si disegnano sulla mappa e non hanno la navigazione passo passo.
- Un itinerario usa una rete sola (vedi [Una rete alla volta](#una-rete-alla-volta)).
- Gli itinerari hanno al più tre cambi, e le tratte a piedi sono stimate dalla linea d'aria (vedi [Parametri del calcolo](#parametri-del-calcolo)).
- Una corsa partita più di 4 ore prima dell'inizio della finestra di ricerca non si legge: le corse più lunghe, rare, non entrano negli itinerari.
- Gli orari sono al minuto, e la pipeline non legge `shapes.txt`.
