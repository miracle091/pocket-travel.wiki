# Privacy e sicurezza

Italiano · [[English|Privacy-and-security]]

## Niente account, niente dati raccolti

L'app non ha un server suo: scarica file pubblici e basta. Non ci sono account, statistiche d'uso o pubblicità.

## Documenti

### Chiave della cassaforte

Le copie di passaporti e biglietti sono **cifrate** (AES-GCM) con una chiave che si sblocca solo con la biometria del dispositivo: impronta o volto, livello "forte". La chiave richiede la biometria forte a ogni operazione, anche sulle versioni di Android più vecchie. Le chiavi già create restano come erano fino a un reset della cassaforte.

Al primo sblocco l'app crea la chiave dei documenti, la avvolge con la chiave del Keystore e la scrive sul dispositivo prima di usarla: se il sistema chiude l'app subito dopo, al riavvio la cassaforte si apre con la stessa chiave e i documenti restano leggibili. Se la scrittura non riesce, per esempio con la memoria piena, lo sblocco non riesce e la chiave non si usa. Lo stesso vale per le chiavi della cronologia dell'assistente: se non si scrivono, la conversazione non si salva.

La chiave sbloccata resta **solo in memoria**. Si scarta quando si esce dalla schermata dei documenti, anche passando a Note nel selettore Documenti | Note, o quando l'app va in background. Ruotare il dispositivo non la scarta. L'array della chiave sbloccata si azzera dopo la copia nella sessione. Le miniature stanno in una cache in memoria che si svuota al blocco.

Un pulsante con il lucchetto blocca subito la cassaforte, con lo stesso effetto del blocco automatico: chiave scartata, lista e miniature svuotate.

### Chiave persa o biometria cambiata

Se si aggiunge o si toglie un'impronta, Android invalida la chiave. I documenti salvati non si possono più aprire, e la schermata propone di reimpostare la cassaforte, che li cancella. Se la reimpostazione non riesce compare «Reimpostazione non riuscita. Riprova».

La schermata offre il reset anche in altri due casi: se la chiave del Keystore sparisce, e se la chiave avvolta salvata sul dispositivo è rovinata o manca. In quest'ultimo caso il reset prende il posto di una chiusura dell'app. Per ogni altro errore allo sblocco, per esempio un guasto momentaneo del Keystore, il reset non compare: resta «Sblocca», da riprovare.

### Biometria non disponibile

Se la biometria forte sparisce mentre la cassaforte è bloccata, al ritorno nell'app compare la spiegazione invece di un errore di sblocco. Con il sensore momentaneamente non disponibile (`BIOMETRIC_ERROR_HW_UNAVAILABLE`) la cassaforte resta bloccata e lo sblocco si riprova. Se Android chiede un aggiornamento di sicurezza per la biometria (`BIOMETRIC_ERROR_SECURITY_UPDATE_REQUIRED`, o `BIOMETRIC_ERROR_UNSUPPORTED`), la schermata lo dice invece di «Sblocco non riuscito».

Su Android 8 e 9 il riquadro dell'impronta non è del sistema ma di `androidx.biometric`, con un tema AppCompat: per questo il tema dell'app deriva da `Theme.AppCompat`. Serve la 1.4.0 di `androidx.biometric`: dalla 1.19 di `androidx.core` le versioni precedenti, su Android 8 e 9, non trovano il sensore e la cassaforte risulta senza biometria.

### Documento in modifica

I campi di un documento in modifica non entrano nello stato che Android salva per l'activity. Stanno in una bozza nel ViewModel (`DocumentDrafts`), che resta dopo una rotazione e si scarta al salvataggio, all'annullamento e al blocco. Il numero del documento si scrive senza correzione automatica, così la tastiera non lo impara. Ogni tipo di documento ha i suoi campi (`DocumentFields`), e quelli che il tipo non mostra non si salvano.

### Niente screenshot

Mentre la cassaforte è aperta la finestra ha `FLAG_SECURE`. Niente screenshot né registrazioni dello schermo. Niente dati del passaporto nella miniatura delle app recenti, che Android scatta a `onPause`, prima che la cassaforte si blocchi.

Lo chiedono anche i dialoghi, che hanno una finestra propria, compresa la fotocamera. Il flag si toglie all'uscita, solo se non c'era già prima.

### Foto dei documenti

