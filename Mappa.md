# Mappa

## PMTiles sul telefono

La mappa è un file **PMTiles**: un solo file con tutte le tile vettoriali, letto direttamente da MapLibre (`pmtiles://`). Niente server di tile e niente migliaia di file piccoli.

Il telefono non scarica una mappa preparata da noi: legge dalla build giornaliera di Protomaps **solo le tile del riquadro della regione** (richieste HTTP a intervalli) e le scrive in un file suo. Le tile uguali, come il mare, si salvano una volta sola.

**Lettura a blocchi**: la build di Protomaps tiene le tile vicine una dopo l'altra, quindi il telefono le legge a blocchi di 16 MB (saltando buchi fino a 256 KB) invece di fare una richiesta per tile. La mappa della Lettonia (248 MB) passa da oltre un'ora a circa 3 minuti sull'emulatore, con il 5% di dati in più. Durante l'estrazione la riga della regione mostra "Estrazione della mappa · X%", calcolata sui byte delle tile da scaricare letti dall'indice della build. Il peso della mappa non si conosce prima: nell'elenco delle nazioni il peso di un download o di un aggiornamento che comprende la mappa è scritto "6,3 MB + mappa", e su rete mobile l'app chiede conferma.

**Aggiornamenti a differenze** (dalla versione 0.9.0): quando esce una nuova versione della mappa di una regione già scaricata, il telefono confronta l'indice della build nuova con quello del suo file e scarica solo le tile nuove o cambiate (una tile uguale ha la stessa lunghezza), copiando le altre dal file che ha già. Per l'Italia, dopo un mese, è circa un terzo dei dati invece di 2,3 GB. Se il confronto non riesce, scarica la mappa intera come prima. Alle zoom basse una tile copre un'area grande e cambia spesso contenuto senza cambiare lunghezza (su San Marino 3 tile su 75 tra due build a sei giorni di distanza): le tile fino a z6 si riscaricano sempre, circa 1,7 MB per l'Italia (fino a z10 sarebbero 115 MB).

Provato sulla Lettonia con due build a sei giorni di distanza (26 settembre → 2 ottobre 2026): 1.125 tile scaricate e 84.290 copiate, **62 MB di rete invece di 263** (24%). Le richieste però raddoppiano (281 invece di 153), perché le tile cambiate sono sparse: si risparmiano dati, non per forza tempo. Il file che ne esce non è identico a una mappa scaricata da zero: 58 tile su 85.415 (0,07%, tra z9 e z14) erano cambiate senza cambiare lunghezza e restano quelle vecchie finché un aggiornamento successivo non le cambia davvero. È il prezzo del confronto per lunghezza: l'indice di PMTiles non ha un'impronta per tile, e alzare la soglia delle tile riscaricate sempre a z8 non ne avrebbe presa nessuna.

### Zoom 14 solo in città (valutato, non fatto)

Lo zoom 14 è quasi metà della mappa (Lettonia 111 MB su 254, Italia 1,1 GB su 2,3). L'idea: scaricarlo solo sotto le tile z13 "dense" e lasciare che MapLibre ingrandisca la z13 altrove. Misurato dagli indici della build del 2 ottobre 2026, tenendo lo z14 solo sotto una z13 di almeno N KB:

| Soglia | Lettonia: risparmio | Italia: risparmio | Zone che tengono lo z14 (LV / IT) |
|---|---|---|---|
| 10 KB | 82 MB (~32% della mappa) | 254 MB (~11%) | 5,9% / 22% |
| 20 KB | 100 MB (~39%) | 569 MB (~25%) | 1,1% / 9,3% |
| 40 KB | 107 MB (~42%) | 909 MB (~40%) | 0,2% / 2,2% |

In Lettonia lo z14 pesante è tutto in poche città (a 20 KB restano Riga, Jurmala, Cesis). In Italia no: montagne e borghi stanno tra 10 e 30 KB (Cortina 27, Abetone e Cinque Terre 18, Gran Sasso 16), quindi il risparmio grande arriva solo togliendo lo z14 proprio dove si cammina. Senza z14 la mappa di Protomaps perde marciapiedi e attraversamenti, tram, funicolari e ferrovie a scartamento ridotto, i contorni più precisi degli edifici e alcuni punti (parchi, cimiteri, supermercati); sentieri, strade minori e cime ci sono già a z13. La scelta della soglia aspetta una prova a vista della mappa ingrandita in campagna e in montagna.

