# Dati e pacchetti

## Da dove vengono

| Dato | Fonte | Licenza |
|---|---|---|
| Guide | Wikivoyage in italiano e, per l'app in inglese, in inglese | CC BY-SA 4.0 |
| Mappe | OpenStreetMap, nella build giornaliera di Protomaps | ODbL |
| Punti di interesse (con orari, indirizzi, contatti e nomi tradotti) | OpenStreetMap | ODbL |
| Numeri civici | OpenStreetMap e i registri ufficiali degli indirizzi di decine di paesi, raccolti da Overture Maps | ODbL per OpenStreetMap; per gli altri la licenza di ogni registro (per lo più CC BY 4.0, Licence Ouverte o pubblico dominio), elencata nella schermata Licenze |
| Percorsi | segmenti di BRouter (da OpenStreetMap) | ODbL |
| Orari dei mezzi pubblici | reti GTFS degli enti: copia del Mobility Database, opentransportdata.swiss, Bus Open Data Service | quella di ogni rete (CC0, CC BY, CC BY-SA, ODbL, Licence Ouverte, OGL, condizioni del NAP spagnolo, del CRTM e di opentransportdata.swiss), elencata nella schermata Licenze |
| Numeri di emergenza | tabella fissa costruita da fonti governative (Canada, Regno Unito) e confrontata con Wikipedia, Wikidata e Wikivoyage | varie (Open Government Licence, CC BY-SA, CC0) |

## Niente server: file statici

Tutto è pubblicato come file statici su GitHub: il catalogo (`manifest.json`) su GitHub Pages, i pacchetti come allegati delle release del repository. Non c'è niente da mantenere acceso e nessun dato degli utenti passa da noi.

