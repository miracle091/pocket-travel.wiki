# Schermata Guida

Italiano · [[English|Guide-screen]]

Questa pagina descrive la scheda Guida della pagina della regione nell'app, non la [guida per sviluppatori](https://github.com/miracle091/pocket-travel/blob/main/docs/GUIDA.md).

La Guida è la prima scheda della pagina della regione, accanto a Mappa, Navigatore e IA. Mostra il testo di Wikivoyage della nazione e una serie di riquadri con i dati pratici del viaggio. Il testo e quasi tutti i riquadri vengono dai pacchetti scaricati e funzionano senza rete. Meteo, allerte, avviso sui consigli di viaggio e tasso di cambio vengono da file o servizi online, con l'ultima risposta salvata per l'uso senza rete. Come si generano i pacchetti è spiegato in [[Dati e pacchetti|Dati-e-pacchetti]]; i comandi per provare la schermata sono nella [guida per sviluppatori](https://github.com/miracle091/pocket-travel/blob/main/docs/GUIDA.md).

## Ordine dei riquadri

Dall'alto in basso la Guida della nazione mostra:

<img src="https://raw.githubusercontent.com/miracle091/pocket-travel/main/docs/images/guide.png" width="270" alt="Guida di San Marino con i filtri per argomento, il meteo nelle vicinanze, i numeri di emergenza e l'ambasciata del proprio paese più vicina" />
<img src="https://raw.githubusercontent.com/wiki/miracle091/pocket-travel/images/guida-monaco.png" width="270" alt="Guida di Monaco: numeri di emergenza, l'Ambasciata d'Italia con telefono, sito ed email, il link a Viaggiare Sicuri, il riquadro Vaccinazioni per un viaggio dall'Italia a Monaco e l'inizio dei Fatti rapidi" />

1. i filtri per categoria («Tutte» e una voce per ogni categoria presente);
2. il meteo;
3. «Allerte in corso», solo quando ce ne sono;
4. l'avviso «Consigli di viaggio aggiornati il …», solo quando l'FCDO ha consigli più recenti del pacchetto;
5. «Numeri di emergenza», con ambasciate e consolati del paese di chi viaggia e i consigli di viaggio del suo ministero degli esteri;
6. «Vaccinazioni»;
7. «Città», con le guide delle città;
8. «Orari dei mezzi pubblici non inclusi», solo nelle regioni con reti escluse;
9. le sezioni della guida, con i Fatti rapidi per primi;
10. le Fonti.

I riquadri dal 2 all'8 compaiono solo con il filtro «Tutte». Scegliendo una categoria restano le sue sezioni e le Fonti. Con una sola categoria i filtri non compaiono: sceglierla nasconderebbe i riquadri senza un modo di tornare indietro.

Sugli schermi larghi la colonna è larga al massimo 720 dp, così le righe del testo non arrivano a 200 caratteri. Un riquadro senza dati non compare, invece di restare vuoto. Fanno eccezione i numeri di emergenza: senza un numero unico il riquadro lo dice (vedi [Numeri di emergenza](#numeri-di-emergenza)).

### Cosa funziona senza rete

| Riquadro | Da dove vengono i dati | Senza rete |
|---|---|---|
| Meteo | Open-Meteo, chiesto dall'app | l'ultima previsione salvata, con l'ora |
| Allerte in corso | GDACS (Global Disaster Alert and Coordination System), USGS (U.S. Geological Survey), Meteoalarm, centri tsunami del NOAA, servizi nazionali | le ultime allerte scaricate, con l'ora |
| Consigli di viaggio aggiornati | GOV.UK Content API | l'ultima data salvata |
| Numeri di emergenza, ambasciate | pacchetto delle guide, punti di interesse | tutto |
| Vaccinazioni | pacchetto delle guide, regole nell'app | tutto; i link ai siti esterni vogliono la rete |
| Città, Medie mensili | pacchetto delle città | tutto |
| Sezioni, Fatti rapidi, termini locali | pacchetto delle guide | tutto |
| Tasso di cambio | `exchange-rates.json` del progetto | l'ultima copia verificata, fino a 14 giorni |

Nessuna di queste richieste passa da un server del progetto. Nessuna manda la posizione precisa del dispositivo (vedi [[Allerte senza posizione|Privacy-e-sicurezza#allerte-senza-posizione]]).

## Cache e limite di 10 minuti

Meteo, allerte e consigli di viaggio aggiornati seguono le stesse tre regole, con la stessa costante (`WEATHER_MIN_REFRESH_MILLIS` in `core/data`).

### Una richiesta ogni 10 minuti

Lo stesso luogo (meteo), la stessa fonte (allerte) o lo stesso paese (consigli) si richiede al più ogni 10 minuti. Il limite vale per tutti i chiamanti: apertura della guida, pulsante «Aggiorna» e assistente. Riaprire la guida più volte di seguito non interroga di nuovo i servizi. Un file con l'ora nel futuro (orologio spostato indietro) non conta come recente. Per i consigli di viaggio il limite conta anche un tentativo fallito.

### Ultima risposta salvata

L'ultima risposta di ogni luogo, fonte o paese resta in un file nella memoria dell'app. Si salva solo una risposta che si legge: una pagina di errore non sostituisce l'ultima buona. Il file si scrive prima in un file temporaneo e poi si sposta al suo posto, così una scrittura interrotta non lo lascia troncato.

### Tetto di 10 secondi

Ogni chiamata a Open-Meteo, alle fonti delle allerte e alla GOV.UK Content API ha un tetto di 10 secondi in tutto. I timeout di connessione e di lettura non limitano la chiamata intera: senza il tetto, con una rete lenta il riquadro resterebbe vuoto per decine di secondi prima di mostrare i dati salvati.

## Meteo

Il riquadro in cima alla guida della nazione e di ogni città mostra il tempo di adesso e le previsioni di 7 giorni: massima, minima e probabilità di pioggia. I dati vengono da Open-Meteo (CC BY 4.0, senza chiave né account). È l'app che interroga Open-Meteo, senza passare dal progetto. In fondo al riquadro ci sono l'ora dell'ultimo aggiornamento e la fonte, come chiede la licenza.

### Quale luogo

Nella guida della nazione il meteo è quello della posizione ("Nelle vicinanze") se il dispositivo è nella regione. La posizione conta se ha meno di 3 ore e se ci sono punti di interesse della regione entro circa 5 km. A Open-Meteo va solo la posizione arrotondata a 0,1 gradi, circa 10 km. Altrimenti il meteo è quello della capitale, anche quando non è la città più popolosa (La Valletta a Malta). Senza capitale vale la città più popolosa.

"Nelle vicinanze" ha una voce della cache per posizione arrotondata, non per regione. Così, senza rete, non mostra le previsioni del posto in cui si era il giorno prima nella stessa regione.

### Coordinate delle città

Le città si trovano con il geocoding di Open-Meteo, per nome e paese. Le coordinate trovate restano nelle preferenze, perché non cambiano. Se il nome intero non si trova, si riprova togliendo il testo tra parentesi e poi una parola alla volta dall'inizio. Le guide usano anche nomi ufficiali che il geocoding non conosce ("Città di San Marino" è "San Marino"). Le coordinate di una città trovata con un nome accorciato ("Rotondo" per "San Giovanni Rotondo") si usano ma non si salvano, perché potrebbero essere di un altro luogo.

### Senza rete e «Aggiorna»

Senza rete resta l'ultimo meteo salvato, finché ha giorni non ancora passati, con l'ora dell'aggiornamento. «Aggiorna» è spento per 10 minuti dopo l'ultimo aggiornamento e si riaccende da solo, senza riaprire la guida. L'assistente usa lo stesso riquadro e la stessa cache (vedi [[Previsioni del tempo|Assistente-IA-ricerca-del-contesto#previsioni-del-tempo]]).

## Allerte in corso

Sotto il meteo, quando ce ne sono, il riquadro «Allerte in corso» mostra le allerte della regione. Senza allerte in corso nella regione il riquadro non compare. Le fonti e le aree di ogni fonte sono descritte in [[Allerte in corso|Dati-e-pacchetti#allerte-in-corso]].

### Cosa mostra il riquadro

Le allerte sono in ordine di gravità, poi dalla più recente. Il riquadro ne mostra 5; «Mostra tutte (N)» apre le altre. Sotto le allerte c'è sempre la frase fissa "Informazioni non ufficiali e non in tempo reale: segui sempre le direttive delle autorità locali". In fondo ci sono la fonte e l'ora: «Fonte: … · aggiornate alle …». Le attribuzioni dei servizi nazionali compaiono solo per quelli che hanno allerte nel riquadro.

Meteoalarm manda un'allerta per ogni periodo. Per questo ogni allerta con inizio e fine mostra quando vale, con il giorno ("Dalle 01:00 alle 06:59 di gio 29 ott"): due allerte uguali per la stessa area si distinguono così. Per Meteoalarm il riquadro mostra anche il servizio meteorologico nazionale, letto da un messaggio CAP del feed. CAP (Common Alerting Protocol) è il formato standard delle allerte. Il riquadro mostra poi l'ora di emissione di ogni allerta, il collegamento a meteoalarm.org e la frase sui ritardi chiesta dai suoi termini.

### Allerte scelte sul dispositivo

Le richieste sono per tutto il mondo o per nazione. Il rettangolo della regione si applica sul dispositivo, anche oltre l'antimeridiano. Il rettangolo viene dall'header della mappa installata (`RegionStorage.mapBounds`).

Un terremoto resta tre giorni se ha magnitudo almeno 4,5 (5,0 nelle nazioni molto sismiche), almeno 100 segnalazioni di chi l'ha sentito o un'allerta PAGER. PAGER è il sistema dello USGS che stima l'impatto di un terremoto. I terremoti verdi di GDACS e i doppioni con USGS si scartano. Degli eventi GDACS contano quelli cominciati negli ultimi 14 giorni; gli eventi lunghi, come le siccità, restano finché GDACS li aggiorna. In Giappone GDACS mostra solo terremoti e vulcani, perché la legge sul servizio meteorologico (art. 23) riserva le allerte meteo alla JMA (Japan Meteorological Agency). Le copie di NWS (National Weather Service) ed ECCC (Environment and Climate Change Canada) per più zone si uniscono in una sola allerta, con le zone in elenco.

### Fonti che non rispondono

Ogni fonte si scarica al più ogni 10 minuti. L'ultima risposta resta per l'uso senza rete ("Ultime allerte scaricate alle"). Se una fonte non risponde (GDACS a volte va in timeout), restano le sue allerte salvate, e il riquadro dice "aggiornate alle" con l'ora delle altre fonti. "Ultime allerte scaricate alle" compare solo quando non risponde nessuna fonte. Se nessuna fonte ha mai risposto, il riquadro non compare.

Le allerte di una regione si scaricano una volta sola, anche quando le chiedono insieme la guida, il riquadro di emergenza dell'assistente e il contesto della risposta. Le fonti partono in parallelo. Quando nessuno aspetta più il risultato, l'annullamento interrompe anche la chiamata di rete. Un errore inatteso lascia il riquadro nascosto e non ferma la guida.

### Testi nella lingua dell'app

Le fonti scrivono solo in inglese, ma con schemi fissi: "Yellow Wind Warning issued for Italy - Basilicata", "M 5.1 - 52 km WNW of Malfa, Italy", "Magnitude 7.7M, Depth:12.647km". L'app ne legge tipo, colore, magnitudo, distanza, direzione e nazioni (`AlertWording.kt`).

Poi li riscrive nella sua lingua, con i nomi delle nazioni di Android: "Allerta gialla per vento", "Terremoto di magnitudo 5,1", "52 km a ovest-nordovest di Malfa, Italia". Nomi di luoghi, cicloni e vulcani restano come sono. Un testo che non segue nessuno schema noto resta originale.

I servizi nazionali hanno nomi inglesi della forma "<pericolo> <tipo>" ("Winter Storm Warning", "Heavy rain emergency warning"). L'app li trasforma in titoli nella sua lingua (`NationalEventWording.kt`). Per ECCC il testo inglese della fonte resta sotto il titolo. Lo stesso vale per il titolo originale di Meteoalarm, come chiedono i suoi termini.

### Notifiche delle allerte

«Notifiche delle allerte» sta in Altro → Impostazioni ed è spento di fabbrica. Acceso, fa girare lo stesso controllo del riquadro circa ogni ora, anche ad app chiusa, solo con la rete. Notifica solo le allerte arancioni e rosse e gli tsunami.

Ogni regione installata riceve al più una notifica per controllo: il nome della regione come titolo, la prima allerta nuova e il numero delle altre ("+2"). Un'allerta si notifica una volta sola; se tocca più regioni, la notifica va alla prima. Gli id delle allerte già notificate restano 7 giorni. Il titolo è nella lingua dell'app, come nel riquadro. Espandendo la notifica si legge anche il titolo originale di Meteoalarm.

Il tocco sulla notifica apre la guida della regione, dove c'è il riquadro «Allerte in corso». Le notifiche usano il canale «Allerte», con importanza alta. Senza il permesso delle notifiche non compare nulla. Che cosa vedono le fonti di queste richieste è in [[Allerte senza posizione|Privacy-e-sicurezza#allerte-senza-posizione]].

### Allerte nell'assistente

Una domanda su una catastrofe o un'allerta meteo mostra lo stesso riquadro nella risposta dell'assistente, e le allerte entrano nel contesto. Le regole sono in [[Emergenze, allerte e previsioni|Assistente-IA-ricerca-del-contesto#emergenze-allerte-e-previsioni]].

## Consigli di viaggio aggiornati

Le guide inglesi contengono le sezioni dei consigli di viaggio dell'FCDO (Foreign, Commonwealth & Development Office, il ministero degli esteri britannico) e di travel.gc.ca. Il pacchetto delle guide si ripubblica di rado per i soli consigli (vedi [[Consigli al più una volta a settimana|Dati-e-pacchetti#consigli-al-più-una-volta-a-settimana]]). Per questo, con la rete, la guida controlla se l'FCDO ha cambiato i consigli dopo il pacchetto.

### Il controllo

La guida inglese legge `public_updated_at` dalla GOV.UK Content API per la nazione della regione. Lo slug, cioè il nome del paese nell'indirizzo della pagina, viene dal link delle sezioni FCDO della guida. Si fa al più una richiesta ogni 10 minuti per paese, e la risposta si salva.

La data si confronta con il piede "Last updated by the UK government: …" delle sezioni FCDO. Le guide tradotte possono avere il piede tradotto: senza un piede leggibile vale il giorno della versione del pacchetto delle guide, cioè della sua pubblicazione. Il confronto è per giorno, in UTC. Se l'FCDO è più recente, compare «Consigli di viaggio aggiornati il …» con «Apri», che apre la pagina GOV.UK.

### Quando non compare

Senza sezioni FCDO nella guida (guide italiane) l'avviso non c'è. Senza rete e senza una risposta salvata l'avviso non c'è. Un errore inatteso lascia l'avviso nascosto e non ferma la guida. La guida chiede alla GOV.UK Content API solo la data dei consigli della nazione della regione.

## Numeri di emergenza

Il riquadro rosso «Numeri di emergenza» viene dalla tabella curata dei numeri di emergenza nel pacchetto delle guide. Ogni numero è una riga che si tocca. Il tocco apre il tastierino del telefono con il numero, senza chiamare. Su un tablet senza app del telefono non succede nulla, invece di un crash. I numeri non si ripetono nei Fatti rapidi, perché qui hanno i pulsanti per chiamare.

Una nazione senza un numero di emergenza unico ha al posto dei numeri la frase "Questa nazione non ha un numero di emergenza unico. Prima di partire, annota i contatti della polizia e delle strutture sanitarie della zona". Il rosso è riservato a questo riquadro.

### Ambasciate e consolati

Sotto i numeri, la parte «Ambasciate e consolati» elenca le rappresentanze della nazionalità scelta nell'app. Compare solo con una nazionalità diversa dalla nazione della regione. Ogni riga ha tipo, nome e indirizzo, e i pulsanti per chiamare, aprire il sito e scrivere una email, quando ci sono. Senza rappresentanze nei dati la parte lo dice e rimanda al sito del ministero degli esteri.

Le rappresentanze vengono dai punti di interesse OSM della regione e dalla tabella `diplomatic_missions` delle guide, presa da Wikidata (vedi [[Ambasciate e consolati da Wikidata|Dati-e-pacchetti#ambasciate-e-consolati-da-wikidata]]). La tabella entra nel database dell'app con l'importazione delle guide (schema Room 18, migrazione da 17 a 18 che crea la tabella vuota). Un'app più vecchia la ignora.

### Fusione e ordine

Una missione già presente su OSM (stesso telefono, o nome simile dello stesso tipo) non si ripete, e completa il punto con tipo e recapiti mancanti. Un consolato "d'Italia" non si fonde con l'ambasciata "d'Italia". L'elenco va per tipo (ambasciate, consolati generali, consolati), poi mette prima le rappresentanze in una città della regione, poi segue il nome.

Con l'ultima posizione nota, in cima ci sono fino a 3 rappresentanze entro 100 km, con la distanza ("Nelle vicinanze"). Poi vengono le altre ("Nel resto della nazione"). Oltre 100 km una rappresentanza non è "vicina", e il riquadro mostra solo l'elenco.

Il sito è modificabile da chiunque su Wikidata, quindi si apre solo se è un indirizzo `http` o `https`; senza schema si assume `https`. Le rappresentanze compaiono anche nell'anteprima di una nazione non scaricata, che prende la nazione dal catalogo.

### Consigli di viaggio del proprio paese

In fondo al riquadro c'è il link ai consigli di viaggio del ministero degli esteri della nazionalità scelta: Viaggiare Sicuri per Italia e San Marino, l'Auswärtiges Amt per la Germania, travel.gc.ca per il Canada e così via. Entrano solo i servizi con una pagina per ogni destinazione. I ministeri che pubblicano solo avvisi sui paesi a rischio (India, Brasile, Israele, Lettonia) non direbbero nulla della maggior parte delle destinazioni.

Per le nazionalità senza un servizio adatto il link è quello dei consigli del governo britannico (GOV.UK). GOV.UK copre 226 destinazioni, è aggiornato di continuo, gratuito e con licenza aperta. La riga dice che è in inglese, che sicurezza e salute valgono per tutti e che i requisiti d'ingresso sono quelli per i cittadini britannici.

L'app mette solo il link: i testi dei ministeri non hanno una licenza aperta, quindi nessun testo della Farnesina o degli altri ministeri entra nell'app. Il nome del servizio resta quello ufficiale, nella sua lingua.

### Viaggiare Sicuri

La riga di Viaggiare Sicuri apre la pagina del paese di destinazione su viaggiaresicuri.it. La pagina si trova dal codice ISO alpha-3 (Kosovo: `KSV`). Resta la pagina iniziale per i territori senza una pagina sul sito (per esempio Groenlandia e Fær Øer), per Italia e Vaticano, che hanno solo una pagina quasi vuota, e per le Canarie, che non hanno un codice alpha-3. La stessa regola vale nella schermata delle vaccinazioni e nell'assistente.

## Vaccinazioni

Il riquadro «Vaccinazioni» apre la schermata «Vaccinazioni per il viaggio». Il riquadro mostra «Partenza: …, destinazione: …» e i certificati richiesti ("Febbre gialla: certificato richiesto", o "richiesto all'uscita"). Senza certificati dice che nei dati dell'app nessun certificato risulta richiesto. Con la partenza uguale alla destinazione chiede di sceglierne un'altra, perché senza la frase l'assenza di risultati non si capirebbe. Senza dati vaccinali nel pacchetto delle guide il riquadro non compare.

### La schermata

Nella schermata si indicano:

- partenza e scali (fino a 4), con le ore di sosta e l'eventuale uscita dall'aeroporto;
- paesi visitati prima (fino a 8);
- età di un bambino sotto un anno;
- un soggiorno di oltre quattro settimane nel paese di partenza, chiesto solo se dalla partenza vale l'obbligo della polio in uscita;
- l'eventuale Hajj o Umrah.

La partenza proposta è il paese della nazionalità; la partenza scelta a mano resta per le volte successive. Con l'Hajj o l'Umrah il calcolo vale anche partendo dal paese di destinazione.

### Il risultato

Il risultato divide le vaccinazioni in obbligatorie, raccomandate e da valutare con il medico. In cima c'è sempre un avviso che ricorda di verificare con l'ambasciata e le fonti ufficiali, e di consultare un medico dalle 4 alle 6 settimane prima di partire. Senza certificati richiesti il testo dice che non è una garanzia, con la data in cui i dati sono stati verificati.

Il calcolo è offline: le regole sono Kotlin nell'app, e i dati arrivano nelle tabelle `vacc_*` del pacchetto delle guide (vedi [[Vaccinazioni per il viaggio|Dati-e-pacchetti#vaccinazioni-per-il-viaggio]]). L'esito arriva anche all'assistente quando la domanda parla di vaccini (vedi [[Vaccini|Assistente-IA-ricerca-del-contesto#vaccini]]).

### Regole sui casi limite

- Per un bambino sotto i 9 mesi la febbre gialla è solo "da valutare con il medico", e non compare tra le raccomandate.
- Uno scalo di durata non indicata o oltre le 12 ore è descritto come scalo, non come provenienza.
- "Più di 12 ore" arriva al calcolo come durata non indicata: un numero fisso (per esempio 13) nasconderebbe le regole sopra le 24 ore.
- La domanda sulla polio in uscita chiede anche se si vive nel paese di partenza.
- Chi vive in Arabia Saudita e fa l'Hajj o l'Umrah vede il vaccino contro il meningococco obbligatorio.

### Aree senza rischio di febbre gialla

Colombia - San Andres e Providencia è tutta fuori dall'area a rischio della Colombia. Con questa destinazione non compaiono le voci di febbre gialla legate alla destinazione (`YF_RISK_FREE_REGIONS`); restano le regole d'ingresso. Vale anche per il riassunto dell'assistente.

### Polio

Egitto, India, Nepal e Iran possono chiedere la vaccinazione contro la polio a chi arriva da paesi in cui circola, senza dire quali. Per questi quattro paesi la schermata mostra una voce "da valutare" per qualunque partenza, con il link al sito degli esteri della nazionalità scelta (o a GOV.UK, con la nota che i requisiti sono per i britannici). Il perché è in [[Polio in ingresso senza elenco|Dati-e-pacchetti#polio-in-ingresso-senza-elenco]].

Quando i dati sulla polio hanno più di 120 giorni dall'ultima verifica, la schermata mostra «Dati sulla polio forse non aggiornati», con l'ultimo statement dell'OMS sulla polio registrato nei dati.

### Link esterni

La voce delle vaccinazioni di routine collega il calendario del paese di partenza sul portale dati dell'OMS (WHO Immunization Data portal). L'indirizzo è lo stesso che costruisce il portale, con il codice ISO alpha-3. Per i 36 paesi che il portale non ha, la riga non compare. L'app mette solo il link, perché i dati del portale hanno termini d'uso non commerciali. La schermata apre anche la pagina della destinazione su Viaggiare Sicuri (vedi [Viaggiare Sicuri](#viaggiare-sicuri)).

## Città

Il riquadro «Città» mostra il numero di guide delle città e le cinque città più popolose della regione, con una stella sulla capitale e gli abitanti. Una città apre subito la sua guida; «Vedi tutte», o il tocco sul riquadro, apre l'elenco completo. Popolazione e capitale vengono dal pacchetto delle città (vedi [[Città principali e coordinate|Dati-e-pacchetti#città-principali-e-coordinate]]).

Elenco e guida della città stanno in un dialogo a schermo intero sopra la scheda Guida, non in una schermata a parte. Indietro va prima dalla guida della città all'elenco, poi chiude il dialogo. Una città aperta dal riquadro torna invece alla guida della nazione.

### Guida della città

La guida della città ha gli stessi filtri e le stesse sezioni della guida della nazione, con Storia e Clima da Wikipedia dopo le sezioni di Wikivoyage (vedi [[Storia e clima delle città|Dati-e-pacchetti#storia-e-clima-delle-città]]). Sopra le sezioni ci sono il meteo della città, le «Medie mensili» e, a Barcellona, Parigi e Lione, la nota sugli orari non inclusi. L'ultima guida di città aperta serve all'assistente per scegliere la città delle previsioni.

### Medie mensili

Il riquadro «Medie mensili», sotto il meteo, mostra il mese in corso: massima, minima, pioggia in mm e giorni di pioggia. «Tutti i mesi» apre la tabella dei dodici mesi, con il mese in corso evidenziato anche in grassetto, non solo dal colore (`ClimateCard` in `GuideClimate.kt`). In fondo c'è la fonte, «Fonte: Wikipedia, tabella climatica», che apre la voce.

La tabella viene dal pacchetto delle città e funziona senza rete (vedi [[Medie mensili delle città|Dati-e-pacchetti#medie-mensili-delle-città]]). Con il filtro «Clima» il riquadro resta, perché è la stessa informazione della sezione. Le app vecchie ignorano la tabella. Un errore di lettura lascia il riquadro nascosto e non ferma la guida. L'assistente usa le medie per le previsioni senza rete (vedi [[Previsioni senza rete|Assistente-IA-ricerca-del-contesto#previsioni-senza-rete]]).

## Orari dei mezzi pubblici non inclusi

Le reti di mezzi pubblici escluse per la licenza sono dichiarate nel riquadro «Orari dei mezzi pubblici non inclusi» della guida della regione e sopra le sezioni della guida di Barcellona, Parigi e Lione. Chi va a Parigi sa così che gli orari della metro mancano per scelta, non per errore. Le licenze sono state verificate il 1° ottobre 2026.

- TMB (Barcellona): la licenza vale solo per l'app che la chiede ed è revocabile.
- Île-de-France Mobilités e TCL (Lione): la Licence Mobilités vuole registrato chi riusa i dati, e un file pubblico non può garantirlo.

Le altre reti che mancano sono elencate nei Contenuti della regione (vedi [[Reti non incluse|Mezzi-pubblici#reti-non-incluse]]).

## Sezioni della guida

Le sezioni vengono dal pacchetto delle guide della lingua dell'app: Wikivoyage, le sezioni di Wikipedia e, nelle guide inglesi, i consigli di viaggio. Ogni sezione ha accanto al titolo un'icona Material Symbols della sua categoria, in un cerchio pieno. L'etichetta della categoria sopra il titolo manca quando lo ripete ("Fatti rapidi").

I colori delle icone sono tre colori dello schema, uno per gruppo di significato: logistica; vita locale e cultura; attenzione (salute, sicurezza, dogane, da sapere). Sono colori pieni, validi anche con i colori del sistema, in chiaro e in scuro. Con alcuni temi i tre colori chiari dei riquadri sembrano uguali, quindi non si usano.

### Sezioni per una sola nazionalità

Alcune sezioni dei consigli di viaggio sono scritte per i cittadini di un solo paese: ingresso e assistenza consolare di Regno Unito e Canada, e le zone solo israeliane della pagina FCDO sulla Palestina. La guida le mostra solo con quella nazionalità, e le aggiorna quando la nazionalità cambia. Il link della sezione porta il suffisso `#for-nationality=…`, che l'app toglie prima di mostrarlo e aprirlo. Quali sezioni sono è in [[Sezioni per una sola nazionalità|Dati-e-pacchetti#sezioni-per-una-sola-nazionalità]].

### Sezioni tradotte

Sotto il titolo di ogni sezione tradotta automaticamente compare la dichiarazione della traduzione, e nelle Fonti la pagina ha "tradotta automaticamente" accanto al sito. Il perché è in [[Dichiarazione della traduzione automatica|Traduzione#dichiarazione-della-traduzione-automatica]].

### Fatti rapidi

La sezione «Fatti rapidi» sta sempre in cima alle sezioni; le altre restano nel loro ordine. Il testo pubblicato resta com'è per l'assistente, e la schermata lo ricompone. L'ordine dei campi è capitale, lingua, elettricità, fuso orario, valuta, prefisso telefonico, lato di guida e trasporti principali. Da dove vengono i campi è in [[Fatti rapidi|Dati-e-pacchetti#fatti-rapidi]].

L'app aggiunge la lingua e la valuta del paese quando la guida non le ha, dai dati di Android ("yen giapponese (JPY)"). «Trasporti principali» conta stazioni dei treni e della metro, autostazioni, porti dei traghetti e aeroporti dai punti di interesse della regione, dal mezzo più diffuso. Nel fuso orario "UTC" diventa "GMT". I numeri di emergenza si tolgono, perché hanno il loro riquadro. Etichette e valori aggiunti sono nella lingua delle guide installate, riconosciuta dai nomi dei campi.

### Tasso di cambio

Sotto «Valuta» compare il tasso dalla valuta della nazionalità scelta a quella del paese, con quattro cifre significative. Un esempio: «1 EUR ≈ 37,52 THB (Frankfurter, 11 nov 2026), indicativo». Quattro cifre bastano per un conto a mente, senza la falsa precisione del dato. Un tasso sotto 0,01 si mostra al contrario: «1 EUR ≈ 1.733 ARS» invece di «1 ARS ≈ 0,0005772 EUR». La data è quella del più vecchio dei due tassi usati.

Per le valute con un mercato parallelo (VES, MMK, IRR, ARS, LBP, NGN) si aggiunge che il tasso è ufficiale e che il cambio reale può essere molto diverso. Per il peso cubano si aggiunge che il tasso è della Banca Centrale di Cuba e può differire dal cambio reale.

Il tasso viene da `exchange-rates.json`, il file firmato del progetto (vedi [[Tasso di cambio|Dati-e-pacchetti#tasso-di-cambio]]). L'app lo scarica all'apertura della guida e con il controllo del catalogo, solo quando è cambiato: la richiesta manda l'ETag della copia salvata. L'ETag è l'impronta che il sito dà a ogni versione di un file; con lo stesso ETag il sito risponde senza mandare di nuovo il file. Senza rete, o con un file rifiutato dalla verifica della firma, vale l'ultima copia verificata.

Il tasso di una valuta non aggiornata da più di 14 giorni sparisce, perché un tasso vecchio sembrerebbe quello del giorno. Senza nazionalità, con la stessa valuta o senza una valuta nota per il paese la riga non c'è.

### Termini locali

I termini locali sono parole della guida spiegate da una voce di Wikipedia: piatti, bevande, feste, usanze, abiti e strumenti (vedi [[Termini locali|Dati-e-pacchetti#termini-locali]]). Ci sono solo nella guida della nazione.

Nella Guida ogni termine è sottolineato la prima volta che compare in una sezione, per nome o redirect, senza badare ad accenti e maiuscole. Il sottolineato dice che la parola si tocca, cosa che il solo colore non basta a dire. Tra due nomi sovrapposti vince il più lungo (`termLinks` in `GuideTermLinks.kt` di `core:data`).

Toccando il termine si apre un foglio con l'introduzione e il collegamento alla voce (`GuideTermSheet` in `core:ui`). Lo stesso foglio si apre dalle risposte dell'assistente (vedi [[Termini locali|Assistente-IA-ricerca-del-contesto#termini-locali]]). Con l'assistente disponibile, «Chiedi all'assistente» apre la scheda IA con «Cos'è …?» già scritto.

### Fonti

Le Fonti stanno una volta sola in fondo alla guida, invece che sotto ogni sezione, come chiede l'attribuzione CC BY-SA. Elencano le pagine da cui vengono le sezioni mostrate, con il titolo della pagina e il sito, ognuna apribile. Le pagine dell'FCDO hanno nomi diversi per sicurezza, salute, requisiti d'ingresso e assistenza consolare, altrimenti si vedrebbero righe uguali. La licenza sta nella schermata Licenze.

### Sezione citata dall'assistente

Una fonte citata in una risposta dell'assistente apre la Guida sulla sezione citata. La guida sceglie la categoria della sezione, scorre fino a lei e ne evidenzia le frasi usate nella risposta. Una sezione di una città apre la guida della città. La lista scorre una volta per richiesta: scegliendo poi un'altra categoria a mano, non salta di nuovo.

## Cambio di lingua e anteprima

Dopo un cambio di lingua le guide della lingua nuova arrivano pochi secondi dopo (vedi [[Catalogo e città dopo il cambio|Architettura#catalogo-e-città-dopo-il-cambio]]). La Guida si ricarica a ogni cambio della versione delle guide installate, così una schermata già aperta non resta nella lingua precedente. Lo stesso vale per i dati delle vaccinazioni.

Le guide di tutte le nazioni si scaricano nel primo avvio, quindi la Guida c'è anche per una nazione non scaricata (anteprima). Nell'anteprima la nazione viene dal catalogo, ma solo per le rappresentanze diplomatiche.

## Moduli e classi

La schermata è in `feature:guide`, divisa in file per sezione (`GuideScreen`, `GuideSections`, `GuideEmergency`, `GuideCities`, `GuideClimate`, `QuickFacts`). Il meteo e le allerte stanno in `core:ui`, perché li usa anche l'assistente.

### Classi delle vaccinazioni

Le regole delle vaccinazioni sono Kotlin senza rete, nel package `vaccination` di `core:data`, e leggono le tabelle `vacc_*`. La schermata è in `feature:guide`. L'esito arriva anche all'assistente, nel contesto, quando la domanda parla di vaccini.

### Classi delle allerte

Il package `alerts` di `core/data` contiene i parser delle fonti, le regole di scelta (`selectAlerts`) e `OnlineAlertsRepository`. I parser sono quelli di GDACS, USGS e Meteoalarm (`JsonAlertParsers`, `MeteoalarmParser`) e dei servizi nazionali: NWS, ECCC, GeoNet, JMA e i centri tsunami. Gli indirizzi dei servizi nazionali sono in `NationalAlertUrls`, e `mergeZones` unisce le copie della stessa allerta per zona.

Il riquadro `AlertsCard` sta in `core/ui`, perché lo usano la guida e il riquadro di emergenza dell'assistente. Per questo `core/ui` dipende da `core/data`, e `MapBounds` con la lettura dell'header PMTiles sta in `core/data` (`RegionStorage.mapBounds`). `AlertWording.kt` legge gli schemi fissi dei testi inglesi delle fonti; `AlertText.kt` di `core/ui` li riscrive nella lingua dell'app. Il testo nella lingua dell'app è una funzione senza Compose (`alertText(alert, resources, locale)`), così lo usano sia il riquadro sia le notifiche.

Le notifiche delle allerte stanno in `core/sync`, che per questo dipende da `core/ui`. `AlertNotificationWorker` gira con WorkManager ogni ora, con la rete. `AlertNotificationRunner` decide quali allerte notificare, una volta sola. `AlertNotificationSwitch` gestisce l'interruttore e la pianificazione.

### Classi dei consigli di viaggio

I consigli di viaggio aggiornati dell'FCDO passano da `TravelAdviceUpdates` in `core/data/advice`. L'avviso nella guida è `TravelAdviceNotice` in `feature/guide`.

### Classi del meteo

`WeatherRepository` in `core/data` serve il riquadro della guida e le previsioni dell'assistente, con la stessa cache. Il riquadro chiama Open-Meteo per le previsioni e per il geocoding, che trova le città. Il riquadro `WeatherCard` sta in `core/ui`, perché compare anche sotto le risposte dell'assistente.

### Classi del tasso di cambio

`ExchangeRates` in `core/data` legge e valida `exchange-rates.json`; `HttpExchangeRates` in `core/sync` lo scarica con `SignedFileCache`, come il catalogo. Il testo del tasso è `exchangeRateText` in `QuickFactsExchangeRate.kt`.

## Limiti noti

- Le allerte non sono ufficiali né in tempo reale: si scaricano all'apertura della guida, al più ogni 10 minuti per fonte, e il riquadro lo dice (vedi [Cosa mostra il riquadro](#cosa-mostra-il-riquadro)).
- Le notifiche delle allerte arrivano circa ogni ora e solo con la rete (vedi [Notifiche delle allerte](#notifiche-delle-allerte)).
- L'avviso sui consigli aggiornati c'è solo per l'FCDO, non per travel.gc.ca né per le guide italiane (vedi [Quando non compare](#quando-non-compare)).
- Il tasso di cambio è indicativo e sparisce dopo 14 giorni senza aggiornamenti (vedi [Tasso di cambio](#tasso-di-cambio)).
- Nell'anteprima di una nazione non scaricata mancano meteo, vaccinazioni, tasso di cambio, lingua e valuta aggiunte ai Fatti rapidi, perché la nazione si legge dalla regione installata (vedi [Cambio di lingua e anteprima](#cambio-di-lingua-e-anteprima)).
- Le coordinate di una città trovata con un nome accorciato si cercano di nuovo a ogni richiesta, perché non si salvano (vedi [Coordinate delle città](#coordinate-delle-città)).
- I dati delle vaccinazioni si aggiornano a mano: oltre 120 giorni la schermata avverte per la polio (vedi [Polio](#polio)).
