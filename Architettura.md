# Architettura dell'app

Italiano · [[English|Architecture]]

## Moduli

L'app è divisa in moduli Gradle con una regola semplice: **ogni `feature` dipende solo dai moduli `core`, mai da un'altra `feature`**. Così una schermata non può rompere le altre. Ogni parte si compila e si prova da sola.

Il modulo `app` dipende dalle feature; le feature dipendono dai moduli `core`. Le frecce vanno da chi usa a chi è usato (dipendenze di `build.gradle.kts`, senza quelle dei test). Per leggibilità mancano le frecce dirette verso `core:data` e `core:ui` dei moduli che li raggiungono già attraverso un altro modulo.

```mermaid
flowchart TD
    accTitle: Dipendenze tra i moduli
    accDescr: app dipende da feature:ai, feature:guide, feature:map, feature:sources, feature:vault e core:sync. feature:ai usa core:speech, core:translate, core:sync, core:ui e core:data. feature:map usa core:routing-engine, core:speech, core:ui e core:data. feature:guide, feature:sources e feature:vault usano core:ui e core:data. core:sync usa core:tiles, core:ui e core:data. core:ui usa core:data e core:poi. core:data usa core:poi e core:transit-routing.
    app["app"] --> ai["feature:ai"]
    app --> guide["feature:guide"]
    app --> map["feature:map"]
    app --> sources["feature:sources"]
    app --> vault["feature:vault"]
    app --> sync["core:sync"]
    ai --> speech["core:speech"]
    ai --> translate["core:translate"]
    ai --> sync
    ai --> ui["core:ui"]
    map --> routing["core:routing-engine"]
    map --> speech
    map --> ui
    guide --> ui
    sources --> ui
    vault --> ui
    sync --> tiles["core:tiles"]
    sync --> ui
    ui --> data["core:data"]
    ui --> poi["core:poi"]
    sync --> data
    data --> poi
    data --> transit["core:transit-routing"]
```

