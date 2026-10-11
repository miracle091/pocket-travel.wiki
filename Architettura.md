# Architettura dell'app

## Moduli

L'app è divisa in moduli Gradle con una regola semplice: **ogni `feature` dipende solo dai moduli `core`, mai da un'altra `feature`**. Così una schermata non può rompere le altre, e ogni parte si compila e si prova da sola.

| Modulo | Cosa fa |
|---|---|
| `app` | navigazione, schermate principali (elenco regioni, impostazioni, onboarding) |
| `core:data` | database Room, file dei pacchetti sul disco, cifratura |
| `core:sync` | catalogo, download e installazione dei pacchetti (WorkManager) |
| `core:poi` | categorie dei punti di interesse (Kotlin puro, usato anche dalla pipeline) |
| `core:ui` | tema Material 3, icone, componenti comuni |
| `feature:guide`, `feature:map`, `feature:ai`, `feature:vault`, `feature:sources` | le singole funzioni |

`core:poi` è Kotlin puro apposta: le stesse regole sui punti di interesse servono sia all'app sia alla pipeline che prepara i dati, e non devono divergere.

Quando una `feature` ha bisogno di qualcosa che sta in un'altra, l'interfaccia va in `core` e l'implementazione resta dove sono i dati: l'assistente (`feature:ai`) chiede il percorso in auto tra due città a `CarRouteCalculator` di `core:data`, che `feature:map` implementa con BRouter (`BRouterCarRouteCalculator`) e collega con Hilt.

## Librerie principali

- **Jetpack Compose + Material 3** per l'interfaccia, con layout adattivo per telefono e tablet.
- **Hilt** per collegare le parti senza passarsi gli oggetti a mano.
- **Room** (SQLite) per regioni installate, guide dei paesi e delle città con ricerca full-text (FTS4, tokenizer `unicode61` che riconosce anche le maiuscole accentate), punti di interesse, documenti e note cifrati.
- **WorkManager** per download e aggiornamenti: sopravvivono alla chiusura dell'app e ai riavvii, e possono aspettare il Wi-Fi. Il download di una regione gira in primo piano (tipo `dataSync`) con una notifica di avanzamento e "Annulla" (da Android 12, che dice il motivo dello stop, "Annulla" cancella anche i file scaricati a metà: prima restavano finché non si riscaricava la regione, se era già installata), così il sistema non lo ferma a schermo spento; da Android 12 un nuovo tentativo partito dallo sfondo non può avviarlo in primo piano e scarica senza notifica. La voce del catalogo che descrive la regione non passa nei dati del lavoro: WorkManager li rifiuta sopra i 10 KB e le regioni con molti segmenti di percorso (Russia - Siberia, Brasile, Australia: 22 in tutto) li superavano, facendo chiudere l'app al tocco di "Scarica". La voce si scrive in un file per richiesta (`DownloadRequestFiles`) e nei dati va solo il nome del file, che il lavoro legge e cancella; i file di richieste mai partite si tolgono dopo 30 giorni. Le notifiche "aggiornamento disponibile" (nazioni, app, modello IA) non scaricano mai nulla da sole: toccate aprono dove si aggiorna, cioè l'elenco delle nazioni, le Impostazioni o la pagina dell'ultima release su GitHub. L'intent è quello esplicito di avvio del pacchetto con un extra (`UpdateAvailableNotifier.EXTRA_OPEN_SCREEN`), di cui `MainActivity` accetta solo i valori noti.
- **MapLibre** per la mappa, **BRouter** per i percorsi, **llama.cpp** per l'assistente: i sorgenti di BRouter e llama.cpp sono copiati in `third-party/`, per avere build riproducibili. In BRouter due aggiunte nostre, segnate nel codice: `TurnInstructions` (lettura delle svolte, i cui campi sono privati del package) e `RoutingEngine.getProgress`, una stima dell'avanzamento del calcolo per la barra della navigazione (ricerca rapida 10% per vicinanza in linea d'aria, ricerca esatta 88% per costo raggiunto rispetto a quello della prima, ricostruzione 2%; tarata su Milano-Roma in auto). Le modifiche ai file copiati stanno anche come patch in `third-party/patches/` (in BRouter i cast per CodeQL, `getProgress` e la correzione di `DirectWeaver` della PR #958 di BRouter, non ancora in una release; in llama.cpp due correzioni della build): dopo un aggiornamento dei sorgenti si riapplicano, quelle di llama.cpp da sole nel CMake di `feature:ai`, e la CI controlla che siano tutte applicate.
- **OkHttp** per i download, **CameraX** per le foto dei documenti.
- **R8** nella build di release: codice e risorse non usati tolti e classi ottimizzate. Le regole di `app/proguard-rules.pro` tengono BRouter intero (crea classi dal nome scritto nei profili `.brf`) e la classe JNI di llama.cpp (i simboli nativi dipendono dal suo nome completo); le stack trace conservano i numeri di riga.
- **Vaccinazioni**: le regole sono Kotlin senza rete in `core:data` (`vaccination`), che legge le tabelle `vacc_*`; la schermata è in `feature:guide`. L'esito serve anche all'assistente, che lo riceve nel contesto quando la domanda parla di vaccini.
- **Meteo**: il riquadro in cima alla guida chiama Open-Meteo (previsioni e geocoding per trovare le città) con un tetto di 10 secondi per l'intera chiamata, e tiene l'ultima risposta in un file scritto prima in un file temporaneo e poi spostato al suo posto, così una scrittura interrotta non lo lascia troncato. "Aggiorna" è spento per 10 minuti dopo l'ultimo aggiornamento, e lo stesso limite vale nel repository anche all'apertura della guida. "Vicino a te" ha una voce della cache per zona, non per regione. Le coordinate di una città trovata con un nome accorciato ("Rotondo" per "San Giovanni Rotondo") si usano ma non si salvano, perché potrebbero essere di un altro luogo.
- **llama.cpp** è al tag v0.5.0 (build b11146).

## Database

Un solo database, `region.db`. Le guide di tutto il mondo sono una tabella con indice full-text; i punti di interesse sono per regione. Dalla versione 18 dello schema c'è anche `diplomatic_missions` (ambasciate e consolati da Wikidata, che arrivano con il pacchetto delle guide). Lo schema 19 aggiunge le tabelle delle vaccinazioni (`vacc_*`, anch'esse dal pacchetto delle guide), il 20 popolazione e capitale delle città, il 21 un indice (regione, latitudine) sui punti di interesse, che accelera le query della mappa nelle nazioni grandi, il 22 un indice (regione, categoria, tag OSM), da cui si leggono le categorie presenti e i conteggi senza scorrere la tabella, il 23 le coordinate delle città (`latitude`, `longitude` in `city_sections`), con cui l'assistente calcola la distanza tra due città, e il 24 la colonna `translated` delle sezioni di guide e città, che segna nelle Fonti le sezioni tradotte automaticamente. L'indice di ricerca degli indirizzi invece non è in Room: è un file SQLite per regione (`addresses-search.db`), letto da `AddressSearchRepository` con una connessione in sola lettura per regione, tenuta aperta tra una ricerca e l'altra (così SQLite riusa le query già preparate) e chiusa quando il file viene sostituito o eliminato, cosa che si controlla a ogni ricerca. Ogni cambio di schema ha la sua migrazione, verificata da test sul dispositivo (niente "cancella e ricrea": si perderebbero i dati scaricati).

