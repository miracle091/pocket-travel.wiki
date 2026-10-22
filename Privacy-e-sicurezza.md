# Privacy e sicurezza

## Niente account, niente dati raccolti

L'app non ha un server suo: scarica file pubblici e basta. Non ci sono account, statistiche d'uso o pubblicità.

## Documenti

Le copie di passaporti e biglietti sono **cifrate** (AES-GCM) con una chiave che si sblocca solo con la biometria del dispositivo (impronta o volto, livello "forte"). La chiave sbloccata resta **solo in memoria** e viene scartata quando si esce dalla schermata dei documenti (anche passando a Note nel selettore Documenti | Note) o l'app va in background; ruotare il dispositivo non la scarta. La chiave richiede la biometria forte a ogni operazione, anche sulle versioni di Android più vecchie (le chiavi già create restano come erano fino a un reset della cassaforte); le miniature stanno in una cache in memoria che si svuota al blocco, e se la chiave del Keystore sparisce la schermata offre il reset. Se si aggiunge o si toglie un'impronta, Android invalida la chiave: i documenti salvati non si possono più aprire e la schermata propone di reimpostare la cassaforte (che li cancella).

Mentre la cassaforte è aperta la finestra ha `FLAG_SECURE`: niente screenshot, registrazioni dello schermo e niente dati del passaporto nella miniatura delle app recenti (che Android scatta a `onPause`, prima che la cassaforte si blocchi). Lo chiedono anche i dialoghi, che hanno una finestra propria, compresa la fotocamera. Il flag si toglie all'uscita, solo se non c'era già prima.

Lo scatto passa da un file temporaneo nella cache dell'app, perché l'EXIF (posizione, modello del dispositivo) si toglie in modo affidabile solo su un file; il file si cancella appena letto in memoria, anche se la rimozione dell'EXIF fallisce (in quel caso lo scatto si scarta). Se il processo muore in mezzo, la cartella dei temporanei si svuota all'apertura della cassaforte e a ogni avvio dell'app. Le foto di un documento non ancora salvato si cancellano anche quando la cassaforte si blocca (per esempio con l'app in background), e la fotocamera non si accende se il dialogo è già stato chiuso.

Un pulsante con il lucchetto blocca subito la cassaforte, con lo stesso effetto del blocco automatico: chiave scartata, lista e miniature svuotate. Ogni tipo di documento ha i suoi campi (`DocumentFields`), e quelli che il tipo non mostra non si salvano. Per i biglietti il completamento di compagnie aeree e aeroporti viene da elenchi compressi dentro l'app (OurAirports, pubblico dominio; Wikidata, CC0), caricati solo quando si compila un biglietto: quello che si scrive non esce dal dispositivo. Nella ricerca l'apostrofo non divide le parole, così un nome con l'apostrofo si trova anche scritto senza ("ohare" trova Chicago O'Hare, "laquila" trova L'Aquila). Nel repository gli elenchi sono `airports.tsv.gz` e `airlines.tsv.gz`, ma nell'APK si chiamano `airports.tsv` e `airlines.tsv`, perché il plugin Android decomprime gli asset `.gz`: l'app li cerca con il nome dell'APK. Fino alla 0.10.0 li cercava con il nome del repository, e scegliere il tipo Biglietto chiudeva l'app.

## Note personali

Le note (prenotazioni, indirizzi, itinerario) sono cifrate con una chiave di Android Keystore che non richiede la biometria: così l'assistente IA può usarle per rispondere senza chiedere ogni volta l'impronta. Restano solo sul dispositivo. La ricerca nelle note, usata anche dall'assistente, ignora gli accenti ("perche" trova "perché"). Per i dati più delicati, come il passaporto, c'è la cassaforte, con lo sblocco biometrico.

Le conversazioni con l'assistente si salvano solo con il motore "Sul dispositivo", nel database `region.db`, cifrate: con il motore "Online" non si salva nulla. Ogni conversazione ha una chiave AES-256-GCM sua, avvolta con la chiave pubblica RSA della cronologia, così i nuovi turni si scrivono senza sblocco. La chiave privata della cronologia è protetta da una chiave RSA di Android Keystore che richiede la biometria forte a ogni uso (`BiometricPrompt` con `CryptoObject`, come la cassaforte): l'apertura della cronologia chiede sempre l'impronta o il volto. La finestra della cronologia ha `FLAG_SECURE` e si chiude, scartando la chiave dalla memoria, quando l'app va in background. Senza biometria forte non si salva nulla; se la biometria cambia la cronologia non è più leggibile e resta solo l'eliminazione, di una conversazione o dell'intera cronologia (da Impostazioni, senza sblocco). Le conversazioni non usate da 30 giorni, dall'ultimo turno, si eliminano da sole all'avvio dell'app.

