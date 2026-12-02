# Mappa

Italiano · [[English|Map]]

Questa pagina spiega le scelte della mappa offline, della mappa d'insieme, della mappa del mondo, del Navigatore e della navigazione passo passo.

## Mappa offline in PMTiles

La mappa è un file **PMTiles**: un solo file che contiene tutte le tile vettoriali (i quadrati della mappa, con strade ed edifici come forme e non come immagini). MapLibre, la libreria che disegna la mappa, lo legge direttamente (`pmtiles://`). Così non servono un server di tile né migliaia di file piccoli.

<img src="https://raw.githubusercontent.com/miracle091/pocket-travel/main/docs/images/map.png" width="270" alt="Mappa offline di San Marino con i punti di interesse e il pulsante dei filtri con il numero delle categorie nascoste" />

### Estrazione sul dispositivo

Il dispositivo non scarica una mappa preparata dal progetto. Legge dalla build giornaliera di Protomaps **solo le tile del rettangolo della regione**, con richieste HTTP a intervalli di byte, e le scrive in un file suo.

Le tile uguali, come il mare, si salvano una volta sola. Si riconoscono dal contenuto, senza calcolare un'impronta SHA-256.

La memoria resta bassa anche nelle regioni molto grandi (Siberia, Nunavut, Estremo Oriente):

- l'estrazione procede a blocchi di id di tile;
- l'indice delle tile già scritte sta in un file temporaneo, non in memoria;
- le voci dell'indice arrivano in ordine di id; quando non è così, si ordinano a pezzi su disco;
- la directory del file finale (radice e foglie) si scrive in streaming;
- per riconoscere le tile uguali l'app ricorda solo i contenuti fino a 4 KB, in una tabella di al massimo 2 MB che tiene quelli già ripetuti.

Un contenuto dimenticato dalla tabella si riscrive. Il file resta corretto, solo un po' più grande. Con 3,5 milioni di tile la memoria usata è di circa 2 MB invece di 240 MB.

### Lettura in rete

La build si legge con l'OkHttpClient dell'app. Ogni risposta passa questi controlli:

- deve essere 206 con un `Content-Range` coerente con la richiesta; una risposta 200 si rifiuta;
- l'ETag della build deve restare lo stesso per tutta l'estrazione.

Connessione e lettura hanno 15 e 30 secondi di tempo. Errori di rete, 5xx, 408 e 429 si riprovano fino a 3 volte, dopo 1 e 3 secondi. Con "Annulla" la richiesta in corso si interrompe subito.

Le tile vicine si chiedono insieme, in blocchi che durano circa 6 secondi alla velocità media delle letture precedenti (media mobile). Un blocco va da 256 KB a 16 MB; il primo è di 1 MB.

Una lettura che riceve i dati a goccia non fa scattare il timeout. Per questo l'app la controlla da sé: la interrompe e la riprova su una connessione nuova, come un errore di rete, in due casi:

- per 15 secondi, contati dall'arrivo delle intestazioni, la velocità resta sotto 2 KB/s;
- dopo almeno 3 letture, la velocità resta sotto un decimo della media.

Senza questo controllo, sull'emulatore la lettura della Siberia scendeva a 20 KB/s su un blocco da 16 MB, che il PC riceveva in poco più di un secondo.

Dopo un fermo i pezzi si dimensionano sulla velocità appena vista. La soglia resta invece un decimo della media precedente, che scende solo con le letture concluse. Se anche la connessione nuova va così piano, finiti i tentativi la regione mostra l'errore. L'alternativa sarebbe procedere per minuti a pochi KB/s.

Una lettura grande si fa a pezzi della stessa durata. Se la rete rallenta a metà, i pezzi successivi si accorciano. Un nuovo tentativo riparte dal byte già ricevuto, non dall'inizio.

Le connessioni della build stanno in un pool separato da quello dell'app. Il pool si svuota dopo ogni lettura ferma e alla fine dell'estrazione, perché `Call.cancel()` da solo non chiude una connessione HTTP/2. "Annulla" interrompe anche la scrittura finale del file, e un file scritto a metà si cancella.

### Lettura a blocchi

La build di Protomaps tiene le tile vicine una dopo l'altra. Per questo il dispositivo le legge a blocchi di 16 MB, saltando buchi fino a 256 KB, invece di fare una richiesta per tile. La mappa della Lettonia (248 MB) richiede circa 3 minuti sull'emulatore invece di oltre un'ora, con il 5% di dati in più.

Durante l'estrazione la riga della regione mostra "Estrazione della mappa · X%". La percentuale si calcola sui byte delle tile da scaricare, letti dall'indice della build.

Il peso della mappa non si conosce prima dell'estrazione. Nell'elenco delle nazioni il peso di un download o di un aggiornamento che comprende la mappa è scritto "6,3 MB + mappa", e su rete mobile l'app chiede conferma. Lo stesso vale per la sola mappa dai Contenuti della regione: "La mappa può superare i 100 MB e il download usa la rete mobile. Continuare?".

### Aggiornamenti a differenze

Quando esce una nuova versione della mappa di una regione già scaricata, il dispositivo confronta l'indice della build nuova con quello del suo file. Scarica solo le tile nuove o cambiate e copia le altre dal file che ha già. Una tile si considera uguale se ha la stessa lunghezza.

Per l'Italia, dopo un mese, l'aggiornamento è circa un terzo dei dati invece di 2,3 GB. Se il confronto non riesce, il dispositivo scarica la mappa intera.

Alle zoom basse una tile copre un'area grande e cambia spesso contenuto senza cambiare lunghezza: su San Marino 3 tile su 75 tra due build a sei giorni di distanza. Per questo le tile fino a z6 si riscaricano sempre. Per l'Italia sono circa 1,7 MB; fino a z10 sarebbero 115 MB.

Prova sulla Lettonia con due build a sei giorni di distanza (26 set → 2 ott 2026):

| Misura | Valore |
|---|---|
| Tile scaricate | 1.125 |
| Tile copiate | 84.290 |
| Dati di rete | **62 MB invece di 263** (24%) |
| Richieste | 281 invece di 153 |

Le richieste raddoppiano perché le tile cambiate sono sparse: si risparmiano dati, non per forza tempo.

