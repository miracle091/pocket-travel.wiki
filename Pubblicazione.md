# Pubblicazione

Quattro workflow di GitHub Actions:

| Workflow | Quando | Cosa fa |
|---|---|---|
| `android-ci.yml` | a ogni push | controlla che le patch dei third-party (`third-party/patches/`) siano applicate, compila, lint, test dell'app e della pipeline, controlli sul calendario delle regioni; il job `device-tests` lancia in parallelo i test sul dispositivo su un emulatore (API 34, x86_64, con KVM): interfaccia Compose, rotte di navigazione, migrazioni Room e installazione dei pacchetti; i test che chiedono il modello GGUF o i segmenti `.rd5` si saltano da soli |
| `publish-apk.yml` | a ogni nuova versione su `main`, o a mano | lint e test unitari, firma l'APK, crea la release `vX.Y.Z` con le note dal CHANGELOG (l'unica con il badge "Latest": le release di dati nascono con `--latest=false`), aggiorna e firma `app-status.json` (così l'app sa che c'è un aggiornamento); a mano aggiorna solo `app-status.json` (vedi sotto) |
| `release-notes.yml` | a ogni push su `main` che cambia `CHANGELOG.md`, o a mano | riallinea le note delle release `vX.Y.Z` alle sezioni del CHANGELOG (`sync-release-notes.sh`): una voce aggiunta dopo un rilascio, come un cambiamento incompatibile emerso più tardi, arriva anche nella release; modifica solo le note diverse |
| `publish-regions.yml` | ogni notte | rigenera un settimo delle regioni e un trentesimo delle celle dei civici, le guide in italiano e in inglese (con le ambasciate e i consolati da Wikidata e, in inglese, i consigli di viaggio di travel.gc.ca e gov.uk, ripubblicati al più una volta a settimana se non cambia il livello di rischio) e, per ogni regione, le città nelle due lingue; unisce il catalogo, lo valida, lo firma e lo pubblica su GitHub Pages; il lunedì controlla le fonti dei dati vaccinali, e con la variabile `TRANSLATE_GUIDES` uguale a `true` aggiunge alle guide italiane i consigli di viaggio del Governo del Canada tradotti (oggi spenta) |

## Controlli prima di pubblicare i dati

- Il catalogo viene **validato** (indirizzi consentiti, sha256, zoom, riquadri).
- Se il nuovo catalogo **perde regioni** rispetto al precedente, la pubblicazione si ferma: è quasi sempre un errore, non una scelta.
- Il **catalogo precedente è obbligatorio** per quel confronto e per la pulizia degli asset: solo un 404 vale come prima pubblicazione. Ogni altro esito (rete, errore 5xx) dopo i tentativi ferma la pubblicazione, invece di saltare in silenzio il confronto e la pulizia.
- Se i dati richiedono una **versione dell'app non ancora rilasciata**, la pubblicazione si ferma.
- Se il job delle celle dei civici fallisce, resta pubblicato l'indice delle celle della notte prima.
- Se la parte inglese di guide o città fallisce, quella italiana si pubblica comunque e resta la versione inglese della notte prima.
- `publish-apk.yml` esegue **lint e test unitari** prima di firmare: un cambio di versione su un commit con i test rossi non produce una release.
- Ogni job ha **solo i permessi che gli servono**: in `publish-apk.yml` il permesso di scrittura ce l'ha solo il job che pubblica la release.
- Ogni job ha un **tempo massimo** (`timeout-minutes`, da 10 minuti per il controllo della versione a 350 per gli shard delle regioni) e i download con `curl` della pipeline un limite di tempo (`--max-time`) e di velocità minima (`--speed-limit`): una connessione appesa fallisce e si riprova invece di tenere fermo il job fino al limite di 6 ore.
- La pulizia degli asset non più usati riprova ogni cancellazione; se una non riesce (per esempio un 502 di GitHub) resta solo un avviso e l'asset lo toglie la pulizia della notte dopo, senza far fallire un job che ha già pubblicato.
- I checkout dei job con permesso di scrittura hanno `persist-credentials: false`: il token di scrittura non resta salvato nel repository clonato. In `publish-apk.yml` `GH_TOKEN` è passato solo ai passi che pubblicano, e il blocco di concorrenza riguarda solo il job di pubblicazione.
- Prima di pubblicare, `publish-regions.yml` controlla anche lo sha256 di `address-grid.json` e `transit.json` rispetto al manifest; la pulizia degli asset parte da un elenco scritto su file e cancella per id, dopo le continuazioni.
- Il **controllo delle fonti vaccinali** (job `vaccinations-check`, il lunedì e nelle esecuzioni manuali) confronta Travel.gc.ca, il PDF saudita per Hajj e Umrah e l'ultimo statement OMS sulla polio con un'istantanea nel repository. Se qualcosa è cambiato lascia un avviso e il resoconto nel riepilogo, senza toccare i dati e senza bloccare la pubblicazione: i TSV si aggiornano a mano e l'istantanea si rigenera con `vaccinations_drift.py --update`.
- `go-pmtiles` si installa da un solo script (`.github/scripts/install-go-pmtiles.sh`), con versione e sha256 fissati, uguale per tutti i job.