Lo scatto passa da un file temporaneo nella cache dell'app, perché l'EXIF (posizione, modello del dispositivo) si toglie in modo affidabile solo su un file. Il file si cancella appena letto in memoria, anche se la rimozione dell'EXIF fallisce; in quel caso lo scatto si scarta.

Se il processo muore in mezzo, la cartella dei temporanei si svuota all'apertura della cassaforte e a ogni avvio dell'app. Le foto di un documento non ancora salvato si cancellano anche quando la cassaforte si blocca, per esempio con l'app in background. La fotocamera non si accende se il dialogo è già stato chiuso.

### Completamento dei biglietti

Per i biglietti il completamento di compagnie aeree e aeroporti viene da elenchi compressi dentro l'app: OurAirports (pubblico dominio), OpenTravelData e GeoNames (CC BY 4.0), Wikidata (CC0). Gli elenchi si caricano solo quando si compila un biglietto. Quello che si scrive non esce dal dispositivo.

Un codice di città come «ROM» o un nome come «Milano» propone prima la città, con i suoi aeroporti, e poi i singoli aeroporti. Ci sono anche le stazioni europee con un codice IATA, come Milano Centrale (`XIK`). Tra le compagnie non ci sono i sistemi di prenotazione che hanno un codice IATA, come Amadeus (`1A`) e Sabre (`1S`).

Nella ricerca l'apostrofo non divide le parole. Così un nome con l'apostrofo si trova anche scritto senza: "ohare" trova Chicago O'Hare, "laquila" trova L'Aquila.

Nel repository gli elenchi sono `airports.tsv.gz` e `airlines.tsv.gz`, ma nell'APK si chiamano `airports.tsv` e `airlines.tsv`, perché il plugin Android decomprime gli asset `.gz`. L'app li cerca con il nome dell'APK. Con il nome del repository non li troverebbe, e scegliere il tipo Biglietto chiuderebbe l'app.

## Note personali

Le note (prenotazioni, indirizzi, itinerario) sono cifrate con una chiave di Android Keystore che non richiede la biometria. Così l'assistente IA può usarle per rispondere senza chiedere ogni volta l'impronta. Le note restano solo sul dispositivo. La ricerca nelle note, usata anche dall'assistente, ignora gli accenti: "perche" trova "perché". Per i dati più delicati, come il passaporto, c'è la cassaforte, con lo sblocco biometrico.

### Cronologia dell'assistente

Le conversazioni con l'assistente si salvano solo con il motore "Sul dispositivo", nel database `region.db`, cifrate. Con il motore "Online" non si salva nulla. Senza biometria forte non si salva nulla.

Ogni conversazione ha una chiave AES-256-GCM sua, avvolta con la chiave pubblica RSA della cronologia, così i nuovi turni si scrivono senza sblocco. La chiave privata della cronologia è protetta da una chiave RSA di Android Keystore che richiede la biometria forte a ogni uso (`BiometricPrompt` con `CryptoObject`, come la cassaforte). Per questo l'apertura della cronologia chiede sempre l'impronta o il volto.

La finestra della cronologia ha `FLAG_SECURE`. Si chiude quando l'app va in background, e la chiave si scarta dalla memoria. Anche la schermata dell'assistente ha `FLAG_SECURE`, finché mostra una conversazione ripresa dalla cronologia. Lo stesso vale mentre la chiave API del motore Online è visibile in chiaro ("Mostra la chiave"): niente screenshot, condivisione dello schermo né miniatura delle app recenti con la chiave.

La ricerca nelle conversazioni non scrive niente sul dispositivo: nessun indice su disco, nessuna tabella in più. Dopo lo sblocco i turni si decifrano in un indice solo in memoria (`ConversationSearchIndex`), che si butta quando la cronologia si chiude, quando l'app va in background e quando si elimina la cronologia. Una ricerca ancora in corso alla chiusura non lo ricrea.

Le righe cancellate non restano nel file del database. L'SQLite di Android è compilato con `SQLITE_SECURE_DELETE` (`PRAGMA secure_delete` = 1, azzeramento completo). `SecureDeleteDeviceTest` controlla che i byte di una conversazione cancellata spariscano dal file dopo il checkpoint del WAL.

"Elimina la cronologia" dalle Impostazioni chiude anche la conversazione aperta nella scheda IA. Se la biometria cambia, la cronologia non è più leggibile e resta solo l'eliminazione: di una conversazione, o dell'intera cronologia da Impostazioni, senza sblocco. Le conversazioni non usate da 30 giorni, contati dall'ultimo turno, si eliminano da sole all'avvio dell'app.