Il file che ne esce non è identico a una mappa scaricata da zero. Nella prova 58 tile su 85.415 (0,07%, tra z9 e z14) erano cambiate senza cambiare lunghezza. Restano quelle vecchie finché un aggiornamento successivo non le cambia davvero. È il prezzo del confronto per lunghezza: l'indice di PMTiles non ha un'impronta per tile. Alzare a z8 la soglia delle tile riscaricate sempre non ne avrebbe presa nessuna.

### Un percorso diverso per ogni versione del file

MapLibre tiene in memoria l'intestazione di un file PMTiles per tutta la vita dell'app. Se il file viene sostituito nello stesso percorso, MapLibre legge dati sbagliati e l'app si chiude. Per questo ogni versione del file ha un percorso diverso (`.v-<nome>-<data>/../file.pmtiles`). I collegamenti al file (link) non sono un'alternativa: Android li vieta alle app.

### Mappa leggera

Nei Contenuti di ogni nazione l'interruttore **Mappa leggera** toglie lo zoom 14, l'ultimo della mappa: l'estrazione non lo cerca nell'indice. La scelta vale per tutta la regione.

L'interruttore è acceso di default, quindi una mappa scaricata da zero è leggera. Una mappa dettagliata già installata resta dettagliata anche agli aggiornamenti, finché non si cambia l'interruttore.

Il file leggero dichiara 13 come zoom massimo e lo stile lo legge dall'header. Ingrandendo, MapLibre allarga la z13 invece di lasciare buchi.

Cambiare la scelta riestrae la mappa con l'aggiornamento a differenze. Verso la mappa leggera non si scarica niente, perché le tile si copiano da quella installata. Verso la mappa dettagliata si scarica solo la z14. Misure sull'emulatore:

- Île-de-France: da 120 a 56 MB in pochi secondi e senza rete, e di nuovo a 120 MB in circa 30 secondi;
- San Marino: da 2,5 a 2,0 MB, con la stessa memoria usata a z17.

Senza z14 si perdono gli edifici piccoli (case sparse, parte dei fabbricati in città) e i nomi di molte vie minori. Strade, sentieri, località e punti di interesse restano.

#### Perché tutto o niente

Lo zoom 14 è quasi metà della mappa: Lettonia 111 MB su 254, Italia 1,1 GB su 2,3. L'alternativa valutata era scaricarlo solo sotto le tile z13 "dense" e lasciare che MapLibre ingrandisca la z13 altrove. Gli indici della build del 2 ott 2026 danno queste misure, tenendo lo z14 solo sotto una z13 di almeno N KB:

| Soglia | Lettonia: risparmio | Italia: risparmio | Tile z13 che tengono lo z14 (LV / IT) |
|---|---|---|---|
| 10 KB | 82 MB (~32% della mappa) | 254 MB (~11%) | 5,9% / 22% |
| 20 KB | 100 MB (~39%) | 569 MB (~25%) | 1,1% / 9,3% |
| 40 KB | 107 MB (~42%) | 909 MB (~40%) | 0,2% / 2,2% |

In Lettonia lo z14 pesante è tutto in poche città: a 20 KB restano Riga, Jurmala e Cesis. In Italia no: montagne e borghi stanno tra 10 e 30 KB (Cortina 27, Abetone e Cinque Terre 18, Gran Sasso 16). Il risparmio grande arriverebbe solo togliendo lo z14 proprio dove si cammina.

Senza z14 la mappa di Protomaps perde anche:

- marciapiedi e attraversamenti;
- tram, funicolari e ferrovie a scartamento ridotto;
- i contorni più precisi degli edifici;
- alcuni punti (parchi, cimiteri, supermercati).

Sentieri, strade minori e cime ci sono già a z13.

Una z14 solo in parte non funziona con MapLibre: dentro lo zoom massimo una tile che manca resta vuota e non si ricava da quella sotto. Per questo la scelta è tutto o niente per regione (2 ott 2026).

## Stile della mappa

Lo stile di MapLibre è il file che dice come disegnare ogni strato della mappa: colori, spessori, etichette, filtri. Sta dentro l'app, quindi una sua correzione vale anche per le mappe già scaricate, senza scaricarle di nuovo.

### Acqua

Lo strato `water` di Protomaps contiene sia le aree d'acqua sia le linee dei corsi d'acqua. Le aree hanno il filtro `Polygon`. Senza questo filtro lo stile riempirebbe anche le linee come poligoni: cunei d'acqua nel deserto di Gibuti, il Reno larghissimo in Liechtenstein. Fiumi, torrenti e canali sono linee blu sottili in uno strato `waterways` a parte, anche nella mappa del mondo.

### Nomi di località e strade

I nomi seguono la lingua dell'app:

- in italiano: `name:it`, poi `name:en`, poi il nome locale;
- in inglese: `name:en`, poi il nome locale.

Nei riquadri dei punti di interesse, nella Guida e nell'assistente l'italiano salta `name:en` in Italia, San Marino, Città del Vaticano e nella Svizzera italiana, perché lì il nome locale è già italiano. La Svizzera italiana è un poligono approssimato di Ticino con Mesolcina e Calanca, Bregaglia e Valposchiavo (`isItalianSpeakingPlace`).

Nella mappa del mondo i nomi dei paesi in inglese vengono dal codice del paese.

### Font

Il font della mappa è Noto Sans, dentro l'app. Copre latino esteso (lettone, polacco, turco, vietnamita…), greco, cirillico, armeno, ebraico, arabo, thai e georgiano.

Mancano cinese, giapponese e coreano, che richiederebbero centinaia di file. Mancano anche le scritture indiane, che MapLibre non compone. In queste scritture un nome senza `name:it` o `name:en` non si vede sulla mappa; si vede nel riquadro del punto.

## Filtri e segnalini


<img src="https://raw.githubusercontent.com/miracle091/pocket-travel/main/docs/images/filters.png" width="270" alt="Filtri della mappa divisi in gruppi, ognuno con i suoi interruttori" />
### Filtri

I filtri stanno nel pulsante in basso a destra, in un foglio diviso in gruppi (Hotel e ristoranti, Visite e tempo libero, Salute ed emergenze…). Un numero sul pulsante conta le categorie nascoste. Il foglio sostituisce una fila di chip sopra la mappa: con più di 20 categorie la fila coprirebbe la mappa e ne mostrerebbe tre o quattro alla volta.