## Firma del catalogo

I JSON che l'app scarica sono firmati con ECDSA P-256 e SHA-256 (perché e come li verifica l'app: [[Privacy e sicurezza|Privacy-e-sicurezza]]): `manifest.json`, `transit.json` e `address-grid.json` da `publish-regions.yml`, dopo la validazione e prima del deploy su GitHub Pages; `app-status.json` da `publish-apk.yml`. Accanto a ogni file si pubblica `<nome>.sig`.

- Firma lo script `.github/scripts/sign-files.sh`, con `openssl`. La chiave privata (PEM) arriva dal secret **`MANIFEST_SIGNING_KEY`**, passato solo al passo che firma; sta su disco, con permessi 0600, solo per la durata dello script. Dopo ogni firma lo script la verifica con la chiave pubblica derivata.
- **Senza il secret il job fallisce**: pubblicare file non firmati romperebbe tutti gli utenti appena l'app richiede la firma. Anche una chiave che non è P-256 fa fallire il passo, perché l'app non verificherebbe nessuna firma.
- Impostazione, una volta sola: si genera la chiave con `openssl ecparam -name prime256v1 -genkey -noout`, si ricava la chiave pubblica in DER e base64 da incorporare nell'app (`SyncConfig.MANIFEST_PUBLIC_KEY`) e si salva la chiave privata come secret del repository (`gh secret set MANIFEST_SIGNING_KEY`). I comandi esatti, compreso il controllo a mano di un file scaricato, sono in [`tools/data-pipeline/README.md`](https://github.com/miracle091/pocket-travel/blob/main/tools/data-pipeline/README.md). La chiave privata non va mai nel repository (il `.gitignore` esclude `*.pem`, `*.jks`, `*.keystore`, `*.p12` e `keystore.properties`).
- **`publishedAt`**: prima della firma ogni JSON riceve l'ora di pubblicazione (secondi Unix): `jq` nei workflow per `manifest.json`, `transit.json` e `app-status.json`, il generatore (`GenerateAddressGrid`) per `address-grid.json`. L'app rifiuta un file più vecchio dell'ultimo accettato.
- **Ordine di rilascio**: prima una pubblicazione delle regioni con le firme (`publish-regions.yml`, che pubblica `.sig` accanto a ogni JSON), poi la versione dell'app che le verifica. Al contrario, l'app nuova troverebbe un catalogo senza firme e lo rifiuterebbe. Le app vecchie ignorano i file `.sig`.
- Cambiare chiave vuol dire una nuova versione dell'app con la nuova chiave pubblica: le app con la chiave vecchia rifiuterebbero i file firmati con quella nuova.

## app-status.json e impronte dei modelli

`app-status.json` dice all'app l'ultima versione e i modelli dell'assistente con impronta (sha256) e dimensione; dalla versione 0.10.0 l'app verifica i download dei modelli con queste impronte (vedi [[Assistente IA|Assistente-IA]]). `publish-apk.yml` lo aggiorna in tre modi:

- **al rilascio** (cambio di `versionCode`): versione dal catalogo di `main`; per ogni modello l'impronta che coincide con il file su HuggingFace, presa dal catalogo o dal file online se la sua firma è valida (`resolve-ai-models.sh` e `resolve_ai_models.py`, che leggono `X-Linked-ETag` e `X-Linked-Size` con una richiesta HEAD senza seguire il redirect). Se nessuna coincide il job si ferma prima di compilare: una release che rifiuterebbe i download non esce;
- **a mano con `update_models`**, lanciato da `upload_hf.py --push --update-app-status` dopo il caricamento di un GGUF con lo stesso nome file: il job `update-app-status-models` scarica il file online, ne verifica la firma (`verify-app-status.sh`; mai firmare un asset manomesso), prende l'URL del modello dal catalogo del tag rilasciato, controlla che sha256 e dimensione coincidano con HuggingFace e cambia solo quelle voci, con un `publishedAt` nuovo. L'input passa dall'ambiente, non dentro lo script, e ha un formato rigido (id, sha256 di 64 cifre esadecimali, dimensione intera). Lo script dà al run un identificativo nel nome (`request_id`), così segue il proprio run e non un altro lancio manuale, e aggiorna `LlmModelCatalog.kt` solo se il job riesce;
- **a mano con `resign_app_status`**: ricostruisce il file dai sorgenti del tag della versione rilasciata, con le stesse regole del rilascio per le impronte, e lo firma.