Le migrazioni sono **una per versione del database uscita in una release** (da 0.4.0 a 0.5.0, da 0.5.0 a 0.6.0…), non una per ogni cambio fatto durante lo sviluppo: gli schemi intermedi mai usciti non esistono sui dispositivi degli utenti, e così le migrazioni restano poche e leggibili. Dentro ciascuna ci sono i passi originali in ordine, con un commento per ciascuno: la 0.10.0 ha `MIGRATION_17_24`, dallo schema 17 della 0.9.0 al 24. Durante lo sviluppo i passi aggiunti dopo l'ultima release stanno in una sola migrazione, e l'ultima resta separata finché la sua versione non esce; al rilascio si unisce alle altre. I test sul dispositivo (`RegionDatabaseMigrationTest`) seguono la stessa divisione. Chi avesse una build di sviluppo con uno schema intermedio (`UNRELEASED_VERSIONS`) riparte da zero.

## Aggiornamenti e spazio su disco

Altro > **Aggiornamenti** raccoglie in una schermata la nuova versione dell'app (da `app-status.json`, con il link alla release su GitHub), le nazioni da aggiornare (lo stesso download dell'elenco, da `RegionListViewModel`), le guide e il nuovo modello IA (`AiModelUpdates`). Le tre notifiche "aggiornamento disponibile" aprono questa schermata. "Aggiorna tutto" parte subito su una rete senza limiti e chiede conferma, con il peso, su una rete a consumo. Senza connessione la schermata dice "Nessuna connessione" invece di "Tutto aggiornato".