## Nazionalità e lingua

La nazionalità (per mostrare ambasciate, consolati, fonti ufficiali del proprio paese e le sezioni delle guide scritte per i suoi cittadini) e la lingua dell'app si scelgono al primo avvio e restano sul dispositivo: non vengono inviate da nessuna parte.

## Posizione

La posizione serve solo alla navigazione (dalla versione 0.9.0): il permesso si chiede la prima volta che il Navigatore usa la posizione o quando si attiva "Percorsi di navigazione", ed è solo in primo piano: l'app non chiede `ACCESS_BACKGROUND_LOCATION`. Il GPS si usa solo nel Navigatore: durante la navigazione, per calcolare un percorso che parte dalla propria posizione, e mentre il Navigatore è aperto senza destinazione, per mostrare la posizione e i punti di interesse vicini (si ferma lasciando la schermata). Per continuare a schermo spento o con l'app in background la navigazione avvia un **servizio in primo piano di tipo posizione**, sempre con una notifica fissa visibile (svolta, distanza, "Termina"): è il modo previsto da Android per usare la posizione fuori dallo schermo senza il permesso in background, e l'utente vede sempre che la posizione è in uso. Il servizio non registra nulla: si ferma quando la navigazione finisce, e con "Spegni il GPS all'arrivo" (attivo di default) anche subito all'arrivo.

Durante la navigazione l'app si mostra **sopra la schermata di blocco** (`setShowWhenLocked`): si vede la navigazione senza sbloccare il dispositivo, ma solo la sua schermata; per passare ad altro serve lo sblocco. Chiusa la navigazione il comportamento torna normale. La navigazione in corso (destinazione, modo, ora di arrivo) resta salvata sul dispositivo per al massimo 12 ore, per poterla riprendere se l'app viene chiusa.

Con il permesso già dato, l'ultima posizione nota al dispositivo (senza accendere il GPS) serve anche a proporre le reti dei mezzi pubblici vicine e a mettere in cima ambasciate e consolati entro 100 km; il paese si ricava dai confini già nell'app, senza servizi esterni. La posizione non esce dal dispositivo, con una sola eccezione voluta: per il meteo "Vicino a te" a Open-Meteo arriva solo la posizione arrotondata a circa 10 km, mai la posizione esatta; Open-Meteo non richiede chiave né account.

## Chiave dell'assistente online

La chiave API personale è cifrata con Android Keystore e resta sul dispositivo. Le domande vanno direttamente al servizio scelto dall'utente.

## Download

Ogni file scaricato viene controllato con la sua impronta sha256 prima di essere usato. L'app accetta solo indirizzi di un elenco fisso (GitHub, Protomaps, BRouter, più l'host del catalogo in uso) e solo in HTTPS; l'unica eccezione è il catalogo di debug, che può essere in chiaro e vale solo nelle build di debug.

- **Dimensione**: un download che supera la dimensione scritta nel catalogo si interrompe subito, anche ripreso a metà, e così la decompressione xz appena il risultato supera la dimensione attesa (un file xz piccolo può espandersi a dismisura). Vale anche per i modelli dell'assistente e per le celle della ricerca degli indirizzi, che restano compresse sul dispositivo e si scompattano per ricostruire `addresses-search.db`: la scompattazione si ferma oltre la dimensione indicata dal catalogo e alla fine controlla dimensione e sha256, come per i pacchetti delle regioni. Un file dei numeri civici installati danneggiato non blocca la lettura delle parti già installate: le voci illeggibili si saltano.
- **Librerie native**: llama.cpp è alla v0.7.0, che contiene la correzione della CVE-2026-107183 (errore di gestione della memoria nella lettura delle chiamate a strumenti, corretto dalla v0.6.0); l'app non usa quella parte della libreria, e il linker la toglie dall'APK. A ogni push la CI cerca su OSV le vulnerabilità note delle librerie Java e Kotlin (vedi [[Pubblicazione|Pubblicazione]]).
- **Concorrenza**: due download sulla stessa cartella di appoggio (per esempio due lavori sulla stessa regione) si mettono in fila invece di scrivere lo stesso file parziale; il secondo riusa i file già completi. Un download o una decompressione annullati (regione eliminata, lavoro sostituito) si fermano subito, senza lasciare file a metà.