Nessuno dei tre chiede un nuovo `versionCode` solo per cambiare un'impronta.

## Limite di 6 ore

GitHub interrompe un job dopo 6 ore, e un job interrotto non consegna niente: il 28 settembre 2026 una rigenerazione completa si è fermata dopo 258 regioni su 355, senza pubblicarne nessuna. Per questo:

- ogni gruppo di regioni (shard) non ne inizia altre dopo 280 minuti: pubblica quelle fatte e **rimanda** le altre;
- il job di pubblicazione **rilancia da solo** le regioni rimandate in una nuova esecuzione, al massimo quattro volte di fila (le guide, la mappa del mondo e i civici non si rifanno nelle continuazioni);
- una sola regione non può durare più di 45 minuti (la più lenta misurata, il Tibet alla prima generazione, ne ha presi 34);
- il peso delle regioni per dividerle tra gli shard è il tempo dell'ultima generazione completa; per quelle mai misurate si stimano 50 secondi per tile;
- **quota adattiva**: finite le regioni del giorno, ogni shard ne prende altre finché la stima (`region-timings.tsv`) sta ancora nel tempo, senza mai rimandarle a una continuazione: prima quelle in ritardo (punti di interesse pubblicati da più di `POI_MAX_AGE_DAYS` giorni o mai pubblicati), dalla più vecchia, poi quelle del giorno dopo. Le giornate tranquille riempiono il tempo libero e alleggeriscono le successive.

## Regioni indipendenti

Il lavoro fatto non si perde, anche se una regione fallisce o un job muore:

- dopo ogni regione, il suo pezzo di catalogo (frammento) si salva subito su una release apposita (`region-fragments`), non solo alla fine del job;
- la pubblicazione di **qualunque** esecuzione, anche quella notturna, recupera i frammenti rimasti in sospeso da esecuzioni annullate o interrotte, se sono più recenti di quanto è pubblicato e non più vecchi di 7 giorni;
- ogni regione si controlla da sola: un frammento non valido si scarta con un avviso e le altre regioni si pubblicano;
- le regioni fallite (con il motivo: tempo scaduto, upload, errore) si riprovano una volta nella prima continuazione;
- il riepilogo dell'esecuzione dice l'esito di ogni frammento (pubblicato, recuperato, scartato, superato).

Alla prova dei fatti (1° ottobre 2026): un'esecuzione notturna annullata a metà aveva lasciato 38 frammenti, e tutte e 38 le regioni sono entrate nel catalogo con l'esecuzione successiva, che poi ha svuotato `region-fragments`; nello stesso giorno una continuazione è partita con la sola regione fallita da riprovare, e un'altra con 33 regioni (28 rimandate per il tempo più quelle fallite), pubblicate tutte.

## Mezzi pubblici

Un job a parte pubblica gli orari delle reti di `tools/data-pipeline/transit-feeds.tsv` (circa 120 reti, solo con una licenza aperta confermata da un testo dell'ente o del suo portale; quelle escluse per la licenza le dichiara la guida della regione): scarica il feed GTFS dalla copia del Mobility Database o, dove la copia manca o è ferma, dal sito o dal portale dell'ente, lo converte in un piccolo database con 90 giorni di orari (`transit.db`, compresso con xz) e scrive l'indice `transit.json` accanto al catalogo. Una rete si ricostruisce solo se il feed è cambiato o dopo 7 giorni; se fallisce, resta quella pubblicata. Tre forme dell'indirizzo del feed coprono i casi particolari: `{ultimo}` prende il file più recente dall'indice del portale, per gli enti che cambiano indirizzo a ogni versione (colonna `cerca_ultimo`); `#percorso` apre uno zip dentro lo zip scaricato (Melbourne, un feed per modo); `script:` compone il feed con un convertitore (Istanbul: `iett_gtfs.py` ricompone i CSV del portale dell'IBB, ne corregge separatore, codifica e coordinate e stima per distanza gli orari fra i punti di controllo). La validazione rifiuta una rete con la pagina della licenza fuori da https, perché l'app scarterebbe l'intero indice. Un feed scaricato che non è uno zip si segnala con l'inizio della risposta, invece dell'errore di Java "zip END header not found": BODS, per esempio, rispondeva 200 con `{"errors":["Invalid region name"]}` all'area `national_coach`, che non esiste più (le corriere britanniche sono nei feed delle aree che attraversano, e la rete a sé è stata tolta). La Svezia è una rete sola, la nazionale GTFS Sverige 2 di Trafiklab (CC0, tutti i 72 operatori; 48.965 fermate, 4,6 MB compressa), al posto delle sei reti regionali di prima, che coprivano solo Stoccolma, Göteborg, Malmö e tre operatori nazionali; GTFS Sweden 3 (694 MB) non copre ancora tutto il paese.