Limite di cui tenere conto: una release di GitHub regge al massimo 1000 file. Per questo i pacchetti sono divisi in più release (per continente o per paese grande) e i file vecchi vengono tolti quando né il catalogo nuovo né quello precedente li usano più (così chi sta scaricando durante l'aggiornamento non resta a metà).

## Contenuti separati

Ogni regione (nella schermata **Nazioni** dell'app) ha contenuti che si scaricano e si aggiornano da soli, ognuno a parte dal foglio **Contenuti per <regione>**:

- **mappa** – estratta sul telefono dalla build di Protomaps, solo per il riquadro della regione;
- **punti di interesse** e **punti di interesse extra** (fontanelle, tavoli da picnic… facoltativi), in un formato compatto: categorie come codici, coordinate come numeri interi;
- **guide delle città** – le pagine delle città della regione, dal dump settimanale di Wikivoyage;
- **numeri civici** – composti sul telefono da celle condivise tra regioni (vedi sotto);
- **percorsi** – segmenti di BRouter ritagliati sulla regione (Lussemburgo da 415 a 6 MB), per la navigazione. Non sono nel download normale ("Scarica"): si aggiungono dai Contenuti della regione, dalla schermata di navigazione o, con "Indicazioni per arrivare nei posti" attivo, con ogni regione;
- **anteprima** – una mappa leggera (al massimo 10 MB) che arriva sempre con la regione;
- **mezzi pubblici** (dalla versione 0.9.0) – gli orari delle reti di autobus, tram, metro, treni e traghetti della regione, uno per rete (GTFS convertito in un piccolo database con 90 giorni di orari: le corse con le stesse fermate agli stessi intervalli si salvano una volta sola, e la Svizzera intera occupa 45 MB invece di 248, 6,8 MB da scaricare; Londra 89 MB invece di 244). Dove ci sono più reti (il Regno Unito ne ha 12, una per area) nei Contenuti c'è una casella per ciascuna, per scaricare solo quelle che servono. Con più di tre reti, di default sono spuntate quelle entro 50 km dall'ultima posizione nota del telefono, solo se è nella stessa nazione (da Como le reti svizzere non contano), altrimenti la più vicina, o tutte se la posizione non è nota; una riga sotto le caselle dice quale regola è stata usata, e la scelta si ricorda dal primo download. Le regioni senza reti mostrano "Mezzi pubblici · Non disponibili", e la scheda di una fermata dice quando per quella zona non ci sono orari. Nella scheda di una fermata o di una stazione ci sono le prossime partenze delle tre ore successive, nel fuso orario della rete, con la data fino a cui valgono e, accanto alla fonte, il giorno in cui gli orari sono stati presi. Entrano solo reti con una licenza aperta confermata dal catalogo dell'ente: per ora Lettonia, Milano, Roma, sei reti svedesi (Stoccolma, Göteborg, Malmö, treni SJ e Snälltåget, traghetti per Gotland), in Spagna i treni suburbani Renfe, Madrid, Barcellona e Catalogna, Valencia, Siviglia e i traghetti Baleària, in Francia i treni SNCF e le reti di Marsiglia, Nizza, Bordeaux, Tolosa, Strasburgo e degli autobus corsi, la Svizzera intera e gli autobus e tram del Regno Unito, area per area.

Nel **primo avvio** si possono già scaricare più regioni: in cima quelle del proprio paese e dei paesi vicini (quelle il cui riquadro tocca quello del paese: non c'è una tabella dei confini), una ricerca, e per ogni regione scelta i pacchetti da scaricare, con il totale dei MB.

Le **guide** invece sono un pacchetto unico per tutto il mondo: pesano poco (circa 1,5 MB compresse) e così si può leggere la guida di qualunque paese.

## Due lingue

Dalla versione 0.9.0 guide e città esistono anche in inglese, prese dalle **pagine di Wikivoyage in inglese** e non tradotte dall'italiano: sono testi scritti da madrelingua, spesso molto più ricchi (la sezione "Acquisti" della Germania: 734 caratteri in italiano, 21.000 in inglese).

- **Guide**: un pacchetto a parte (`guidesEn` nel catalogo), non una colonna "lingua" nello stesso file, perché le app vecchie importerebbero anche le righe inglesi. L'app scarica quello della lingua scelta e, cambiando lingua, riscarica subito l'altro (pochi MB).
- **Città**: un pacchetto inglese per regione (`citiesEn`). Sul Wikivoyage inglese le pagine non dicono direttamente in che paese sono: la città si riconosce dal modello `{{usablecity}}`/`{{guidecity}}` e si risale `{{isPartOf}}` fino al paese (Kyoto → Kyoto (prefecture) → … → Japan). Tutto il dump inglese (130 MB) si legge in circa 40 secondi.
- **Fatti rapidi**: le pagine inglesi non li hanno nel testo (li prendono da Wikidata quando si aprono), quindi elettricità e fuso orario vengono dal riquadro della pagina italiana, solo se sono valori neutri ("230V/50Hz", "UTC+1"; le prese "europea", "britannica" si traducono), mentre lingua e valuta le calcola l'app dal codice del paese.
- Le versioni installate portano la lingua davanti ("en-…"): guide italiane e inglesi escono nella stessa pubblicazione con la stessa versione, e senza il prefisso un cambio di lingua non farebbe riscaricare nulla.
- Tradurre in italiano le sezioni inglesi più ricche è previsto ma **in pausa**.

## Punti di interesse: cosa portano

- **Categorie** decise in `core:poi` (condiviso con la pipeline): "Da vedere" diviso per tipo, e sempre meno punti in "Altro"; quello che non serve a chi viaggia (servizi sociali, depositi, armadietti per pacchi…) non si pubblica proprio.
- **Orari e indirizzo** per cibo, alloggi, farmacie, ospedali, ambulatori, negozi e rappresentanze diplomatiche; **sito ed email** per alloggi e rappresentanze. Se manca il nome, per queste categorie si usa il marchio (`brand`).
- **Rappresentanze diplomatiche** anche col tag più recente `office=diplomatic`, con il paese rappresentato: la guida mostra ambasciate e consolati del paese di chi viaggia (la nazionalità scelta nell'app).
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

I civici per regione (solo OpenStreetMap) non si pubblicano più: le app più vecchie della 0.8.0, che non conoscono le celle, tengono quelli già scaricati ma non ne ricevono di nuovi. È un sacrificio scelto apposta, per avere un solo modo di pubblicare i civici da mantenere.

## Compressione

Guide, punti di interesse e civici si scaricano compressi in **xz** (le guide da 6,3 a 1,5 MB). Sul Wi-Fi cambia poco, ma su rete mobile e in roaming conta. Il catalogo dice sia il file compresso sia l'impronta (sha256) di quello decompresso: l'app li controlla entrambi.

## Aggiornamenti settimanali

Una pipeline in `tools/data-pipeline`, lanciata ogni notte da GitHub Actions, rifà a turno un settimo delle regioni. Le celle dei civici hanno un turno più lungo: ogni notte se ne rifà un trentesimo. Rigenera solo quello che è cambiato: se le tile di una regione non sono cambiate, la mappa resta la stessa versione e gli utenti non la riscaricano.

## Compatibilità con le versioni vecchie dell'app

Il catalogo porta `minAppVersionCode`: se i dati richiedono un'app più recente, l'app non prova a scaricarli e mostra "Aggiorna l'app" invece di un errore. La pipeline, a sua volta, si rifiuta di pubblicare dati che richiedono un'app non ancora rilasciata.

## Pulizia del testo delle guide

Le guide arrivano dal wikitext di Wikivoyage, che la pipeline trasforma in testo semplice. Oltre a titoli, elenchi e link, dalla versione 0.9.0 si occupa anche di: entità HTML (`&mdash;`, `&nbsp;`, lettere accentate), template annidati (i valori come le valute diventano testo: "500 ALL"), link dentro le didascalie delle immagini, gallerie e tabelle (tolte), a capo dentro un paragrafo (uno spazio, come su Wikivoyage), righe vuote dopo i sottotitoli e fra le voci di un elenco, apostrofi attaccati al corsivo ("l'Arte").