## Filtri e nomi

- I **filtri** stanno nel pulsante in basso a destra, in un foglio diviso in gruppi (Hotel e ristoranti, Visite e tempo libero, Salute ed emergenze…), con un numero sul pulsante per le categorie nascoste. Prima erano una fila di chip sopra la mappa, che con più di 20 categorie copriva la mappa e ne mostrava tre o quattro alla volta. Il foglio elenca solo le categorie presenti nella regione.
- I **nomi** di località e strade seguono la lingua dell'app (`name:it` → `name:en` → nome locale in italiano, `name:en` → nome locale in inglese); nella mappa del mondo i nomi dei paesi in inglese vengono dal codice del paese. Il font della mappa (Noto Sans, dentro l'app) copre latino esteso (lettone, polacco, turco, vietnamita…), greco, cirillico, armeno, ebraico, arabo, thai e georgiano. Mancano cinese, giapponese e coreano (centinaia di file) e le scritture indiane, che MapLibre non compone: lì un nome senza `name:it` o `name:en` non si vede sulla mappa (si vede nella scheda).
- **Guida**: ogni sezione ha un'icona Material Symbols della sua categoria in un cerchio pieno accanto al titolo, in tre colori dello schema per gruppi di significato (logistica; vita locale e cultura; salute e sicurezza). Le reti di mezzi pubblici escluse per la licenza (TMB a Barcellona, Île-de-France Mobilités e TCL a Lione) sono dichiarate in una scheda della guida della regione.
- I **porti turistici** hanno una categoria propria nel gruppo Trasporti, con l'icona della barca a vela; prima erano in "Altro".

## Cosa si vede quando la mappa non c'è

La scheda Mappa non è mai vuota:

1. **mappa completa** se è scaricata;
2. altrimenti l'**anteprima** della regione (strade principali e confini, zoom 0-9, al massimo 10 MB), che arriva con ogni download della regione;
3. altrimenti, se c'è rete, la **mappa del mondo online** (zoom 0-8), un file nostro pubblicato su GitHub e letto a pezzi;
4. altrimenti uno sfondo che dice che la mappa manca, con il pulsante per scaricarla.

I punti di interesse si vedono sempre. Una barra ricorda che i dettagli delle strade e i percorsi richiedono la mappa scaricata.

## Con disabilità

Con la casella "Con disabilità" (primo avvio o Impostazioni → Come ti sposti):

- la mappa nasconde i posti che OpenStreetMap segna come non accessibili in sedia a rotelle (`wheelchair=no`);
- i posti accessibili hanno un **distintivo** sul segnalino, pieno se accessibili, vuoto se solo in parte (`wheelchair=limited`), disegnato dentro l'icona: se MapLibre nasconde un segnalino sovrapposto, sparisce anche il distintivo;
- nei filtri c'è **Solo posti accessibili** (con la categoria dei bagni diventa "bagni accessibili");
- compaiono i **parcheggi per disabili** (stalli con `parking_space=disabled` o `capacity:disabled`), che senza la casella restano nascosti come gli altri stalli singoli.

