# Dati e pacchetti

## Da dove vengono

| Dato | Fonte | Licenza |
|---|---|---|
| Guide | Wikivoyage in italiano e, per l'app in inglese, in inglese | CC BY-SA 4.0 |
| Mappe | OpenStreetMap, nella build giornaliera di Protomaps | ODbL |
| Punti di interesse (con orari, indirizzi, contatti e nomi tradotti) | OpenStreetMap | ODbL |
| Numeri civici | OpenStreetMap e i registri ufficiali degli indirizzi di decine di paesi, raccolti da Overture Maps | ODbL per OpenStreetMap; per gli altri la licenza di ogni registro (per lo più CC BY 4.0, Licence Ouverte o pubblico dominio), elencata nella schermata Licenze |
| Rete stradale | segmenti di BRouter (da OpenStreetMap) | ODbL |
| Orari dei mezzi pubblici | reti GTFS degli enti: copia del Mobility Database, opentransportdata.swiss, Bus Open Data Service | quella di ogni rete (CC0, CC BY, CC BY-SA, ODbL, Licence Ouverte, OGL, condizioni del NAP spagnolo, del CRTM e di opentransportdata.swiss), elencata nella schermata Licenze |
| Ambasciate e consolati (oltre a quelli dei punti di interesse) | Wikidata | CC0 |
| Storia e clima delle città | Wikipedia (italiano o inglese, come la guida) | CC BY-SA 4.0 |
| Popolazione, capitale e coordinate delle città | Wikivoyage e Wikidata | CC BY-SA 4.0 e CC0 |
| Vaccinazioni per il viaggio | Travel.gc.ca e TravelHealthPro, riscritti con parole nostre | Open Government Licence - Canada 2.0 e v3.0 |
| Meteo | Open-Meteo, scaricato dall'app mentre si legge la guida | CC BY 4.0 |
| Numeri di emergenza | tabella fissa costruita da fonti governative (Canada, Regno Unito) e confrontata con Wikipedia, Wikidata e Wikivoyage | varie (Open Government Licence, CC BY-SA, CC0) |

## Niente server: file statici

Tutto è pubblicato come file statici su GitHub: il catalogo (`manifest.json`) su GitHub Pages, i pacchetti come allegati delle release del repository. Non c'è niente da mantenere acceso e nessun dato degli utenti passa da noi. Il catalogo e gli altri indici JSON sono firmati, e l'app rifiuta quelli senza una firma valida (vedi [[Privacy e sicurezza|Privacy-e-sicurezza]]).