Il foglio elenca solo le categorie presenti nella regione. Un occhio barrato nasconde tutte le categorie: in alto per il foglio intero, accanto a ogni gruppo per il gruppo. Un occhio le mostra tutte. In alto compare solo l'icona utile, o entrambe quando alcune categorie sono nascoste e altre no. Il testo "Mostra tutto" o "Nascondi tutto" resta come descrizione per TalkBack.

### Segnalini

L'app mostra al massimo circa 3.000 punti di interesse dell'area inquadrata. Li sceglie per cella, così il campione copre tutta l'area. Caricare tutti i punti insieme chiuderebbe l'app per memoria esaurita nella scheda Mappa dell'Italia scaricata per intero.

Categorie nascoste, "In sedia a rotelle" e "Solo posti accessibili" si applicano **nella query, prima** di contare e scegliere il campione. Con "solo farmacie" il campione si sceglie fra le farmacie, non fra tutti i punti per poi togliere quelli nascosti. Per lo stesso motivo i parcheggi per disabili non occupano celle.

Le categorie presenti nell'area vengono dalla stessa query, filtri compresi. Una categoria nascosta resta quindi nel foglio, per poterla riattivare.

Due indici sui punti di interesse tengono veloci queste query nelle nazioni grandi: regione e latitudine, regione e codice della categoria con il tag OSM. Dal secondo si leggono le categorie presenti senza scorrere la tabella. Le categorie si leggono una volta per regione, non a ogni spostamento.

Per sapere se l'area supera il massimo, la query chiede una riga in più del massimo invece di contare tutta l'area.

Su un'area alta più di mezzo grado il campione si sceglie leggendo la regione in ordine di rowid (`spreadInWideBounds`). A quell'altezza la fascia di latitudine di una nazione grande ha già decine di migliaia di righe sparse sul disco, più costose da leggere della tabella in sequenza.

Le richieste di ricaricare i segnalini passano da un solo raccoglitore conflato. Un caricamento iniziato finisce sempre, e poi si legge lo stato più recente. Annullarlo a ogni fermo della mappa lascerebbe una nazione grande senza segnalini.

Una vista a cavallo dei 180° (Nuova Zelanda, Estremo Oriente russo, Alaska) mostra i segnalini come le altre.

I segnalini sono un livello dello stile: una sorgente GeoJSON con un livello di simboli. L'app non usa il plugin delle annotazioni di MapLibre, che non riceve più aggiornamenti. Con quel plugin il gestore dei simboli andava chiuso prima di ogni cambio di stile, altrimenti l'app si chiudeva.

### Tipi e categorie dei punti di interesse

Sotto il nome, il pannello del punto e i risultati della ricerca mostrano il **tipo preciso** (`poiTypeLabel` in `PoiTypes.kt`). Quando il tag non ha un tipo, mostrano la categoria. I luoghi famosi presi solo con `wikidata` hanno il loro tipo: Ponte, Piazza (anche le piazze pedonali e le relazioni di vie), Parco nazionale, Cima, Catena montuosa. I siti monumentali (`type=site`) mostrano "Luogo storico".

Alcuni tipi hanno una categoria propria:

- **Porti turistici**, nel gruppo Trasporti, con l'icona della barca a vela.
- **Cambio valuta** (`amenity=bureau_de_change`), nel gruppo con banche e bancomat, con l'icona `currency_exchange`, visibile in ogni modo. Dentro le banche i cambiavalute si perderebbero. In 28 paesi di Asia, Africa e Sud America sono il 4% delle banche (3.221 contro 83.229), ma nei paesi turistici molti di più: Emirati 59%, Tanzania 33%, Thailandia 13%.
- **Internet cafe** (`amenity=internet_cafe`), nel gruppo Servizi pubblici accanto alle biblioteche, con l'icona `computer`. Di default si vedono solo a piedi e con i mezzi pubblici. Servono per stampare la carta d'imbarco, chiamare o usare un PC. In 42 regioni sono 7.750, per lo più in India, Filippine, Etiopia, Giappone (molti sono manga kissa aperti di notte) e Sud America; in Nord America quasi nessuno.

I mercati all'aperto (`amenity=marketplace`) stanno tra i negozi. I villaggi turistici e i residence (`leisure=resort`) stanno tra gli alloggi.