Spazio (misure dell'11 ottobre 2026): le librerie native si installano senza simboli di debug (`ndkVersion` nell'app perché AGP le "strippi", `-g0` nel CMake di llama.cpp) e la release contiene solo arm64-v8a, la debug anche x86_64 per gli emulatori: APK da 116 a 20 MB, librerie estratte da ~190 a 35 MB. `region.db` non si restringe da solo dopo una cancellazione: `DatabaseCompactor` fa VACUUM quando le pagine libere sono almeno 32 MB e c'è spazio, mai durante un'installazione. Dallo schema Room 25 i POI sono compatti (`PoiRow`: `regionRef` e `code` interi verso le tabelle `poi_region` e `poi_code`, coordinate `latE6`/`lonE6` intere, indici `(regionRef)`, `(regionRef, latE6)`, `(regionRef, code)`): per l'Italia 94 MB in `region.db` invece di 180, contro i 54 del `poi.db` scaricato. Le query restituiscono ancora `PoiEntity` con join e alias. La migrazione 24→25 converte i dati in SQL se il disco ha due volte la stima della tabella più 8 MB (la tabella nuova passa dal WAL), e ricalcola in SQL il peso dei POI di ogni nazione con le stesse costanti della stima. Senza spazio toglie i POI e scrive come versione `da-riscaricare`: la nazione risulta "da aggiornare", e all'avvio un controllo del catalogo (al massimo uno al giorno) manda la notifica "Punti di interesse da riscaricare" che apre Aggiornamenti. Spazio mostra la stima `PoiEntity.estimatedStorageBytes`, tarata sull'Italia (−0,7%).

## Catalogo in memoria

Il catalogo delle regioni (`manifest.json`, circa 2,5 MB) va scaricato, verificato e letto per intero. `ManifestClient.recentManifest()` riusa quello scaricato negli ultimi 10 minuti (lo stesso tempo di Cache-Control del sito) per chi lo legge solo per mostrarlo: elenco delle nazioni, pagina della regione, Licenze e controllo della rete stradale mancante nel Navigatore. Le richieste passano una alla volta (`RecentFetch`): all'avvio elenco e pagina della regione lo chiedono insieme, e la seconda trova il valore della prima. `fetchManifest()` lo riscarica sempre: per il controllo manuale degli aggiornamenti e prima di scaricare un pacchetto. `ManifestClient` è un singleton: con un'istanza per ViewModel la cache valeva solo dentro la stessa schermata, e ogni apertura della pagina di una regione riscaricava i 2,5 MB.

## Navigatore: navigazione, servizio e notifica

La navigazione passo passo vive nel Navigatore (`NavigationInstructions`), non in una rotta di navigazione a parte. Il Navigatore compare in due posti, la barra principale e la scheda Navigatore della pagina di una regione, ma pianificatore (`NavigationPlannerViewModel`) e navigazione (`NavigationViewModel`) sono **uno solo per l'app**, legati all'activity e non alla schermata: i due posti mostrano la stessa destinazione e la stessa navigazione, e una navigazione avviata da una parte non compare dall'altra come interrotta. Il `NavigationViewModel` resta il **proprietario del GPS e del tracking**. Il catalogo e i download della rete stradale mancante stanno nel modulo `app` (`RoutingDownloadViewModel`), che `feature:map` non vede: li passa al Navigatore come funzioni.

- **`NavigationSession`** (singleton) fa da ponte tra il ViewModel e il servizio: il ViewModel scrive uno stato da mostrare (svolta, distanza, strada, tempo e ora di arrivo; `null` = nessuna navigazione) e dalla notifica tornano le richieste "Termina" e "apri il Navigatore". Nessuno dei due conosce l'altro.
- **`NavigationService`** è un servizio in primo piano di tipo `location`: non traccia nulla, tiene solo l'app in primo piano (senza, Android limita le posizioni a schermo spento e la navigazione si bloccherebbe) e disegna la notifica dallo stato della sessione, al massimo una volta al secondo. Si ferma da solo quando lo stato torna `null`. Su Android 16 la notifica è un Live Update (`POST_PROMOTED_NOTIFICATIONS`).
- Toccando la notifica, `MainActivity` (`onNewIntent`) passa la richiesta alla sessione: se è aperta la pagina di una regione passa alla sua scheda Navigatore, altrimenti si apre il Navigatore della barra principale.
- Preferenze del Navigatore (`NavigationPreferences`, dalle Impostazioni): "Spegni il GPS all'arrivo", "Vibrazione a piedi" e la navigazione in corso (`ActiveNavigation`), salvata per riprenderla dopo una chiusura forzata.
- L'avviso di partenza ("Avvisami quando partire") è un `AlarmManager` con due receiver, uno per la notifica e uno che lo riprogramma dopo il riavvio (vedi [[Mappa|Mappa]]).