Limite di cui tenere conto: una release di GitHub regge al massimo 1000 file. Per questo i pacchetti delle regioni sono distribuiti su 32 release (`region-data-r00` … `region-data-r31`), ciascuna regione sempre sulla stessa in base al suo identificativo: circa 140 file per release, con margine per il doppio delle regioni senza dover dividere nulla a mano. Le vecchie release per continente si svuotano man mano che le regioni si rigenerano e vengono tolte quando restano vuote. I file vecchi vengono tolti quando né il catalogo nuovo né quello precedente li usano più (così chi sta scaricando durante l'aggiornamento non resta a metà).

## Contenuti separati

Ogni regione (nella schermata **Nazioni** dell'app) ha contenuti che si scaricano e si aggiornano da soli, ognuno a parte dal foglio **Contenuti per <regione>**:

- **mappa** – estratta sul telefono dalla build di Protomaps, solo per il riquadro della regione;
- **punti di interesse** e **punti di interesse extra** (fontanelle, tavoli da picnic… facoltativi), in un formato compatto: categorie come codici, coordinate come numeri interi;
- **guide delle città** – le pagine delle città della regione, dal dump settimanale di Wikivoyage;
- **numeri civici** – composti sul telefono da celle condivise tra regioni (vedi sotto);
- **rete stradale** – segmenti di BRouter ritagliati sulla regione (Lussemburgo da 415 a 6 MB), per calcolare i percorsi. Non è nel download normale ("Scarica"): si aggiunge dai Contenuti della regione, dal Navigatore o, con "Percorsi di navigazione" attivo, con ogni regione. Nei Contenuti si sceglie per quali mezzi: **Auto** scarica solo le strade per l'auto (circa il 60% del peso della rete completa: dal 24% all'89% sulle 90 regioni del catalogo del 4 ottobre 2026, mediana 57%; Italia del nord-est da 199 a 86 MB), **Bici e piedi** e **Tutti** il pacchetto completo, che vale per ogni mezzo (una variante senza auto risparmierebbe lo 0,7%). Le due varianti hanno gli stessi nomi di file e la stessa versione, ma la preparazione sul telefono è separata, così un download annullato non fa fallire per checksum quello dell'altra, e la variante installata si registra da ciò che si è scaricato, non dalla scelta del momento. Cambiare scelta con la rete stradale installata la riscarica. Senza una scelta nei Contenuti la variante segue i modi di spostarsi (`RoutingVariantChoices`): solo auto o camper scaricano quella per l'auto, i soli mezzi senza motore quella completa con "Bici e piedi", le scelte miste "Tutti"; una scelta nei Contenuti vince sempre. Dal Navigatore a piedi o in bici "Scarica" prende sempre il pacchetto completo;
- **mappa d'insieme** – una mappa a bassa risoluzione (al massimo 10 MB) che arriva sempre con la regione;
- **mezzi pubblici** (dalla versione 0.9.0) – gli orari delle reti di autobus, tram, metro, treni e traghetti della regione, uno per rete (GTFS convertito in un piccolo database con 90 giorni di orari: le corse con le stesse fermate agli stessi intervalli si salvano una volta sola, e la Svizzera intera occupa 45 MB invece di 248, 6,8 MB da scaricare; Londra 89 MB invece di 244). Dove ci sono più reti (il Regno Unito ne ha 12, una per area) nei Contenuti c'è una casella per ciascuna, per scaricare solo quelle che servono. Con più di tre reti, di default sono spuntate quelle entro 50 km dall'ultima posizione nota del telefono, solo se è nella stessa nazione (da Como le reti svizzere non contano), altrimenti la più vicina, o tutte se la posizione non è nota; una riga sotto le caselle dice quale regola è stata usata, e la scelta si ricorda dal primo download. Nei Contenuti una regione senza reti mostra "Non disponibile per questa nazione" sotto "Mezzi pubblici" ("per questa regione" per una parte di una nazione divisa, come "Francia - Bretagna"; lo stesso per gli altri pacchetti che il catalogo non offre), e la scheda di una fermata dice quando per quella zona non ci sono orari. Nella scheda di una fermata o di una stazione ci sono le prossime partenze delle tre ore successive, nel fuso orario della rete, con la data fino a cui valgono e, accanto alla fonte, il giorno in cui gli orari sono stati presi. Entrano solo reti con una licenza aperta confermata dal catalogo dell'ente: per ora Lettonia, Milano, Roma, la rete nazionale svedese (tutti gli operatori), in Spagna i treni suburbani e quelli ad alta velocità, lunga e media distanza di Renfe, Madrid, Barcellona e Catalogna, Valencia, Siviglia e, nelle Canarie, i traghetti Fred. Olsen (i Baleària sono stati tolti: la fonte ufficiale ha orari solo fino a marzo 2025), in Francia i treni SNCF e le reti di Marsiglia, Nizza, Bordeaux, Tolosa, Strasburgo e degli autobus corsi, la Svizzera intera e gli autobus e tram del Regno Unito, area per area.

Nel **primo avvio** si possono già scaricare più regioni: in cima quelle del proprio paese e dei paesi vicini (quelle il cui riquadro tocca quello del paese: non c'è una tabella dei confini), una ricerca, e per ogni regione scelta i pacchetti da scaricare, con il totale dei MB; i pacchetti proposti seguono i modi di spostarsi (gli orari dei mezzi pubblici con un modo senza auto: a piedi, in bici, escursionismo o con i mezzi pubblici; la rete stradale con "Percorsi di navigazione"). Con "Scarica e continua" i download partono in background e il primo avvio va avanti senza aspettarli. Nell'elenco delle nazioni una regione in download o in coda sta già tra le scaricate: i download hanno il tag `region-download` e uno con il proprio `regionId`, letti da `RegionSyncScheduler.observeDownloadingRegions`. Senza catalogo (offline, o non ancora letto) l'elenco mostra le nazioni installate con il nome tradotto nella lingua dell'app.

Le **guide** invece sono un pacchetto unico per tutto il mondo: pesano poco (circa 1,5 MB compresse) e così si può leggere la guida di qualunque paese. Nello stesso `guides.db` (e in `guides-en.db`) c'è anche la tabella delle ambasciate e dei consolati di tutto il mondo (vedi sotto).

## Ambasciate e consolati da Wikidata

OpenStreetMap ha molte rappresentanze diplomatiche, ma spesso senza tipo, sito o email, e in molti paesi ne mancano. Per questo le guide portano anche la tabella `diplomatic_missions`, circa 10 mila ambasciate, consolati generali e consolati da **Wikidata** (CC0), con paese che invia e paese che ospita (codici ISO), tipo, nome in italiano e in inglese (o, se mancano, in un'altra lingua), città, indirizzo, telefono, sito, email e, quando ci sono, le coordinate.

- **Pipeline**: `wikidata_missions.py` interroga l'endpoint SPARQL di Wikidata con una query per tipo e una per proprietà (una sola query con tutti gli `OPTIONAL` va in timeout) e scarta le missioni chiuse (data di fine passata) e quelle senza codice ISO del paese. Ha un tetto di 15 minuti in tutto e rifiuta un risultato sotto le 6000 righe, che sarebbe quasi certamente un errore. I valori si controllano prima di scriverli (righe con colonne sbagliate o campi obbligatori vuoti saltate, coordinate fuori dai limiti tolte) e il file si scrive in modo atomico. Se Wikidata non risponde si ricopia la tabella dal `guides.db` già pubblicato; senza nemmeno quella le guide escono senza tabella, con un avviso: non falliscono mai per questo.
- **Sul telefono**: la tabella entra nel database dell'app con l'importazione delle guide (schema Room 18, migrazione da 17 a 18 che crea la tabella vuota). Un'app più vecchia la ignora. Nella scheda emergenze della guida le rappresentanze del paese di chi viaggia si fondono con i punti di interesse OSM della regione: una missione già presente su OSM (stesso telefono, o nome simile dello stesso tipo) non si ripete e completa il punto con tipo e recapiti mancanti. Con l'ultima posizione nota, in cima ci sono fino a 3 rappresentanze entro 100 km, con la distanza ("Vicino a te"), poi le altre ("Nel resto del paese"). Il sito, modificabile da chiunque su Wikidata, si apre solo se è un indirizzo `http`/`https`.

## Vaccinazioni per il viaggio

Una scheda nella guida del paese di destinazione apre una schermata in cui si indicano partenza, scali (con le ore di sosta e l'eventuale uscita dall'aeroporto), paesi visitati prima, età di un bambino sotto un anno, un soggiorno di oltre quattro settimane nel paese di partenza e l'eventuale Hajj o Umrah. Il risultato divide le vaccinazioni in obbligatorie, consigliate e da valutare con il medico, con un avviso sempre in cima che ricorda di verificare con l'ambasciata e le fonti ufficiali. Il calcolo è **offline**: le regole stanno nell'app e i dati arrivano nelle tabelle `vacc_*` del pacchetto delle guide.

- **Dati**: file TSV curati a mano nel repository (febbre gialla in ingresso, in uscita e per rischio, polio, requisiti speciali come Hajj e Umrah, vaccini consigliati per paese), tutte le righe e non solo quelle delle regioni pubblicate, perché partenza e scali possono essere paesi senza regione. Le fonti sono Travel.gc.ca (Open Government Licence - Canada 2.0) e TravelHealthPro (Open Government Licence v3.0), riscritte con parole nostre; `vaccinations_draft.py` produce solo bozze da rivedere a mano. I paesi dubbi si sono riletti a uno a uno sulle due fonti (4 ottobre 2026, 25 paesi).
- **Regole sui casi limite**: per un bambino sotto i 9 mesi la febbre gialla è solo "da valutare con il medico" e non compare tra le consigliate; uno scalo di durata non indicata o oltre le 12 ore è descritto come scalo, non come provenienza; la domanda sulla polio in uscita chiede anche se si vive nel paese di partenza; chi vive in Arabia Saudita e fa l'Hajj o l'Umrah vede il vaccino contro il meningococco obbligatorio.
- **Controllo settimanale delle fonti**: il job `vaccinations-check` di `publish-regions.yml` (il lunedì e nelle esecuzioni manuali) confronta Travel.gc.ca (febbre gialla, polio, vaccini per paese) e il PDF saudita per Hajj e Umrah con un'istantanea nel repository, e controlla che l'OMS non abbia pubblicato uno statement sulla polio più recente di quello registrato. Se qualcosa è cambiato lascia un avviso e il resoconto nel riepilogo dell'esecuzione: non tocca i TSV e non blocca la pubblicazione, perché i dati si aggiornano a mano.

## Meteo, storia e clima, città principali

- **Meteo**: la scheda in cima alla guida di una nazione e di ogni città mostra il tempo di adesso e le previsioni di 7 giorni (massima, minima, probabilità di pioggia), da Open-Meteo (CC BY 4.0, senza chiave né account). Nella guida della nazione è il meteo della posizione, arrotondata a circa 10 km, se il telefono è nella regione ("Vicino a te"), altrimenti della capitale; senza rete resta l'ultimo salvato, con l'ora dell'aggiornamento. "Aggiorna" lo richiede al massimo ogni 10 minuti. Non passa da noi: è l'app che interroga Open-Meteo.
- **Storia e clima delle città**: sezioni dalla voce di Wikipedia della città (IT o EN, come la guida), trovata dal sitelink Wikidata della pagina di Wikivoyage e letta dall'API di Wikipedia, a lotti: i dump completi (5 e 24 GB) non stanno nei runner. Sono nuove righe di `cities.db` (categorie `STORIA` e `CLIMA`, con la voce come fonte); della Storia si tiene l'inizio, fino all'ultimo paragrafo entro 4.000 caratteri. Le app vecchie saltano le categorie che non conoscono. Un errore di rete lascia la città senza le due sezioni, mai senza guida; il tempo è limitato a 20 minuti per shard e lingua.
- **Città principali**: la scheda delle città mostra le cinque più popolose, con una stella sulla capitale; popolazione e capitale vengono da Wikivoyage (campo "Abitanti") o da Wikidata (P1082 e P36) e finiscono in `cities.db`.
- **Coordinate delle città**: da Wikidata (P625, con la stessa richiesta della popolazione), nelle colonne `latitude` e `longitude` di `cities.db`, ripetute su ogni sezione della città come la popolazione. Servono all'assistente per la distanza tra due città (vedi [[Assistente IA|Assistente-IA]]). Arrivano man mano che le regioni vengono rigenerate; l'app legge anche i `cities.db` senza le colonne, e lì le città restano senza coordinate. Un errore di rete lascia le coordinate già presenti nel file.

## Due lingue

Dalla versione 0.9.0 guide e città esistono anche in inglese, prese dalle **pagine di Wikivoyage in inglese** e non tradotte dall'italiano: sono testi scritti da madrelingua, spesso molto più ricchi (la sezione "Acquisti" della Germania: 734 caratteri in italiano, 21.000 in inglese).

- **Guide**: un pacchetto a parte (`guidesEn` nel catalogo), non una colonna "lingua" nello stesso file, perché le app vecchie importerebbero anche le righe inglesi. L'app scarica quello della lingua scelta e, cambiando lingua, riscarica subito l'altro (pochi MB).
- **Città**: un pacchetto inglese per regione (`citiesEn`). Sul Wikivoyage inglese le pagine non dicono direttamente in che paese sono: la città si riconosce dal modello `{{usablecity}}`/`{{guidecity}}` e si risale `{{isPartOf}}` fino al paese (Kyoto → Kyoto (prefecture) → … → Japan). Tutto il dump inglese (130 MB) si legge in circa 40 secondi.
- **Fatti rapidi**: le pagine inglesi non li hanno nel testo (li prendono da Wikidata quando si aprono), quindi elettricità e fuso orario vengono dal riquadro della pagina italiana, solo se sono valori neutri ("230V/50Hz", "UTC+1"; le prese "europea", "britannica" si traducono), mentre lingua e valuta le calcola l'app dal codice del paese.
- Le versioni installate portano la lingua davanti ("en-…"): guide italiane e inglesi escono nella stessa pubblicazione con la stessa versione, e senza il prefisso un cambio di lingua non farebbe riscaricare nulla.
- Dopo un cambio di lingua l'elenco delle nazioni rilegge il catalogo: le città installate nell'altra lingua risultano da aggiornare, e un download prende sempre quelle della lingua attuale, anche se parte prima che l'elenco si sia riletto.
- **Guide arricchite dall'altra lingua**: implementate ma **spente**. `translate_guides.py` confronta, per regione o città e categoria, la sezione con quella dell'altra lingua (assente, sotto 300 caratteri o lunga meno della metà) e, dove l'altra è più ricca, la traduce con MarianMT (`opus-mt-tc-big`, CC BY 4.0, CTranslate2 int8 su CPU): l'italiano dall'inglese e l'inglese dall'italiano. La sezione tradotta sostituisce quella povera, con `translated = 1` (le app vecchie ignorano la colonna) e una nota nelle Licenze, perché è un'opera derivata di Wikivoyage. Si accende solo con la variabile del repository `TRANSLATE_GUIDES` uguale a `true`: sui dati attuali sostituirebbe circa 2.000 sezioni italiane, da rivedere a campione prima. Non è mai bloccante: senza motore, modello o tempo la guida esce com'è, e la cache delle frasi già tradotte tiene il lavoro fatto. Finché è spenta, le guide pubblicate non sono tradotte.

## Punti di interesse: cosa portano

- **Categorie** decise in `core:poi` (condiviso con la pipeline): "Da vedere" diviso per tipo. È una **lista bianca**: si pubblica solo quello che ha una categoria precisa, mentre quello che non serve a chi viaggia (servizi sociali, depositi, armadietti per pacchi…) e ogni tag che le regole non conoscono (`ALTRO`) non si pubblica e non si mostra. OpenStreetMap ha centinaia di tipi rari e ogni regione ne porta di nuovi: su 14 regioni "Altro" aveva 825 tipi diversi, 617 con meno di 5 punti. Prima della lista bianca i tipi utili sono stati spostati nelle categorie (impianti sportivi, piscine e terme in Sport; sale da ballo, escape room, karaoke e musica dal vivo in Svago; acquari, planetari, cimiteri con un nome, money transfer e mobile money, car sharing, barbecue, dispensari, posti di salute…) o in categorie nuove (Cambio valuta, Internet cafe). Su 42 regioni ne restano fuori 90.072 su 5,66 milioni (1,6%), per lo più centri civici, college, scuole private, uffici pubblici e tribunali.
- **Controllo delle regole**: `./gradlew :tools:data-pipeline:content:poiCategoryReport --args="poi.db [poi.db ...]"` rilegge dei `poi.db` già pubblicati con le regole attuali e stampa quanti punti restano per categoria e i tag che non si pubblicherebbero più, da guardare prima di ripubblicare le regioni.
- **Orari e indirizzo** per cibo, alloggi, farmacie, ospedali, ambulatori, negozi e rappresentanze diplomatiche; **sito ed email** per alloggi e rappresentanze. Se manca il nome, per queste categorie si usa il marchio (`brand`).
- **Rappresentanze diplomatiche** anche col tag più recente `office=diplomatic`, con il paese rappresentato: la guida mostra ambasciate e consolati del paese di chi viaggia (la nazionalità scelta nell'app), uniti a quelli di Wikidata (vedi sopra).
- **Conteggio pubblicato**: il catalogo porta il numero di punti di interesse di ogni regione (`poi.count`). La pipeline rifiuta un `poi.db` vuoto o con meno della metà dei punti di quello pubblicato (una risposta valida ma vuota di una fonte, non una regione che ha perso davvero metà dei punti) e tiene quello di prima.
- **Nomi tradotti** (`name:en`, `name:it`) quando OpenStreetMap li ha: con alfabeti diversi fanno la differenza ("Kiyomizu-dera" invece di "清水寺"). Indirizzi e civici restano nella lingua del posto, come sui cartelli.
- Le pensiline delle fermate (`shelter_type=public_transport`) si scartano: sarebbero centinaia di segnalini.
- Il file `poi.db` cresce solo con **colonne facoltative in più**: le versioni vecchie dell'app leggono solo le colonne che conoscono.

Perché separati: l'Italia completa pesa gigabyte, ma a chi serve solo la guida e i ristoranti bastano pochi megabyte.

## Numeri civici a celle

I civici non sono pubblicati per regione ma in **celle** di una griglia: ogni cella è un file intero di al massimo circa 10 MB compressi. Dove i civici sono tanti la cella si divide in quattro, fino a riquadri di pochi chilometri; dove sono pochi una cella copre un territorio grande. L'app scarica le celle che coprono la regione e le unisce in un solo file; agli aggiornamenti riscarica solo le celle cambiate. Per un viaggio servono pochi file: Roma 1, Lazio 5, Italia 109, Stati Uniti continentali 474.

Perché così:

- con Overture i civici sono molti di più (Roma circa 8 volte quelli di OpenStreetMap) e crescono di rilascio in rilascio: con le celle una zona che cresce si divide da sola, senza ridisegnare le regioni;
- scartato: dividere i paesi più grandi in macro-aree, che risolve il peso di oggi ma non la crescita;
- scartato: leggere a pezzi un file grande dalle release di GitHub, come si fa per la mappa con Protomaps, per non rischiare i limiti di richieste di GitHub. Ogni cella è un download normale, controllato con sha256.

Le fonti di Overture sono state lette una per una: entrano solo quelle di un elenco nel repository (`tools/data-pipeline/overture-address-sources.tsv`), e una fonte nuova o con la licenza cambiata resta fuori finché non la si rivede (la pipeline lo segnala con una issue). Il criterio è una licenza scritta dall'ente che pubblica i dati, trovata nei suoi testi o nei metadati del suo catalogo: per questo mancano il **Brasile** (l'IBGE dice solo che i file sono pubblici) e il **Mississippi** (solo un disclaimer), dove restano i civici di OpenStreetMap. Una fonte può essere ammessa tranne una zona: il Minnesota entra senza **Lake County**, che dichiara i suoi dati "non per terzi", tolta con il suo confine ufficiale del Census. I doppioni si tolgono prima di pubblicare: un civico di Overture si scarta se entro 30 metri c'è già lo stesso numero in OpenStreetMap.

Lo "stesso numero" si confronta senza spazi né maiuscole, e con bis, ter e quater scritti come una lettera: in Francia Overture (dalla BAN) scrive "12B" dove OpenStreetMap ha "12 bis", "12bis" o "12b". Un civico di OpenStreetMap con più numeri ("12;14") o un intervallo ("20-24") copre ogni numero della lista e i due estremi, non quelli in mezzo. "12", "12A" e "12B" restano civici diversi, e quello mostrato nell'app è sempre scritto come nella fonte. Misura sui dati veri (ottobre 2026), quota dei civici di Overture che restano come nuovi:

| Zona | Prima | Dopo |
|---|---|---|
| Parigi, XI arrondissement | 23,1% | 17,7% |
| Utrecht | 5,5% | 5,0% |
| Bologna | 4,7% | 4,7% |

Quasi tutto il resto sono davvero civici diversi e vicini. Non si uniscono di proposito un numero senza lettera e uno con la lettera ("12" e "12a"): nei Paesi Bassi Overture non ha le lettere, ma unirli toglierebbe anche i "12" veri accanto ai "12a".

Le celle stanno su **12 release** (`address-cells-0` … `address-cells-11`, scelta con un hash stabile dell'id della cella), per restare lontani dal limite di 1000 file per release; all'inizio erano 6. Dodici è un multiplo di sei: una cella con hash modulo 12 minore di 6 resta dov'era, le altre passano alla release n+6 solo quando si rigenerano, e gli indirizzi già pubblicati in `address-grid.json` restano validi fino ad allora.

Se una cella è già pubblicata e una delle due fonti (OpenStreetMap o Overture) fallisce, la cella non si ripubblica con i soli dati dell'altra: resta la versione pubblicata. Una cella mai pubblicata esce comunque, con quello che c'è.

### Indice di ricerca degli indirizzi

Per cercare un indirizzo nel Navigatore ("Via Roma 12", vedi [[Mappa|Mappa]]) ogni cella pubblica, accanto ai civici, un piccolo database SQLite, `addresses-search.db` (formato 2):

- una tabella `street` con il nome della via, la città e una chiave di ricerca (minuscole, senza accenti, punteggiatura ridotta a spazi: la stessa funzione nella pipeline e nell'app);
- una tabella `address` `WITHOUT ROWID`, con chiave primaria (via, civico) e coordinate relative a un'origine della cella, in pagine da 1 KB: file piccolo e ricerca per chiave primaria;
- la via di ogni civico viene dalla fonte (Overture, `addr:street` di OSM) o, se manca, dalla strada con nome più vicina entro 50 m, presa dalle tile della mappa già scaricate per la cella.

Nell'indice delle celle (`address-grid.json`) la voce `search` è **facoltativa**: le celle pubblicate prima non l'hanno e funzionano come sempre, solo senza ricerca. Una cella pubblicata senza indice si rigenera al suo turno anche se i civici non sono cambiati; se cambia solo l'indice, restano i civici pubblicati e cambia solo la versione della cella. Sul telefono le celle della regione si uniscono in un solo `addresses-search.db` per regione (vie uguali in celle diverse diventano una sola, coordinate ricalcolate su un'origine unica, ordinamento passando da un file temporaneo e non dalla memoria, che per milioni di civici non basterebbe). L'app lo legge con una connessione in sola lettura per regione, fuori da Room, che si chiude quando il file viene sostituito o eliminato.

I civici per regione (solo OpenStreetMap) non si pubblicano più: le app più vecchie della 0.8.0, che non conoscono le celle, tengono quelli già scaricati ma non ne ricevono di nuovi. È un sacrificio scelto apposta, per avere un solo modo di pubblicare i civici da mantenere.

## Compressione

Guide, punti di interesse e civici si scaricano compressi in **xz** (le guide da 6,3 a 1,5 MB). Sul Wi-Fi cambia poco, ma su rete mobile e in roaming conta. Il catalogo dice sia il file compresso sia l'impronta (sha256) di quello decompresso: l'app li controlla entrambi.

## Aggiornamenti settimanali

Una pipeline in `tools/data-pipeline`, lanciata ogni notte da GitHub Actions, rifà a turno un settimo delle regioni. Le celle dei civici hanno un turno più lungo: ogni notte se ne rifà un trentesimo. Rigenera solo quello che è cambiato: se le tile di una regione non sono cambiate, la mappa resta la stessa versione e gli utenti non la riscaricano.

## Compatibilità con le versioni vecchie dell'app

Il catalogo porta `minAppVersionCode`: se i dati richiedono un'app più recente, l'app non prova a scaricarli e mostra "Aggiorna l'app" invece di un errore. La pipeline, a sua volta, si rifiuta di pubblicare dati che richiedono un'app non ancora rilasciata.

## Pulizia del testo delle guide

Le guide arrivano dal wikitext di Wikivoyage, che la pipeline trasforma in testo semplice. Oltre a titoli, elenchi e link, dalla versione 0.9.0 si occupa anche di: entità HTML (`&mdash;`, `&nbsp;`, lettere accentate), template annidati (i valori come le valute diventano testo: "500 ALL"), link dentro le didascalie delle immagini, gallerie e tabelle (tolte), a capo dentro un paragrafo (uno spazio, come su Wikivoyage), righe vuote dopo i sottotitoli e fra le voci di un elenco, apostrofi attaccati al corsivo ("l'Arte").