### Microfono

Il microfono serve solo a dettare la domanda all'assistente, da Android 12. Il permesso `RECORD_AUDIO` si chiede al primo tocco sul microfono. Il riconoscimento è quello sul dispositivo (`createOnDeviceSpeechRecognizer`) e funziona anche senza internet. L'audio resta al servizio di sistema: l'app riceve solo il testo e non salva né invia audio.

## Nazionalità e lingua

La nazionalità e la lingua dell'app si scelgono al primo avvio e restano sul dispositivo: non vengono inviate da nessuna parte. La nazionalità serve a mostrare ambasciate, consolati e fonti ufficiali del proprio paese, e le sezioni delle guide scritte per i suoi cittadini.

## Posizione

### Permesso e GPS

La posizione serve solo alla navigazione. Il permesso si chiede la prima volta che il Navigatore usa la posizione, o quando si attiva "Percorsi di navigazione". È solo in primo piano: l'app non chiede `ACCESS_BACKGROUND_LOCATION`.

Il GPS si usa solo nel Navigatore, in tre casi:

- durante la navigazione;
- per calcolare un percorso che parte dalla propria posizione;
- mentre il Navigatore è aperto senza destinazione, per mostrare la posizione e i punti di interesse vicini; il GPS si ferma lasciando la schermata.

### Servizio in primo piano

Per continuare a schermo spento o con l'app in background, la navigazione avvia un **servizio in primo piano di tipo posizione**. Il servizio ha sempre una notifica fissa visibile, con svolta, distanza e "Termina". È il modo previsto da Android per usare la posizione fuori dallo schermo senza il permesso in background, e l'utente vede sempre che la posizione è in uso.

Il servizio non registra nulla. Si ferma quando la navigazione finisce. Con "Spegni il GPS all'arrivo", attivo di default, si ferma anche subito all'arrivo.

### Sopra la schermata di blocco

Durante la navigazione l'app si mostra **sopra la schermata di blocco** (`setShowWhenLocked`). Si vede la navigazione senza sbloccare il dispositivo, ma solo la sua schermata; per passare ad altro serve lo sblocco. Chiusa la navigazione, il comportamento torna normale.

La navigazione in corso (destinazione, modo, ora di arrivo) resta salvata sul dispositivo per al massimo 12 ore, per poterla riprendere se l'app viene chiusa.

### Allerte senza posizione

Le allerte in corso vengono da GDACS, USGS, Meteoalarm, dai centri tsunami del NOAA e dai servizi nazionali. Non si scaricano mai con la posizione, ma per tutto il mondo, per nazione, per stato (National Weather Service) o per il rettangolo della regione (Environment and Climate Change Canada). Il rettangolo si applica comunque sul dispositivo. Le fonti vedono solo l'indirizzo IP, come per ogni pagina web.

"Notifiche delle allerte" sta in Altro → Impostazioni, è spento di fabbrica e chiede il permesso delle notifiche. Acceso, fa girare lo stesso controllo circa ogni ora anche ad app chiusa, solo con la rete. Ricorda gli id delle allerte già notificate per 7 giorni. Il tocco sulla notifica apre la guida della regione.

La guida inglese chiede alla GOV.UK Content API solo la data dei consigli di viaggio della nazione della regione.

### Link di mappe abbreviati