## Assistente IA: quando compare

`AiAvailability` (singleton in `feature:ai`) dice se l'assistente è utilizzabile: una chiave API salvata, o un modello scaricato tra quelli visibili per la RAM e la lingua delle guide. Combina due flussi, `AiSettingsStore.hasApiKeyFlow` e `LlmModelManager.downloadedModelIds` (per questo `LlmModelManager` è un singleton: una sola copia dello stato dei file), più un `refresh()` dopo un cambio di lingua. La pagina della regione nasconde la scheda IA quando è falso. La configurazione è un composable di `feature:ai` (`AiSettingsSection`) inserito nella schermata Impostazioni di `app`, con lo stesso ViewModel della chat.

## Lingua dell'app

Italiano e inglese (dalla versione 0.9.0). La lingua si sceglie al primo avvio e in Altro → Impostazioni; senza una scelta vale l'italiano se il dispositivo è in italiano, **l'inglese in tutti gli altri casi** (anche con un dispositivo in francese o tedesco, dove Android mostrerebbe altrimenti i testi di default, cioè l'italiano).

- Da Android 13 è la **lingua per app di sistema** (`LocaleManager`, la stessa delle impostazioni del dispositivo); prima l'app la salva e la applica da sola all'avvio.
- Da Android 13 il cambio di lingua non ricrea l'activity (`configChanges="locale|layoutDirection"`): Compose ridisegna i testi con la configurazione nuova, invece di lasciare circa un secondo di schermo nero, e `onConfigurationChanged` fa riscaricare le guide nella lingua nuova. Le schermate che mostrano la lingua scelta la rileggono quando cambia la configurazione.
- L'elenco delle nazioni (`RegionListViewModel`) sopravvive al cambio di lingua e tiene in memoria il catalogo, letto per la lingua di quel momento (le città inglesi al posto di quelle italiane, `forLanguage`). Quando la lingua cambia lo rilegge: le guide delle città installate nell'altra lingua risultano da aggiornare, con la dimensione giusta. Al download, se le città della voce sono ancora nell'altra lingua (download partito prima che l'elenco si rileggesse), il pacchetto delle città si prende dal catalogo letto in quel momento (`hasCitiesIn`). Senza queste due regole le città scaricate subito dopo il cambio restavano nella lingua di prima, e l'assistente rispondeva con le loro frasi in quella lingua.
- La schermata **Licenze** segue la lingua dell'app: nomi, licenze e note sono in `strings.xml` in italiano e in inglese, non più in `LicenseData.kt`, e ogni licenza ha il pulsante "Pagina della licenza" con il suo testo.
- Nel primo avvio il passo delle nazioni passa a `RegionListViewModel` la lingua scelta al passo 1, come l'elenco delle nazioni: senza, i nomi restavano nella lingua del dispositivo.
- L'APK non è diviso per lingua: la lingua si cambia dentro l'app, e servono sempre entrambe.
- I testi dei dati (guide, città) arrivano in pacchetti separati per lingua (vedi [[Dati e pacchetti|Dati-e-pacchetti]]); nomi di paesi, valute e lingue li calcola Android nella lingua scelta, senza tabelle da mantenere.

## Primo avvio e suggerimenti

Il primo avvio ha tre passi (`OnboardingStep`): lingua, modi di spostarsi e nazionalità; le nazioni da scaricare, che partono in background; un riepilogo. Nel primo passo si va avanti solo con almeno un modo di spostarsi e una nazionalità; la nazionalità proposta viene dal paese delle impostazioni di sistema, perché `Locale.getDefault()` segue la lingua dell'app, che non ha paese. Le guide di tutte le nazioni si scaricano da sole all'ultimo passo.

Le spiegazioni su assistente IA, Documenti e Fonti ufficiali sono un `ContextualHint` (`core:ui`): un riquadro in cima alla schermata, solo la prima volta che si apre, con un flag "visto" nelle preferenze locali. "Rivedi tutorial" azzera i flag.

## Alternative scartate

- **Un modulo unico**: più semplice all'inizio, ma ogni modifica ricompilava tutto e le dipendenze si intrecciavano.
- **Room per la mappa**: le tile stanno meglio in un file PMTiles, letto direttamente da MapLibre.
