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

## Librerie principali

- **Jetpack Compose + Material 3** per l'interfaccia, con layout adattivo per telefono e tablet.
- **Hilt** per collegare le parti senza passarsi gli oggetti a mano.
- **Room** (SQLite) per regioni installate, guide dei paesi e delle città con ricerca full-text (FTS4, tokenizer `unicode61` che riconosce anche le maiuscole accentate), punti di interesse, documenti e note cifrati.
- **WorkManager** per download e aggiornamenti: sopravvivono alla chiusura dell'app e ai riavvii, e possono aspettare il Wi-Fi.
- **MapLibre** per la mappa, **BRouter** per i percorsi, **llama.cpp** per l'assistente: i sorgenti di BRouter e llama.cpp sono copiati in `third-party/`, per avere build riproducibili. In BRouter due aggiunte nostre, segnate nel codice: `TurnInstructions` (lettura delle svolte, i cui campi sono privati del package) e `RoutingEngine.getProgress`, una stima dell'avanzamento del calcolo per la barra della navigazione (ricerca rapida 10% per vicinanza in linea d'aria, ricerca esatta 88% per costo raggiunto rispetto a quello della prima, ricostruzione 2%; tarata su Milano-Roma in auto).
- **OkHttp** per i download, **CameraX** per le foto dei documenti.

## Database

Un solo database, `region.db`. Le guide di tutto il mondo sono una tabella con indice full-text; i punti di interesse sono per regione. Ogni cambio di schema ha la sua migrazione, verificata da test sul dispositivo (niente "cancella e ricrea": si perderebbero i dati scaricati).

Le migrazioni sono **una per versione rilasciata dell'app** (da 0.4.0 a 0.5.0, da 0.5.0 a 0.6.0…), non una per ogni cambio fatto durante lo sviluppo: gli schemi intermedi mai usciti non esistono sui telefoni degli utenti, e così le migrazioni restano poche e leggibili. Chi avesse una build di sviluppo con uno schema intermedio riparte da zero.

## Lingua dell'app

Italiano e inglese (dalla prossima versione). La lingua si sceglie al primo avvio e in Altro; senza una scelta vale l'italiano se il telefono è in italiano, **l'inglese in tutti gli altri casi** (anche con un telefono in francese o tedesco, dove Android mostrerebbe altrimenti i testi di default, cioè l'italiano).

- Da Android 13 è la **lingua per app di sistema** (`LocaleManager`, la stessa delle impostazioni del telefono); prima l'app la salva e la applica da sola all'avvio.
- Il pacchetto per il Play Store non è diviso per lingua: la lingua si cambia dentro l'app, e servono sempre entrambe.
- I testi dei dati (guide, città) arrivano in pacchetti separati per lingua (vedi [[Dati e pacchetti|Dati-e-pacchetti]]); nomi di paesi, valute e lingue li calcola Android nella lingua scelta, senza tabelle da mantenere.

## Alternative scartate

- **Un modulo unico**: più semplice all'inizio, ma ogni modifica ricompilava tutto e le dipendenze si intrecciavano.
- **Room per la mappa**: le tile stanno meglio in un file PMTiles, letto direttamente da MapLibre.