| Modulo | Cosa fa |
|---|---|
| `app` | navigazione, schermate principali (elenco delle nazioni, impostazioni, primo avvio) |
| `core:data` | database Room, file dei pacchetti sul disco, cifratura |
| `core:sync` | catalogo, download e installazione dei pacchetti (WorkManager) |
| `core:poi` | categorie dei punti di interesse (Kotlin puro, usato anche dalla pipeline) |
| `core:tiles` | id delle tile PMTiles di un rettangolo, a blocchi (Kotlin puro, usato anche dalla pipeline) |
| `core:ui` | tema Material 3, icone, componenti comuni |
| `core:speech` | lettura ad alta voce con la voce di sistema |
| `core:routing-engine` | BRouter con le patch del progetto (usato anche dalla pipeline) |
| `core:transit-routing` | viaggi con i mezzi pubblici su una rete GTFS (RAPTOR), in Kotlin puro |
| `core:translate` | traduttore sul dispositivo (bergamot-translator) e decompressore zstd |
| `feature:guide`, `feature:map`, `feature:ai`, `feature:vault`, `feature:sources` | le singole funzioni |
| `baselineprofile` | genera il baseline profile dell'app e misura l'avvio (non entra nell'APK) |

### Dettagli dei moduli

- `core:tiles` serve alla pipeline anche per l'impronta della mappa.
- `core:ui` usa i colori del sistema, da Android 12, se l'interruttore "Colori del sistema" di Impostazioni → Aspetto è acceso.
- `core:speech` (`ReadAloud`, `SystemReadAloud`) legge per l'assistente e dà la voce del Navigatore (`NavigationVoice`): vedi [[Accessibilità e voce|Accessibilita-e-voce#lettura-ad-alta-voce]].
- `core:routing-engine` compila BRouter dal submodule `third-party/brouter`.
- `baselineprofile` gira su un emulatore o un telefono e misura l'avvio con e senza profilo.

`core:transit-routing` calcola con RAPTOR i viaggi con i mezzi pubblici su una rete ([[Mezzi pubblici|Mezzi-pubblici#parametri-del-calcolo]]).

`core:translate` compila con JNI bergamot-translator e il decompressore zstd: vedi [[Traduzione sul dispositivo|Traduzione#traduzione-sul-dispositivo]].

### Codice condiviso con la pipeline

`core:poi` e `core:tiles` sono Kotlin puro apposta. Le stesse regole sui punti di interesse e gli stessi id delle tile servono sia all'app sia alla pipeline che prepara i dati, e non devono divergere.

### Interfacce tra feature

Quando una `feature` ha bisogno di qualcosa che sta in un'altra, l'interfaccia va in `core` e l'implementazione resta dove sono i dati. Per esempio l'assistente (`feature:ai`) chiede il percorso in auto tra due città a `CarRouteCalculator` di `core:data`. `feature:map` lo implementa con BRouter (`BRouterCarRouteCalculator`) e lo collega con Hilt.

## Librerie principali

- Jetpack Compose e Material 3 per l'interfaccia, con layout adattivo per telefono e tablet.
- Hilt per collegare le parti senza passarsi gli oggetti a mano.
- Room 3 per il database (vedi [Room](#room) e [Database](#database)).
- WorkManager per download e aggiornamenti (vedi [WorkManager](#workmanager)).
- MapLibre per la mappa.
- BRouter per i percorsi, llama.cpp per l'assistente e bergamot-translator per la traduzione, come submodule (vedi [Submodule e patch](#submodule-e-patch)).
- OkHttp per i download, CameraX per le foto dei documenti.
- R8 nella build di release (vedi [R8](#r8)).

### Room

Room usa SQLite con il driver di Android (`AndroidSQLiteDriver`). Contiene regioni installate, guide dei paesi e delle città, punti di interesse, documenti e note cifrati. La ricerca full-text usa FTS4 con il tokenizer `unicode61`, che riconosce anche le maiuscole accentate.

### WorkManager

Download e aggiornamenti passano da WorkManager perché sopravvivono alla chiusura dell'app e ai riavvii, e possono aspettare il Wi-Fi.

#### Download in primo piano

Il download di una regione gira in primo piano (tipo `dataSync`), con una notifica di avanzamento e "Annulla". Così il sistema non lo ferma a schermo spento. Da Android 12, che dice il motivo dello stop, "Annulla" cancella anche i file scaricati a metà, anche per una regione già installata.

Da Android 12 un nuovo tentativo partito dallo sfondo non può avviare il lavoro in primo piano, e scarica senza notifica. Senza notifica il lavoro ha il limite di 10 minuti, e l'estrazione della mappa riparte da capo a ogni stop. Per questo dal terzo tentativo senza notifica il download si ferma con un errore.

#### Un lavoro per ogni richiesta

Ogni richiesta di download è un lavoro a sé, con un nome univoco per richiesta. Il tag `region-download:<regione>` serve a seguirla e ad annullarla. Con una catena sul nome della regione, un download fallito farebbe fallire anche quelli accodati dopo.

Le richieste della stessa regione si mettono in fila sul lock della preparazione. Tra più download finiti, le schermate seguono l'ultimo accodato (tag `region-download-at:<ora>`), perché WorkManager non restituisce in ordine i lavori di un tag. Ogni richiesta pulisce solo la propria cartella di staging. Così una seconda richiesta della stessa regione non cancella quella della prima, in attesa di riprovare.

#### La voce del catalogo in un file

La voce del catalogo che descrive la regione non passa nei dati del lavoro. WorkManager rifiuta dati sopra i 10 KB, e le regioni con molti segmenti della rete stradale li superano (Russia - Siberia, Brasile, Australia: 22 in tutto). Senza questa regola l'app si chiuderebbe al tocco di "Scarica".

La voce si scrive in un file per richiesta (`DownloadRequestFiles`). Nei dati del lavoro va solo il nome del file, che il lavoro legge e poi cancella. I file di richieste mai partite si tolgono dopo 30 giorni.

#### Letture con un tetto

Catalogo, firme e file firmati si leggono con un tetto di dimensione (`ReadBodyAtMost`). Un catalogo con una dimensione zero si rifiuta. `enqueueDownload` ed `enqueueGuidesSync` sono `suspend` e lavorano su IO.

#### Controllo periodico e notifiche

Il controllo periodico delle nazioni (`RegionManifestSyncWorker`) confronta anche numeri civici e orari dei mezzi pubblici, come l'elenco delle nazioni (`regionUpdates`). Gli indici dei civici e dei mezzi si scaricano solo se una regione installata ha quel pacchetto. Per i mezzi contano le reti già installate.

Le notifiche "aggiornamento disponibile" (nazioni, app, modello IA) non scaricano mai nulla da sole. Mostrano il peso con l'unità giusta ("4,7 kB", "12 MB"). Il tocco apre la schermata Aggiornamenti, da cui si aggiorna. L'intent è quello esplicito di avvio del pacchetto con un extra (`UpdateAvailableNotifier.EXTRA_OPEN_SCREEN`), e `MainActivity` ne accetta solo i valori noti.

### Submodule e patch

BRouter, llama.cpp e bergamot-translator sono submodule git in `third-party/`. BRouter e llama.cpp stanno ognuno sul commit di una release upstream; llama.cpp è al tag v1.0.0. bergamot-translator sta sul commit `9271618`, perché il progetto non fa release dal 2024. Così i build sono riproducibili, e un aggiornamento è un cambio di tag. La correzione di sicurezza di llama.cpp che riguarda l'app è descritta in [[Librerie native, in Privacy e sicurezza|Privacy-e-sicurezza#librerie-native]].

I submodule restano uguali all'upstream. Le modifiche del progetto sono patch in `third-party/patches/`, che il build applica a una copia:

- per llama.cpp, il CMake di `feature:ai` in `feature/ai/.cache/cxx/llama-cpp-src`;
- per bergamot-translator, il CMake di `core:translate` in `core/translate/.cache/cxx/bergamot-src`, senza i file `nonbreaking_prefixes` di ssplit-cpp, che sono LGPL;
- per BRouter, il task `brouterSources` in `core/routing-engine/build/generated/brouter`.

Una patch che non si applica più fa fallire il build con il suo nome. La CI controlla prima del build che le patch si applichino ai submodule. Ogni patch dice nella descrizione la PR o l'issue upstream («Upstream:») e quando si toglie («Da togliere quando:»). La CI avvisa, senza fallire, quando una patch risulta già nel submodule.

Le patch di BRouter sono quattro:

- i cast per CodeQL;
- `RoutingEngine.getProgress`, descritta qui sotto;
- la correzione di `DirectWeaver` della PR #958 di BRouter, non ancora in una release;
- `foundTracks`, l'elenco di tutti i percorsi calcolati, che dà il principale e due alternative con un calcolo solo invece di tre.

`getProgress` stima l'avanzamento del calcolo per la barra della navigazione. La ricerca rapida vale il 10%, misurata per vicinanza in linea d'aria. La ricerca esatta vale l'88%, misurata per costo raggiunto rispetto a quello della prima. La ricostruzione vale il 2%. La stima è tarata su Milano-Roma in auto.

Oltre alle patch, il modulo `:core:routing-engine` aggiunge a BRouter un file proprio, `TurnInstructions`, che legge le svolte: i loro campi sono privati del package.

L'unica patch di llama.cpp abbassa il messaggio "Git repository not found" da avviso a informazione, perché la copia compilata non ha `.git`.

Le 11 patch di bergamot-translator sono elencate in [[Traduzione|Traduzione#patch]].

### R8

Nella build di release R8 toglie codice e risorse non usati e ottimizza le classi. Le regole di `app/proguard-rules.pro` tengono BRouter intero, perché crea classi dal nome scritto nei profili `.brf`. Tengono anche la classe JNI di llama.cpp, perché i simboli nativi dipendono dal suo nome completo. Le stack trace conservano i numeri di riga.

### Dipendenze controllate

A ogni push la CI cerca su OSV le vulnerabilità note di tutte le librerie risolte, transitive comprese. Dependency Guard confronta poi le dipendenze dell'APK di release con l'elenco di `app/dependencies/releaseRuntimeClasspath.txt`. Una libreria in più, per esempio Google Play Services portato da un'altra, fa fallire il job finché l'elenco non si rigenera. Il comando è nella [guida per sviluppatori, «Compilare e provare»](https://github.com/miracle091/pocket-travel/blob/main/docs/GUIDA.md#compilare-e-provare); gli altri controlli sono nella pagina [[Pubblicazione|Pubblicazione]].

### Baseline profile

L'APK di release contiene l'elenco delle classi e dei metodi usati all'avvio (`app/src/release/generated/baselineProfiles`). Android li compila subito, invece di interpretarli ai primi avvii. `profileinstaller` li fa compilare anche quando l'APK arriva da GitHub Releases e non dal Play Store.

Il profilo si rigenera su un emulatore o un telefono con Android 13 o più recente, e si committa. `StartupBenchmark` dello stesso modulo misura l'avvio a freddo senza compilazione e con il profilo. I due comandi sono nella [guida per sviluppatori, «Compilare e provare»](https://github.com/miracle091/pocket-travel/blob/main/docs/GUIDA.md#compilare-e-provare).

### Classi della Guida

Moduli e classi di vaccinazioni, allerte, meteo e tasso di cambio della Guida sono in [[Schermata Guida|Schermata-Guida#moduli-e-classi]].

## Repository, dispatcher e stato delle schermate

### Repository come interfacce

`RegionRepository`, `AddressSearchRepository` e `TransitRepository` di `core:data` sono interfacce. Le implementano `RoomRegionRepository`, `SqliteAddressSearchRepository` e `SqliteTransitRepository`, collegate con Hilt. I fake per i test (`FakeRegionRepository` e gli altri) stanno in `testFixtures`, come quelli di `feature:ai`. Così un ViewModel si prova con un test unitario, senza database né dispositivo.

### Dispatcher iniettati

Le classi create da Hilt ricevono il dispatcher con i qualificatori `@IoDispatcher` e `@DefaultDispatcher` (`core:data`), invece di scrivere `Dispatchers.IO` o `Dispatchers.Default`. Così i test passano un dispatcher di test. Per lo stesso motivo le preferenze locali si creano con `PreferencesFactory`.

### Un solo stato per schermata

`NavigationViewModel`, `NavigationPlannerViewModel`, `MapRouteViewModel`, `RegionListViewModel`, `RegionHubViewModel` e `SettingsViewModel` espongono un solo `StateFlow` di `UiState` (per esempio `RegionHubUiState`), invece di un flusso per campo. Così la schermata legge sempre uno stato coerente.

### Due schemi di ViewModel

Ciò che deriva dai repository e dalle preferenze si costruisce con `combine(...).stateIn(viewModelScope, WhileSubscribed(5_000), ...)`. Lo stato che il ViewModel cambia da sé (una domanda in corso, un download) sta in un `MutableStateFlow` aggiornato con `update { it.copy(...) }`. I due schemi convivono anche nello stesso ViewModel.

### Effetti una tantum

Quello che la schermata deve fare una volta sola passa da un `Channel` letto con `receiveAsFlow()`: aprire un'altra schermata, mostrare un messaggio che poi sparisce. Così funzionano anche le richieste di navigazione dell'assistente. Un esito che resta visibile è stato, non effetto, perché dopo una rotazione deve restare uguale. Un esempio è la nota "aggiornato" dopo "Aggiorna" dei mezzi pubblici.

### Messaggi

`UiMessage` in `core:ui` è il testo che il ViewModel decide: `Res` con risorsa e argomenti, `Plain` con un testo pronto. `asString()` lo legge con `stringResource`, così segue la lingua dell'app. Per ora lo usa l'errore del catalogo nelle Impostazioni; le altre schermate passano a `UiMessage` una alla volta.

### Stato dopo la chiusura da parte del sistema

Dopo la chiusura dell'app da parte del sistema, alcune schermate tornano come le si era lasciate:

- destinazione, modo e ora di arrivo del Navigatore (`SavedStateHandle`);
- la domanda non ancora inviata all'assistente (`SavedStateHandle` di `AiAssistantViewModel`);
- la sezione e la città scelte nella guida e il testo cercato tra le nazioni (`rememberSaveable` nella schermata).

Il modulo del passaporto non torna, perché finirebbe in chiaro nello stato che il sistema salva.

### File per sezione

`NavigationPlannerScreen`, `NavigationScreen`, `GuideScreen`, `RegionListScreen`, `AiAssistantScreen`, `VaccinationScreen` e `VaultScreen` sono divisi in file per sezione. `RegionListViewModel` tiene i tipi dello stato in `RegionListUiState.kt` e le funzioni che costruiscono le righe in `RegionUiItems.kt`. Nessuna schermata supera le 600 righe circa.

### Navigazione tra le schermate

L'app ha un solo NavHost, `PocketTravelNavHost`, con le rotte type-safe in `PocketTravelDestinations.kt`. Le schermate si registrano con funzioni `NavGraphBuilder.xxxScreen(navController)` in `navigation/graph/`, un file per area: regioni, Navigatore, Documenti, Altro, onboarding, browser interno.

Il browser interno (`InAppBrowserScreen`) apre i siti delle fonti. Se una pagina non si apre, si interrompe o ha un certificato non valido, al posto della pagina di errore di Android mostra una schermata che dice se il dispositivo è offline o se la pagina non è disponibile, con il tasto «Riprova». Gli errori HTTP come 404 mostrano la pagina del sito; se il sito manda una risposta vuota, compare la schermata dell'app. Dopo un errore l'app chiude il WebView: «Riprova» apre la pagina in uno nuovo e Indietro ricarica la pagina precedente. Se Android chiude il processo della pagina, l'app resta aperta e mostra la stessa schermata. Se il sito ha un service worker e la pagina non si scarica, la schermata compare solo quando il service worker non ha una copia salvata: l'app lo capisce dall'indirizzo della pagina mostrata, letto quando entra nella cronologia.

Le aperture automatiche all'avvio sono una coda di comandi di `StartDestinationViewModel.startCommands`, eseguita in ordine. Esempi sono la mappa dell'ultima regione e il Navigatore dalla notifica. Pianificatore e navigazione sono uno solo per l'app: il NavHost li prende dall'activity e li passa alle schermate con `LocalNavigatorViewModels`.

### Indietro una volta sola

Le frecce Indietro chiamano `popBackStack()` dentro `dropUnlessResumed`, che ignora i tocchi mentre la schermata sta già uscendo. Senza, due tocchi veloci su Indietro nella pagina di una regione toglierebbero dalla pila anche l'elenco delle nazioni.

### Widget

«Emergenza» e «Scorciatoie» sono widget Jetpack Glance 1.2.0 nel package `widget` dell'app. `WidgetStateLoader` legge solo dati locali: ultima regione, numeri di emergenza, nazionalità, rappresentanze diplomatiche, disponibilità dell'assistente.

Il flusso `changes` di `WidgetStateLoader` fa ridisegnare i widget da `WidgetRefresher`, con 1 s di attesa. A sessione Glance aperta li fa anche rileggere con `produceState`, perché `updateAll` da solo ridisegna senza rileggere i dati.

I tocchi aprono `MainActivity` con `EXTRA_OPEN_SCREEN` (`region:<id>:<scheda>`, `navigator`, `documents`), con i valori controllati da `openScreenTarget`. La pagina di una regione si apre sopra Nazioni. Se la stessa regione è già aperta cambia solo la scheda (`OpenScreenRequests.regionTab`), così una risposta in corso non si perde.

Un numero apre il tastierino con `ACTION_DIAL`, senza chiamare. «Nessun numero di emergenza unico» compare solo se la tabella lo dice. Se mancano i dati compare «Numeri non ancora disponibili».

### StrictMode nell'APK di debug

`StrictModeModule` in `app/src/debug` accende StrictMode all'avvio, come uno degli `AppInitializer`. Scrive nel log, con il tag `StrictMode`, le letture e scritture su disco e le chiamate di rete sul thread principale. Segnala anche i `Closeable` e i cursori SQLite non chiusi e le activity trattenute. Non chiude mai l'app, e la release non lo contiene.

### Test di navigazione su JVM

`PocketTravelNavHostTest` fa girare il NavHost vero con Robolectric e un grafo Hilt di test (`@TestInstallIn`), senza rete. Controlla il percorso d'avvio, la barra principale con una sola copia per destinazione, Indietro dall'hub e l'apertura del Navigatore dalla notifica. Alla prima esecuzione Robolectric scarica da Maven Central la libreria Android dell'SDK di test.

### Costanti con un nome

I numeri fissi del codice sono costanti con un nome, invece di numeri scritti nel mezzo di un'espressione.

## Database

### Tabelle di `region.db`

L'app ha un solo database Room, `region.db`, allo schema 28. Contiene:

- le guide di tutto il mondo, in una tabella con indice full-text;
- i punti di interesse per regione, in forma compatta (vedi [Punti di interesse compatti](#punti-di-interesse-compatti));
- `diplomatic_missions`, le ambasciate e i consolati da Wikidata, che arrivano con il pacchetto delle guide;
- le tabelle delle vaccinazioni (`vacc_*`), anch'esse dal pacchetto delle guide;
- popolazione, capitale e coordinate delle città (`latitude`, `longitude` in `city_sections`), con cui l'assistente calcola la distanza tra due città;
- la colonna `translated` delle sezioni di guide e città, che segna nelle Fonti le sezioni tradotte automaticamente;
- `conversations` e `conversation_turns`, la cronologia dell'assistente, cifrata con le chiavi di `HistoryKeys` (vedi [[Cronologia dell'assistente, in Privacy e sicurezza|Privacy-e-sicurezza#cronologia-dellassistente]]);
- `city_climate`, le medie mensili delle città;
- `guide_terms`, i termini locali delle guide.

Sui punti di interesse un indice per regione e latitudine accelera le query della mappa nelle nazioni grandi. Un indice per regione, categoria e tag OSM dà le categorie presenti e i conteggi senza scorrere la tabella.

### Indice degli indirizzi

L'indice di ricerca degli indirizzi non è in Room: è un file SQLite per regione (`addresses-search.db`). Lo legge `SqliteAddressSearchRepository`, con una connessione in sola lettura per regione. La connessione resta aperta tra una ricerca e l'altra, così SQLite riusa le query già preparate. Si chiude quando il file viene sostituito o eliminato, cosa che si controlla a ogni ricerca.

### Migrazioni

Ogni cambio di schema ha la sua migrazione, verificata da test sul dispositivo. Il database non si cancella e ricrea, perché si perderebbero i dati scaricati.

Le migrazioni sono **una per versione del database uscita in una release**, non una per ogni cambio fatto durante lo sviluppo. Gli schemi intermedi mai usciti non esistono sui dispositivi degli utenti, e così le migrazioni restano poche e leggibili. Dentro ciascuna ci sono i passi originali in ordine, con un commento per ciascuno.

Durante lo sviluppo i passi aggiunti dopo l'ultima release stanno in una sola migrazione. L'ultima resta separata finché la sua versione non esce, e al rilascio si unisce alle altre; oggi è `MIGRATION_27_28`. I test sul dispositivo (`RegionDatabaseMigrationTest`) seguono la stessa divisione. Una build di sviluppo con uno schema intermedio (`UNRELEASED_VERSIONS`) riparte da zero.

## Aggiornamenti e spazio su disco

### Schermata Aggiornamenti

Altro > **Aggiornamenti** raccoglie in una schermata:

- la nuova versione dell'app, da `app-status.json`;
- le nazioni da aggiornare, con lo stesso download dell'elenco (`RegionListViewModel`);
- le guide;
- il nuovo modello IA (`AiModelUpdates`).

Sotto ogni nazione un elenco puntato dice quali pacchetti cambiano e quanto pesano. La mappa si pesa solo estraendola, quindi vale circa quanto quella installata (`mapEstimateBytes`). Con più di un pacchetto ognuno ha il suo "Aggiorna". È lo stesso download di un pacchetto del foglio Contenuti, con la stessa conferma sulla rete mobile.

Il controllo manuale degli aggiornamenti sta solo in questa schermata. L'elenco delle nazioni non ha il trascinamento in giù né l'azione di TalkBack, e le sue righe mantengono "da aggiornare" e il pulsante Aggiorna.

### Una sola notifica

Gli aggiornamenti disponibili hanno **una sola notifica**, "N aggiornamenti disponibili", che apre la schermata Aggiornamenti. I controlli di catalogo, app e modello IA scrivono ognuno la sua parte di un elenco salvato (`PendingUpdatesStore`). La notifica si rifà con lo stesso ID, su un solo canale, "Aggiornamenti disponibili".

La notifica suona solo quando arriva qualcosa di nuovo: una nazione ripubblicata, un'altra versione dell'app o del modello. Senza novità si aggiorna in silenzio se è visibile, e non ricompare se l'utente l'ha chiusa. Senza aggiornamenti si toglie.

### Aggiornamento dell'app

Quando `app-status.json` ha impronta e dimensione dell'APK, la sezione App mostra "Aggiorna" con la dimensione. L'APK si scarica in background (`AppUpdateDownloads`). Poi si controllano impronta, pacchetto, `versionCode` e certificato di firma, e "Installa" passa l'APK a `PackageInstaller`.

Da Android 12 un'app che aggiorna sé stessa non mostra la finestra di sistema. La prima volta serve il permesso "Installa app sconosciute", che la sezione spiega con un pulsante verso le impostazioni. Su una rete a consumo il download chiede conferma con il peso ("Scaricare senza Wi-Fi?").

Se la rete richiesta manca, WorkManager ferma il download. La sezione dice allora "In attesa della rete", o "In attesa del Wi-Fi" se la rete a consumo non è stata accettata, con la percentuale letta dal file `.part` (`networkWait`). Quando la rete torna, il download riprende con `Range`. Se l'utente annulla nella finestra di sistema, la sezione dice "Installazione annullata".

Dopo l'aggiornamento Android chiude l'app e non la riapre. Per questo `AppUpdatedReceiver` (`MY_PACKAGE_REPLACED`) mostra la notifica "Pocket Travel aggiornata alla X.Y.Z". La notifica compare solo se la versione installata è quella consegnata da "Installa" (`PendingAppInstall`), non dopo un aggiornamento dal browser.

"Novità della versione" apre la release `vX.Y.Z` su GitHub, che riporta la sezione del CHANGELOG. "Scarica da GitHub" resta come alternativa. È l'unica azione quando il file non ha l'impronta (versioni fino alla 0.14.0). Lo è anche dopo un errore che lo stesso APK ripeterebbe: firma, pacchetto, versione o archivio sbagliati (`canRetry`).

Dopo un errore di rete o un'impronta diversa "Aggiorna" resta. L'errore vale solo per la versione che l'ha dato: con una versione più nuova in `app-status.json` "Aggiorna" torna (`relevantDownload`).

### Controllo e rete

Sotto "Controlla gli aggiornamenti" la schermata dice l'ora dell'ultimo controllo riuscito di `app-status.json`, con la data se non è di oggi. L'ora la scrive `HttpAppStatusClient`, anche nel controllo giornaliero. "Aggiorna tutto" parte subito su una rete senza limiti, e chiede conferma con il peso su una rete a consumo.

Senza connessione la schermata dice "Nessuna connessione" invece di "Tutto aggiornato". Il controllo è senza rete quando non arriva `app-status.json`, che si scarica sempre, e il dispositivo non ha una rete utilizzabile (`updateCheckOffline`). Il catalogo non basta, perché negli ultimi 10 minuti arriva dalla memoria anche senza rete. Con la rete presente un errore è del server, e la schermata tiene i valori di prima.

### Spazio occupato

Le misure sono dell'11 ott 2026, dove non è scritta un'altra data.

Le librerie native si installano senza simboli di debug. Per questo l'app dichiara `ndkVersion`, perché AGP le "strippi", e il CMake di llama.cpp compila con `-g0`. La release contiene solo arm64-v8a; la debug anche x86_64 per gli emulatori. Così l'APK scende da 116 a 20 MB e le librerie estratte da circa 190 a 35 MB. I dispositivi a 32 bit restano alla 0.10.0.

Le librerie llama e llama-common di llama.cpp sono statiche dentro `libllm-engine.so` (`--exclude-libs,ALL`). Così il linker toglie il codice che l'app non usa: download, server HTTP, parser degli argomenti. La libreria scende da 8,3 a 4,9 MB su arm64 (20 ott 2026). ggml resta condivisa, perché le varianti CPU si caricano con `dlopen`.

`region.db` si restringe da solo dopo una cancellazione. L'SQLite di Android crea i database con `auto_vacuum` FULL, che a ogni commit restituisce al disco le pagine liberate, anche con la minSdk 26. Per questo l'app non fa VACUUM.

### Punti di interesse compatti

I punti di interesse sono in forma compatta (`PoiRow`). `regionRef` e `code` sono interi che puntano alle tabelle `poi_region` e `poi_code`, e le coordinate `latE6`/`lonE6` sono intere. Gli indici sono `(regionRef)`, `(regionRef, latE6)` e `(regionRef, code)`. Per l'Italia (misura dell'11 ott 2026) occupano 94 MB in `region.db` invece di 180, contro i 54 del `poi.db` scaricato. Le query restituiscono ancora `PoiEntity`, con join e alias.

La migrazione 24→25 converte i dati in SQL se il disco ha due volte la stima della tabella più 8 MB, perché la tabella nuova passa dal WAL. Ricalcola anche in SQL il peso dei POI di ogni nazione, con le stesse costanti della stima. Senza spazio toglie i POI e scrive come versione `da-riscaricare`.

Una nazione con la versione `da-riscaricare` risulta "da aggiornare". All'avvio un controllo del catalogo, al massimo uno al giorno, manda la notifica degli aggiornamenti disponibili, con il testo "<nazione>: mancava lo spazio per aggiornarli", che apre Aggiornamenti. Spazio di archiviazione mostra la stima `PoiEntity.estimatedStorageBytes`, tarata sull'Italia (−0,7%).

### File temporanei

Durante l'installazione il file compresso si cancella appena scompattato e verificato. La cache della mappa del mondo online è limitata a 20 MB.

All'avvio si cancellano i file `.part` dei download rimasti a metà, anche per le nazioni già installate, se nessun download è in coda. Restano a metà, per esempio, dopo un "Annulla" su Android 8–11 o dopo un crash.

## Catalogo in memoria

### Download solo quando cambia

`manifest.json`, il file delle regioni del catalogo (circa 3,7 MB), va verificato e letto per intero. Si scarica però solo quando è cambiato. Con l'`ETag` della copia salvata il sito risponde 304, e l'app rilegge la copia, verificata di nuovo (vedi [[Catalogo firmato, in Privacy e sicurezza|Privacy-e-sicurezza#catalogo-firmato]]). Sull'emulatore il secondo avvio dell'app riceve 8 kB invece del file intero.

### Copia recente e copia dal sito

`ManifestClient.recentManifest()` riusa il catalogo scaricato negli ultimi 10 minuti, lo stesso tempo di Cache-Control del sito. Serve a chi lo legge solo per mostrarlo: elenco delle nazioni, pagina della regione, Licenze e controllo della rete stradale mancante nel Navigatore. Le richieste passano una alla volta (`RecentFetch`). All'avvio elenco e pagina della regione lo chiedono insieme, e la seconda trova il valore della prima.

`fetchManifest()` lo chiede sempre al sito. Serve al controllo manuale degli aggiornamenti e prima di scaricare un pacchetto.

`ManifestClient` è un singleton. Con un'istanza per ViewModel la cache varrebbe solo dentro la stessa schermata, e ogni apertura della pagina di una regione riscaricherebbe il file intero.

### Elenco delle nazioni all'avvio

Con la rete, alla prima lettura l'elenco delle nazioni parte da `savedManifest()`: il catalogo in memoria, o la copia verificata sul telefono, letta senza rete. Le nazioni scaricate dicono "Controllo degli aggiornamenti…" finché il sito non risponde. Senza rete dicono "Controllo del catalogo…" finché il tentativo non fallisce; poi resta l'elenco delle nazioni installate.

Download e scelte dei contenuti restano disattivati finché arriva il catalogo del sito, perché le voci della copia non hanno civici a griglia e mezzi pubblici. La copia si mostra anche se il sito non manda l'`ETag`; in quel caso il controllo successivo riscarica il catalogo per intero. Se il sito non risponde, l'elenco torna alle nazioni installate.

## Navigatore: servizio e notifica

### Un solo Navigatore per l'app

La navigazione passo passo vive nel Navigatore (`NavigationInstructions`), non in una rotta di navigazione a parte. Il Navigatore compare in due posti: la barra principale e la scheda Navigatore della pagina di una regione. Pianificatore (`NavigationPlannerViewModel`) e navigazione (`NavigationViewModel`) sono però **uno solo per l'app**, legati all'activity e non alla schermata.

Così i due posti mostrano la stessa destinazione e la stessa navigazione. Una navigazione avviata da una parte non compare dall'altra come interrotta.

GPS, tracking, ricalcolo, voce e notifica stanno in `NavigationController`, un singleton e non un ViewModel: la navigazione continua anche con l'app tolta dalle recenti, finché vive il servizio in primo piano. Il `NavigationViewModel` la avvia, la ferma e ne legge lo stato. Un ViewModel nuovo, dopo la riapertura dell'app, ritrova la navigazione già in corso.

Il catalogo e i download della rete stradale mancante stanno nel modulo `app` (`RoutingDownloadViewModel`), che `feature:map` non vede. Il modulo `app` li passa al Navigatore come funzioni.

### Sessione, servizio e notifica

`NavigationSession` (singleton) fa da ponte tra `NavigationController` e il servizio. `NavigationController` scrive uno stato da mostrare: svolta, distanza, strada, tempo e ora di arrivo, oppure `null` quando non c'è una navigazione. Dalla notifica tornano le richieste "Termina" e "apri il Navigatore". Nessuno dei due conosce l'altro.

`NavigationService` è un servizio in primo piano di tipo `location`. Non traccia nulla: tiene solo l'app in primo piano, perché senza Android limita le posizioni a schermo spento e la navigazione si bloccherebbe. Disegna la notifica dallo stato della sessione, al massimo una volta al secondo. Si ferma da solo quando lo stato torna `null`. Su Android 16 la notifica è un Live Update (`POST_PROMOTED_NOTIFICATIONS`).

Al tocco sulla notifica, `MainActivity` (`onNewIntent`) passa la richiesta alla sessione. Se è aperta la pagina di una regione, passa alla sua scheda Navigatore; altrimenti si apre il Navigatore della barra principale.

### Preferenze e avviso di partenza

Le preferenze del Navigatore stanno in `NavigationPreferences`, scritte dalle Impostazioni: "Spegni il GPS all'arrivo" e "Vibrazione a piedi". Lì sta anche la navigazione in corso (`ActiveNavigation`), salvata per riprenderla dopo una chiusura forzata. L'avviso di partenza ("Imposta un promemoria di partenza") è un `AlarmManager` con due receiver: uno per la notifica e uno che lo riprogramma dopo il riavvio. Il comportamento del Navigatore è descritto in [[Navigatore, nella pagina Mappa|Mappa#navigatore]].

## Assistente IA: quando compare

`AiAvailability` (singleton in `feature:ai`) dice se l'assistente è utilizzabile. Lo è con una chiave API salvata, o con un modello scaricato tra quelli visibili per la RAM e la lingua delle guide. La pagina della regione nasconde la scheda IA quando è falso.

`AiAvailability` combina due flussi, `AiSettingsStore.hasApiKeyFlow` e `LlmModelManager.downloadedModelIds`, più un `refresh()` dopo un cambio di lingua. Per questo `LlmModelManager` è un singleton: una sola copia dello stato dei file.

La configurazione è un composable di `feature:ai` (`AiSettingsSection`) inserito nella schermata Impostazioni di `app`, con lo stesso ViewModel della chat.

## Lingua dell'app

### Lingua predefinita

L'app è in italiano e in inglese. La lingua si sceglie al primo avvio e in Altro → Impostazioni. Senza una scelta vale l'italiano se il dispositivo è in italiano, e **l'inglese in tutti gli altri casi**. Anche con un dispositivo in francese o tedesco vale l'inglese: altrimenti Android mostrerebbe i testi di default, cioè l'italiano.

Da Android 13 la lingua è la **lingua per app di sistema** (`LocaleManager`), la stessa delle impostazioni del dispositivo. Su Android 8–12 l'app la salva e la applica da sola all'avvio.

L'APK non è diviso per lingua, perché la lingua si cambia dentro l'app e servono sempre entrambe. I testi dei dati (guide, città) arrivano in pacchetti separati per lingua (vedi [[Dati e pacchetti|Dati-e-pacchetti]]). Nomi di paesi, valute e lingue li calcola Android nella lingua scelta, senza tabelle da mantenere.

### Cambio di lingua senza ricreare l'activity

Da Android 13 il cambio di lingua non ricrea l'activity (`configChanges="locale|layoutDirection"`). Compose ridisegna i testi con la configurazione nuova, invece di lasciare circa un secondo di schermo nero. `onConfigurationChanged` fa riscaricare guide e città nella lingua nuova (`LanguageChangeReload`, vedi [[Dati e pacchetti|Dati-e-pacchetti]]). Lo fa solo quando cambia la lingua, non a ogni rotazione o cambio di tema.

Prima del confronto `MainActivity` allinea la lingua predefinita (`Locale.getDefault()`) alla propria configurazione. Un processo già vivo senza schermate, per esempio avviato da WorkManager dopo un aggiornamento, terrebbe altrimenti la lingua di prima quando cambia la lingua per app. `currentGuidesLanguage()` legge questa lingua in tutta l'app. Le schermate che mostrano la lingua scelta la rileggono quando cambia la configurazione.

### Catalogo e città dopo il cambio

L'elenco delle nazioni (`RegionListViewModel`) sopravvive al cambio di lingua. Tiene in memoria il catalogo letto per la lingua di quel momento, con le città inglesi al posto di quelle italiane (`forLanguage`). Quando la lingua cambia lo rilegge, e le guide delle città installate nell'altra lingua risultano da aggiornare, con la dimensione giusta.

Un download può partire prima che l'elenco si rilegga. Se le città della voce sono ancora nell'altra lingua, il pacchetto delle città si prende dal catalogo letto in quel momento (`hasCitiesIn`). Senza queste due regole le città scaricate subito dopo il cambio resterebbero nella lingua di prima, e l'assistente risponderebbe con le loro frasi in quella lingua.

Nel primo avvio il passo delle nazioni passa a `RegionListViewModel` la lingua scelta al passo 1, come l'elenco delle nazioni. Senza, i nomi resterebbero nella lingua del dispositivo.

## Schermata Licenze

La schermata **Licenze** ha tre sezioni, Software, Modelli IA e Dati, più le fonti dei numeri civici e le reti dei mezzi pubblici del catalogo. L'elenco si genera alla compilazione con il plugin Gradle AboutLibraries (`res/raw/aboutlibraries.json`). Contiene tutte le librerie dell'APK, dipendenze indirette comprese, con una voce ciascuna.

Le definizioni a mano di `app/aboutlibraries` coprono quello che Gradle non vede: llama.cpp con ggml, KleidiAI, nlohmann/json e cpp-httplib, LLVM OpenMP, BRouter, font, icone, modelli e dati. Nomi e note delle definizioni a mano sono in `strings.xml`, in italiano e in inglese (`LicenseData.kt`).

Ogni voce apre la pagina del componente con l'avviso di copyright e il testo completo della licenza, leggibili senza internet. In fondo c'è il pulsante "Pagina della licenza". I testi delle licenze restano nella lingua originale.

Il build si ferma se una libreria ha una licenza fuori da quelle ammesse. Le licenze di codice ammesse sono un elenco in `app/build.gradle.kts`. Quelle di modelli e dati vengono dalle definizioni con `tag` `data` o `models` di `app/aboutlibraries/libraries`. `LicenseDataTest` controlla che ogni definizione della cartella arrivi nella schermata e che ogni voce abbia il testo della sua licenza. La pagina web delle licenze, generata dalle stesse definizioni, è descritta in [[Pubblicazione|Pubblicazione]].

## Primo avvio e suggerimenti

Il primo avvio ha tre passi (`OnboardingStep`):

1. lingua, modi di spostarsi e nazionalità;
2. le nazioni da scaricare, che partono in background;
3. un riepilogo.

Nel primo passo si va avanti solo con almeno un modo di spostarsi e una nazionalità. La nazionalità proposta viene dal paese delle impostazioni di sistema, perché `Locale.getDefault()` segue la lingua dell'app, che non ha paese. Le guide di tutte le nazioni si scaricano da sole all'ultimo passo.

Le spiegazioni su assistente IA, Documenti e Fonti ufficiali sono un `ContextualHint` (`core:ui`). È un riquadro in cima alla schermata, solo la prima volta che si apre, con un flag "visto" nelle preferenze locali. "Introduzione" in Altro azzera i flag.

## Alternative scartate

- Un modulo unico: più semplice all'inizio, ma ogni modifica ricompilava tutto e le dipendenze si intrecciavano.
- Room per la mappa: le tile stanno meglio in un file PMTiles, letto direttamente da MapLibre.