## Tempi

Quasi tre quarti del tempo di una generazione completa erano le richieste dei punti di interesse ai server Overpass pubblici (molti tentativi e attese). Ora i punti di interesse arrivano dagli estratti giornalieri di Geofabrik (gli stessi dati OpenStreetMap, filtrati con osmium in pochi secondi), e Overpass resta il ripiego se qualcosa va storto. Degli estratti Geofabrik si prendono solo le "foglie" che toccano il riquadro, scartando quelli che ne contengono altri: un estratto composto può avere il confine in comune con la foglia (`us` e `us-pacific` con `us/alaska`), quindi un punto sul bordo conta come dentro. Prima il Yukon scaricava tutti gli Stati Uniti e superava il tempo della regione. Ogni regione prende poi solo gli estratti della propria nazione (codice ISO dell'indice Geofabrik, anche da `iso3166-2` o dal genitore; il riquadro solo se nessuno corrisponde): il riquadro della Norvegia comprende Svezia e Finlandia, quello dell'Arabia Saudita Egitto, Iran e Iraq. Norvegia da 3,7 a 1,3 GB di estratti, Arabia Saudita da 1,1 GB a 242 MB, Italia da 5,8 a 2,1 GB. I punti di interesse dei paesi confinanti dentro il riquadro restano nelle loro regioni. Se un estratto `-latest` risponde 404 o con redirect in loop si usa il file datato del giorno, anche per le aree di primo livello (in `asia/` e nella radice), i cui file datati si leggono dalla pagina dell'estratto: così Arabia Saudita e Isole Marshall non ripiegano più su Overpass. Tra i punti di interesse presi anche come aree (non solo come punti) ci sono stazioni, autostazioni, terminal dei traghetti, parcheggi, dal 30 settembre 2026 i porti turistici e dal 2 ottobre musei, gallerie, attrazioni, castelli, monumenti, rovine, siti archeologici, forti e porte di città con un nome: la Tour Eiffel (un edificio) e il Louvre (un complesso) prima mancavano, nel centro di Parigi sono 85 posti in più. Regioni vicine dello stesso gruppo riusano gli estratti già filtrati e le parti già scaricate dei segmenti di percorso. Alcune cose si fanno una volta sola: i dump di Wikivoyage stanno nella cache di GitHub Actions per tutto il mese (a inizio mese, finché il dump nuovo non è finito, si usa quello datato precedente), e l'anteprima di una regione riparte dallo zoom già pubblicato invece di rifare ogni volta le estrazioni troppo grandi.

## Fonti Overture dei civici

A ogni nuovo rilascio di Overture la pipeline confronta tutte le fonti del rilascio con l'elenco di quelle riviste. Se ce ne sono di nuove o con la licenza cambiata (che resterebbero fuori in silenzio) apre una issue con etichetta `overture-licenze` e la tabella delle fonti da rivedere. Non blocca la pubblicazione. Dopo un cambio dell'elenco si possono rigenerare subito le celle toccate, invece di aspettare il loro turno di 30 giorni (input `address_cells`).

## Traduzione delle guide

Il passo che traduce con MarianMT i consigli di viaggio del Governo del Canada per le guide italiane (vedi [[Dati e pacchetti|Dati-e-pacchetti]]) è **spento**: gira solo con la variabile del repository `TRANSLATE_GUIDES` uguale a `true`. Traduce solo le sezioni di travel.gc.ca che la passata inglese pubblica (`GUIDES_FINAL_COPY`), quindi parte dopo le guide inglesi; la traduzione delle sezioni di Wikivoyage resta spenta anche con la variabile accesa. Quando è acceso non è mai bloccante: l'azione `setup-translation` prepara motore, modelli convertiti e cache delle frasi, i tempi hanno un tetto per direzione e per shard, e se qualcosa non riesce le guide escono come prima.

## Versioni

[Semantic Versioning](https://semver.org/lang/it/). Ogni modifica visibile va nel `CHANGELOG.md`, nella sezione "Non rilasciato"; al rilascio le voci passano sotto `## [X.Y.Z] - AAAA-MM-GG` ([Keep a Changelog](https://keepachangelog.com/it/1.1.0/), con i link di confronto in fondo al file), in cima resta un "Non rilasciato" vuoto, e la sezione della versione diventa le note della release (`publish-apk.yml` e `sync-release-notes.sh` trovano l'intestazione con o senza data).

Le licenze stanno su Pages, non nel repository: il job `publish` genera `licenses.html` e `licenses-en.html` con `licenses_page.py` dagli `address-grid.json` e `transit.json` appena copiati nel sito, così le fonti dei civici e le reti dei mezzi pubblici sono sempre quelle pubblicate. Software, modelli e dati fissi sono tabelle nello script, da tenere allineate a `LicenseData.kt`. Se lo script fallisce la pubblicazione continua, con un avviso. Un file nel repository avrebbe richiesto un commit automatico su `main` a ogni pubblicazione, che nessun workflow fa.

Il README non si aggiorna a ogni rilascio: i collegamenti per scaricare l'app puntano a `releases/latest`, che GitHub fa coincidere con l'ultima release `vX.Y.Z` perché le release di dati nascono con `--latest=false`, e il badge della versione legge il tag `v*` più alto in ordine semver (`github/v/tag` di shields.io con `filter=v*&sort=semver`). Il badge `github/v/release` con `filter` non si usa: legge l'elenco delle release, dove i circa 100 tag delle release di dati non sono numeri di versione, e mostra "invalid".

## Modelli dell'assistente

Si pubblicano a mano con `tools/data-pipeline/scripts/upload_hf.py`, mai dalla pipeline automatica: il repository nasce privato e diventa pubblico solo con un'opzione esplicita, e lo script rifiuta di pubblicare pesi addestrati su testi con licenza non verificata.

## Parti che non fermano una regione

- **Anteprima**: prima di scaricare, la dimensione a ogni zoom si stima dall'indice della build (`pmtiles extract --dry-run`, pochi secondi): gli zoom chiaramente sopra il tetto di 10 MB non si scaricano (la Norvegia scaricava 112 e 43 MB per poi scartarli). Ogni estrazione ha un limite di 3 minuti e due tentativi; se build.protomaps.com non risponde la regione esce con l'anteprima già pubblicata (o senza), invece di perdere punti di interesse e percorsi già costruiti.
- **Punti di interesse**: se alcune richieste a Overpass (usato solo quando gli estratti Geofabrik non ci sono) falliscono e la regione ha già punti di interesse pubblicati, la regione fallisce e restano quelli pubblicati, invece di sostituirli con un elenco parziale. Lo stesso per le guide quando quelle pubblicate non si riescono a leggere.
- **Numeri civici**: una cella che nell'indice pubblicato è già divisa in celle più piccole passa subito a quelle, senza essere ricostruita a ogni giro. Se una fonte (OpenStreetMap o Overture) fallisce su una cella già pubblicata, la cella resta com'era invece di uscire con i dati di una fonte sola. Le celle stanno su 12 release, `address-cells-0` … `address-cells-11` (prima 6), scelte con un hash dell'id (`ADDRESS_CELL_RELEASES`); con le celle ci sono anche gli indici di ricerca degli indirizzi (vedi [[Dati e pacchetti|Dati-e-pacchetti]]).
- **Punti di interesse vuoti**: un `poi.db` vuoto o con meno della metà dei punti pubblicati (campo `poi.count` del catalogo; per le voci più vecchie si contano sul file pubblicato) fa fallire la regione, e resta il pacchetto pubblicato.
- **Percorsi**: una tile di BRouter che nel riquadro della regione non ha strade (mare, costa al bordo) si salta, invece di far fallire la regione.
- **Ambasciate da Wikidata**: se l'endpoint non risponde entro 15 minuti o il risultato è sotto le 6000 righe, le guide ricopiano la tabella già pubblicata (o escono senza, con un avviso); le guide non falliscono mai per questo.