## Catalogo firmato

L'impronta sha256 protegge i pacchetti solo se il catalogo che la contiene è autentico. Per questo i JSON che l'app scarica sono **firmati** con ECDSA P-256 e SHA-256 (supportati da `java.security` già da Android 8, a differenza di Ed25519):

| File | Pubblicato da |
|---|---|
| `manifest.json`, il file delle regioni del catalogo | `publish-regions.yml`, su GitHub Pages |
| `transit.json` (indice dei mezzi pubblici) | `publish-regions.yml`, su GitHub Pages |
| `address-grid.json` (indice delle celle dei numeri civici) | `publish-regions.yml`, su GitHub Pages |
| `app-status.json` (nuova versione dell'app e dei modelli IA, con le impronte con cui si verificano i download dei modelli) | `publish-apk.yml`, sulla release `app-status` |

Accanto a ogni file c'è `<nome>.sig`, la firma DER sui byte esatti del file. L'app la scarica dallo stesso host (solo quelli ammessi per il catalogo) e la verifica con la **chiave pubblica incorporata nell'app** prima di leggere il file: una firma mancante, sbagliata o illeggibile vale come un download fallito, mai come un via libera. Un errore temporaneo del server (5xx, 408, 429) fa riprovare; una firma assente (404) no. Per gli indici salvati per versione la firma verificata resta accanto al file, così si ricontrolla anche senza rete. Con il catalogo di debug (solo nelle build di debug) la firma non si controlla, perché un server locale di prova non ha la chiave.

Ogni file firmato porta anche `publishedAt`, l'ora di pubblicazione in secondi, dentro i dati firmati. Dopo la firma l'app lo confronta con l'ultimo accettato per quel file e rifiuta un valore più basso, o un file senza il campo dopo averne visto uno: una vecchia coppia file + `.sig`, ripubblicata da chi avesse ottenuto il permesso di scrivere sulle release, non riporta indietro il catalogo né nasconde gli avvisi di aggiornamento. Le versioni dell'app precedenti ignorano il campo.

**Catalogo personalizzato**: in **Altro → Impostazioni → Catalogo** si può usare il catalogo di un fork, con l'indirizzo di `manifest.json` (solo HTTPS, senza credenziali né frammenti) e la sua chiave pubblica P-256. L'app scarica `manifest.json` e la firma, le verifica con quella chiave e controlla che sia davvero un catalogo; solo allora salva le due cose e si riavvia, così nessun componente resta con il catalogo precedente. Quella chiave vale per `manifest.json`, `transit.json` e `address-grid.json`; `app-status.json` (avvisi di nuove versioni dell'app e impronte dei modelli) resta del progetto, con la chiave incorporata e il suo `publishedAt`. Le date `publishedAt` del catalogo precedente si dimenticano all'avvio dopo il cambio. "Torna al catalogo ufficiale" ripristina quello del progetto.

La chiave privata vive solo nel secret `MANIFEST_SIGNING_KEY` del repository ed è passata solo al passo del workflow che firma; nei workflow di pubblicazione i checkout non salvano il token di scrittura (`persist-credentials: false`) e in `publish-apk.yml` il token di GitHub è esposto solo ai passi che pubblicano; senza il secret quel passo fallisce invece di pubblicare file non firmati (vedi [[Pubblicazione|Pubblicazione]]).

## Link

Siti web e indirizzi aperti dall'app vengono spesso da dati che chiunque può modificare (OpenStreetMap, Wikidata) o da database scaricati. Il browser interno e i pulsanti "Sito web" aprono solo indirizzi `http` e `https` con un host: `intent:`, `market:`, `content:`, `file:`, `javascript:` e simili si scartano, anche nei reindirizzamenti dentro il browser. Un sito senza schema ("www.esempio.it") diventa `https://`, anche quando l'indirizzo contiene ":" dopo il nome del sito (per esempio nei parametri), che non si scambia per uno schema. I nomi di dominio con lettere non ASCII ("münchen.de", "www.zürich.ch") sono validi e si aprono. Le pagine del browser interno non possono leggere i file locali né i content provider dell'app. Un'altra app non può far aprire al browser interno un indirizzo a scelta: i deep link impliciti di navigazione sono stati tolti dagli intent. Anche `tel:` e `mailto:` presi da OpenStreetMap si costruiscono con `Uri.fromParts`, non incollando il testo: numeri e indirizzi con caratteri come "#" o "?" si aprono.