Non esiste un filtro "Altro": un punto senza una categoria precisa non compare sulla mappa (vedi [[Punti di interesse in Dati e pacchetti|Dati-e-pacchetti#punti-di-interesse-cosa-portano]]). Le versioni dell'app che hanno ancora "Altro" vi mostrano i tipi spostati nelle categorie nuove.

## Icone e reti escluse nella Guida

Le icone delle sezioni della Guida e il riquadro delle reti escluse sono descritti in [[Sezioni della guida|Schermata-Guida#sezioni-della-guida]] e [[Orari non inclusi|Schermata-Guida#orari-dei-mezzi-pubblici-non-inclusi]].

## Cosa si vede quando la mappa non c'è

La scheda Mappa non è mai vuota. Mostra la prima disponibile di queste mappe:

1. la **mappa completa**, se è scaricata;
2. la **mappa d'insieme** della regione: strade principali e confini, zoom 0–9, al massimo 10 MB; arriva con ogni download della regione;
3. con la rete, la **mappa del mondo** (zoom 0–8): un file del progetto pubblicato su GitHub e letto a pezzi;
4. uno sfondo che dice che la mappa manca, con il pulsante per scaricarla.

I punti di interesse si vedono sempre. Una barra ricorda che il dettaglio delle strade e il calcolo dei percorsi richiedono la mappa e la rete stradale scaricate. Se il suo «Scarica» non raggiunge il catalogo, la barra lo dice al posto del promemoria. Quando Android blocca la rete dell'app, dice anche il motivo.

La sorgente della mappa resta indefinita (`null` in `MapRouteViewModel`) finché il controllo dei file non finisce. Senza questa attesa la barra "Scarica la mappa" comparirebbe per un attimo anche con la mappa già installata.

Tornando alla scheda Mappa dalla Guida o dal Navigatore, la mappa resta dove era stata lasciata. Le schede della pagina della regione stanno in un `SaveableStateHolder`, che conserva la camera. L'area inquadrata si azzera solo cambiando regione.

## Mappa delle nazioni

La mappa delle nazioni colora i paesi secondo lo stato: disponibili e scaricati. Lo stato arriva dopo il primo stile, quando il catalogo è caricato.

Lo stile si ricarica solo per tema e lingua. Le nazioni disponibili e quelle scaricate sono due livelli a colore fisso sopra la terra. Il loro filtro sui codici dei paesi si cambia con `setFilter`, che ricalcola i livelli.

Il motivo è un comportamento di MapLibre 13.7.1: un nuovo stile con lo stesso GeoJSON riusa le tile già preparate e non ricalcola i livelli aggiunti o cambiati. Un secondo `setStyle` con il colore per stato lascerebbe le nazioni nere o senza colore.

Per lo stesso motivo ogni lingua ha la sua sorgente delle etichette (`labels-it`, `labels-en`), che MapLibre disegna da capo. Con una sorgente sola, dopo un cambio di lingua i nomi dei paesi resterebbero nella lingua precedente.

## In sedia a rotelle

La casella «In sedia a rotelle» nasconde i posti non accessibili e mostra distintivi e parcheggi per disabili: le scelte sono in [[Accessibilità e voce|Accessibilita-e-voce#in-sedia-a-rotelle]].

## Fermate e partenze

Il riquadro di una fermata mostra le partenze delle tre ore successive, con i ritardi dove l'ente li pubblica. Il pulsante «Fermate vicine» elenca le fermate entro 500 metri: regole e motivi sono in [[Mezzi pubblici|Mezzi-pubblici#partenze-e-fermate]].

## Navigatore

Il **Navigatore** compare in due posti:

<img src="https://raw.githubusercontent.com/miracle091/pocket-travel/main/docs/images/navigator.png" width="270" alt="Navigatore senza destinazione: la propria posizione e i punti di interesse vicini, con la ricerca «Cerca una destinazione»" />
<img src="https://raw.githubusercontent.com/miracle091/pocket-travel/main/docs/images/route.png" width="270" alt="Navigatore con il percorso a piedi fino al Palazzo Pubblico di San Marino: la stella dei preferiti, Aggiungi tappa, i modi fino ai mezzi pubblici, tempo, distanza, Altri percorsi e il pulsante per partire" />

- nella barra principale (Nazioni, Navigatore, Documenti, Altro), per cercare e navigare fra tutte le nazioni scaricate;
- come scheda della pagina di ogni regione (Guida, Mappa, Navigatore, IA), con quella regione per prima nella ricerca.

Destinazione e navigazione in corso sono le stesse nei due posti. Come lo ottiene il codice è spiegato in [[Navigatore in Architettura|Architettura#navigatore-servizio-e-notifica]].

La schermata segue il modello delle app di navigazione:

- la mappa a tutto schermo;
- senza destinazione, in alto la barra "Cerca una destinazione";
- con la destinazione, un pannello agganciato al bordo con partenza, arrivo, il pulsante per scambiarli e il modo;
- in basso, un pannello trascinabile con tempo e distanza, **Avvia** e le svolte del percorso.

Il modo iniziale segue i modi di spostarsi scelti: l'auto se c'è auto o camper, altrimenti la bici, altrimenti a piedi.

### Ricerca della destinazione

#### Per nome

La ricerca cerca per nome tra i punti di interesse di tutte le regioni installate, prima quella aperta. I risultati hanno tipo, distanza e regione.

Maiuscole e accenti non contano: "riga" trova "Rīga", anche con nomi in cirillico o greco. Ogni lettera diventa il gruppo delle sue varianti in un pattern `GLOB` di SQLite. Così la ricerca non richiede indici né migrazioni del database.

La regola vale nei due versi anche per le lettere che non sono una lettera base con un accento (ł, ø, đ, ð, ħ, ŧ, ı): "Łódź" trova "Lodz" e "kırklareli" trova "Kirklareli". I nomi scritti in OpenStreetMap con l'accento separato dalla lettera si trovano solo nei pacchetti dei punti di interesse costruiti con questa normalizzazione; quelli installati prima la ricevono al loro aggiornamento.

Prima vengono i posti da visitare (musei, monumenti, luoghi di culto, attrazioni, parchi a tema e zoo) e i nomi uguali alla ricerca, poi la distanza. Così "Louvre" dà il museo prima di hotel e parcheggi con il suo nome.

#### Per indirizzo

La ricerca legge anche indirizzi come "Via Roma 12" o "12 Rue de Rivoli", nelle regioni con i numeri civici scaricati. Il civico è l'ultima parola se somiglia a un numero civico, altrimenti la prima. I risultati hanno il tipo "Indirizzo".

Con il civico si trova l'indirizzo esatto. Senza, compare una voce per via, sul civico più vicino al centro della via.

I dati sono nell'indice di ricerca degli indirizzi della regione (vedi [[Indice di ricerca degli indirizzi|Dati-e-pacchetti#indice-di-ricerca-degli-indirizzi]]). Le regioni con i numeri civici scaricati prima di questo indice non danno risultati finché le loro celle non si aggiornano.

#### Coordinate e link

Nel campo della destinazione e delle tappe si possono scrivere:

- coordinate in gradi decimali («43.6, 1.44», «43,6 1,44»), con virgola, punto e virgola o spazio fra i due numeri, o in gradi, primi e secondi («41°53'24.8"N 12°29'32.3"E», «N 41° 53.413' E 12° 29.538'»);
- Plus Code completi («8FHJVHXV+5Q», anche nei link di plus.codes e di Google Maps);
- link di Google Maps (`@lat,lon`, `!3d…!4d…`, `q`, `query`, `ll`, `destination`, `daddr`, il nome da `/place/`; nei link vecchi `destination` e `daddr` valgono più di `ll`, che è il centro della mappa); di un percorso (`/maps/dir/…`) si prende solo l'arrivo;
- link di OpenStreetMap (`mlat`/`mlon`, `#map=zoom/lat/lon`) e i loro link brevi (`osm.org/go/…`), che contengono già le coordinate;
- link di Apple Maps (`ll`, `q`, `coordinate`, `sll`, e di un percorso l'arrivo da `daddr`), Waze (`ll`, `q` e i link `waze.com/ul/h…`), Organic Maps e CoMaps (`omaps.app/…`, `ge0://…`), OsmAnd, HERE WeGo, Mapy e Magic Earth.

Questi testi danno subito la sola riga «Coordinate», senza la ricerca per nome (`readPlace` in `PlaceReader.kt`). Fanno eccezione i link con un testo da cercare, come quelli di Google Maps senza coordinate (`q`, `query`, il nome da `/place/` o `/search/`), Waze (`q`), HERE WeGo (`/search/…`, `/discover/…`) e Mapy (`q`): la destinazione è quel nome e parte la ricerca, non il centro della vista del link, tranne quando il testo è già una coppia di coordinate. Il punto va alla regione installata il cui riquadro lo contiene, altrimenti a quella aperta.

I link abbreviati di Google (`goo.gl`, `maps.app.goo.gl`), Apple (`maps.apple/p/…`) e Mapy (`mapy.com/s/…`, `mapy.cz/s/…`) contengono solo un codice e si leggono con la rete, dopo il consenso (`ShortLinkExpander.kt`):

- al primo link una finestra dice quale servizio si contatta; «Consenti» vale per i tre servizi e si cambia con «Link abbreviati» in Altro → Impostazioni, «Non ora» vale finché la ricerca resta aperta;
- la richiesta parte solo con la ricerca a schermo, e si annulla se il testo cambia. Contiene solo il codice del link e lo User-Agent dell'app, senza cookie. Le richieste sono al più 5, in 10 secondi al massimo, solo in HTTPS e verso i domini del servizio;
- il posto si prende dall'indirizzo del redirect; solo di Apple si legge la pagina, che ha il punto nei meta tag. Le pagine di Google non si aprono, perché il loro centro può essere la posizione di chi chiede;
- un link incollato dà la riga «Coordinate», uno condiviso apre l'anteprima; uno scritto a mano si legge solo con il tasto Cerca della tastiera, così non parte un codice a metà. Se porta solo un nome, parte la ricerca di quel nome. Se la rete manca, il tasto Cerca riprova la lettura.

Senza consenso o senza rete l'app chiede di incollare il link completo. I link `share.here.com/p/…` di HERE WeGo si leggono senza rete quando contengono le coordinate; quelli con il solo id del posto non si leggono. Nemmeno i Plus Code corti, senza le prime quattro cifre, si leggono.

#### Da altre app

Il Navigatore riceve una destinazione da altre app in due modi:

- un indirizzo `geo:` aperto da un'altra app (rubrica, browser, chat);
- un testo con coordinate o un link di mappe condiviso con «Navigatore» dal menù Condividi (alias `SharePlaceAlias` di `MainActivity`; «Chiedi all'assistente» resta).

In entrambi i casi il Navigatore si apre con la destinazione nell'anteprima del percorso, senza avviare la navigazione. Un `geo:0,0?q=testo` apre la ricerca della destinazione con quel testo. Un testo senza un posto leggibile, o una navigazione in corso, danno un avviso. Il testo si accorcia a 2.000 caratteri.

`MainActivity` è `singleTop`. Con l'app in cima al suo task, la richiesta arriva all'istanza aperta con `onNewIntent` invece di aprirne un'altra. La prende solo l'istanza visibile.

#### Punto sulla mappa

Tenendo premuto sulla mappa della scheda Mappa compaiono il segnalino della destinazione e un foglio «Punto sulla mappa» con le coordinate. **Naviga qui** apre il Navigatore con quel punto. Anche **Percorso** nel riquadro di un punto della mappa apre il Navigatore con quella destinazione.

### Partenza, recenti e preferiti

La partenza è la propria posizione (GPS) o un altro posto, cercato come la destinazione. Da un posto scelto si vede solo il percorso: la navigazione passo passo parte dalla propria posizione.

Le ultime 10 destinazioni restano sul dispositivo, la più recente per prima. Il pannello dei Recenti parte chiuso, con il solo titolo, e si apre trascinandolo. La X toglie una destinazione; il cestino le toglie tutte, con conferma.

La stella accanto alla destinazione la salva tra i preferiti con un nome libero, con «Alloggio» proposto sotto il campo. Il campo della destinazione prende il nome scelto, e salvare di nuovo lo stesso punto ne cambia il nome. I preferiti restano solo sul dispositivo (`FavoriteDestinations`, preferenze `navigation_favorites`, al massimo 50). A campo vuoto compaiono in cima ai recenti, nella ricerca della destinazione e delle tappe. La stella piena o la X li tolgono.

### Senza destinazione

Con il GPS acceso e senza destinazione, la mappa mostra la propria posizione e i punti di interesse attorno:

- entro 150 m, oppure 300 e 600 m se vicino ce ne sono meno di 5, così in campagna la mappa non resta vuota;
- al massimo 30, i più vicini, con lo zoom che inquadra il raggio;
- ricercati dopo ogni spostamento di 50 m.

La ricerca del Navigatore non riparte a ogni rilevazione del GPS, ma solo quando la posizione si sposta di più di 200 m.

Prima del calcolo del percorso la mappa mostra le regioni di partenza e arrivo, non solo quella aperta.

### Tappe

"Aggiungi tappa" aggiunge fino a tre tappe fra partenza e arrivo. Si cercano come la destinazione: luoghi, indirizzi, coordinate, recenti e preferiti. Ogni tappa ha le frecce per l'ordine e la X per toglierla. "Scambia" le mette in ordine inverso. Una nuova destinazione dal riquadro di un punto della mappa le toglie.

A BRouter vanno tutti i punti in `lonlats`: partenza, tappe, arrivo. Per ogni tappa il percorso tiene l'indice del suo punto più vicino (`Route.viaPointIndexes`).

Il controllo della rete stradale mancante e la scelta delle regioni da unire guardano anche le tappe. Con le tappe manca il nuovo tentativo con una regione sola quando la partenza o l'arrivo restano isolati, perché il percorso con una regione sola salterebbe le tappe fuori da quella regione.

### Rete stradale

La rete stradale è il contenuto con strade e sentieri su cui BRouter calcola i percorsi. È fatta di segmenti in file `.rd5`, il formato di BRouter: tile di 5×5 gradi con la rete già pronta per il calcolo.

Non è nel download normale di una regione, perché pesa molto: l'Italia 840 MB. Se manca, la schermata la scarica con un tocco e poi calcola da sola. Chi attiva "Percorsi di navigazione" (primo avvio o Impostazioni → Modi di spostarsi) la riceve con ogni regione.

Nei Contenuti si sceglie per quali modi è la rete stradale (vedi [[Dati e pacchetti|Dati-e-pacchetti]]): la rete stradale completa o la rete stradale solo auto. Con la rete solo auto, a piedi, in bici o in sedia a rotelle il Navigatore lo dice e propone di scaricare quella completa. Dal Navigatore, "Scarica" a piedi o in bici prende sempre quella completa.

#### Rete stradale mancante

Prima di calcolare, il Navigatore controlla se la linea fra partenza e arrivo esce dalle zone della rete stradale scaricata. L'alternativa sarebbe aspettare un errore generico di BRouter dopo un lungo calcolo.

Se la linea esce, un riquadro elenca le regioni da scaricare, in ordine dalla partenza all'arrivo e con il peso di ciascuna. L'icona di download le scarica tutte, con l'avanzamento complessivo, e il percorso si ricalcola da solo quando arrivano. Se il catalogo non si legge (senza rete), il pannello dice solo che il percorso esce dalla rete stradale scaricata.

Le regioni seguono il **cammino via terra** fra i paesi. I vicini sono i paesi che condividono un vertice nei confini Natural Earth già nell'app. Il cammino è il più corto fra i centri dei paesi del catalogo. Da San Marino a Riga passa per Italia, Austria, Cechia, Polonia e Lituania, non per la Croazia o Kaliningrad, che la linea dritta sfiora sul mare.

Per ogni paese si prende la regione sotto la linea o, se la linea non ci passa, la sua più vicina. Un punto delle Canarie o di Ceuta e Melilla, fuori dal rettangolo della Spagna, prende la loro regione, non quella della Spagna. Senza un cammino via terra (isole) si segue la linea, saltando i punti in mare.

Le nazioni che attraversano il meridiano di 180° (Figi, la Čukotka in Russia) hanno il centro al posto giusto. Un confine senza poligoni non blocca il calcolo.

### Calcolo del percorso

Il percorso lo calcola **BRouter** sul dispositivo, sulla rete stradale scaricata. Un profilo BRouter (file `.brf`) è lo script che dà a ogni strada un costo secondo il modo: per esempio vieta le scale in sedia a rotelle o preferisce le ciclabili in bici. L'anteprima del percorso usa sempre il modo e la scelta sulle scale appena cambiati.

#### Svolte

I profili hanno `turnInstructionMode = 1`, che vuol dire "decide chi chiede". Per questo la richiesta passa `timode`: senza, BRouter non calcola le svolte. L'arrivo si aggiunge nell'app, perché BRouter lo toglie. Per le rotonde percorse a sinistra (paesi con guida a sinistra) BRouter dà il numero dell'uscita negativo.

#### Aggancio alla strada più vicina

`DirectWeaver` di BRouter cerca la strada più vicina alla partenza e all'arrivo solo fra i link nel loro verso. Senza correzione il punto a volte si aggancia a una strada che non è la più vicina, e il percorso si ferma circa 200 m prima della destinazione (issue #952 di BRouter). La correzione è la PR #958 di BRouter, fusa dopo la v1.7.10 ma non ancora in una release. Sta come patch `0003` in `third-party/patches/brouter`, applicata dal build, da togliere con l'aggiornamento a una release che la contiene. In auto il percorso non cambia.

#### Calcoli lunghi

Milano–Roma in auto (575 km) richiede 45–48 secondi sull'emulatore; un dispositivo è più lento. Il tempo massimo è 3 minuti, poi compare "destinazione troppo lontana". Durante il calcolo una barra mostra una stima dell'avanzamento (vedi [[Patch di BRouter in Architettura|Architettura#submodule-e-patch]]).

Nei cinque profili di BRouter `pass2coefficient = 1.0`. La seconda passata della ricerca usa così la distanza in linea d'aria (A\*) invece di Dijkstra, il predefinito di BRouter (proposta nell'issue #967 di BRouter). Su Berlino–Dresda e Berlino–Cottbus (120–190 km) il calcolo è da 1,2 a 2,7 volte più rapido, con un costo del percorso identico o al massimo +0,002%.

Un calcolo annullato non sovrascrive con il suo avanzamento in ritardo l'anteprima del nuovo percorso, nel Navigatore e nel pianificatore.

#### Errori

"Riprova" è un'icona sulla riga del messaggio. Un profilo di calcolo mancante o una sua variabile non valida danno un errore del calcolo con "Riprova" e non chiudono l'app. Lo stesso vale se il motore di calcolo non si crea (copia del profilo, disco pieno). Senza posizione il messaggio è "Segnale GPS assente: accendi il GPS o scegli un punto di partenza".

L'interfaccia dice solo "percorso non trovato" o "manca la rete stradale". Il messaggio di BRouter, con profilo, cartella dei segmenti e tratti esplorati, va nel log con il tag `RouteEngine`, anche nelle build di rilascio. Nello stesso log vanno gli errori dell'unione delle reti stradali di più regioni.

Quando le reti stradali di più regioni non si uniscono (file rovinato, spazio pieno), il Navigatore calcola con la sola prima regione. Se il percorso ne esce, dice che le reti non si sono potute unire e invita a liberare spazio e riprovare.

### Viaggi con i mezzi pubblici

Il modo «Con i mezzi pubblici» calcola con RAPTOR itinerari con al più tre cambi, su una rete sola: parametri e limiti sono in [[Mezzi pubblici|Mezzi-pubblici#viaggi-con-i-mezzi-pubblici]].

### Orario di arrivo e avviso di partenza

Scelta l'ora di arrivo (oggi, o domani se quell'ora è passata da più di un'ora), il pannello mostra "Parti alle HH:MM" e un riquadro che cambia colore:

- neutro;
- "Parti tra X minuti" quando manca poco;
- rosso, con i minuti di ritardo, quando partendo adesso non si arriva più in tempo.

I conti passano dal fuso orario del dispositivo. La notte del cambio dell'ora legale un'ora d'orologio non vale quindi per forza un'ora vera.

"Imposta un promemoria di partenza" programma una notifica con `AlarmManager`. WorkManager non va bene, perché in Doze può ritardare di minuti. Il permesso degli allarmi esatti non è dichiarato: su Play è riservato a sveglie e calendari. L'avviso usa quindi `setAndAllowWhileIdle`, che in Doze può tardare di qualche minuto ma non salta.

C'è un solo avviso alla volta, salvato nelle preferenze. Dopo un riavvio del dispositivo un receiver lo riprogramma. Se l'ora è passata da meno di 30 minuti (dispositivo spento in quel momento), la notifica compare subito. L'avviso si annulla con Avvia, all'arrivo e a ogni cambio del percorso (partenza, destinazione, ora di arrivo).

Il permesso delle notifiche si chiede quando serve. Se Android non lo chiede più, o le notifiche sono spente, sotto «Notifiche disattivate» compare «Impostazioni», che apre la pagina dell'app.

## Navigazione passo passo

**Avvia** fa partire la navigazione dentro la scheda Navigatore. La schermata ha:

- in alto, un riquadro con la prossima svolta (freccia, nome della strada, distanza) e quella dopo ("Poi");
- la mappa con il percorso, il segnalino della destinazione e l'anello della partenza;
- in basso, un pannello con il tempo e la distanza che mancano, l'ora di arrivo e le svolte successive.

**Termina** (una X rossa) chiude la navigazione. Il modo (a piedi, in bici, in auto) si sceglie prima di partire.

### Mappa durante la navigazione

La mappa gira nella direzione di marcia, presa dal percorso 30 m davanti alla posizione. Così non scatta a ogni curva, e prima di una svolta ruota già verso la strada dopo. La posizione sta nella parte bassa dello schermo, con più strada davanti.

Sul percorso il punto della posizione sta sulla strada, non dove lo sposta l'errore del GPS. Fuori percorso o senza segnale torna la posizione vera. Il percorso già fatto resta disegnato in grigio.

Lo zoom segue la prossima svolta: vicino all'incrocio la mappa si avvicina (zoom 17 sotto i 150 m), sulle strade lunghe si allontana (fino a 12 oltre gli 8 km).

Fuori dalla regione scaricata la mappa non è vuota. Sotto ci sono i confini dei paesi inclusi nell'app e, con la rete, la mappa del mondo (zoom al massimo 11; oltre non mostra più niente). Dentro la regione le terre le disegna lo strato `earth` della regione, preciso sulle coste.

### Nomi delle strade

I segmenti di BRouter non hanno i nomi delle strade. Si prendono dalla mappa scaricata (livello `roads`): per ogni svolta, la strada più vicina (entro 15 m) a metà del tratto subito dopo.

Si cercano solo le svolte entro 1,5 km dalla posizione e nell'area visibile della mappa, perché le tile delle svolte lontane non sono ancora caricate. Ogni svolta ha al massimo 3 tentativi, con una ricerca ogni 5 secondi. Le svolte fuori da quell'area non consumano tentativi e prendono il nome quando diventano vicine.

La ricerca parte solo a mappa ferma e disegnata (`OnDidBecomeIdle`), non alla fine del movimento della camera. Leggere le strade della mappa prima che sia disegnata (`querySourceFeatures`) manda in crash MapLibre, con un SIGSEGV nel renderer.

### Tempo che manca e ritardo

Il tempo che manca viene dai tempi di BRouter per ogni punto del percorso, non dalla velocità media. I tempi tengono conto di velocità della strada, pendenza e svolte, ma non del traffico. Così, dopo un tratto lento in città, il tempo che resta per la strada veloce è quello giusto. In auto l'anteprima lo dice sotto la distanza: "Tempo stimato senza traffico".

Con un'ora di arrivo scelta, il tempo che manca diventa rosso con "X minuti di ritardo" se non si arriva più in tempo; altrimenti compare "In orario per le HH:MM".

### GPS e navigazione in background

La navigazione funziona solo con il GPS acceso. Senza permesso di posizione o con il GPS spento non parte, e si ferma se il GPS si spegne. Finché non arriva una posizione recente (degli ultimi 10 secondi) si legge "In attesa del segnale GPS…", anche nella notifica. Si usa solo il GPS del dispositivo (`LocationManager`): niente rete e niente Google Play Services.

Senza GPS, per esempio su un tablet, l'app non si chiude aprendo il Navigatore. Si accetta solo il permesso di posizione precisa.

La navigazione continua a schermo spento, in background e con l'app chiusa dalle app recenti. Senza un servizio in primo piano di tipo posizione, Android limiterebbe le posizioni alle app in background e la navigazione si bloccherebbe. Il servizio e il controllo della navigazione vivono quanto il processo, non la schermata: la loro struttura è descritta in [[Navigatore in Architettura|Architettura#navigatore-servizio-e-notifica]].

Non serve il permesso di posizione in background, perché il servizio parte solo dalla navigazione avviata con l'app aperta. Riaprendo l'app si apre il Navigatore, agganciato alla navigazione in corso. La navigazione finisce solo con "Termina" (nell'app o nella notifica) o all'arrivo con "Spegni il GPS all'arrivo".

La notifica fissa mostra la prima svolta appena il percorso è calcolato, senza aspettare la posizione successiva. Poi mostra svolta, distanza, strada, tempo che manca e ora di arrivo, con "Termina". Su Android 16 è un Live Update, con la distanza in un chip della barra di stato. Toccandola si torna al Navigatore.

Mentre la navigazione è attiva l'attività si mostra sopra la schermata di blocco (`setShowWhenLocked`), così si segue senza sbloccare il dispositivo. Chiusa la navigazione, il blocco torna normale.

In galleria, se il segnale si perde, navigazione e mappa restano con un avviso e lo schermo resta acceso.

### Navigazione interrotta

Destinazione, regione, modo e ora di arrivo della navigazione in corso si salvano sul dispositivo. Se l'app viene chiusa o il processo ucciso, riaprendola (anche dall'icona) compare "Riprendere la navigazione?" con Riprendi e No, per al massimo 12 ore.

### Posizione sul percorso e ricalcolo

La navigazione ricalcola il percorso in tre casi:

- **partenza nella direzione sbagliata**: ci si allontana di oltre 150 m dal primo punto del percorso;
- **fuori percorso**: due posizioni di fila oltre la soglia del modo (30 m a piedi, 35 m in bici, 40 m in auto, `RouteProfile.offRouteMeters`), con una precisione del GPS entro 40 m, al massimo ogni 10 secondi;
- dopo "Salta la tappa".

Una sola posizione sbagliata non basta, così le posizioni imprecise, tipiche in città, non fanno ricalcolare di continuo. Finché il punto più vicino è l'inizio del percorso non si è fuori strada: si sta raggiungendo la strada da cui parte, per esempio da una zona pedonale.

Un ricalcolo da una posizione fuori dalle regioni con la rete stradale non chiama BRouter: il percorso precedente resta. Dopo un ricalcolo la voce riparte dal nuovo percorso.

#### Ricerca del tratto

La posizione si cerca vicino al punto più avanti già raggiunto, quindi dopo un'inversione a U la posizione non torna indietro. La finestra di ricerca va:

- indietro, fino a 30 m: un tratto poco dietro vince solo se è più vicino di almeno 1 m, così dopo un'inversione a U resta il tratto di ritorno;
- avanti, fino a quanto si può percorrere dalla posizione precedente: la velocità media recente per 1,5 più 5 m/s, al massimo la velocità credibile del modo (5 m/s a piedi, 15 in bici, 60 in auto), più 30 m di errore del GPS.

In avanti la ricerca guarda al più i 2 km successivi, così sui percorsi lunghi ogni posizione costa poco. Tutto il percorso si guarda solo quando si è fuori strada.

Sui tornanti e sui sentieri di andata e ritorno, una posizione imprecisa non salta così all'altro passaggio della stessa strada, e la prossima indicazione non torna a una svolta già superata. Nelle prove con il GPS simulato con 5 m di errore (10 percorsi per modo), l'indicazione superata non resta mai indietro di oltre 20 m.

### Tappe e arrivo

Durante la navigazione, sotto il tempo e la distanza c'è "Prossima tappa: <nome>" con "Salta la tappa". Una tappa è raggiunta entro la soglia dell'arrivo dal suo punto sul percorso, o quando la posizione è già oltre quel punto. La voce dice "Tappa raggiunta: <nome>", a piedi il telefono vibra come all'arrivo, e la navigazione prosegue sullo stesso percorso.

"Salta la tappa" toglie la tappa e ricalcola dall'ultima posizione verso le altre. Ogni ricalcolo passa dalle tappe non ancora raggiunte, che si salvano anche con la navigazione interrotta.

L'arrivo scatta a 15 m dalla fine del percorso a piedi, 20 m in bici e 30 m in auto, dove si parcheggia. Compare "Destinazione raggiunta: <nome>" e si torna alla ricerca.

Con "Spegni il GPS all'arrivo" (Impostazioni, attivo di default) la navigazione si chiude e il GPS si spegne subito, anche con l'app in background. Con l'opzione spenta la navigazione resta attiva finché non la si chiude: l'arrivo lo decide solo questa opzione.

L'avviso a schermo si dà solo se l'arrivo è di meno di 2 minuti prima: riaprendo l'app più tardi nessuno è lì a leggerlo. Voce e vibrazione dell'arrivo arrivano nel momento in cui si arriva, anche a schermo spento.

### Voce, vibrazione e TalkBack

La navigazione si segue anche senza guardare lo schermo, con guida vocale, vibrazione a piedi e annunci di TalkBack: vedi [[Accessibilità e voce|Accessibilita-e-voce#navigazione-passo-passo]].

### Avvisi fissi

In auto, se il percorso passa da un paese dove si guida dall'altro lato rispetto alla propria nazionalità, un avviso fisso lo ricorda ("Paese con guida a sinistra"). Dall'Italia verso il Regno Unito l'avviso c'è, verso la Francia no. Senza nazionalità si assume la guida a destra. L'elenco dei paesi con guida a sinistra è fisso nell'app.

In bici e in auto (camper e moto usano l'auto) un avviso fisso dice che autovelox, limiti di velocità e zone a traffico limitato o a basse emissioni non sono segnalati, perché la rete stradale non li ha. L'invito a rispettare sempre la segnaletica è in grassetto. A piedi l'avviso non c'è.

### In sedia a rotelle

A piedi con «In sedia a rotelle» il percorso usa il profilo `wheelchair.brf`: vedi [[Percorsi a piedi in sedia a rotelle|Accessibilita-e-voce#percorsi-a-piedi-in-sedia-a-rotelle]].

### Percorsi tra due regioni

Con partenza in una regione, arrivo in una vicina e la rete stradale di entrambe scaricata, il percorso passa il confine. I segmenti delle due regioni si uniscono sul dispositivo e la mappa mostra entrambe. Se la regione dell'arrivo o della partenza non ha la rete stradale, la schermata propone di scaricarla.

#### Unione dei segmenti

Le regioni si pubblicano in giorni diversi, quindi i loro segmenti vengono da build diverse di brouter.de. Unendo pezzetto per pezzetto (micro-cella), una strada modificata sul bordo fra le due build può puntare a un nodo che nell'altra non c'è più. BRouter allora non la percorre, e un percorso che parte da lì finisce su un'isola. Con regioni a sei giorni di distanza le strade rotte erano 2 fra Belgio e Alta Francia e 5 fra Cechia e Austria.

Per questo `Rd5Merger` sceglie le micro-celle di tutte le tile insieme e sposta i bordi. Due micro-celle vicine (anche in tile diverse) o unite da una strada, prese da regioni diverse, vanno bene se una delle due è identica nelle due regioni. Altrimenti si prende la micro-cella della regione più vecchia. Le strade si leggono con il decoder di BRouter (`BRouterRd5Links`) solo nella fascia dove i ritagli si sovrappongono.

Sugli stessi dati le strade rotte sono 0. L'unione richiede 1–3 secondi sul PC, una volta per combinazione di regioni: la cartella unita resta in cache, e `MERGE_VERSION` nella chiave la fa rifare quando cambia il metodo.

Se sui segmenti uniti la partenza o l'arrivo restano isolati, `FallbackRouteEngine` cerca il percorso con ogni regione da sola.

Il 2 ott 2026 sette percorsi di confine (San Marino–Rimini, Chiasso–Como, Lugano–Ponte Tresa, Domodossola–Briga, Campione d'Italia–Lugano e altri), a piedi, in bici e in auto, hanno dato distanze uguali entro un metro a quelle sulla tile intera.

### GPS simulato nelle prove

Nelle build di debug il percorso calcolato si scrive nel log con il tag `PocketTravelRoute`, e lo script `tools/dev/simulate-route.js` muove il GPS dell'emulatore lungo il percorso. Il percorso va nel log su più righe perché logcat tronca le righe oltre circa 4 KB (comandi e formato in [`docs/GUIDA.md`, «Compilare e provare»](https://github.com/miracle091/pocket-travel/blob/main/docs/GUIDA.md#compilare-e-provare)).