Verificato il 2 ottobre 2026: con il testo al 200% il Navigatore (ricerca, pianificatore, foglio del percorso, guida passo passo) non taglia nulla di essenziale, solo i nomi lunghi nei Recenti finiscono con "…". Tutti i colori del Navigatore e dei distintivi superano il contrasto WCAG AA (il distintivo blu scuro sul fondo chiaro della mappa 6,6:1, sull'acqua 5,1:1).

## Navigatore

Nell'hub di ogni regione c'è la scheda **Navigatore** (Guida, Mappa, Navigatore, IA), sul modello delle app di navigazione: la mappa a tutto schermo; in alto, senza meta, la barra "Dove vuoi andare?"; scelta la meta, un pannello agganciato al bordo con partenza, arrivo, il pulsante per scambiarli e il mezzo; in basso un pannello trascinabile con tempo e distanza, **Avvia** e le svolte del percorso.

- **Ricerca della meta**: per nome tra i punti di interesse di tutte le regioni installate, prima quella aperta, i risultati con tipo, distanza e regione. Maiuscole e accenti non contano ("riga" trova "Rīga", anche con nomi in cirillico o greco): ogni lettera diventa il gruppo delle sue varianti in un pattern `GLOB` di SQLite, senza indici né migrazioni del database.
- **Ricerca per indirizzo**: "Via Roma 12" o "12 Rue de Rivoli" (il civico è l'ultima parola se somiglia a un numero civico, altrimenti la prima), nelle regioni con i numeri civici scaricati; i risultati hanno il tipo "Indirizzo". Con il civico si trova l'indirizzo esatto; senza, una voce per via, sul civico più vicino al centro della via. I dati sono nell'indice di ricerca degli indirizzi della regione (vedi [[Dati e pacchetti|Dati-e-pacchetti]]): le regioni con civici scaricati prima di questo indice non danno risultati finché le loro celle non si aggiornano.
- **Partenza**: la propria posizione (GPS) o un altro posto cercato allo stesso modo. Da un posto scelto c'è solo l'anteprima; la guida passo passo parte dalla propria posizione.
- **Recenti**: le ultime 10 mete restano sul telefono, la più recente per prima. La X toglie una meta, il cestino le toglie tutte (con conferma).
- **Indicazioni** nella scheda di un punto della mappa apre il Navigatore con quella meta.
- **Percorsi mancanti**: senza i Percorsi della regione il pannello propone di scaricarli, con una barra di avanzamento, e ricalcola da solo quando arrivano; se il download fallisce il pulsante ricompare. Se partenza o arrivo sono fuori dalla zona dei percorsi scaricati e la regione aperta li ha già, il pannello lo dice invece di proporre un download che non servirebbe.
- **Programma un orario di arrivo**: scelta l'ora di arrivo (oggi, o domani se quell'ora è passata da più di un'ora), il pannello mostra "Parti alle HH:MM" e un riquadro che cambia colore: neutro, "Parti tra X minuti" quando manca poco, rosso con i minuti di ritardo quando partendo adesso non si arriva più in tempo. I conti passano dal fuso orario del telefono, quindi la notte del cambio dell'ora legale un'ora d'orologio non vale per forza un'ora vera.
- **Avviso di partenza**: "Avvisami quando partire" programma una notifica con `AlarmManager` (non WorkManager, che in Doze può ritardare di minuti). Il permesso degli allarmi esatti non è dichiarato (su Play è riservato a sveglie e calendari): l'avviso usa `setAndAllowWhileIdle`, che in Doze può tardare di qualche minuto ma non salta. Un solo avviso alla volta, salvato nelle preferenze: dopo un riavvio del telefono un receiver lo riprogramma, e se l'ora è passata da meno di 30 minuti (telefono spento in quel momento) la notifica compare subito. Si annulla con Avvia, all'arrivo e a ogni cambio del percorso (partenza, meta, ora di arrivo). Il permesso delle notifiche si chiede quando serve.

## Navigazione passo passo (dalla versione 0.9.0)

**Avvia** fa partire la guida dentro la scheda Navigatore (non più in una schermata a parte): un riquadro con la prossima svolta (freccia, nome della strada, distanza) e quella dopo ("Poi"), la mappa con il percorso, il segnalino della meta e l'anello della partenza, e in basso un pannello con il tempo e la distanza che mancano, l'ora di arrivo e le svolte successive. **Termina** (una X rossa) la chiude. Il mezzo (a piedi, in bici, in auto) si sceglie prima di partire; il percorso lo calcola **BRouter** sul telefono, con i segmenti del pacchetto Percorsi.

- **Solo con il GPS acceso.** Senza permesso di posizione o con il GPS spento la guida non parte, e si ferma se il GPS si spegne; finché non arriva una posizione recente (degli ultimi 10 secondi) si legge "In attesa del segnale GPS…", anche nella notifica. Si usa solo il GPS del telefono (`LocationManager`), niente rete e niente Google Play Services.
- **A schermo spento e in background**: la guida tiene acceso un servizio in primo piano di tipo posizione (`NavigationService`), perché senza Android limita le posizioni alle app in background e la guida si bloccherebbe. La sua notifica fissa mostra svolta, distanza, strada, tempo che manca e ora di arrivo, con "Termina"; su Android 16 è un Live Update, con la distanza in un chip della barra di stato. Toccandola si torna al Navigatore. Non serve il permesso di posizione in background: il servizio parte solo dalla guida avviata con l'app aperta.
- **Sopra la schermata di blocco**: mentre la guida è attiva l'attività si mostra sopra il blocco (`setShowWhenLocked`), così si segue senza sbloccare il telefono; chiusa la guida il blocco torna normale.
- **Ritardo**: con un'ora di arrivo scelta, il tempo che manca diventa rosso con "X minuti di ritardo" se non si arriva più in tempo, altrimenti c'è "In orario per le HH:MM".
- **Arrivo**: "Sei arrivato: <meta>" e il ritorno alla ricerca. Con "Spegni il GPS all'arrivo" (Impostazioni, attivo di default) la guida si chiude e il GPS si spegne subito, anche con l'app in background; spento, la guida resta attiva finché non la si chiude. L'avviso e la vibrazione dell'arrivo si danno solo se l'arrivo è di meno di 2 minuti prima: riaprendo l'app più tardi nessuno è lì a sentirli.
- **Guida interrotta**: meta, regione, mezzo e ora di arrivo della guida in corso si salvano sul telefono. Se l'app viene chiusa o il processo ucciso, riaprendola (anche dall'icona) compare "Riprendere la navigazione?" con Riprendi e No, per al massimo 12 ore.
- **Vibrazione a piedi** (Impostazioni, attiva di default): un impulso breve e leggero a ogni svolta, due all'arrivo, per seguire la guida col telefono in mano senza guardarlo. In bici e in auto no: lì non si sente o distrae.
- **Lato di guida**: in auto, se il percorso passa da un paese dove si guida dall'altro lato rispetto alla propria nazionalità, un avviso fisso lo ricorda ("Paese con guida a sinistra"): dall'Italia verso il Regno Unito sì, verso la Francia no. Senza nazionalità si assume la guida a destra. L'elenco dei paesi con guida a sinistra è fisso nell'app.
- **TalkBack**: la distanza dalla svolta si annuncia solo al passaggio di una soglia: ogni 100 m, poi 50, 40, 30, 20 e 10 m. Le soglie si allargano con la velocità reale (per 2 in bici, per 5 in auto in città, per 10 su strada veloce), così l'annuncio arriva con un anticipo simile in secondi. I riquadri del ritardo si annunciano solo quando cambiano stato, non a ogni minuto.
- **Avviso fisso in bici e in auto** (camper e moto usano l'auto): autovelox, limiti di velocità e zone a traffico limitato o a basse emissioni non sono segnalati, perché i dati di percorso non li hanno, con in grassetto l'invito a rispettare sempre la segnaletica. A piedi l'avviso non c'è.
- **Tra due regioni vicine** (partenza in una, arrivo nell'altra, con i Percorsi di entrambe scaricati) il percorso passa il confine: i segmenti delle due regioni si uniscono sul telefono, prendendo per ogni pezzetto quello più recente, e la mappa mostra entrambe. Se la regione dell'arrivo o della partenza non ha i Percorsi, la schermata propone di scaricarli. Il rischio era che due ritagli di giorni diversi non si ricollegassero al bordo di un pezzetto: provato il 2 ottobre 2026 con il motore e l'unione dell'app su sette percorsi di confine (San Marino–Rimini, Chiasso–Como, Lugano–Ponte Tresa, Domodossola–Briga, Campione d'Italia–Lugano e altri), a piedi, in bici e in auto, anche unendo ritagli di due giorni diversi: nessun errore, e distanze uguali entro un metro a quelle sulla tile intera.
- **Zoom secondo la prossima svolta**: vicino all'incrocio la mappa si avvicina (zoom 17 sotto i 150 m), sulle strade lunghe si allontana (fino a 12 oltre gli 8 km).
- **Fuori dalla regione scaricata** la mappa non è vuota: sotto ci sono i confini dei paesi inclusi nell'app e, con la rete, la mappa del mondo (zoom al massimo 11, oltre non mostra più niente). Dentro la regione le terre le disegna lo strato `earth` della regione, preciso sulle coste.
- **In sedia a rotelle**: a piedi con "Con disabilità" il percorso usa un profilo BRouter apposito (`wheelchair.brf`): niente scale (salvo rampe), niente tornelli e scalette, e costano di più sampietrini, ghiaia, fondi rovinati, pendenze oltre il 6% e cordoli alti. Con **Accetto qualche gradino** le scale sono molto penalizzate invece che vietate (variabile del profilo `allow_steps`, passata a BRouter come `profile:allow_steps=1`). I dati OSM su scale, cordoli e fondi sono incompleti: la schermata lo ricorda.
- **Fuori percorso** (più di 40 m dalla strada) si ricalcola, al massimo ogni 10 secondi. Finché il punto più vicino è l'inizio del percorso non si è fuori strada: si sta raggiungendo la strada da cui parte (partenza in una zona pedonale).
- **Nomi delle strade**: i segmenti di BRouter non li hanno. Si prendono dalla mappa scaricata (livello `roads`): per ogni svolta, la strada più vicina (entro 15 m) a metà del tratto subito dopo. Solo per le svolte le cui tile sono già caricate, cioè vicine alla parte visibile.
- **Calcoli lunghi**: Milano-Roma in auto (575 km) richiede 45-48 secondi sull'emulatore, un telefono è più lento. Tempo massimo 3 minuti, poi "destinazione troppo lontana". Durante il calcolo una barra mostra una stima dell'avanzamento (vedi Architettura).
- **Pacchetto Percorsi**: non è nel download normale di una regione (l'Italia pesa 840 MB). Se manca, la schermata lo scarica con un tocco e poi calcola da sola; chi attiva "Indicazioni per arrivare nei posti" (primo avvio o Impostazioni → Come ti sposti) lo riceve con ogni regione.
- **Simulare il GPS durante lo sviluppo**: nelle build di debug il percorso calcolato si scrive nel log con il tag `PocketTravelRoute`. Lo script `tools/dev/simulate-route.js` lo legge e muove il GPS dell'emulatore lungo il percorso, una posizione al secondo alla velocità scelta (`node tools/dev/simulate-route.js 12` per l'auto in città): basta aprire il Navigatore, toccare Avvia e lanciarlo.

## Problemi risolti (da ricordare)

- **MapLibre tiene in memoria l'intestazione di un file PMTiles per tutta la vita dell'app**: se il file viene sostituito, legge dati sbagliati e si chiude. Soluzione: ogni versione del file ha un percorso diverso (`.v-<nome>-<data>/../file.pmtiles`). Collegamenti al file (link) non si possono usare: Android li vieta alle app.
- **Leggere le strade della mappa prima che sia disegnata** (`querySourceFeatures`) manda in crash MapLibre (SIGSEGV nel renderer). Per i nomi delle strade la ricerca parte solo a mappa ferma e disegnata (`OnDidBecomeIdle`), non alla fine del movimento della camera.
- **Svolte di BRouter**: i profili hanno `turnInstructionMode = 1`, che vuol dire "decide chi chiede"; senza `timode` nella richiesta BRouter non calcola le svolte. L'arrivo lo aggiungiamo noi: BRouter lo toglie. Per le rotonde percorse a sinistra (paesi con guida a sinistra) il numero dell'uscita arriva negativo.
- **Cambio di stile con i simboli ancora attivi**: con il plugin delle annotazioni di MapLibre il gestore dei simboli andava chiuso *prima* di cambiare stile, altrimenti l'app andava in crash. Dalla prossima versione i segnalini sono un livello normale dello stile (una sorgente GeoJSON con un livello di simboli), senza il plugin, che non riceve più aggiornamenti: il problema non esiste più.