I link abbreviati di Google, Apple e Mapy nel Navigatore si leggono con la rete solo dopo il consenso, spento all'inizio (Altro → Impostazioni → Link abbreviati). Il servizio riceve il link senza parametri, il nome dell'app con l'indirizzo del progetto (User-Agent) e l'indirizzo IP, mai la posizione del dispositivo o cookie. Nessuna richiesta parte in background. Vedi [[Coordinate e link|Mappa#coordinate-e-link]].

### Ultima posizione nota

Con il permesso già dato, l'ultima posizione nota al dispositivo serve anche a proporre le reti dei mezzi pubblici vicine. Serve anche a mettere in cima ambasciate e consolati entro 100 km. Non accende il GPS. Il paese si ricava dai confini già nell'app, senza servizi esterni.

La posizione non esce dal dispositivo, con una sola eccezione voluta. Per il meteo "Nelle vicinanze" a Open-Meteo arriva solo la posizione arrotondata a circa 10 km, mai la posizione esatta. Open-Meteo non richiede chiave né account.

## Widget e testo da altre app

I widget «Emergenza» e «Scorciatoie» stanno solo sulla schermata Home, non su quella di blocco. Mostrano l'ultima regione aperta, i numeri di emergenza e l'ambasciata della nazionalità scelta. Non mostrano documenti, note o posizione, e non accedono alla rete. Documenti dal widget chiede ancora lo sblocco biometrico.

Il testo selezionato o condiviso da un'altra app resta sul dispositivo con il motore Sul dispositivo. Con il motore Online parte al servizio scelto insieme alla domanda, solo dopo un tocco, senza posizione, vaccinazioni o nota personale. Non entra nella cronologia.

## Chiave dell'assistente online

### Chiave e domande

La chiave API personale è salvata sul dispositivo, cifrata con Android Keystore. La chiave e le domande vanno direttamente al servizio scelto dall'utente.

Con la domanda partono i testi pertinenti delle guide scaricate. Se l'interruttore è spento, restano fuori le sezioni scritte per la nazionalità scelta, come i visti. Nota personale, dati vicini alla posizione, partenza e nazionalità partono solo con **Invia dati personali al servizio** acceso, spento all'inizio.

### Foto al servizio

Una foto parte solo con **Invia le foto al servizio** acceso per quel servizio, spento all'inizio. Parte anche dopo «Invia» nell'avviso alla prima foto mandata a quel servizio. Le domande successive della stessa conversazione la rimandano. Prima dell'invio l'app ricodifica la foto senza metadati, quindi posizione, data e telefono restano sul dispositivo.

### Log e lettura ad alta voce

Una risposta non riuscita lascia nel log di sistema solo il motore e il tipo dell'errore, con il codice HTTP. Non lascia mai la domanda, la chiave o il testo della risposta.

«Ascolta» legge le risposte di entrambi i motori solo con voci installate sul dispositivo. Con **Voci online per Ascolta** acceso, spento all'inizio, la voce la sceglie la sintesi vocale del dispositivo. Se quella voce è online, riceve il testo della risposta.

## Download

### Impronte e host ammessi

Ogni file scaricato viene controllato con la sua impronta sha256 prima di essere usato. L'app accetta solo indirizzi di un elenco fisso (GitHub, Protomaps, BRouter, più l'host del catalogo in uso) e solo in HTTPS. L'unica eccezione è il catalogo di debug, che può essere in chiaro e vale solo nelle build di debug.

### Feed dei mezzi pubblici

I feed del tempo reale e degli avvisi di servizio dei mezzi pubblici vengono dai siti degli enti, fuori dall'elenco. Il loro indirizzo (`realtimeUrl`, `alertsUrl`) arriva da `transit.json`, firmato, ed è solo HTTPS, con host e senza credenziali.

I feed si scaricano solo con il riquadro di una fermata aperto, mai in background. L'ente vede l'indirizzo IP, come per ogni pagina web. Il feed decompresso ha un tetto di dimensione e non si salva su disco.

### Dimensione

Un download che supera la dimensione scritta nel catalogo si interrompe subito, anche ripreso a metà. Lo stesso vale per la decompressione xz, appena il risultato supera la dimensione attesa, perché un file xz piccolo può espandersi a dismisura.

La regola vale anche per i modelli dell'assistente e per le celle della ricerca degli indirizzi. Le celle restano compresse sul dispositivo e si scompattano per ricostruire `addresses-search.db`. La scompattazione si ferma oltre la dimensione indicata dal catalogo, e alla fine controlla dimensione e sha256, come per i pacchetti delle regioni.

Un file dei numeri civici installati danneggiato non blocca la lettura delle parti già installate: le voci illeggibili si saltano.

### Librerie native

llama.cpp è alla v1.0.0, che contiene la correzione della CVE-2026-107183: un errore di gestione della memoria nella lettura delle chiamate a strumenti, corretto dalla v0.6.0. L'app non usa quella parte della libreria. A ogni push la CI cerca su OSV le vulnerabilità note delle librerie Java e Kotlin (vedi [[Controlli della CI, in Pubblicazione|Pubblicazione]]).

### Concorrenza

Due download sulla stessa cartella di appoggio, per esempio due lavori sulla stessa regione, si mettono in fila invece di scrivere lo stesso file parziale. Il secondo riusa i file già completi. Un download o una decompressione annullati (regione eliminata, lavoro sostituito) si fermano subito, senza lasciare file a metà. Anche le installazioni di più nazioni nel database si mettono in fila, perché con due insieme la seconda scadeva dopo 30 secondi e falliva. Eliminare una nazione mentre se ne installa un'altra e il database resta occupato oltre quel tempo mostra il messaggio d'errore dell'eliminazione, senza chiudere l'app.

## Catalogo firmato

L'impronta sha256 protegge i pacchetti solo se il catalogo che la contiene è autentico. Per questo i JSON che l'app scarica sono **firmati** con ECDSA P-256 e SHA-256. `java.security` li supporta già da Android 8, a differenza di Ed25519.

| File | Pubblicato da |
|---|---|
| `manifest.json`, il file delle regioni del catalogo | `publish-regions.yml`, su GitHub Pages |
| `transit.json` (indice dei mezzi pubblici) | `publish-regions.yml`, su GitHub Pages |
| `address-grid.json` (indice delle celle dei numeri civici) | `publish-regions.yml`, su GitHub Pages |
| `app-status.json` (nuova versione dell'app e dei modelli IA) | `publish-apk.yml`, sulla release `app-status` |
| `online-models.json` (modelli proposti per i servizi del motore Online, con i prezzi) | `publish-online-models.yml`, sulla release `app-status` |
| `exchange-rates.json` (tassi di cambio indicativi dei fatti rapidi delle guide) | `publish-exchange-rates.yml`, sulla release `app-status` |

`app-status.json` contiene anche le impronte con cui si verificano i download dei modelli.

### Verifica della firma

Accanto a ogni file c'è `<nome>.sig`, la firma DER sui byte esatti del file. L'app la scarica dallo stesso host, solo tra quelli ammessi per il catalogo. La verifica con la **chiave pubblica incorporata nell'app** prima di leggere il file.

```mermaid
sequenceDiagram
    accTitle: Verifica del catalogo firmato
    accDescr: L'app scarica manifest.json e manifest.json.sig da un host ammesso, verifica la firma con la chiave pubblica incorporata e usa il file solo se la firma è valida; altrimenti il download conta come fallito.
    participant App
    participant Pages as GitHub Pages
    App->>Pages: manifest.json
    App->>Pages: manifest.json.sig
    App->>App: verifica con la chiave pubblica incorporata
    alt firma valida
        App->>App: legge il catalogo
    else firma mancante o sbagliata
        App->>App: download fallito, il file non si usa
    end
```

Una firma mancante, sbagliata o illeggibile vale come un download fallito, mai come un via libera. Un errore temporaneo del server (5xx, 408, 429) fa riprovare; una firma assente (404) no. Per gli indici salvati per versione la firma verificata resta accanto al file, così si ricontrolla anche senza rete.

Con il catalogo di debug, solo nelle build di debug, la firma non si controlla, perché un server locale di prova non ha la chiave.

### Copie salvate ed ETag

`manifest.json`, `app-status.json` e `online-models.json` si scaricano solo quando cambiano (`SignedFileCache`). L'app salva i byte verificati, la firma e l'`ETag` del sito, e alla richiesta dopo manda `If-None-Match`. Con la risposta 304 rilegge la copia salvata e la verifica di nuovo, firma e `publishedAt`, come un download nuovo.

Una copia che non passa (chiave cambiata, file alterato) si cancella e si riscarica per intero. Un `ETag` con caratteri non ammessi in un'intestazione non si salva. Le copie dei cataloghi usati prima si cancellano alla prima lettura dopo il riavvio che segue il cambio di catalogo.

### Ora di pubblicazione

Ogni file firmato porta anche `publishedAt`, l'ora di pubblicazione in secondi, dentro i dati firmati. Dopo la firma l'app lo confronta con l'ultimo accettato per quel file. Rifiuta un valore più basso, o un file senza il campo dopo averne visto uno.

Così una vecchia coppia file + `.sig`, ripubblicata da chi avesse ottenuto il permesso di scrivere sulle release, non riporta indietro il catalogo né nasconde gli avvisi di aggiornamento. Le versioni dell'app senza questo controllo ignorano il campo.

### Catalogo personalizzato

In **Altro → Impostazioni → Catalogo** si può usare il catalogo di un fork. Servono l'indirizzo di `manifest.json` (solo HTTPS, senza credenziali né frammenti) e la sua chiave pubblica P-256. L'app scarica `manifest.json` e la firma, le verifica con quella chiave e controlla che sia davvero un catalogo. Solo allora salva le due cose e si riavvia, così nessun componente resta con il catalogo precedente.

Quella chiave vale per `manifest.json`, `transit.json` e `address-grid.json`. `app-status.json` (avvisi di nuove versioni dell'app e impronte dei modelli) e `online-models.json` restano del progetto, con la chiave incorporata e il loro `publishedAt`.

L'elenco dei modelli online decide solo i nomi dei modelli e la temperatura. L'indirizzo di ogni servizio è scritto nell'app, quindi la chiave API va sempre e solo al suo servizio. Le date `publishedAt` del catalogo precedente si dimenticano all'avvio dopo il cambio. "Torna al catalogo ufficiale" ripristina quello del progetto.

### Chiave privata

La chiave privata vive solo nel secret `MANIFEST_SIGNING_KEY` del repository, ed è passata solo al passo del workflow che firma. Senza il secret quel passo fallisce invece di pubblicare file non firmati. Nei workflow di pubblicazione i checkout non salvano il token di scrittura (`persist-credentials: false`). In `publish-apk.yml` il token di GitHub è esposto solo ai passi che pubblicano. I workflow sono descritti in [[Pubblicazione|Pubblicazione]].

## Rapporto dopo una chiusura inattesa

Dopo un crash, un blocco (ANR) o una chiusura per memoria, al lancio successivo l'app mostra "L'app si è chiusa in modo inatteso", con il rapporto da leggere prima di condividerlo. Il rapporto resta in `filesDir/crash/` e si cancella con "Chiudi"; non parte mai da solo.

"Condividi il rapporto" usa il foglio di condivisione di Android. "Apri una segnalazione su GitHub" apre il modulo "Problema nell'app", con versione, Android, dispositivo e rapporto già scritti nell'indirizzo. I moduli delle segnalazioni su GitHub sono quattro: problema nell'app, dati sbagliati di una regione o di una guida, assistente IA, idea.

### Contenuto del rapporto

Le etichette del rapporto (Evento, Schermata, Modello caricato) seguono la lingua dell'app. Il rapporto contiene:

- versione dell'app, versione di Android, modello del dispositivo e RAM;
- tipo e ora della chiusura;
- nome della schermata, senza i suoi argomenti;
- id del modello dell'assistente caricato, con la sua fascia di RAM e quella del dispositivo;
- la traccia.

Per i crash Java la traccia ha solo classi e righe del codice, con le righe "Caused by:" ma senza i messaggi delle eccezioni, che potrebbero contenere testo dell'utente. Per gli ANR la traccia è la pila dei thread. Per i crash del codice nativo non c'è traccia, perché quella di Android contiene anche pezzi della memoria del processo, che possono essere domande o note.

Il rapporto non contiene conversazioni, note, documenti, posizione né chiavi API. Le chiusure per memoria e i crash nativi si leggono con `ApplicationExitInfo`, da Android 11.

## Link

Siti web e indirizzi aperti dall'app vengono spesso da dati che chiunque può modificare (OpenStreetMap, Wikidata) o da database scaricati. Il browser interno e i pulsanti "Sito web" aprono solo indirizzi `http` e `https` con un host. `intent:`, `market:`, `content:`, `file:`, `javascript:` e simili si scartano, anche nei reindirizzamenti dentro il browser.

Un sito senza schema ("www.esempio.it") diventa `https://`. Vale anche quando l'indirizzo contiene ":" dopo il nome del sito, per esempio nei parametri, che non si scambia per uno schema. I nomi di dominio con lettere non ASCII ("münchen.de", "www.zürich.ch") sono validi e si aprono. Si aprono anche gli indirizzi che dopo il nome del sito contengono `|`, `{`, `}`, `[`, `]`, `^` o `` ` ``, come fanno i browser; nel nome del sito questi caratteri restano non validi.

Le pagine del browser interno non possono leggere i file locali né i content provider dell'app. Un'altra app non può far aprire al browser interno un indirizzo a scelta, perché gli intent dell'app non hanno deep link impliciti di navigazione. Anche `tel:` e `mailto:` presi da OpenStreetMap si costruiscono con `Uri.fromParts`, non incollando il testo. Così numeri e indirizzi con caratteri come "#" o "?" si aprono.
