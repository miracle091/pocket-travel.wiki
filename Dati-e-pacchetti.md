# Dati e pacchetti

Italiano · [[English|Data-and-packages]]

Questa pagina spiega da dove vengono i dati di Pocket Travel e perché arrivano sul dispositivo in pacchetti separati. I comandi della pipeline sono nel [README di `tools/data-pipeline`](https://github.com/miracle091/pocket-travel/blob/main/tools/data-pipeline/README.md).

## Da dove vengono

| Dato | Fonte | Licenza |
|---|---|---|
| Guide | Wikivoyage in italiano e, per l'app in inglese, in inglese | CC BY-SA 4.0 |
| Mappe | OpenStreetMap, Natural Earth e la copertura del suolo di ESA WorldCover (z0-7, non disegnata), nella build giornaliera di Protomaps | ODbL; Natural Earth pubblico dominio; ESA WorldCover CC BY 4.0 |
| Punti di interesse (con orari, indirizzi, contatti e nomi tradotti) | OpenStreetMap | ODbL |
| Numeri civici | OpenStreetMap e i registri ufficiali degli indirizzi di decine di paesi, raccolti da Overture Maps (una fondazione che pubblica dati geografici aperti uniti da più fonti) | ODbL per OpenStreetMap; per gli altri la licenza di ogni registro (per lo più CC BY 4.0, Licence Ouverte o pubblico dominio), elencata nella schermata Licenze |
| Rete stradale | segmenti di BRouter (da OpenStreetMap) | ODbL |
| Orari dei mezzi pubblici | reti GTFS degli enti (GTFS è il formato standard degli orari dei mezzi pubblici): copia del Mobility Database, siti e portali di dati aperti degli enti, opentransportdata.swiss, Bus Open Data Service | quella di ogni rete, elencata nella schermata Licenze: CC0, CC BY, CC BY-SA, ODbL, Licence Ouverte, OGL, MIT, la Otvorena dozvola croata, le condizioni del NAP spagnolo (il portale nazionale dei dati di trasporto), del CRTM, di opentransportdata.swiss e di data.gov.gr, i termini propri di alcuni enti, come BART e MBTA |
| Ambasciate e consolati (oltre a quelli dei punti di interesse) | Wikidata | CC0 |
| Storia e clima delle città | Wikipedia (italiano o inglese, come la guida) | CC BY-SA 4.0 |
| Cucina, tradizioni, media e telecomunicazioni nelle guide | Wikipedia, voce della regione (italiano o inglese, come la guida) | CC BY-SA 4.0 |
| Popolazione, capitale e coordinate delle città | Wikivoyage e Wikidata | CC BY-SA 4.0 e CC0 |
| Fatti rapidi: capitale, prefisso telefonico, lato di guida e i campi che la pagina di Wikivoyage non ha | Wikidata | CC0 |
| Fama e patrimonio dei punti di interesse (bene tutelato, patrimonio dell'umanità UNESCO; Pocket Travel non è affiliata all'UNESCO) | Wikidata; il patrimonio UNESCO anche dal tag `ref:whc` di OpenStreetMap | CC0, ODbL |
| Vaccinazioni per il viaggio | Travel.gc.ca e TravelHealthPro, riformulati; per la polio in ingresso di Egitto, India, Nepal e Iran France Diplomatie e GOV.UK | Open Government Licence - Canada 2.0 e v3.0, Licence Ouverte 2.0 |
| Consigli di viaggio delle guide in inglese | Travel.gc.ca; gov.uk Foreign travel advice (FCDO) per Palestina, Pitcairn e Wallis e Futuna e, per tutti i paesi, per ingresso e assistenza consolare dei britannici | Open Government Licence - Canada 2.0 e v3.0 |
| Tassi di cambio indicativi nei fatti rapidi | Frankfurter (media dei tassi delle banche centrali; il peso cubano dalla Banca Centrale di Cuba), file firmato pubblicato ogni giorno | libero da usare |
| Meteo | Open-Meteo, scaricato dall'app mentre si legge la guida | CC BY 4.0 |
| Allerte in corso | GDACS, U.S. Geological Survey, Meteoalarm (Europa), National Weather Service e centri tsunami del NOAA, Environment and Climate Change Canada, GeoNet (Nuova Zelanda), Japan Meteorological Agency, scaricati dall'app | termini d'uso GDACS, pubblico dominio (USGS, NOAA), termini di Meteoalarm (equivalenti a CC BY 4.0), licenza d'uso dei server di dati di ECCC, CC BY 3.0 NZ, condizioni d'uso della JMA (compatibili con CC BY 4.0) |
| Numeri di emergenza | tabella fissa costruita da fonti governative (Canada, Regno Unito) e confrontata con Wikipedia, Wikidata e Wikivoyage | varie (Open Government Licence, CC BY-SA, CC0) |

I dati partono da fonti aperte, passano dalla pipeline nei workflow di GitHub e arrivano all'app come file statici firmati: pacchetti nelle release, catalogo su GitHub Pages.

```mermaid
flowchart LR
    accTitle: Percorso dei dati
    accDescr: OpenStreetMap, Wikivoyage, Wikidata, Overture e i feed GTFS entrano nella pipeline di publish-regions, che pubblica i pacchetti nelle release di GitHub e il catalogo firmato su GitHub Pages; l'app scarica il catalogo, ne verifica la firma e poi scarica i pacchetti.
    osm["OpenStreetMap"] --> pipe["Pipeline<br/>publish-regions"]
    wv["Wikivoyage"] --> pipe
    wd["Wikidata"] --> pipe
    ov["Overture Maps"] --> pipe
    gtfs["Feed GTFS"] --> pipe
    pipe --> rel["Release di GitHub<br/>pacchetti delle regioni"]
    pipe --> pages["GitHub Pages<br/>catalogo firmato"]
    pages --> app["App: verifica la firma"]
    rel --> app
```

## File statici, senza server

Tutto è pubblicato come file statici su GitHub. Il catalogo (`manifest.json`, `transit.json` e `address-grid.json`) sta su GitHub Pages. I pacchetti sono allegati delle release del repository. Non c'è niente da mantenere acceso, e nessun dato degli utenti passa dal progetto. Il catalogo e gli altri indici JSON sono firmati, e l'app rifiuta quelli senza una firma valida (vedi [[Privacy e sicurezza|Privacy-e-sicurezza]]).

### Il limite di 1000 file per release

Una release di GitHub regge al massimo 1000 file. Per questo i pacchetti delle regioni sono distribuiti su 32 release (`region-data-r00` … `region-data-r31`). Ogni regione sta sempre sulla stessa release, scelta in base al suo identificativo. Ne risultano circa 140 file per release: c'è margine per il doppio delle regioni senza dividere nulla a mano. La rete stradale solo per l'auto sta su altre 32 release parallele (`region-data-car-r00` … `region-data-car-r31`).

Le release per continente, usate in precedenza, si svuotano man mano che le regioni si rigenerano, e si tolgono quando restano vuote. I file vecchi si tolgono solo quando né il catalogo nuovo né quello precedente li usano: così chi sta scaricando durante l'aggiornamento non resta a metà.

## Contenuti di una regione

### Elenco delle nazioni

Nella schermata **Nazioni** le nazioni scaricate hanno gli stessi nomi e gli stessi gruppi dei continenti. Le regioni di una nazione divisa (Francia, Stati Uniti, Guinea Equatoriale) stanno sotto il nome della nazione, anche quando nella sezione ce n'è una sola. Ogni gruppo conta le regioni della sua sezione; il contatore delle nazioni scaricate conta le nazioni. Tra le scaricate le regioni sono aperte di default, e le nazioni da aggiornare vengono prima.

<img src="https://raw.githubusercontent.com/miracle091/pocket-travel/main/docs/images/regions.png" width="270" alt="Nazioni scaricate e le altre divise per continente, con la ricerca in cima e il pulsante per la mappa delle nazioni" />

### Contenuti che si scaricano a parte

Ogni regione ha contenuti che si scaricano e si aggiornano da soli, ognuno a parte, dal foglio **Contenuti per <regione>**:

<img src="https://raw.githubusercontent.com/wiki/miracle091/pocket-travel/images/contenuti-monaco.png" width="270" alt="Contenuti di Monaco: Mappa e Mappa leggera, Rete stradale con la scelta tra Auto, Bici e piedi e Tutti, Punti di interesse, Punti di interesse extra, Numeri civici e Mezzi pubblici con la rete degli autobus CAM, ognuno con il peso e il pulsante per scaricarlo o eliminarlo" />

- mappa: estratta sul dispositivo dalla build di Protomaps, solo per il rettangolo della regione;
- punti di interesse e punti di interesse extra (fontanelle, tavoli da picnic… facoltativi), in un formato compatto: categorie come codici, coordinate come numeri interi;
- guide delle città: le pagine delle città della regione, dal dump settimanale di Wikivoyage;
- numeri civici: composti sul dispositivo da celle condivise tra regioni (vedi [[Numeri civici a celle|Dati-e-pacchetti#numeri-civici-a-celle]]);
- rete stradale: segmenti di BRouter ritagliati sulla regione, per calcolare i percorsi;
- mappa d'insieme: una mappa a bassa risoluzione (al massimo 10 MB) che arriva sempre con la regione;
- mezzi pubblici: gli orari delle reti della regione, una per pacchetto.

I contenuti sono separati perché l'Italia completa pesa gigabyte, ma a chi servono solo la guida e i ristoranti bastano pochi megabyte.

### Rete stradale

I segmenti di BRouter (il motore che calcola i percorsi senza rete) sono ritagliati sulla regione: il Lussemburgo scende da 415 a 6 MB.

La pipeline controlla che ogni segmento di brouter.de abbia la stessa versione maggiore dei lookups di `lookups.dat` dell'app (oggi 11). I lookups sono la tabella che traduce i tag di OpenStreetMap nei codici dei segmenti. Con una versione diversa BRouter non leggerebbe il segmento: la regione non si ripubblica e resta il pacchetto precedente. Con la sola versione minore più alta c'è un avviso.

La rete stradale non è nel download normale ("Scarica"). Si aggiunge dai Contenuti della regione, dal Navigatore o, con "Percorsi di navigazione" attivo, con ogni regione.

#### Varianti per modo

Nei Contenuti si sceglie per quali modi serve la rete stradale:

- **Auto** scarica solo le strade per l'auto. Pesa circa il 60% della rete completa: dal 24% all'89% sulle 90 regioni del catalogo del 4 ottobre 2026, con una mediana del 57%. L'Italia del nord-est scende da 199 a 86 MB.
- **Bici e piedi** e **Tutti** scaricano il pacchetto completo, che vale per ogni modo. Una variante senza auto risparmierebbe solo lo 0,7%.

Le due varianti hanno gli stessi nomi di file e la stessa versione. La loro preparazione sul dispositivo è separata: un download annullato non fa fallire il controllo dell'impronta di quello dell'altra variante. La variante installata si registra da ciò che si è scaricato, non dalla scelta del momento. Cambiare scelta con la rete stradale installata la riscarica.

Senza una scelta nei Contenuti la variante segue i modi di spostarsi (`RoutingVariantChoices`):

- solo auto o camper: la variante per l'auto;
- solo modi senza motore: il pacchetto completo, con "Bici e piedi";
- scelte miste: "Tutti".

Una scelta nei Contenuti vince sempre. Dal Navigatore, a piedi o in bici, "Scarica" prende sempre il pacchetto completo.

### Mezzi pubblici

Ogni rete di mezzi pubblici è un contenuto a parte, con 90 giorni di orari in `transit.db`. Reti incluse ed escluse, scelta delle reti, tempo reale e versione del contenuto sono in [[Mezzi pubblici|Mezzi-pubblici#dati-degli-orari]].

### Download nel primo avvio

Nel primo avvio si possono già scaricare più regioni. In cima ci sono quelle del proprio paese e dei paesi vicini, cioè quelle il cui rettangolo tocca quello del paese: non c'è una tabella dei confini. Seguono una ricerca e, per ogni regione scelta, i pacchetti da scaricare, con il totale dei MB.

I pacchetti proposti seguono i modi di spostarsi:

- gli orari dei mezzi pubblici con un modo senza auto (a piedi, in bici, escursionismo o con i mezzi pubblici);
- la rete stradale con "Percorsi di navigazione".

Con "Scarica e continua" i download partono in background, e il primo avvio va avanti senza aspettarli.

Nell'elenco delle nazioni una regione in download o in coda sta già tra le scaricate. I download hanno il tag `region-download` e uno con il proprio `regionId`, letti da `RegionSyncScheduler.observeDownloadingRegions`. Senza catalogo (offline, o non ancora letto) l'elenco mostra le nazioni installate con il nome tradotto nella lingua dell'app. Nel primo avvio i nomi delle nazioni seguono la lingua scelta al primo passo, non quella del dispositivo.

Le bandiere sono vettoriali e mostrate in un cerchio. Larghezza e altezza seguono la proporzione del disegno. Con un'altra proporzione il cerchio schiaccerebbe ai lati alcune bandiere, come quelle delle Isole Cook e di Montserrat (3:2 su un disegno 2:1).

### Solo una zona delle nazioni grandi

Per una regione con un rettangolo di oltre 200.000 km² (Italia, Spagna, Francia...) "Scarica" chiede se scaricare tutta la nazione o una zona. La zona è l'area visibile di una mappa a schermo intero con città e strade principali. La mappa si sposta e si ingrandisce con il doppio tocco e il pizzico; sotto c'è la misura ("Circa 1005 × 1315 km").

Della zona si scaricano mappa, rete stradale (solo le tile `.rd5` che la toccano) e numeri civici (solo le sue celle). Punti di interesse e guide restano di tutta la nazione. La zona (`RegionZonePreferences`, `RegionManifestEntry.restrictedTo`) vale per ogni download della regione, aggiornamenti compresi. Nell'elenco vale anche per le dimensioni e per la versione dei numeri civici.

La zona può prendere anche altre nazioni del catalogo, per esempio San Marino. La loro parte si stima su una griglia di punti, in cui il mare non conta. L'app elenca queste nazioni e propone "Solo <nazione più presente>" o "Scarica tutto". "Scarica tutto" non riduce alla zona le nazioni vicine già scaricate per intero.

Nei Contenuti la riga "Zona" cambia la zona: mappa e rete stradale si rifanno subito, riusando quello che c'è già.

### Fasi del download

Dopo il download dei file e l'estrazione della mappa, la notifica e la riga della nazione mostrano "Installazione…" senza percentuale, mentre si importano punti di interesse e guide. Così non restano ferme al 100%.

Una chiusura dell'app a metà lavoro non lascia pacchetti incompleti:

- se il sistema chiude l'app durante l'estrazione della mappa, il file temporaneo dell'estrazione (`.tiles.tmp`, decine di MB) si cancella al tentativo successivo;
- se l'app si chiude fra la cancellazione dei file di un pacchetto e la sua rimozione dal database, all'avvio `RegionStartupRecovery` dimentica i pacchetti registrati senza file sul disco. Così non restano "Installato · 0 B", e il Navigatore propone di scaricare la rete stradale;
- senza `addresses.pmtiles` le celle dei numeri civici si scaricano tutte, invece di risultare già installate.

I file da 32 MB in su si scaricano su 4 connessioni, a segmenti da 16 MB, con la ripresa dai segmenti finiti, come i modelli dell'assistente (vedi [[Download dei modelli|Assistente-IA-modelli-e-addestramento#download-dei-modelli]]). Un server che non risponde alle richieste a intervalli si usa su una connessione sola.

Android può limitare la rete dell'app con Risparmio dati o con il firewall del telefono. In quel caso il motivo e il pulsante per le impostazioni compaiono:

- sotto la riga della nazione, nell'elenco e in Aggiornamenti;
- nel Navigatore, quando scarica la rete stradale, anche se a fallire è la lettura del catalogo;
- in Aggiornamenti, per l'APK dell'app;
- nell'elenco delle nazioni, al posto di «Catalogo non raggiungibile», quando il catalogo non si legge.

Il Risparmio dati conta solo se la rete attiva è a consumo. Con l'app in primo piano non blocca mai: la lettura del catalogo (elenco delle nazioni, «Scarica la mappa», rete stradale del Navigatore) dà il suo messaggio solo per il sospetto di un blocco della rete dell'app. Dopo un blocco della rete i file già scaricati restano nella cartella di appoggio e servono al nuovo tentativo. Se la nazione installata non è più nel catalogo, «Scarica la mappa» dice «Il catalogo non offre più la mappa di questa nazione», invece di «Impossibile contattare il catalogo delle nazioni».

### Isole e città autonome

Le **Isole Canarie** sono una regione a sé (la Spagna arriva fino allo stretto di Gibilterra), con gli orari dei traghetti Fred. Olsen fra le isole. **Ceuta** e **Melilla**, le città autonome spagnole in Africa, sono due regioni del gruppo "Ceuta e Melilla". Hanno la bandiera spagnola e i punti di interesse tagliati sul confine della Spagna.

Gli **arcipelaghi lontani** dalla loro nazione sono regioni a sé nel gruppo della nazione:

- San Andrés e Providencia per la Colombia;
- Azzorre e Madeira (con le Selvagge) per il Portogallo;
- Galápagos per l'Ecuador;
- Isola di Pasqua e Juan Fernández per il Cile;
- Bioko e Annobón per la Guinea Equatoriale;
- Lord Howe per l'Australia.

Un rettangolo della nazione steso sull'oceano fino alle isole sarebbe soprattutto mare. La regione principale ha solo il nome della nazione ("Portogallo" accanto ad "Azzorre"). Fa eccezione la Guinea Equatoriale, dove si chiama "Río Muni" perché la capitale Malabo è su Bioko. Rodrigues è nella regione di Mauritius. Agaléga resta fuori: in OpenStreetMap non ha punti di interesse.

## Guide: un pacchetto per tutto il mondo

Le guide sono un pacchetto unico per tutto il mondo. Pesano poco: circa 2,6 MB compresse in italiano e 4,5 MB in inglese. Così si può leggere la guida di qualunque nazione, comprese le sezioni "Cosa vedere" e "Cosa fare" della nazione.

Lo stesso `guides.db` (e `guides-en.db`) contiene anche:

- la tabella delle ambasciate e dei consolati di tutto il mondo (vedi [[Ambasciate e consolati da Wikidata|Dati-e-pacchetti#ambasciate-e-consolati-da-wikidata]]);
- le sezioni delle pagine tematiche di Wikivoyage su salute, jet lag, documenti, truffe, telefono all'estero e simili: dieci pagine in italiano, undici in inglese con le mance.

Le sezioni tematiche hanno regionId `_general`, e l'assistente le usa per le domande generali (vedi [[Guida generale|Assistente-IA-ricerca-del-contesto#guida-generale]]). Pesano circa il 5% del file compresso. Una pagina non scaricata riprende le sezioni già pubblicate.

Se due aggiornamenti delle guide partono insieme, il secondo non riscarica e non reimporta le guide. Un download interrotto in una lingua non rovina quello nell'altra.

## Ambasciate e consolati da Wikidata

OpenStreetMap ha molte rappresentanze diplomatiche, ma spesso senza tipo, sito o email, e in molti paesi ne mancano. Per questo le guide portano anche la tabella `diplomatic_missions`: circa 10 mila ambasciate, consolati generali e consolati da **Wikidata** (CC0).

Ogni riga ha paese che invia e paese che ospita (codici ISO), tipo, nome in italiano e in inglese (o, se mancano, in un'altra lingua), città, indirizzo, telefono, sito, email e, quando ci sono, le coordinate.

### Nella pipeline

`wikidata_missions.py` interroga l'endpoint SPARQL di Wikidata (SPARQL è il linguaggio di interrogazione dei suoi dati). Usa una query per tipo e una per proprietà: una sola query con tutti gli `OPTIONAL` va in timeout. Lo script scarta le missioni chiuse (data di fine passata) e quelle senza codice ISO del paese. Ha un tetto di 15 minuti in tutto. Rifiuta un risultato sotto le 6000 righe, che sarebbe quasi certamente un errore.

I valori si controllano prima di scriverli: le righe con colonne sbagliate o campi obbligatori vuoti si saltano, le coordinate fuori dai limiti si tolgono. Il file si scrive in modo atomico. Se Wikidata non risponde, si ricopia la tabella dal `guides.db` già pubblicato. Senza nemmeno quella le guide escono senza tabella, con un avviso: non falliscono mai per questo.

### Sul dispositivo

Come la Guida fonde e ordina le rappresentanze è in [[Ambasciate e consolati|Schermata-Guida#ambasciate-e-consolati]].

## Vaccinazioni per il viaggio

Le vaccinazioni si calcolano sul dispositivo con le tabelle `vacc_*` del pacchetto delle guide; schermata e regole sono in [[Vaccinazioni|Schermata-Guida#vaccinazioni]].

### Dati

I dati sono file TSV curati a mano nel repository: febbre gialla in ingresso, in uscita e per rischio, polio, requisiti speciali come Hajj e Umrah, vaccini raccomandati per paese. Contengono tutte le righe, non solo quelle delle regioni pubblicate, perché partenza e scali possono essere paesi senza regione.

Le fonti sono Travel.gc.ca (Open Government Licence - Canada 2.0) e TravelHealthPro (Open Government Licence v3.0), riformulate. `vaccinations_draft.py` produce solo bozze da rivedere a mano. I paesi dubbi sono stati riletti a uno a uno sulle due fonti (4 ottobre 2026, 25 paesi).

### Polio in ingresso senza elenco

Egitto, India, Nepal e Iran possono chiedere la vaccinazione a chi arriva da paesi in cui circola la polio. Nessuna fonte aperta e attuale dice da quali paesi (una ventina di fonti cercate l'8 ottobre 2026).

Per questi quattro paesi `polio-entry.tsv` ha una riga con provenienza `UNLISTED`. Le fonti sono France Diplomatie per l'Egitto e GOV.UK per gli altri. La riga diventa una voce "da valutare" per qualunque partenza, con il link al sito degli esteri della nazionalità scelta (o a GOV.UK, con la nota che i requisiti sono per i britannici). Le app precedenti leggono `UNLISTED` come un paese inesistente, e ignorano la riga.

### Controllo settimanale delle fonti

Il job `vaccinations-check` di `publish-regions.yml` gira il lunedì e nelle esecuzioni manuali. Confronta con un'istantanea nel repository:

- Travel.gc.ca: febbre gialla, polio (compresa la sezione polio della pagina d'ingresso) e vaccini per paese;
- il PDF saudita per Hajj e Umrah.

Controlla anche che l'OMS non abbia pubblicato uno statement sulla polio più recente di quello registrato. Se qualcosa è cambiato, lascia un avviso e il resoconto nel riepilogo dell'esecuzione. Non tocca i TSV e non blocca la pubblicazione, perché i dati si aggiornano a mano.

## Meteo, allerte e dati delle città

### Meteo

I dati vengono da Open-Meteo (CC BY 4.0, senza chiave né account), chiesti dall'app senza passare dal progetto; riquadro e cache sono in [[Meteo|Schermata-Guida#meteo]].

### Allerte in corso

Le allerte del riquadro vengono da queste fonti, lette dall'app; riquadro, scelta e notifiche sono in [[Allerte in corso|Schermata-Guida#allerte-in-corso]].

#### Fonti per tutto il mondo

- Catastrofi di GDACS (Global Disaster Alert and Coordination System): arancioni e rosse di ogni tipo; verdi solo per cicloni, alluvioni, vulcani e siccità, perché gli incendi verdi sono centinaia a settimana.
- Terremoti dello U.S. Geological Survey: feed del giorno da magnitudo 2,5 e feed settimanale dei terremoti significativi.
- Per tutte le regioni, gli ultimi messaggi CAP (Common Alerting Protocol, il formato standard delle allerte) dei due centri tsunami del NOAA: allerte, allerte preventive, attenzione e minacce, mai i messaggi informativi.

#### Meteoalarm in Europa

In Europa le allerte meteo vengono da Meteoalarm, con una richiesta per nazione. Le regioni che sono una parte della nazione tengono solo le loro aree dell'allerta (`MeteoalarmZones.kt`). EMMA_ID è il codice di Meteoalarm per le aree di allerta.

- Azzorre e Madeira si riconoscono dal nome dell'area.
- Canarie (EMMA_ID da ES120 a ES132 a terra, da ES879 a ES889 sulla costa), Ceuta (ES250, ES871) e Melilla (ES251, ES872) hanno un codice proprio (`ic`, `ea`), ma leggono il feed della Spagna.
- Svalbard e Jan Mayen (codice `sj`, feed della Norvegia) si riconoscono dal poligono dell'allerta, perché il feed norvegese non ha codici di area: valgono le allerte a nord di 74°N o a ovest di Greenwich.
- Ogni regione della Francia riconosce i suoi dipartimenti dal codice NUTS3 del 2010 (la classificazione statistica europea delle province), che il feed francese dà al posto di EMMA_ID.

Le regioni Portogallo, Spagna e Norvegia non ricevono le aree delle isole, di Ceuta e di Melilla. Nelle regioni grandi un'allerta con un codice sconosciuto resta.

#### Servizi nazionali

Nelle regioni dei servizi nazionali si aggiungono le loro allerte:

- National Weather Service, per lo stato degli Stati Uniti (`area=` con il codice dello stato, User-Agent con il contatto del progetto). Restano fuori le allerte solo per il mare, come Gale Warning e Small Craft Advisory.
- Environment and Climate Change Canada, per il rettangolo della regione (MSC GeoMet, collezione `weather-alerts`). Il testo inglese della fonte sta sempre sotto il titolo.
- GeoNet, per i vulcani della Nuova Zelanda dal livello di allerta 2.
- Japan Meteorological Agency, per tutto il Giappone, con un file `map.json` di circa 150 kB. Entrano allerte, allerte di pericolo e allerte speciali, mai le segnalazioni. I nomi inglesi delle zone vengono da una tabella copiata da `area.json`.

### Storia e clima delle città

Le sezioni vengono dalla voce di Wikipedia della città (IT o EN, come la guida). La voce si trova dal sitelink di Wikidata della pagina di Wikivoyage, cioè dal collegamento che Wikidata tiene tra le voci dello stesso argomento. Si legge dall'API di Wikipedia, a lotti, perché i dump completi (5 e 24 GB) non stanno nei runner.

Le sezioni sono nuove righe di `cities.db`, nelle categorie `STORIA` e `CLIMA`, con la voce come fonte. Della Storia si tiene l'inizio, fino all'ultimo paragrafo entro 4.000 caratteri. Le app vecchie saltano le categorie che non conoscono. Un errore di rete lascia la città senza le due sezioni, mai senza guida. Il tempo è limitato a 20 minuti per shard (la parte delle regioni elaborata da un job) e per lingua.

### Medie mensili delle città

La tabella climatica viene dallo stesso wikitext della voce (wikitext è il testo sorgente delle pagine wiki):

- in italiano `{{ClimaAnnuale}}`, con i mesi in parametri separati o in elenco;
- in inglese `{{Weather box}}`, con °F e pollici convertiti, o un template a parte come `{{Paris weatherbox}}`, letto con una richiesta in più.

La tabella diventa `city_climate` in `cities.db`: massima, minima, pioggia in mm e giorni di pioggia per città e mese, con la voce come fonte. Se la voce ha più tabelle (una per stazione), vale la prima. Su 25 città italiane la tabella c'è in 22 voci italiane e in 23 inglesi.

Il riquadro della guida della città è in [[Medie mensili|Schermata-Guida#medie-mensili]].

### Sezioni di Wikipedia nelle guide

Le sezioni vengono dalla voce di Wikipedia della regione (IT o EN, come la guida). La voce si trova allo stesso modo, dalla pagina di Wikivoyage in inglese. Si prendono queste sezioni:

- in italiano Gastronomia o Cucina, Tradizioni e Festività, Media o Mezzi di comunicazione, Telecomunicazioni o Comunicazioni;
- in inglese Cuisine, Traditions, Holidays e Festivals, Media, Telecommunications o Communications.

Sono righe di `guides.db` nelle categorie che l'app ha già (Cibo e bevande, Usi e costumi, Vita quotidiana, Connettività). Stanno in fondo alla guida, con la voce come fonte, anche dove Wikivoyage ha la categoria. Le versioni dell'app che mostrano le fonti di Wikipedia le vedono senza aggiornamento.

Le sezioni più corte di 200 caratteri (di solito il solo rimando alla voce a parte) si scartano. Le lunghe si fermano all'ultimo paragrafo entro 4.000 caratteri. Una voce non letta lascia le sezioni già pubblicate. Con le voci di ottobre 2026 ci sono circa 250 sezioni di 160 regioni in italiano, e 390 di 250 regioni in inglese.

### Termini locali

I termini locali sono piatti, bevande, feste, usanze, abiti e strumenti che la guida della regione nomina. Ognuno ha l'introduzione della sua voce di Wikipedia (fino a 600 caratteri), l'indirizzo e la revisione della voce. Li produce `local_terms.py`, nella tabella `guide_terms` di `guides.db`.

#### Da dove vengono i termini

La prima fonte sono le categorie di Wikipedia del paese che Wikidata collega agli argomenti del paese (P971) e alla sua cucina. Un termine vale se la guida lo nomina come parola intera, con il titolo della voce o con un suo redirect (un titolo alternativo che porta alla stessa voce). Si scartano elenchi, disambigue, persone, luoghi e i nomi che sono il titolo di un'altra voce. Il nome mostrato è quello che usa la guida.

La seconda fonte sono i testi in grassetto o corsivo delle sezioni su mangiare, bere, eventi, acquisti e usanze. Entrano se sono voci di Wikipedia legate al paese su Wikidata (paese d'origine, o paese se non sono un luogo), e se sono di un tipo da cibo, feste, abiti o strumenti. Sulle dieci nazioni di prova aggiunge 12 termini in italiano e 14 in inglese.

#### Voci scartate

Le voci generiche si scartano con il numero di lingue in cui Wikipedia ha la voce (`sitelinks`, nella stessa richiesta a Wikidata):

- nella prima fonte, le voci con 80 lingue o più e nessun paese (Natale, Capodanno, Ginger) e gli elenchi («Public holidays in India»);
- nella seconda fonte, le voci con almeno due paesi d'origine e 80 lingue o più (caffè, sidro).

Su 21 regioni in italiano e 23 in inglese (19 novembre 2026) questo filtro toglie 17 termini su 349 in italiano e 43 su 742 in inglese. La precisione, su 50 termini per lingua controllati a mano, è del 94-96% in italiano e del 90-94% in inglese. Il filtro perde anche alcune voci giuste senza paese su Wikidata (Biryani, Shinto, Epifania e Ognissanti in Italia).

Si scartano anche le cucine di un paese, i festival di musica e cinema e le voci che su Wikidata sono luoghi, enti, imprese, edifici o programmi televisivi. Vale anche quando il tipo è più specifico, come un birrificio o una catena di pizzerie.

#### Precisione misurata

- Sui termini inglesi delle regioni rilette il 20 novembre 2026 la precisione è del 94% su 300 termini controllati a mano. Si contano come giuste anche le voci su un piatto di più paesi (Goulash, Strudel).
- Su dieci nazioni di prova (novembre 2026) escono circa 190 termini in italiano e 400 in inglese. La precisione è del 96-98% su 100 termini per lingua controllati a mano. Il Marocco ne ha 0.

#### Regioni lette a ogni esecuzione

Una regione non letta tiene i termini già pubblicati. Ogni esecuzione ha 20 minuti per lingua, che non bastano per tutte le regioni. Si leggono prima le regioni mai lette, poi quelle lette meno di recente. L'ordine sta nella tabella `guide_terms_read` di `guides.db`, che l'app non legge.

#### Termini nella Guida

Come la Guida mostra i termini è in [[Termini locali|Schermata-Guida#termini-locali]].

### Città principali e coordinate

Il riquadro delle città mostra le cinque più popolose, con una stella sulla capitale. Popolazione e capitale vengono da Wikivoyage (campo "Abitanti") o da Wikidata (P1082 e P36), e finiscono in `cities.db`.

Le coordinate vengono da Wikidata (P625), con la stessa richiesta della popolazione. Stanno nelle colonne `latitude` e `longitude` di `cities.db`, ripetute su ogni sezione della città come la popolazione. Servono all'assistente per la distanza tra due città (vedi [[Distanza tra due città|Assistente-IA-ricerca-del-contesto#distanza-tra-due-città]]).

Le coordinate arrivano man mano che le regioni si rigenerano. L'app legge anche i `cities.db` senza le colonne, e lì le città restano senza coordinate. Un errore di rete lascia le coordinate già presenti nel file.

## Due lingue

Guide e città esistono in italiano e in inglese. Quelle inglesi vengono dalle **pagine di Wikivoyage in inglese**, non sono tradotte dall'italiano: sono testi scritti da madrelingua, spesso molto più ricchi. La sezione "Acquisti" della Germania, per esempio, ha 734 caratteri in italiano e 21.000 in inglese.

### Pacchetti per lingua

- Guide: un pacchetto a parte (`guidesEn` nel catalogo), non una colonna "lingua" nello stesso file, perché le app vecchie importerebbero anche le righe inglesi. L'app scarica quello della lingua scelta e, cambiando lingua, riscarica subito l'altro (pochi MB).
- Città: un pacchetto inglese per regione (`citiesEn`).

Le versioni installate portano la lingua davanti ("en-…"). Guide italiane e inglesi escono nella stessa pubblicazione con la stessa versione: senza il prefisso, un cambio di lingua non farebbe riscaricare nulla.

### Città nella regione giusta

Sul Wikivoyage inglese le pagine non dicono direttamente in che paese sono. La città si riconosce dal modello `{{usablecity}}`/`{{guidecity}}`, e si risale `{{isPartOf}}` fino alla prima regione del catalogo: Kyoto → Kyoto (prefecture) → … → Japan. Tenerife si ferma alle Canarie e non entra anche nella Spagna.

Sul Wikivoyage italiano conta il Quickbar della città: la Regione o lo Stato federato, se sono una regione del catalogo, vengono prima dello Stato. Tutto il dump inglese (130 MB) si legge in circa 40 secondi.

### Fatti rapidi

I campi della pagina di Wikivoyage italiana vengono prima, perché sono più ricchi: lingue regionali, prese per nome, fusi orari dei paesi grandi. Nella guida italiana sono lingua, elettricità, fuso orario e valuta.

Le pagine inglesi non hanno questi campi nel testo: li prendono da Wikidata quando si aprono. La guida inglese prende dalla pagina italiana elettricità e fuso orario, solo se sono valori neutri ("230V/50Hz", "UTC+1"); le prese "europea" e "britannica" si traducono. Prende anche la lingua, tradotta con i nomi delle lingue del JDK.

Il resto viene da **Wikidata** (CC0): capitale, prefisso telefonico, lato di guida e i campi che la pagina non ha. I dati stanno in `countries.tsv`, un file curato con una riga per regione, che `wikidata_countries.py` rigenera a mano. Negli stati USA, nelle province del Canada e della Cina, nelle regioni della Francia e nelle Canarie capitale e fuso orario sono quelli della regione.

Una tabella di correzioni nello script copre le lacune e gli errori noti di Wikidata (fusi orari, valute, prese). I numeri di emergenza restano quelli della tabella curata.

### Tasso di cambio

Il tasso viene da `exchange-rates.json`, firmato e pubblicato ogni giorno sulla release `app-status` (vedi [[Pubblicazione|Pubblicazione]]). Come la Guida lo mostra è in [[Tasso di cambio|Schermata-Guida#tasso-di-cambio]].

### Consigli di viaggio nelle guide inglesi

#### Sezioni da travel.gc.ca

`build-guides.sh en` scarica per ogni paese il JSON open data di travel.gc.ca. `GenerateTravelAdvice.kt` ne fa quattro sezioni, ognuna con il link alla pagina e la data di aggiornamento:

- sicurezza, con il livello di rischio e gli avvisi per le zone da evitare in testa;
- leggi e cultura;
- catastrofi naturali e clima;
- salute.

Restano fuori ingresso e uscita, uffici consolari, i vaccini (stanno nella schermata Vaccinazioni) e le frasi scritte per i canadesi. Della salute restano gli avvisi di epidemia, le strutture sanitarie, le medicine e, per ogni malattia, il rischio nel paese, senza la prevenzione uguale per tutti. L'avviso generico di travel.gc.ca sulle misure per l'Ebola resta solo nei paesi africani e dove la parte salute della pagina nomina l'Ebola.

#### Paesi che il Canada non copre

Palestina, Pitcairn e Wallis e Futuna prendono le stesse sezioni dalla pagina FCDO della GOV.UK Content API, senza le parti per i britannici. La pagina FCDO copre "Israel and Palestine". Le zone e i rischi solo israeliani vanno in una sezione con il link che finisce in `#for-nationality=IL`. Questa sezione si mostra, anche all'assistente, solo con la nazionalità israeliana; gli altri vedono un rimando alla guida di Israele. Le app precedenti non conoscono questo suffisso: guide e app vanno pubblicate insieme.

#### Sezioni per una sola nazionalità

Per tutti i paesi, le parti che i due governi scrivono per i propri cittadini diventano sezioni visibili solo con quella nazionalità, anche all'assistente:

- dalla pagina FCDO di ogni paese, "Entry requirements" e "Getting help", per intero, anche con il titolo scritto con spazi o maiuscole diverse. Il link finisce in `#for-nationality=GB`. Gli slug sono in `fcdo-slugs.tsv`; Groenlandia e Fær Øer usano la pagina della Danimarca, Svalbard quella della Norvegia, che ne parlano nella parte sull'ingresso;
- da travel.gc.ca, ingresso e uscita e gli uffici consolari, con il link che finisce in `#for-nationality=CA`.

Il testo canadese sull'assistenza consolare nomina il centro di emergenza di Ottawa senza numeri. La pipeline aggiunge subito dopo quella frase telefono, SMS ed email, letti a ogni aggiornamento dalla pagina di travel.gc.ca sull'assistenza d'emergenza. Se la pagina non si scarica, restano quelli già pubblicati.

#### Misure e fonti mostrate

Sui dati del 17 ottobre 2026 sono 680 sezioni britanniche e 668 canadesi, +0,27 MB di `guides-en.db` compresso. Le guide italiane non hanno le sezioni per una sola nazionalità.

Nelle Fonti e nelle citazioni dell'assistente le sezioni compaiono come consigli del Governo del Canada o del Regno Unito. Nelle Fonti il Regno Unito ha una riga per ciascuna delle sue pagine: sicurezza, salute e, con la nazionalità britannica, requisiti d'ingresso e assistenza consolare.

### Consigli aggiornati dopo il pacchetto

Con la rete la guida inglese controlla se l'FCDO ha consigli più recenti del pacchetto: vedi [[Consigli di viaggio aggiornati|Schermata-Guida#consigli-di-viaggio-aggiornati]].

### Consigli al più una volta a settimana

Il testo di travel.gc.ca cambia per quasi tutti i paesi ogni due settimane, il rischio di rado. La tabella `travel_advice_meta` di `guides-en.db` tiene livello di rischio, avvisi e data di download per regione; le app la ignorano.

La pipeline tiene il `guides-en.db` pubblicato quando sono cambiati solo i consigli, scaricati da meno di 7 giorni, senza cambi di rischio. Un cambio di rischio pubblica subito, con un avviso nel job; così fa anche un cambio di Wikivoyage. Un paese non scaricato tiene i consigli pubblicati. Con i consigli `guides-en.db` pesa 20,5 MB (3,8 MB compresso).

### Cambio di lingua

Dopo un cambio di lingua l'elenco delle nazioni rilegge il catalogo. Le città installate nell'altra lingua risultano da aggiornare. Un download prende sempre le città della lingua attuale, anche se parte prima che l'elenco si sia riletto.

Guide e città si riscaricano da sole (`LanguageChangeReload` in `core/sync`; la parte dell'app che reagisce al cambio è descritta nella pagina [[Architettura|Architettura]]). Mappa, rete stradale, punti di interesse, numeri civici e orari sono uguali in ogni lingua e restano. Allerte e meteo non dipendono dalla lingua: le richieste non la contengono, e l'app scrive i testi nella lingua attuale quando li mostra.

Le città installate nell'altra lingua si confrontano con il catalogo salvato, senza rete. Il `manifest.json` (circa 3,7 MB) si scarica solo se c'è qualcosa da riprendere. Si salta una regione che nel catalogo non ha le città nella lingua nuova: tiene quelle che ha.

Ogni regione è un download del solo pacchetto delle città: fino a 5 MB su qualunque rete, sopra solo con il Wi-Fi, come le guide. Un cambio di lingua successivo annulla i download ancora in coda (tag `cities-language-reload`).

#### Copie delle città

Ogni pacchetto delle città scaricato resta anche come file compresso (`cities-copies/<sha256>` nella cartella della regione, `CityPackageCopies`). Al ritorno a una lingua già usata la ricarica lo reinstalla senza rete; senza rete usa le versioni del catalogo salvato. Oltre 20 MB in tutto si tolgono le copie usate meno di recente.

Le copie contano nella dimensione delle città della regione (`RegionStorage.CITIES_COPIES_DIR`). La dimensione si legge dal disco ogni volta che l'elenco delle nazioni o Spazio di archiviazione la mostrano (`RegionRepository.regionBytes`), perché il download di un'altra regione può togliere delle copie. Le copie si cancellano con le città o con la regione.

### Consigli del Governo del Canada nelle guide italiane

Le guide italiane hanno in fondo i consigli del Governo del Canada tradotti dall'inglese con un modello IA, e le sezioni di Wikivoyage povere sostituite da quelle inglesi tradotte. Modello, controlli e asset sono descritti in [[Traduzione delle guide|Traduzione#traduzione-delle-guide-nella-pipeline]].

## Punti di interesse: cosa portano

### Categorie: una lista bianca

Le categorie si decidono in `core:poi`, un modulo condiviso con la pipeline. "Da vedere" è diviso per tipo. Le regole sono una **lista bianca**: si pubblica solo quello che ha una categoria precisa. Non si pubblica e non si mostra quello che non serve a chi viaggia (servizi sociali, depositi, armadietti per pacchi…), né ogni tag che le regole non conoscono (`ALTRO`).

OpenStreetMap ha centinaia di tipi rari, e ogni regione ne porta di nuovi: su 14 regioni "Altro" aveva 825 tipi diversi, 617 con meno di 5 punti. Perché la lista bianca non perda tipi utili, questi hanno una categoria:

- impianti sportivi, piscine e terme in Sport;
- sale da ballo, escape room, karaoke e musica dal vivo in Svago;
- acquari, planetari, cimiteri con un nome, money transfer e mobile money, car sharing, barbecue, dispensari, posti di salute… in altre categorie esistenti;
- Cambio valuta e Internet cafe come categorie proprie.

Su 42 regioni restano fuori 90.072 punti su 5,66 milioni (1,6%): per lo più centri civici, college, scuole private, uffici pubblici e tribunali.

### Controllo delle regole

Il task `poiCategoryReport` rilegge dei `poi.db` già pubblicati con le regole attuali. Stampa quanti punti restano per categoria e i tag che non si pubblicherebbero più. Serve da guardare prima di ripubblicare le regioni (comando in [`docs/GUIDA.md`, «Provare con dati tuoi»](https://github.com/miracle091/pocket-travel/blob/main/docs/GUIDA.md#provare-con-dati-tuoi)).

### Confine

#### Nazioni e territori

I punti di interesse di una nazione si tagliano sul suo confine di OpenStreetMap, non sul rettangolo della regione. Il rettangolo comprende anche paesi vicini: metà dei punti di San Marino erano in Italia.

- I territori (Riunione, Porto Rico, Hong Kong) si tagliano sul proprio confine.
- Le Canarie, Bonaire e Sint Eustatius e Saba restano sul rettangolo, che non tocca altri paesi. In OpenStreetMap sono parti della Spagna e dei Paesi Bassi, non nazioni. Il confine delle Canarie segue la costa, quindi lascerebbe fuori porti, terminal dei traghetti e aree marine.
- Gli stati degli Stati Uniti e le province e regioni di Canada, Cina e Francia si tagliano sul proprio confine: così due regioni vicine non ripetono gli stessi punti.
- Le regioni economiche della Russia, che non sono confini in OpenStreetMap, si tagliano sul confine della nazione. Kaliningrad, che è una provincia, si taglia sul proprio.

#### Regioni sovrapposte della Russia

I rettangoli delle regioni russe si sovrappongono. Un punto di interesse che sta in più rettangoli va alla regione con il centro del rettangolo più vicino: Nizhny Novgorod e Kazan' a Volga-Vjatka, Čeljabinsk agli Urali europei. Così anche lì ogni punto sta in una regione sola.

#### Terre fuori da ogni regione

Alcune terre non sono in nessuna regione: mappa, percorsi e punti di interesse non le comprendono.

- Le terre oltre il meridiano di 180° di una nazione con una sola regione: Chatham e Kermadec per la Nuova Zelanda, Attu e Shemya per l'Alaska, la punta della Čukotka e l'isola di Wrangel per la Russia, le Phoenix occidentali per Kiribati.
- Agaléga, che in OpenStreetMap non ha punti di interesse.
- Le terre disabitate o contese: Spratly, Paracel, Sahara Occidentale.

#### Il punto di ogni oggetto

Ogni punto di interesse ha un solo punto sulla mappa, sempre sul luogo:

- per un nodo, il nodo;
- su una via aperta, il punto a metà della sua lunghezza;
- in un'area (anche una via chiusa ad anello), il centro del suo rettangolo se cade dentro l'area, altrimenti un punto interno (aree a C o a L);
- per una relazione che non è un'area, il punto del suo membro con l'id più basso.

Il punto di interesse sta nella regione il cui confine contiene quel punto, e in nessun'altra. Le vie e le aree a cavallo del confine compaiono una volta sola. I tratti lontani delle relazioni lunghe stanno nella loro regione: la Grande Muraglia attraversa Mongolia Interna, Shanxi, Hebei, Pechino e Tianjin, e compare in ciascuna solo con i suoi tratti.

#### Poligono completo e fonti di riserva

Il confine è il poligono completo di OpenStreetMap. I poligoni semplificati di due regioni vicine si sovrappongono di qualche metro, e un punto sul confine finirebbe in tutte e due. Se il geocoder di OpenStreetMap (Nominatim) non restituisce il poligono completo, il taglio usa quello semplificato, e la regione si rigenera alla generazione successiva.

Di solito i punti di interesse vengono dagli estratti di Geofabrik, il servizio che pubblica OpenStreetMap ritagliato per regione. Quando gli estratti non sono usabili, vengono da Overpass, l'API di interrogazione di OpenStreetMap. In quel caso confine e regola delle regioni russe si applicano al centro del rettangolo dell'oggetto, che per le vie aperte e le aree a C non è il punto sull'oggetto. I tratti di una stessa relazione restano punti separati.

Ogni regione riceve queste regole quando i suoi punti di interesse si rigenerano.

### Orari, indirizzo e contatti

**Orari e indirizzo** ci sono per cibo, alloggi, farmacie, ospedali, ambulatori, negozi e rappresentanze diplomatiche. **Sito ed email** ci sono per alloggi e rappresentanze. Se manca il nome, per queste categorie si usa il marchio (`brand`).

### Luoghi famosi

Una misura su 486 luoghi famosi di 11 regioni (i più citati da Wikipedia) ne trovava mancanti 45. Per questo la query Overpass e il filtro di `geofabrik_pois.py` prendono anche:

- chiese e moschee disegnate come relazioni;
- i parchi nazionali, anche le aree protette di classe 2;
- solo con il tag `wikidata`: ponti, piazze, giardini, complessi religiosi e gli altri valori di `historic`.

`PoiRules` dà una categoria ai tag nuovi, che altrimenti finirebbero in `ALTRO` e non si pubblicherebbero. Le versioni precedenti dell'app non mostrano ponti, piazze, complessi religiosi e parchi nazionali.

#### Altri oggetti con il tag `wikidata`

Sempre solo con il tag `wikidata` entrano anche:

- le piazze pedonali (`highway=pedestrian` come area: place de la Bastille);
- le relazioni di vie (`type=associatedStreet`) con un nome di piazza e anche una voce di Wikipedia (place des Vosges). Senza la voce sarebbero migliaia di piazze di paese;
- i siti monumentali come relazione (`type=site`: santuari di Nikko);
- le biblioteche disegnate come aree (Bibliotheca Alexandrina);
- le catene montuose (Olimpo);
- le cime con anche una voce di Wikipedia: in Italia circa 3.600 invece di 13.800.

Il filtro non richiede `type=multipolygon` alle piazze pedonali come relazione. `osmium export` toglie quel tag dalle aree che ricava: con il requisito, nell'Île-de-France restavano fuori 122 piazze, tra cui place de la Bastille.

#### Relazioni e aree su più estratti

Le relazioni che `osmium export` non assembla come aree (`type=building`, `site`, `collection`: Ponte di Rialto, Palmeral di Elche) prendono il centro dai loro membri, come `out center` di Overpass. Il ritaglio completa tutte le relazioni (`-S types=any`): così un parco nazionale che esce dalla regione non sparisce.

Un parco che si estende su più estratti regionali di Geofabrik ha in ognuno solo una parte del contorno, e nessun estratto da solo ne ricompone l'area. È il caso dei Picos de Europa, tra Asturie, Cantabria e Castiglia e León, e di Fuji-Hakone-Izu, tra più prefetture. Queste aree si ricompongono dall'unione degli estratti e compaiono una volta sola.

#### Chiave che vince

Quando un luogo ha più chiavi da punto di interesse, vince la prima dell'elenco che dà un punto pubblicato. Così un `tourism=yes` o un'area protetta non di classe 2 accanto a `leisure=garden` o `place=square` non nascondono il giardino o la piazza: New York Botanical Garden, Parco della pace di Hiroshima, piazza dei Miracoli.

#### Misure

- 24 ottobre 2026, sui pacchetti rigenerati: mancavano 18 luoghi su 484 (3,7%).
- 7 novembre 2026: ne mancavano 9 (1,9%), quasi tutti voci che non sono luoghi o senza un oggetto OSM.

Ogni regione riceve questi luoghi quando i suoi punti di interesse si rigenerano.

### Rappresentanze diplomatiche

Le rappresentanze entrano anche con il tag più recente `office=diplomatic`, con il paese rappresentato. Come la Guida le mostra è in [[Ambasciate e consolati|Schermata-Guida#ambasciate-e-consolati]].

### Conteggio pubblicato

Il catalogo porta il numero di punti di interesse di ogni regione (`poi.count`). La pipeline rifiuta un `poi.db` vuoto o con meno della metà dei punti di quello pubblicato, e tiene quello di prima. Un calo così è quasi sempre una risposta valida ma vuota di una fonte, non una regione che ha perso davvero metà dei punti.

### Nomi tradotti

I nomi tradotti (`name:en`, `name:it`) entrano quando OpenStreetMap li ha, solo se diversi dal nome. Un `name:it` uguale al nome resta se c'è anche `name:en`: così l'app in italiano non mostra il nome inglese. Con alfabeti diversi i nomi tradotti fanno la differenza ("Kiyomizu-dera" invece di "清水寺"). Indirizzi e numeri civici restano nella lingua del posto, come sui cartelli.

Le pensiline delle fermate (`shelter_type=public_transport`) si scartano: sarebbero centinaia di segnalini.

### Formato di `poi.db`

Il file `poi.db` cresce solo con **colonne facoltative in più**: le versioni vecchie dell'app leggono solo le colonne che conoscono.

L'app legge solo il formato compatto: `PRAGMA user_version` 1, tabella `poi_code`, coordinate in microgradi. Il formato precedente (`user_version` 0, pubblicato fino al 27 settembre 2026) fa fallire l'installazione con un errore permanente. `MergeManifests` lo produce ancora quando converte una regione v1.

## Numeri civici a celle

I numeri civici non sono pubblicati per regione ma in **celle** di una griglia. Ogni cella è un file intero di al massimo circa 10 MB compressi.

### Come si dividono le celle

Dove i numeri civici sono tanti, la cella si divide in quattro, fino a rettangoli di pochi chilometri. Dove sono pochi, una cella copre un territorio più grande, ma mai più di una cella di zoom 7 (circa 313 km di lato all'equatore).

Una cella più grande si divide anche se pesa poco, e restano solo le figlie che hanno numeri civici. Così chi scarica un'isola lontana non scarica anche quelli di un arcipelago vicino: Madeira, per esempio, scende da circa 7,7 a circa 1,3 MB. Le aree senza nessun numero civico, come Annobón o le Galápagos, restano senza cella. La divisione è automatica (`ADDRESS_CELL_MIN_ZOOM`): ogni cella si divide al suo turno, partendo dal file già pubblicato.

### Celle sul dispositivo

L'app scarica le celle che coprono la regione e le unisce in un solo file. Agli aggiornamenti riscarica solo le celle cambiate. Per un viaggio servono pochi file: Roma 1, Lazio 5, Italia 109, Stati Uniti continentali 474.

Le celle si assegnano alle regioni quando l'app legge il catalogo (`attachAddressGridCells`). Il calcolo riguarda centinaia di regioni e migliaia di celle: per questo gira fuori dal thread principale e legge gli id delle celle una volta sola.

### Perché le celle

- Con Overture i numeri civici sono molti di più (a Roma circa 8 volte quelli di OpenStreetMap) e crescono di rilascio in rilascio. Con le celle una zona che cresce si divide da sola, senza ridisegnare le regioni.
- Scartato: dividere i paesi più grandi in macro-aree. Risolve il peso di oggi, ma non la crescita.
- Scartato: leggere a pezzi un file grande dalle release di GitHub, come si fa per la mappa con Protomaps. Si rischierebbero i limiti di richieste di GitHub. Ogni cella è invece un download normale, controllato con sha256.

### Fonti di Overture

Le fonti di Overture sono state lette una per una. Entrano solo quelle di un elenco nel repository, [`overture-address-sources.tsv`](https://github.com/miracle091/pocket-travel/blob/main/tools/data-pipeline/overture-address-sources.tsv). Una fonte nuova o con la licenza cambiata resta fuori finché non la si rivede; la pipeline lo segnala con una issue.

Il criterio è una licenza scritta dall'ente che pubblica i dati, trovata nei suoi testi o nei metadati del suo catalogo. Per questo mancano il **Brasile** (l'IBGE dice solo che i file sono pubblici) e il **Mississippi** (solo un disclaimer): lì restano i numeri civici di OpenStreetMap. Una fonte può essere ammessa tranne una zona. Il Minnesota entra senza **Lake County**, che dichiara i suoi dati "non per terzi"; la contea si toglie con il suo confine ufficiale del Census.

### Doppioni tra Overture e OpenStreetMap

I doppioni si tolgono prima di pubblicare: un civico di Overture si scarta se entro 30 metri c'è già lo stesso numero in OpenStreetMap.

Lo "stesso numero" si confronta senza spazi né maiuscole, con bis, ter e quater scritti come una lettera. In Francia, per esempio, Overture (dalla BAN) scrive "12B" dove OpenStreetMap ha "12 bis", "12bis" o "12b". Un civico di OpenStreetMap con più numeri ("12;14") o un intervallo ("20-24") copre ogni numero della lista e i due estremi, non quelli in mezzo. "12", "12A" e "12B" restano numeri civici diversi. Il numero mostrato nell'app è sempre scritto come nella fonte.

Misura sui dati veri (ottobre 2026), quota dei numeri civici di Overture che restano come nuovi, senza e con le regole di confronto descritte sopra:

| Luogo | Senza | Con |
|---|---|---|
| Parigi, XI arrondissement | 23,1% | 17,7% |
| Utrecht | 5,5% | 5,0% |
| Bologna | 4,7% | 4,7% |

Quasi tutto il resto sono davvero numeri civici diversi e vicini. Un numero senza lettera e uno con la lettera ("12" e "12a") non si uniscono di proposito. Nei Paesi Bassi Overture non ha le lettere, ma unirli toglierebbe anche i "12" veri accanto ai "12a".

### Release delle celle

Le celle stanno su **24 release** (`address-cells-0` … `address-cells-23`), per restare lontani dal limite di 1000 file per release. La release si sceglie con un hash stabile dell'id della cella.

Ventiquattro è un multiplo di 12, il numero di release usato in precedenza. Una cella con hash modulo 24 minore di 12 resta dov'era. Le altre passano alla release n+12 solo quando si rigenerano. Gli indirizzi già pubblicati in `address-grid.json` restano validi fino ad allora.

### Tile e fonti che falliscono

Nel file `addresses.pmtiles` unito sul dispositivo le tile sono sempre compresse in gzip, il formato che MapLibre legge. PMTiles è un formato a file unico per le tile di una mappa. Le celle possono arrivare con tile in gzip o senza compressione. Durante l'unione l'app comprime in gzip le tile delle celle senza compressione. Così una regione con celle dei due tipi funziona, e lo spazio occupato sul dispositivo non cambia.

Se una cella è già pubblicata e una delle due fonti (OpenStreetMap o Overture) fallisce, la cella non si ripubblica con i soli dati dell'altra: resta la versione pubblicata. Una cella mai pubblicata esce comunque, con quello che c'è.

### App più vecchie della 0.8.0

Si pubblicano solo le celle, non i numeri civici per regione (solo OpenStreetMap). Le app più vecchie della 0.8.0, che non conoscono le celle, tengono i numeri civici già scaricati ma non ne ricevono di nuovi. È un sacrificio scelto apposta, per avere un solo modo di pubblicare i numeri civici da mantenere.

### Indice di ricerca degli indirizzi

Per cercare un indirizzo nel Navigatore ("Via Roma 12", vedi [[Mappa|Mappa]]) ogni cella pubblica, accanto ai numeri civici, un piccolo database SQLite, `addresses-search.db` (formato 2):

- una tabella `street` con il nome della via, la città e una chiave di ricerca (minuscole, senza accenti, punteggiatura ridotta a spazi: la stessa funzione nella pipeline e nell'app). Nella ricerca il numero civico si riconosce anche quando lo separa dalla via uno spazio unificatore, che alcune tastiere inseriscono;
- una tabella `address` `WITHOUT ROWID`, con chiave primaria (via, civico) e coordinate relative a un'origine della cella, in pagine da 1 KB: file piccolo e ricerca per chiave primaria;
- la via di ogni civico viene dalla fonte (Overture, `addr:street` di OSM) o, se manca, dalla strada con nome più vicina entro 50 m, presa dalle tile della mappa già scaricate per la cella.

#### L'indice nel catalogo

Nell'indice delle celle (`address-grid.json`) la voce `search` è **facoltativa**. Le celle pubblicate senza ricerca non l'hanno, e funzionano lo stesso, solo senza ricerca. Le celle dell'indice stanno in ordine di id come testo ("4/11/4" prima di "4/9/3"), l'ordine che l'app controlla. Con un ordine diverso l'app scarta l'indice, e i numeri civici risultano non disponibili.

Una cella pubblicata senza indice si rigenera al suo turno, anche se i numeri civici non sono cambiati. Se cambia solo l'indice, restano i numeri civici pubblicati e cambia solo la versione della cella.

#### L'indice sul dispositivo

Sul dispositivo le celle della regione si uniscono in un solo `addresses-search.db` per regione:

- vie uguali in celle diverse diventano una sola;
- le coordinate si ricalcolano su un'origine unica;
- l'ordinamento passa da un file temporaneo e non dalla memoria, che per milioni di numeri civici non basterebbe.

L'app legge il file con una connessione in sola lettura per regione, fuori da Room. La connessione si chiude quando il file viene sostituito o eliminato.

Le celle della ricerca restano compresse (`<cella>.db.xz` in `addresses-search/`, il file scaricato e verificato). Servono solo per sapere quali riscaricare e per ricostruire `addresses-search.db`, l'unico letto dalla ricerca. Si scompattano in una cartella temporanea durante l'unione. Scompattate accanto all'unione, che non è più piccola della loro somma, occuperebbero il doppio: per l'Italia si risparmiano circa 170 MB.

## Compressione

Guide, punti di interesse e numeri civici si scaricano compressi in **xz** (`-9e`, dizionario da 16 MiB). Le guide di ottobre 2026 scendono da 8,8 a 2,0 MB in italiano e da 19,5 a 3,7 MB in inglese. Con la guida generale e Cosa vedere arrivano a circa 2,6 e 4,5 MB.

Sul Wi-Fi la compressione cambia poco, ma su rete mobile e in roaming conta. Le guide si aggiornano da sole anche su rete mobile solo sotto i 5 MB compressi (`GUIDES_METERED_MAX_BYTES`); sopra aspettano il Wi-Fi.

Snellire le guide senza togliere testo rende poco (misura dell'11 ottobre 2026 sulla guida inglese). Il testo di Wikivoyage è il 70% del file compresso. I paragrafi ripetuti dei consigli del Canada valgono 20 KB. Una sola colonna del nome nelle 10.249 sedi diplomatiche vale 30 KB. `VACUUM` e altri parametri di xz valgono meno di 10 KB.

Il catalogo dice sia il file compresso sia l'impronta (sha256) di quello decompresso: l'app li controlla entrambi.

Le celle dei numeri civici hanno le tile **senza compressione** dentro il file xz. xz non trova ripetizioni dentro i flussi gzip: senza gzip le celle pesano circa il 40% in meno, per tutto il mondo da circa 1,95 a circa 1,15 GB. Sul dispositivo occupano lo stesso spazio delle celle in gzip. L'app comprime le tile in gzip quando unisce le celle in un solo file, e copia così come sono quelle delle celle già in gzip.

## Aggiornamenti settimanali

Una pipeline in `tools/data-pipeline`, lanciata ogni notte da GitHub Actions, rifà a turno un settimo delle regioni. Le celle dei numeri civici hanno un turno più lungo: ogni notte se ne rifà un trentesimo. La pipeline rigenera solo quello che è cambiato. Se le tile di una regione non sono cambiate, la mappa resta la stessa versione e gli utenti non la riscaricano.

## Compatibilità con le versioni vecchie dell'app

Il catalogo porta `minAppVersionCode`. Se i dati richiedono un'app più recente, l'app non prova a scaricarli. Invece di un errore mostra in basso "Aggiorna Pocket Travel per scaricare le nazioni", con l'azione "Aggiorna" che apre Aggiornamenti. Il download automatico delle guide si salta in silenzio. La pipeline, a sua volta, si rifiuta di pubblicare dati che richiedono un'app non ancora rilasciata.

Il catalogo richiede oggi la 0.11.0 (`minAppVersionCode` 12, nel file `tools/data-pipeline/min-app-version-code`). La soglia protegge due formati:

- le sezioni delle guide per una sola nazionalità (`#for-nationality=`), che la 0.9.0 mostrerebbe a tutti: per queste serve almeno la 0.10.0 (`minAppVersionCode` 11);
- le tile senza compressione delle celle dei numeri civici: le versioni precedenti alla 0.11.0 le copierebbero così come sono nel file unito, che dichiara le tile in gzip.

## Pulizia del testo delle guide

Le guide arrivano dal wikitext di Wikivoyage, che la pipeline trasforma in testo semplice. Oltre a titoli, elenchi e link, la pipeline tratta:

- le entità HTML (`&mdash;`, `&nbsp;`, lettere accentate);
- i template annidati: i valori come le valute diventano testo ("500 ALL");
- i link dentro le didascalie delle immagini;
- gallerie e tabelle, che si tolgono;
- gli a capo dentro un paragrafo, che diventano uno spazio, come su Wikivoyage;
- le righe vuote dopo i sottotitoli e fra le voci di un elenco;
- gli apostrofi attaccati al corsivo ("l'Arte").
