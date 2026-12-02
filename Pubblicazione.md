# Pubblicazione

Italiano · [[English|Publishing]]

Il progetto non ha un server: app, catalogo e dati si pubblicano con sette workflow di GitHub Actions, su GitHub Pages e sulle release del repository. Questa pagina spiega come sono fatti i workflow, quali controlli fermano una pubblicazione, come si firmano i file e come si gestiscono le versioni. I comandi per usarli sono nella [guida per sviluppatori](https://github.com/miracle091/pocket-travel/blob/main/docs/GUIDA.md) e nel [README della pipeline dei dati](https://github.com/miracle091/pocket-travel/blob/main/tools/data-pipeline/README.md).

Alcuni termini ricorrono in tutta la pagina:

- un **asset** è un file allegato a una release di GitHub, scaricabile dall'app;
- un **artifact** è un file che un job lascia alla run, perché lo leggano gli altri job della stessa run;
- l'**impronta sha256** è un codice di 64 cifre esadecimali calcolato dal contenuto di un file: cambia se cambia anche un solo byte;
- uno **shard** è un gruppo di regioni che un job di `publish-regions.yml` genera in parallelo agli altri;
- una **continuazione** è una nuova run di `publish-regions.yml` che il workflow lancia da solo per le regioni rimandate.

## Workflow

| Workflow | Quando parte | Cosa fa |
|---|---|---|
| `android-ci.yml` | a ogni push, tranne quelli che toccano solo file `.md` o `docs/` | compila, prova e controlla l'app e la pipeline |
| `publish-apk.yml` | a ogni nuova versione su `main`, o a mano | firma l'APK, crea la release e aggiorna `app-status.json` |
| `publish-online-models.yml` | a ogni push su `main` che cambia l'elenco dei modelli online, ogni lunedì alle 04:17 UTC, o a mano | pubblica i modelli proposti per il motore Online |
| `publish-exchange-rates.yml` | ogni giorno alle 17:47 UTC, a ogni push su `main` che cambia `exchange_rates.py`, o a mano | pubblica i tassi di cambio |
| `release-notes.yml` | a ogni push su `main` che cambia `CHANGELOG.md`, o a mano | riallinea le note delle release al CHANGELOG |
| `publish-regions.yml` | ogni notte (cron alle 02:17 UTC) | rigenera una parte delle regioni e pubblica il catalogo |
| `cache-cleanup.yml` | ogni giorno alle 05:00 UTC, o a mano | toglie le cache di Actions superate |

### `android-ci.yml`

I push che toccano solo file `.md` o `docs/` non lanciano la CI. Le model card in `tools/data-pipeline/model-cards/` contano come codice, perché un test le legge.

A ogni push il workflow esegue questi passi:

- Scarica i submodule di llama.cpp, BRouter e bergamot-translator. I submodule interni di Bergamot si scaricano con `third-party/init-bergamot-submodules.sh`, a profondità 1.
- Controlla che le patch dei third-party (`third-party/patches/`) si applichino ancora. Avvisa se una patch è già nel submodule.
- Compila l'app, anche l'APK di release, non firmato.
- Controlla che negli APK di debug e di release non ci siano classi di Google Play Services, Firebase, librerie Play o ML Kit. Il controllo usa `dexdump`, senza rete. Serve anche l'APK di debug, perché R8 rinomina i package nella release.
- Cerca i tracker noti con exodus-standalone in Docker, con le firme di εxodus. Un tracker trovato fa fallire il job. Se il servizio delle firme non risponde dopo quattro tentativi, resta solo un avviso.
- Esegue lint e detekt, con le regole di formattazione di ktlint, anche su `core:poi` e sulla pipeline.
- Esegue i test dell'app e della pipeline. Un test Python che lascia file aperti, o un'eccezione non gestita anche in un thread, fa fallire il job.
- Esegue shellcheck (un controllo statico degli script shell) su tutti gli script `.sh` e controlla il calendario delle regioni.
- Verifica la firma di `app-status.json` pubblicato (`verify-app-status.sh`).
- Cerca le vulnerabilità delle dipendenze con `.github/scripts/check-dependencies.py`. Lo script cerca su OSV, il database pubblico delle vulnerabilità note, tutte le librerie risolte da Gradle, transitive comprese. Una vulnerabilità nota fa fallire il job. Una versione più nuova di quelle del catalogo delle versioni è solo una nota. Un servizio che non risponde dà un avviso, perché la CI non fallisca per un'API di terzi.
- Controlla che le dipendenze dell'APK di release siano quelle di `app/dependencies/releaseRuntimeClasspath.txt` (Dependency Guard).

Il workflow ha anche quattro job separati:

- `device-tests` lancia in parallelo i test sul dispositivo su un emulatore (API 34, x86_64, con KVM): interfaccia Compose, rotte di navigazione, migrazioni Room e installazione dei pacchetti. I test che chiedono il modello GGUF o i segmenti `.rd5` si saltano da soli.
- `actionlint` controlla tutti i workflow con actionlint (un controllo statico dei file dei workflow) e shellcheck. Versione e sha256 di actionlint sono fissi.
- `windows-scripts` esegue su Windows i test Python e una prova degli script dei workflow (vedi "Script dei workflow").
- `llm-smoke` compila `llama-server` per la CPU con le patch e controlla poche risposte fisse del modello più piccolo del catalogo dei modelli: risposta attesa, rifiuto, nessun blocco `<think>`, grammatica della categoria. Parte solo quando cambiano le patch di llama.cpp, il commit del submodule, il catalogo dei modelli o gli script e i file che la prova legge.

### `publish-apk.yml`

Il workflow parte solo con un push su `main` che tocca `app/build.gradle.kts`. Pubblica solo se `versionCode` sale, e mai sotto il `versionCode` già pubblicato.

- Esegue lint e test unitari, poi firma l'APK.
- Crea la release `vX.Y.Z` già con l'APK e con le note prese dal CHANGELOG.
- La release dell'app è l'unica con il badge "Latest": le release di dati nascono con `--latest=false`.
- Aggiorna e firma `app-status.json`, da cui l'app sa che c'è un aggiornamento.

Un rilancio sulla stessa versione rifà l'APK solo dallo stesso commit del tag. Da un altro commit serve un nuovo `versionCode`. Lanciato a mano, il workflow aggiorna solo `app-status.json` (vedi "`app-status.json` e impronte dei modelli").

### `publish-online-models.yml`

Il workflow parte anche con un push su `main` che cambia `feature/ai/src/main/assets/online-models.json` o `online_models.py`. Pubblica `online-models.json` sulla release `app-status`: così i modelli proposti per il motore Online cambiano senza rilasciare l'app.

- Controlla con `jq` le stesse regole dell'app: un solo modello Automatico per servizio, nomi non ripetuti, prezzi non negativi.
- Aggiunge `otherModels` da LiteLLM e models.dev (`online_models.py`). Senza le fonti, con più di 60 modelli per servizio o con un prezzo oltre 1000 dollari per milione di token, pubblica senza `otherModels`, con un avviso.
- Aggiunge `publishedAt`, firma il file e lo pubblica.

### `publish-exchange-rates.yml`

Il workflow scarica da Frankfurter v2 i tassi di cambio sull'euro, cioè la media dei tassi delle banche centrali. Per il peso cubano usa il tasso della Banca Centrale di Cuba.

- `exchange_rates.py` tiene solo i codici di tre lettere maiuscole con un tasso positivo, e fallisce sotto le 100 valute.
- Il workflow aggiunge `publishedAt`, firma `exchange-rates.json` e lo pubblica sulla release `app-status`.
- Se Frankfurter non risponde, il job fallisce e resta pubblicato il file precedente.

### `release-notes.yml`

Il workflow riallinea le note delle release `vX.Y.Z` alle sezioni del CHANGELOG (`sync-release-notes.sh`). Così arriva nella release anche una voce aggiunta dopo il rilascio, per esempio un cambiamento incompatibile emerso più tardi. Il workflow modifica solo le note diverse. Scrive sulle release solo da `main`, anche quando lo si avvia a mano da un altro ramo.

### `publish-regions.yml`

Il cron è alle 02:17 UTC perché al minuto 0 GitHub accumula ore di ritardo. Ogni notte il workflow:

- rigenera un settimo delle regioni e un trentesimo delle celle dei numeri civici;
- rigenera le guide in italiano e in inglese, con le ambasciate e i consolati da Wikidata;
- aggiunge alle guide inglesi i consigli di viaggio di travel.gc.ca e gov.uk, ripubblicati al più una volta a settimana se il livello di rischio non cambia;
- rigenera, per ogni regione, le città nelle due lingue;
- unisce il catalogo, lo valida, lo firma e lo pubblica su GitHub Pages.

L'ordine dei job di `publish-regions.yml`: le frecce seguono i `needs` del workflow. I job di controllo (Overture, vaccinazioni) girano a parte e non fermano la pubblicazione.

```mermaid
flowchart LR
    accTitle: Job di publish-regions
    accDescr: Piano degli shard avvia Guide, Mezzi pubblici e Regioni divise in shard. Mappa del mondo e Civici partono da soli. Pubblicazione aspetta Guide, Mappa del mondo, Civici, Mezzi pubblici e Regioni; poi vengono Firma e deploy, Dopo il deploy e Pulizia degli asset.
    plan["Piano degli shard"] --> guides["Guide"]
    plan --> transit["Mezzi pubblici"]
    plan --> build["Regioni<br/>shard 0, 1, 2…"]
    world["Mappa del mondo"] --> publish["Pubblicazione"]
    grid["Civici"] --> publish
    guides --> publish
    transit --> publish
    build --> publish
    publish --> deploy["Firma e deploy"]
    deploy --> after["Dopo il deploy"]
    after --> cleanup["Pulizia degli asset"]
```

Il lunedì il workflow controlla anche le fonti dei dati vaccinali. Con la variabile del repository `TRANSLATE_GUIDES` uguale a `true` aggiunge alle guide italiane i consigli di viaggio del Governo del Canada tradotti (vedi "Traduzione delle guide"). Dopo il deploy il job `cleanup` toglie dalle release gli asset non più usati.

### `cache-cleanup.yml`

Il workflow toglie le cache di Actions superate (vedi "Cache di GitHub Actions"). Gira alle 05:00 UTC, prima delle run di `publish-regions.yml`. Lanciato a mano con `dry_run`, elenca le voci senza cancellarle.

## Cache di GitHub Actions

Il repository ha 10 GB di cache. Oltre il limite GitHub toglie le voci usate meno di recente, anche quelle utili, come i dump di Wikivoyage e le frasi tradotte.

- La cache di Gradle la scrive solo il job `build` di `android-ci.yml`, a ogni push su `main`. Il job compila l'app e la pipeline, quindi la cache contiene le dipendenze di tutti i job. Gli altri job la leggono soltanto (`cache-read-only` di `setup-gradle`).
- La build cache di Gradle è accesa anche in locale (`org.gradle.caching=true`). Se contiene un risultato vuoto del KSP di un modulo, la build si ferma con errori `[Dagger/MissingBinding]` per tutti i binding di quel modulo, in ogni worktree o clone dello stesso commit. Si ripara rilanciando il task KSP del modulo con `--rerun` (comando e dettagli in `docs/GUIDA.md`, "Compilare e provare").
- I job `build` e `device-tests` di `android-ci.yml` compilano llama.cpp e bergamot-translator per l'app con ccache, al massimo 500 MB.
- La cache di ccache cambia solo con il commit del submodule di llama.cpp o di bergamot-translator, con le loro patch, con il codice nativo di `feature/ai` e di `core/translate` o con i loro `build.gradle.kts`. Il controllo del compilatore usa la versione dell'NDK letta da `ndkVersion`.
- La cache di ccache la scrive solo il job `build`, anche quando il job fallisce, perché gli oggetti già compilati servono alla run successiva. `device-tests` e la build di rilascio di `publish-apk.yml` la leggono soltanto.
- Installazione di ccache e ripristino stanno in un'azione comune (`.github/actions/setup-ccache-llama`), così i tre job usano la stessa chiave.
- In CI Gradle ha 3 GB di heap invece dei 2 GB di `gradle.properties`, e l'emulatore di `device-tests` usa 4 core.
- Il job `llm-smoke` di `android-ci.yml` tiene in cache il modello che prova (circa 530 MB, con una chiave che contiene lo sha256 del catalogo dei modelli) e i file compilati di llama.cpp per Linux. Il job gira di rado, e GitHub toglie le voci non usate da 7 giorni: in quel caso il modello si riscarica da Hugging Face.
- Un modello in cache con un'impronta diversa da quella del catalogo si riscarica e si salva con una chiave nuova, che i ripristini successivi preferiscono.
- L'immagine di sistema dell'emulatore di `device-tests` (circa 1,3 GB) è in cache con una chiave fissa, quindi non si riscarica a ogni run.

`cache-cleanup.yml` raggruppa le voci per famiglia di chiavi, cioè la chiave senza hash, data o numero della run. Di ogni famiglia tiene le 2 voci usate più di recente. Toglie le voci di una sola run dopo 3 giorni, salvo la più recente della famiglia, e le voci dei rami diversi da `main`. Il riepilogo della run mostra le voci tolte e lo spazio prima e dopo.

## Controlli prima di pubblicare i dati

### Validazione del catalogo

- Il catalogo viene validato: indirizzi consentiti, sha256, zoom, rettangoli.
- In `transit.json` si rifiuta una rete con il nome vuoto. Si rifiuta anche una voce di `missing` con il nome vuoto o con id di regione non sicuri.
- In `address-grid.json` gli id di cella devono essere in forma canonica, senza zeri iniziali ("1/1/0", non "1/01/0").
- Se il nuovo catalogo perde regioni rispetto al precedente, la pubblicazione si ferma: è quasi sempre un errore, non una scelta.
- Se i dati richiedono una versione dell'app non ancora rilasciata, la pubblicazione si ferma.
- Prima di pubblicare, `publish-regions.yml` controlla lo sha256 di `address-grid.json` e `transit.json` rispetto a `manifest.json`.

### Catalogo precedente e firme pubblicate

- Il catalogo precedente è obbligatorio, perché serve al confronto delle regioni e alla pulizia degli asset. Solo un 404 vale come prima pubblicazione. Ogni altro esito (rete, errore 5xx) dopo i tentativi ferma la pubblicazione: saltare in silenzio il confronto e la pulizia sarebbe peggio.
- Nella CI del progetto i job usano `manifest.json`, `address-grid.json` e `transit.json` pubblicati solo se la firma si verifica con la chiave incorporata nell'app (`verify_published_signature`). Nei fork, firmati con un'altra chiave, il controllo si salta.
- Il download del catalogo ritenta una volta sugli errori di rete.
- Subito dopo un deploy, la CDN (la rete di server che distribuisce GitHub Pages) può servire per qualche minuto catalogo e firma di versioni diverse. Per questo la pubblicazione riprova la firma fino a 4 volte, a 20 secondi l'una. Se fallisce, scrive nel log il codice HTTP del file `.sig` o l'esito della verifica.
- `manifest.json`, `address-grid.json` e `transit.json` già pubblicati si leggono con un parametro diverso a ogni run e con `Cache-Control: no-cache`. GitHub Pages risponde con `max-age=600` dietro la CDN: senza questi accorgimenti una run partita meno di 10 minuti dopo il deploy precedente unirebbe le regioni a un catalogo vecchio.

### Formato dei dati pubblicati

Un cambio del formato dei dati pubblicati fa fallire `PublishedFormatTest`, un test della pipeline, quindi anche la CI. Il test confronta con un'istantanea nel repository lo schema e i marcatori di formato dei database, la compressione delle tile dei civici e i campi di `manifest.json` e `address-grid.json`. Restano fuori la compressione xz e i campi aggiunti dagli script con jq.

Il messaggio del test chiede di decidere se le app già rilasciate leggono ancora i dati. Se non li leggono, si alza `tools/data-pipeline/min-app-version-code` e si scrive la voce in "Cambiamenti incompatibili" del CHANGELOG. Poi si aggiorna l'istantanea.

### Contenuti che falliscono

- Se il job delle celle dei numeri civici o quello dei mezzi pubblici fallisce, resta pubblicato il suo indice della notte prima.
- Il job di pubblicazione scarica i due indici solo se il loro job è riuscito. In una continuazione quei job non girano, e un download senza artifact segnerebbe un errore nella run.
- Una cella dei numeri civici che si divide e ha una figlia fallita esce con errore, e la cella genitore resta nell'indice.
- `region-timings.tsv` si azzera solo con un 404, non con un errore passeggero.
- Se la parte inglese di guide o città fallisce, quella italiana si pubblica comunque e resta la versione inglese della notte prima.
- I punti di interesse con richieste fallite e senza un pacchetto già pubblicato escono con un avviso e con `poi.partial`, e si rigenerano alla run successiva.

### Città

La voce `cities`/`citiesEn` del catalogo ha `stats`: città con popolazione, città con coordinate, sezioni da Wikipedia. Se uno dei tre valori cala di oltre il 10% rispetto alla voce pubblicata, `build-cities.sh` lascia un avviso e resta il database pubblicato. Le voci senza `stats` non si confrontano.

Quando i dati sono calati alla fonte, una run manuale con l'input `force_cities` pubblica lo stesso il database nuovo. L'input arriva a `build-cities.sh` come `FORCE_CITIES=1` e passa anche alle continuazioni automatiche.

### Tile vuote della rete stradale

Una tile della rete stradale vuota dopo il ritaglio si annota in `routing.emptyTiles` con la sua sorgente. Così il confronto con il catalogo non la conta come mancante, e la regione non si rigenera a ogni run.

Una tile cambiata che dopo il ritaglio è vuota fa rigenerare la regione per intero, e la rigenerazione la sposta in `routing.emptyTiles`. La run incrementale, invece, la riscaricherebbe a ogni run.

### Permessi, tempi e credenziali

- `publish-apk.yml` esegue lint e test unitari prima di firmare: un cambio di versione su un commit con i test rossi non produce una release.
- Ogni job ha solo i permessi che gli servono. In `publish-apk.yml` il permesso di scrittura ce l'ha solo il job che pubblica la release.
- Ogni job ha un tempo massimo (`timeout-minutes`): da 10 minuti per il controllo della versione a 350 per gli shard delle regioni.
- I download con `curl` della pipeline hanno un limite di tempo (`--max-time`) e di velocità minima (`--speed-limit`). Così una connessione appesa fallisce e si riprova, invece di tenere fermo il job fino al limite di 6 ore.
- I checkout dei job con permesso di scrittura hanno `persist-credentials: false`, quindi il token di scrittura non resta salvato nel repository clonato. Lo stesso vale per i checkout di `android-ci.yml` e dei controlli di `publish-regions.yml` (`overture-check`, `vaccinations-check`).
- In `publish-apk.yml` e `publish-regions.yml` `GH_TOKEN` è passato solo ai passi che chiamano `gh`. Gli script che elaborano i dati delle regioni girano senza.
- In `publish-apk.yml` la pubblicazione dell'APK e l'aggiornamento di `app-status.json` hanno due blocchi di concorrenza separati.
- `go-pmtiles` si installa da un solo script (`.github/scripts/install-go-pmtiles.sh`), uguale per tutti i job, con versione e sha256 fissati. Il download si ritenta anche dopo una serie di 504 di GitHub. La mappa del mondo installa `go-pmtiles` solo quando si rigenera.

### Pulizia degli asset

- `publish-regions.yml` pubblica solo da `refs/heads/main`.
- La pulizia degli asset parte da un elenco scritto su file e cancella per id, dopo le continuazioni.
- La pulizia riprova ogni cancellazione. Se una non riesce, per esempio per un 502 di GitHub, resta solo un avviso e l'asset lo toglie la pulizia della notte dopo. Così un job che ha già pubblicato non fallisce.

### Run manuali e concorrenza

- Un giorno del calendario settimanale senza regioni pubblica solo le regioni in ritardo della quota adattiva (vedi "Limite di 6 ore"). "Tutte le regioni" vale solo per le run manuali senza `regions`.
- Una run manuale con l'input `only` (`addresses`, `transit`, `guides`, `world-map` o `regions`) costruisce solo quel tipo di dati. Gli altri job non partono e il catalogo tiene le loro voci pubblicate.
- Gli shard senza regioni non partono mai.
- Con `guides` o `world-map` può non esserci niente da pubblicare, se guide o mappa non sono cambiate. In quel caso la run finisce in verde con un avviso, senza deploy.
- Il gruppo di concorrenza `pages` tiene una sola run in attesa di pubblicare, e una run nuova annulla quella in attesa. Con tre run vicine la pubblicazione di quella di mezzo si perde. Le sue regioni si recuperano dai frammenti in sospeso di `region-fragments` (vedi "Regioni indipendenti"); guide, mappa del mondo e indici di civici e mezzi pubblici no.
- Una run manuale non si lancia mentre un'altra aspetta la pubblicazione.
- Il gruppo `pages` non tiene insieme `publish` e `deploy` di una run. Se nel frattempo un'altra run ha pubblicato, il `manifest.json` online non è più quello su cui `publish` ha fatto il merge. In quel caso `deploy` si ferma con un errore invece di firmare un catalogo senza le voci dell'altra run, e la run va rilanciata.

### Fonti vaccinali

Il job `vaccinations-check` confronta con un'istantanea nel repository tre fonti: Travel.gc.ca, il PDF saudita per Hajj e Umrah e l'ultimo statement dell'OMS sulla polio. Gira il lunedì e nelle run manuali con `only` uguale a `all`.

Se qualcosa è cambiato, il job lascia un avviso e il resoconto nel riepilogo, senza toccare i dati e senza bloccare la pubblicazione. I TSV si aggiornano a mano, e l'istantanea si rigenera con `vaccinations_drift.py --update`.

## Avvisi nei log della CI

Build e test non devono lasciare avvisi del progetto. Molti task in CI arrivano dalla cache e non ristampano i loro avvisi: per vederli tutti si rilancia il controllo in locale con `--rerun-tasks --warning-mode all`. Restano due avvisi che non dipendono dal codice del progetto:

- "Deprecated Gradle features were used" viene dal plugin di detekt 2.0.0-alpha.6 (`Configuration.setVisible`). Sparisce con una versione di detekt che lo corregge.
- `sun.misc.Unsafe` da protobuf nei test sul dispositivo esce dal processo che AGP avvia per eseguirli, a cui il progetto non può passare opzioni JVM. `JAVA_TOOL_OPTIONS` lo toglierebbe, ma stampa a sua volta un avviso in ogni processo Java.

I messaggi dell'emulatore (libX11, Netsim, Quickboot) vengono dall'emulatore e dall'action che lo avvia.

## Script dei workflow

I passi lunghi dei job stanno in script (`.github/scripts/`, `.github/scripts/publish-regions/`), non nei file YAML. La CI li controlla con shellcheck e actionlint, e i test Python della pipeline e dei workflow li provano. La preparazione comune dei job delle regioni (JDK, Gradle, go-pmtiles, duckdb, osmium) è l'azione `.github/actions/setup-pipeline`.

Gli script girano anche su un PC, Linux o Windows con Git Bash (macOS no). Fuori da GitHub Actions eseguono solo i comandi `gh` che leggono. I comandi che scriverebbero sul repository (upload, cancellazioni, cache, issue, nuove run) li stampano soltanto. Così una prova in locale non tocca i dati pubblicati. Requisiti, esempi e il modo per eseguire davvero le scritture sono nel [README della pipeline dei dati](https://github.com/miracle091/pocket-travel/blob/main/tools/data-pipeline/README.md), paragrafo «Prove in locale».

## Firma del catalogo

I JSON che l'app scarica sono firmati con ECDSA P-256 e SHA-256. Perché e come l'app li verifica è spiegato in [[Privacy e sicurezza|Privacy-e-sicurezza]]. Accanto a ogni file si pubblica `<nome>.sig`. I file e i workflow che li firmano:

| File | Workflow |
|---|---|
| `manifest.json`, `transit.json`, `address-grid.json` | `publish-regions.yml`, dopo la validazione e prima del deploy su GitHub Pages |
| `app-status.json` | `publish-apk.yml` |
| `online-models.json` | `publish-online-models.yml` |
| `exchange-rates.json` | `publish-exchange-rates.yml` |

### Chiave di firma

- Firma lo script `.github/scripts/sign-files.sh`, con `openssl`.
- La chiave privata (PEM) arriva dal secret `MANIFEST_SIGNING_KEY`. Il secret passa solo al passo che firma, in un job a parte che non esegue Gradle né gli script che elaborano i dati. La chiave sta su disco, con permessi 0600, solo per la durata dello script.
- Dopo ogni firma lo script la verifica con la chiave pubblica derivata.
- Nel repository del progetto la chiave pubblica derivata deve coincidere con `OFFICIAL_PUBLIC_KEY` di `SyncConfig.kt`, altrimenti lo script non firma. Con un'altra chiave P-256 le firme sarebbero valide per openssl, ma l'app le rifiuterebbe tutte. In un fork il controllo non c'è, perché il fork firma con la sua chiave.
- Senza il secret il job fallisce: pubblicare file non firmati romperebbe tutti gli utenti appena l'app richiede la firma.
- Anche una chiave che non è P-256 fa fallire il passo, perché l'app non verificherebbe nessuna firma.
- La chiave si genera una volta sola. La chiave pubblica, in DER e base64, è incorporata nell'app (`SyncConfig.MANIFEST_PUBLIC_KEY`). I comandi esatti, compreso il controllo a mano di un file scaricato, sono nel [README della pipeline dei dati](https://github.com/miracle091/pocket-travel/blob/main/tools/data-pipeline/README.md).
- La chiave privata non va mai nel repository: il `.gitignore` esclude `*.pem`, `*.jks`, `*.keystore`, `*.p12` e `keystore.properties`.

### Ora di pubblicazione

Prima della firma ogni JSON riceve l'ora di pubblicazione `publishedAt`, in secondi Unix. Per `manifest.json`, `transit.json`, `app-status.json`, `online-models.json` ed `exchange-rates.json` la scrive `jq` nei workflow; per `address-grid.json` il generatore (`GenerateAddressGrid`). L'app rifiuta un file più vecchio dell'ultimo accettato.

### Ordine di rilascio e cambio di chiave

Una versione dell'app che verifica le firme esce solo dopo una pubblicazione delle regioni con le firme (`publish-regions.yml`, che pubblica `.sig` accanto a ogni JSON). Nell'ordine inverso l'app nuova troverebbe un catalogo senza firme e lo rifiuterebbe. Le app senza la verifica ignorano i file `.sig`.

Cambiare chiave richiede una nuova versione dell'app con la nuova chiave pubblica: le app con la chiave vecchia rifiuterebbero i file firmati con quella nuova.

## `app-status.json` e impronte dei modelli

`app-status.json` dice all'app l'ultima versione, con impronta (`apkSha256`) e dimensione (`apkSizeBytes`) del suo APK. Contiene anche i modelli dell'assistente, con impronta sha256 e dimensione. L'app verifica i download dei modelli con queste impronte; le versioni precedenti alla 0.10.0 non le usano (vedi [[Aggiornamenti e impronte dei modelli|Assistente-IA-modelli-e-addestramento#aggiornamenti-e-impronte]]).

`publish-apk.yml` aggiorna il file in tre modi. Nessuno dei tre chiede un nuovo `versionCode` solo per cambiare un'impronta.

### Al rilascio

Al cambio di `versionCode` la versione viene dal catalogo di `main`. Sha256 e dimensione di `app-release.apk` si calcolano nel job che lo compila (`apk-fingerprint.sh`), non sull'asset della release, che chi ha accesso in scrittura potrebbe sostituire. I file pubblicati fino alla 0.14.0 non hanno questi due campi.

Per ogni modello il job prende l'impronta che coincide con il file su Hugging Face. La prende dal catalogo o dal file online, se la sua firma è valida (`resolve-ai-models.sh` e `resolve_ai_models.py`). Gli script leggono `X-Linked-ETag` e `X-Linked-Size`, le intestazioni con cui Hugging Face dà impronta e dimensione del file, con una richiesta HEAD che non segue il redirect. Se nessuna impronta coincide, il job si ferma prima di compilare: una release che rifiuterebbe i download non esce.

### A mano con `update_models`

Questo modo lo lancia `upload_hf.py --push --update-app-status`, dopo il caricamento di un GGUF con lo stesso nome file. Il job `update-app-status-models`:

- scarica il file online e ne verifica la firma (`verify-app-status.sh`), per non firmare mai un asset manomesso;
- prende l'URL del modello dal catalogo del tag rilasciato;
- controlla che sha256 e dimensione coincidano con Hugging Face;
- cambia solo quelle voci, con un `publishedAt` nuovo.

L'input passa dall'ambiente, non dentro lo script, e ha un formato rigido: id, sha256 di 64 cifre esadecimali, dimensione intera. Lo script dà al run un identificativo nel nome (`request_id`), così segue il proprio run e non un altro lancio manuale. Aggiorna `LlmModelCatalog.kt` solo se il job riesce.

Il job cambia solo i modelli già presenti in `app-status.json`. Per un modello nuovo lo script scrive le impronte soltanto in `LlmModelCatalog.kt`, e `publish-apk.yml` le porta in `app-status.json` al rilascio successivo.

`verify-app-status.sh` legge la chiave pubblica da `OFFICIAL_PUBLIC_KEY` in `SyncConfig.kt` e, se non la trova, lo dice con un errore. `resolve-ai-models.sh` distingue nel log il file non scaricabile dalla firma non valida.

### A mano con `resign_app_status`

Questo modo ricostruisce il file dai sorgenti del tag della versione rilasciata e lo firma. Per le impronte valgono le stesse regole del rilascio. L'impronta dell'APK viene solo dal file online con firma valida e con lo stesso `versionCode`; altrimenti il file non ne ha.

## Limite di 6 ore

GitHub interrompe un job dopo 6 ore, e un job interrotto non consegna niente. Il 28 set 2026 una rigenerazione completa si è fermata dopo 258 regioni su 355, senza pubblicarne nessuna. Per questo `publish-regions.yml` divide il lavoro così:

- Ogni shard non inizia altre regioni dopo 270 minuti: pubblica quelle fatte e rimanda le altre.
- Il job di pubblicazione rilancia da solo le regioni rimandate in una continuazione, al massimo quattro volte di fila.
- Le continuazioni non rifanno guide, mappa del mondo e numeri civici.
- Le continuazioni non tolgono gli asset superati. Pubblicano un catalogo pochi minuti dopo quello della run principale, e la pulizia toglierebbe asset del catalogo di prima ancora in uso dalle app.
- Una sola regione non può durare più di 45 minuti. Il limite è 70 minuti per Germania, Regno Unito, Russia - Siberia e Canada - Nunavut, che con i download da Geofabrik lenti superano i 45. Tra le altre regioni la più lenta misurata, il Tibet alla prima generazione, ha preso 34 minuti.
- Il peso delle regioni per dividerle tra gli shard è il tempo dell'ultima generazione completa. Per le regioni mai misurate si stimano 50 secondi per tile.

La quota adattiva usa il tempo libero degli shard. Finite le regioni del giorno, ogni shard ne prende altre finché la stima di `region-timings.tsv` sta ancora nel tempo, e non le rimanda mai a una continuazione. Prende prima le regioni in ritardo, dalla più vecchia: quelle con i punti di interesse pubblicati da più di `POI_MAX_AGE_DAYS` giorni o mai pubblicati. Poi prende quelle del giorno dopo. Così le giornate con poco lavoro alleggeriscono le successive.

## Regioni indipendenti

Il lavoro fatto non si perde, anche se una regione fallisce o un job muore:

- Dopo ogni regione, il suo pezzo di catalogo (frammento) si salva subito su una release apposita, `region-fragments`, non solo alla fine del job.
- La pubblicazione di qualunque run, anche quella notturna, recupera i frammenti rimasti in sospeso da run annullate o interrotte. Li recupera se sono più recenti di quanto è pubblicato e non più vecchi di 7 giorni.
- Ogni regione si controlla da sola: un frammento non valido si scarta con un avviso, e le altre regioni si pubblicano.
- Le regioni fallite, con il motivo (tempo scaduto, upload, errore), si riprovano una volta nella prima continuazione.
- Il riepilogo della run dice l'esito di ogni frammento: pubblicato, recuperato, scartato, superato.

Il meccanismo è stato verificato il 1° ott 2026. Una run notturna annullata a metà aveva lasciato 38 frammenti, e tutte le 38 regioni sono entrate nel catalogo con la run successiva, che poi ha svuotato `region-fragments`. Lo stesso giorno una continuazione è partita con la sola regione fallita da riprovare, e un'altra con 33 regioni (28 rimandate per il tempo più quelle fallite), pubblicate tutte.

## Tempi della generazione delle regioni

### Punti di interesse dagli estratti Geofabrik

I punti di interesse arrivano dagli estratti giornalieri di Geofabrik: gli stessi dati OpenStreetMap, filtrati con osmium in pochi secondi. Le richieste ai server Overpass pubblici, con molti tentativi e attese, occupavano quasi tre quarti del tempo di una generazione completa. Overpass resta il ripiego quando gli estratti non si possono usare.

### Scelta degli estratti

- Degli estratti Geofabrik si prendono solo le "foglie" che toccano il confine della regione, non solo il suo rettangolo. Per il Nunavut sono 9 su 14, senza Alberta e British Columbia.
- Si scartano gli estratti che ne contengono altri. Senza questa regola il Yukon scaricherebbe tutti gli Stati Uniti e supererebbe il tempo della regione.
- Un estratto che gli altri coprono per meno del 15% conta come una foglia, tranne quelli di primo livello (i continenti). È il caso del distretto Nord-Ovest della Russia, che contiene solo l'estratto di Kaliningrad. Non contano le sue parti separate che questo estratto copre per almeno il 95%, quindi la regione di Kaliningrad usa solo il proprio estratto.
- Un estratto composto può avere il confine in comune con la foglia (`us` e `us-pacific` con `us/alaska`), quindi un punto sul bordo conta come dentro.
- Si scaricano 3 estratti alla volta.
- Ogni regione prende solo gli estratti della propria nazione: il codice ISO dell'indice Geofabrik, anche da `iso3166-2` o dal genitore. Il rettangolo vale solo se nessun codice corrisponde. Il rettangolo della Norvegia comprende Svezia e Finlandia, quello dell'Arabia Saudita Egitto, Iran e Iraq.
- Con gli estratti della sola nazione la Norvegia scarica 1,3 GB invece di 3,7, l'Arabia Saudita 242 MB invece di 1,1 GB, l'Italia 2,1 GB invece di 5,8.
- I punti di interesse dei paesi confinanti dentro il rettangolo restano nelle loro regioni.

### Nazioni senza un estratto proprio

Alcune nazioni non hanno un estratto proprio, e la loro terra non sta in nessuna foglia che tocca il rettangolo. Per loro l'estratto è indicato in `geofabrik_pois.py` (`ESTRATTI_DELLE_NAZIONI`):

- Isole Vergini Britanniche e Trinidad e Tobago prendono `central-america`. Gli estratti delle Isole Vergini Americane e del Venezuela non le contengono, e dopo il taglio sul confine resterebbe un solo punto di interesse.
- San Marino sta tra i poligoni di `centro` e `nord-est` senza esserne coperto, e solo `italy` (2,1 GB) lo contiene: a 0,4 MB/s il download supera i 45 minuti concessi a ogni regione. Prende l'estratto giornaliero di openstreetmap.fr (`extracts/europe/san_marino`, 1,6 MB).
- Saint-Pierre e Miquelon sta solo in `canada` (6,5 GB), e la foglia `newfoundland-and-labrador` ne ha un solo oggetto. Prende l'estratto giornaliero di openstreetmap.fr (`extracts/north-america/saint_pierre_et_miquelon`, 1,5 MB, gli stessi dati OpenStreetMap), indicato in tabella con l'URL completo. Se quel download non riesce, la regione ripiega su Overpass come per gli estratti Geofabrik.

### File mancanti e poligoni vuoti

- Se un estratto `-latest` risponde 404 o con un redirect in loop, si usa il file datato del giorno. Vale anche per le aree di primo livello (in `asia/` e nella radice), i cui file datati si leggono dalla pagina dell'estratto. Così Arabia Saudita e Isole Marshall non ripiegano su Overpass.
- Un estratto con il poligono vuoto nell'indice (succede, per esempio, al Giappone) prende il poligono del suo file `.geojson`, accanto al pbf. Il `.geojson` contiene la sola geometria, piena anche dove il `.poly` è vuoto, come per Kyushu.
- Se il `.geojson` è vuoto, l'estratto prende il poligono del `.poly`. Se sono vuoti tutti e due, prende quello dell'antenato più vicino. Senza un poligono la regione ripiegherebbe su Overpass, che con più shard insieme risponde 429.
- Il poligono dell'antenato è più grande del vero: al massimo fa scaricare un estratto in più, mai mancare punti.
- Un file vuoto non resta in cache. Geofabrik risponde senza contenuto mentre rigenera i poligoni.

### Errori di Geofabrik e ripiego su Overpass

Un errore temporaneo di Geofabrik si riprova per circa 4 minuti, con attese di 15, 30, 60 e 120 secondi, prima di passare a Overpass. Se Geofabrik non risponde nemmeno così, per mezz'ora le regioni successive dello stesso job non lo provano e passano subito a Overpass. Il segnale è un file `fuori-uso-<host>` nella cartella degli estratti, fuori dalle cache. Così, con Geofabrik giù per ore, i 4 minuti di attesa li perde una regione ogni mezz'ora, non ogni regione.

Quando gli estratti non si possono usare, la regione lo segnala tra gli avvisi della run. Overpass fa allora due giri sui mirror invece di uno, con attese fino a 2 minuti.

### Cache degli estratti

- Nel job `build` gli estratti ridotti ai punti di interesse e l'indice stanno in una cache di GitHub Actions che vale un giorno. Continuazioni e nuovi tentativi dello stesso giorno li riusano, anche tra shard.
- I confini di Nominatim e i poligoni degli estratti stanno in una cache che vale una settimana.
- Le cache si salvano anche se il job fallisce, solo se la run ha aggiunto file, e mai oltre 1,5 GB di estratti per shard.
- Gli estratti del giorno li toglie l'ultima run della catena, quella che non lancia una continuazione. Così non occupano circa 1,5 GB di cache fino al giorno dopo.

### Taglio sul confine della nazione

I punti di interesse si tagliano sul confine OpenStreetMap della nazione. `country_border.py` lo chiede a Nominatim, una volta per nazione e per job. Il taglio usa `osmium extract -p` sugli estratti e l'area della relazione nella query Overpass.

Il rettangolo da solo comprende i paesi vicini. La misura dell'11 ott 2026 sui pacchetti pubblicati dava il 2,8% dei punti in un'altra nazione: la metà a San Marino, il 47% in Ungheria, il 67% in Oman.

- Vale solo la relazione con lo stesso codice ISO 3166-1: per `pr` Nominatim restituisce il Perù.
- I confini marittimi si scartano e vale il territorio. Per "New Caledonia" Nominatim restituisce prima la zona economica esclusiva, con lo stesso codice NC, da cui osmium non estrae nessun punto di interesse.
- I risultati in cache si rivalutano a ogni run.
- I territori che per Nominatim non sono nazioni (Riunione, Porto Rico, Hong Kong) si cercano per nome, con il titolo Wikivoyage della regione. Restano sul rettangolo solo Canarie, Bonaire e Sint Eustatius.

### Taglio sul confine della suddivisione

Le regioni di una nazione divisa si tagliano sul confine della propria suddivisione. Il gruppo sta in `regions.sh`: stati USA, province di Canada e Cina, regioni della Francia. Senza questo taglio cade fuori dalla regione il 31% dei punti, in parte all'estero (Virginia Occidentale: 73%).

- La suddivisione si cerca per nome, con il codice ISO 3166-2 della nazione.
- La suddivisione vale solo se il suo rettangolo copre almeno il 70% di quello della regione, perché il nome da solo sbaglia: per "Hubei" Nominatim restituisce anche Hebei, che non lo copre affatto.
- Il rettangolo passa a `country_border.py` come `--bbox=…`, con l'uguale. Staccato, un rettangolo che comincia con una longitudine negativa sembra ad argparse un'altra opzione.
- Non si usa l'intersezione su unione: in OpenStreetMap il rettangolo di Hawaii, Alaska, Shanghai e Tianjin comprende isole lontane o mare.
- Senza una suddivisione valida, come per le regioni economiche della Russia, vale il confine della nazione.

### Confine nel catalogo

- Il catalogo registra la relazione usata (`poi.borderRelation`). Quando cambia, i punti di interesse si rigenerano subito, e il controllo del numero di punti non confronta pacchetti tagliati in modo diverso.
- La voce `poi` del catalogo ha `border: true`. Il controllo "almeno metà dei punti pubblicati" confronta solo pacchetti tagliati allo stesso modo.
- Se il confine non si trova per una regione già tagliata, la regione fallisce invece di ripubblicare i punti dei paesi vicini.
- I punti di interesse pubblicati senza taglio si rigenerano alla prima run, anche se hanno meno di 6 giorni.

### Punti di interesse presi come aree

Alcuni punti di interesse si prendono anche come aree, non solo come punti: stazioni, autostazioni, terminal dei traghetti, parcheggi, porti turistici, musei, gallerie, attrazioni, castelli, monumenti, rovine, siti archeologici, forti e porte di città con un nome. Come soli punti mancherebbero la Tour Eiffel (un edificio) e il Louvre (un complesso): nel centro di Parigi le aree aggiungono 85 posti.

### Lavoro riusato

- Regioni vicine dello stesso gruppo riusano gli estratti già filtrati e le parti già scaricate dei segmenti della rete stradale.
- I dump di Wikivoyage stanno nella cache di GitHub Actions per tutto il mese. A inizio mese, finché il dump nuovo non è finito, si usa quello datato precedente.
- La mappa d'insieme di una regione riparte dallo zoom già pubblicato, invece di rifare ogni volta le estrazioni troppo grandi.

## Parti che non fermano una regione

### Mappa d'insieme

Prima di scaricare, la dimensione a ogni zoom si stima dall'indice della build (`pmtiles extract --dry-run`, pochi secondi). Gli zoom chiaramente sopra il tetto di 10 MB non si scaricano: senza la stima la Norvegia scaricherebbe 112 e 43 MB per poi scartarli.

Ogni estrazione ha un limite di 3 minuti e due tentativi. Se build.protomaps.com non risponde, la regione esce con la mappa d'insieme già pubblicata, o senza. Così non perde punti di interesse e rete stradale già costruiti.

### Punti di interesse

- Overpass si usa solo quando gli estratti Geofabrik non ci sono. Se alcune sue richieste falliscono e la regione ha già punti di interesse pubblicati, la regione fallisce e restano quelli pubblicati, invece di un elenco parziale.
- Lo stesso vale per le guide, quando quelle pubblicate non si riescono a leggere.
- Un `poi.db` vuoto o con meno della metà dei punti pubblicati fa fallire la regione, e resta il pacchetto pubblicato. Il numero pubblicato è il campo `poi.count` del catalogo; per le voci più vecchie si contano i punti sul file pubblicato.
- Il campo `poi.extracts` del catalogo elenca gli estratti usati. Se uno di quelli pubblicati non viene più scelto, la run lo segnala con un avviso e nel riepilogo, e la pubblicazione continua. Va controllato se altri estratti coprono la stessa zona. Le voci senza il campo non danno avvisi; con Overpass resta l'elenco pubblicato.

### Numeri civici

- Una cella che nell'indice pubblicato è già divisa in celle più piccole passa subito a quelle, senza essere ricostruita a ogni giro.
- Se una fonte (OpenStreetMap o Overture) fallisce su una cella già pubblicata, la cella resta com'era invece di uscire con i dati di una fonte sola.
- Le celle stanno su 24 release, da `address-cells-0` a `address-cells-23`, scelte con un hash dell'id (`ADDRESS_CELL_RELEASES`). Con le celle ci sono anche gli indici di ricerca degli indirizzi (vedi [[Dati e pacchetti|Dati-e-pacchetti]]).

### Rete stradale

Una tile di BRouter che nel rettangolo della regione non ha strade (mare, costa al bordo) si salta, invece di far fallire la regione.

### Ambasciate da Wikidata

Se l'endpoint di Wikidata non risponde entro 15 minuti, o il risultato è sotto le 6000 righe, le guide ricopiano la tabella già pubblicata, o escono senza con un avviso. Le guide non falliscono mai per questo.

### Popolazione e coordinate delle città

`city_population.py` chiede a Wikidata le due proprietà con un solo giro di richieste.

- I tre shard arrivano al passo delle città quasi insieme, e Wikimedia risponde 429 alle raffiche. Ogni richiesta rispetta il `Retry-After` della risposta.
- Senza `Retry-After` la richiesta aspetta 10, 20, 40, 80 e 160 secondi, più fino a 5 secondi a caso, perché gli shard non riprovino nello stesso istante. Si riprova anche su una risposta troncata, e l'attesa tra due tentativi non supera il tempo rimasto alla scadenza della richiesta.
- Con `CITY_FACTS_CACHE` i dati di ogni città, anche "nessun dato", valgono 60 giorni: si chiedono solo le città nuove o scadute.
- Il workflow conserva il file con `actions/cache`. Ogni shard riparte dalla sua copia più recente, o da quella di un altro shard se manca. Poi salva la sua copia e toglie le sue più vecchie.
- Se Wikidata non risponde, le città restano con i dati della cache o del file, senza far fallire la regione.

### Fama e patrimonio dei punti di interesse

`poi_wikidata.py` chiede a Wikidata, per i punti di interesse con il tag `wikidata`, i sitelinks e la tutela (UNESCO o altra). Usa gli stessi tentativi di `city_population.py`.

- Lo script toglie i tag che indicano una persona o un centro abitato, per esempio l'ufficio postale con l'elemento del suo comune.
- Toglie anche i tag che indicano un luogo a più di 20 km. Per parchi nazionali, riserve naturali e catene montuose il limite è 150 km: il punto di Wikidata di Fuji-Hakone-Izu è a 88 km da quello di OpenStreetMap.
- La cache `POI_WIKIDATA_CACHE` è un file accanto a quello di `CITY_FACTS_CACHE`, nella cartella `city-facts/` conservata dal workflow, e vale 60 giorni.
- Ogni regione si ferma dopo 10 minuti e completa gli elementi rimasti nelle run successive.
- Senza risposta i punti di interesse restano senza le due colonne.

Il patrimonio UNESCO viene anche dal tag `ref:whc` di OpenStreetMap, sul punto di interesse stesso o sul perimetro del sito. `geofabrik_pois.py` copia il tag del perimetro sui punti di interesse tutelati o culturali con il punto dentro, come il Louvre nel sito «Paris, rives de la Seine».

- Opere d'arte, targhe ed edicole ricevono il tag solo con un nome. Giardini, torri e ponti solo con il tag `wikidata`.
- Non ricevono mai il tag i punti senza nome né `wikidata`, le Stolpersteine, le targhe commemorative, le pietre di confine e le miliari.
- Contano anche i punti a meno di 10 m dal bordo (le porte sulle mura), le relazioni membro di un sito (Amburgo) e le aree protette con `heritage=1` e il numero del sito in `ref` (Bath).
- Non contano le regioni (le Dolomiti) e le zone tampone.
- Nel ripiego su Overpass i perimetri arrivano da una query a parte.

## Mezzi pubblici

Un job a parte pubblica gli orari delle reti di `tools/data-pipeline/transit-feeds.tsv`: circa 160 reti, solo con una licenza aperta confermata da un testo dell'ente o del suo portale. La guida della regione dichiara le reti escluse per la licenza. Le reti escluse a mano (licenza, o orari senza una fonte da ricontrollare) stanno in `tools/data-pipeline/transit-missing.tsv`.

Come l'app usa gli orari, il tempo reale e i viaggi è descritto in [[Mezzi pubblici|Mezzi-pubblici]].

### Download e conversione

- Il job scarica il feed GTFS dalla copia del Mobility Database. Dove la copia manca o è ferma, lo scarica dal sito o dal portale dell'ente.
- Converte il feed in un piccolo database con 90 giorni di orari (`transit.db`, compresso con xz) e scrive l'indice `transit.json` accanto al catalogo.
- Una rete si ricostruisce solo se il feed è cambiato o dopo 7 giorni. Se la ricostruzione fallisce, resta la rete pubblicata.
- Per le reti con `url_rt` (il feed GTFS-RT dell'ente, con i ritardi in tempo reale) `build-transit.sh` conserva i `trip_id` e gli `stop_id` del GTFS (`--gtfs-ids` di `GenerateTransit`). Misura anche il peso di un download del feed (`realtimeSizeBytes`).

### Limiti dei download

- Ogni download di un feed si ferma se resta sotto 10 KB/s per 5 minuti.
- Nessun download va oltre il tempo del job meno 20 minuti, lasciati alla conversione delle ultime reti e alla pubblicazione.
- Un download ha 30 secondi per connettersi. Un host che non risponde a nessun tentativo non si riprova per le altre reti dello stesso job, che tengono la voce pubblicata. Vale anche per un convertitore `script:`, come quello del portale dell'IBB di Istanbul. Senza questo limite le cinque reti liguri su un server irraggiungibile allungherebbero il job di oltre un'ora.
- Un feed scaricato che non è uno zip si segnala con l'inizio della risposta, invece dell'errore di Java "zip END header not found". BODS, per esempio, risponde 200 con `{"errors":["Invalid region name"]}` a un'area che non esiste più, come `national_coach`. Le corriere britanniche sono nei feed delle aree che attraversano.

### Indirizzi dei feed particolari

Tre forme dell'indirizzo del feed coprono i casi particolari:

- `{ultimo}` prende il file più recente dall'indice del portale, per gli enti che cambiano indirizzo a ogni versione (colonna `cerca_ultimo`).
- `#percorso` apre uno zip dentro lo zip scaricato, come per Melbourne, che ha un feed per tipo di mezzo.
- `script:` compone il feed con un convertitore. Per Istanbul `iett_gtfs.py` ricompone i CSV del portale dell'IBB, ne corregge separatore, codifica e coordinate e stima per distanza gli orari fra i punti di controllo.

### Linee escluse

- Non entrano le linee che l'ente segna nel feed come scuolabus, servizio a chiamata o taxi (`route_type` 712, 715 e 1500-1599).
- Negli aggregati regionali francesi (Oùra, Korrigo, Fluo Grand Est) non entrano le linee che un'altra rete della lista pubblica già, come i TER di SNCF (colonna `agenzie_escluse`).
- In alcune reti le linee scolastiche e a chiamata hanno il tipo di un autobus normale e si riconoscono solo dal nome breve: Marsiglia, Bastia, Abbeville, le corriere lecar delle Bocche del Rodano, Transp'Or. Le toglie un'espressione regolare per rete (colonna `linee_escluse`).
- Se l'espressione non trova più nessuna linea, il job lascia un warning, perché vuol dire che il feed ha cambiato i nomi.

### Coordinate scambiate

Una fermata con latitudine e longitudine scambiate (una a Bastia, tre a Berck) si corregge quando, scambiandole di nuovo, cade entro un grado dalle altre. Senza la correzione il rettangolo della rete arriverebbe fino all'Africa, e l'app proporrebbe la rete come vicina in mezza Francia.

### Orari scaduti

- Una rete con gli orari scaduti, cioè senza corse nei prossimi 90 giorni, non si pubblica.
- La data di fine conta solo i servizi del calendario con almeno una corsa con orari. Alcuni enti, come Corsica Ferries, pubblicano il calendario fino a fine anno e gli orari solo per la stagione in corso.
- Il job mette da solo la rete scaduta tra le reti "Non incluse" di `transit.json`, con il motivo, e lascia un warning nella run.
- Quando l'ente pubblica orari validi la rete torna pubblicata, con un altro warning.
- Finché resta scaduta, la rete non dà altri warning e resta nel riepilogo "Orari scaduti".
- Se il file scaricato è lo stesso della volta prima (stesso sha256, `sourceSha256` nella voce delle "Non incluse"), la rete non si riconverte.

### Validazione delle reti

- La validazione rifiuta una rete con la pagina della licenza fuori da https, perché l'app scarterebbe l'intero indice.
- Rifiuta anche un `realtimeUrl` che non sia https con host e senza credenziali, o una rete con `realtimeUrl` senza gli id GTFS (`gtfsIds`).

### Svezia

La Svezia è una rete sola, la nazionale GTFS Sverige 2 di Trafiklab: CC0, tutti i 72 operatori, 48.965 fermate, 4,6 MB compressa. Le sei reti regionali disponibili coprono solo Stoccolma, Göteborg, Malmö e tre operatori nazionali. GTFS Sweden 3 (694 MB) non copre ancora tutto il paese.

## Fonti Overture dei numeri civici

A ogni nuovo rilascio di Overture la pipeline confronta tutte le fonti del rilascio con l'elenco di quelle riviste. Le fonti nuove o con la licenza cambiata resterebbero fuori in silenzio: per queste la pipeline apre una issue con etichetta `overture-licenze` e la tabella delle fonti da rivedere. Il controllo non blocca la pubblicazione.

Dopo un cambio dell'elenco si possono rigenerare subito le celle toccate con l'input `address_cells`, invece di aspettare il loro turno di 30 giorni.

## Traduzione delle guide

Il passo aggiunge alle guide italiane i consigli di viaggio del Governo del Canada tradotti e le sezioni di Wikivoyage tradotte dall'inglese (vedi [[Traduzione|Traduzione#traduzione-delle-guide-nella-pipeline]]). È acceso: gira con la variabile del repository `TRANSLATE_GUIDES` uguale a `true`.

- Le traduzioni si fanno sul PC e stanno nell'asset `guide-translations.en-it.jsonl.xz` della release `guide-translations`.
- Il job scarica l'asset e lo applica alle sezioni di travel.gc.ca che la passata inglese pubblica (`GUIDES_FINAL_COPY`), quindi dopo le guide inglesi. La passata inglese non traduce nulla.
- Il passo non è mai bloccante: se l'asset non si scarica, il passo fallisce con il motivo nel riepilogo. Le guide italiane tengono i consigli tradotti già pubblicati, e al posto delle sezioni di Wikivoyage tradotte tornano le sezioni italiane.
- I paragrafi senza traduzione vanno nell'artifact `guide-translations-missing`. Sono i paragrafi inglesi nuovi o cambiati dopo l'ultimo giro sul PC, e le traduzioni scartate dal controllo dei numeri, che vanno rilette a mano.
- Una categoria con un paragrafo senza traduzione non usa la traduzione nuova finché il paragrafo non si traduce sul PC e l'asset non si ricarica: restano i consigli tradotti già pubblicati (la prima volta la categoria resta fuori), o la sezione italiana di Wikivoyage.

Modello, controlli e gestione dei paragrafi nuovi sono in [[Traduzione|Traduzione#asset-guide-translations]]. Il passo prepara MarianMT anche per le città, ma oggi non traduce nulla (vedi [[Città|Traduzione#città]]).

## Versioni

Il progetto segue [Semantic Versioning](https://semver.org/lang/it/) e tiene il `CHANGELOG.md` nel formato [Keep a Changelog](https://keepachangelog.com/it/1.1.0/). Ogni modifica visibile va nella sezione "Non rilasciato", perché al rilascio la sezione della versione diventa le note della release. `publish-apk.yml` e `sync-release-notes.sh` trovano l'intestazione `## [X.Y.Z]` con o senza data. I passi del rilascio sono nella [guida per sviluppatori](https://github.com/miracle091/pocket-travel/blob/main/docs/GUIDA.md), sezione «Rilasciare una versione».

### Pagina delle licenze

Le licenze di software, modelli e dati stanno su GitHub Pages, non nel repository. Un file nel repository richiederebbe un commit automatico su `main` a ogni pubblicazione, che nessun workflow fa. Come le mostra la schermata Licenze dell'app è spiegato in [[Architettura dell'app|Architettura]].

- Il job `publish` di `publish-regions.yml` genera `licenses.html` e `licenses-en.html` con `licenses_page.py`, dagli `address-grid.json` e `transit.json` appena copiati nel sito. Così le fonti dei numeri civici e le reti dei mezzi pubblici sono sempre quelle pubblicate.
- Software e modelli sono tabelle nello script.
- I dati vengono dalle definizioni della schermata Licenze dell'app (`app/aboutlibraries`): nome, sito e licenza delle voci `data`, una riga per nome. L'uso nell'app è scritto in `DATA_USE`.
- Una fonte senza uso in `DATA_USE`, o un nome in più, fa fallire `test_licenses_page.py`.
- Se lo script fallisce, la pubblicazione continua con un avviso.

### README e ultima release

Il README non si aggiorna a ogni rilascio. I collegamenti per scaricare l'app puntano a `releases/latest`, che GitHub fa coincidere con l'ultima release `vX.Y.Z` perché le release di dati nascono con `--latest=false`.

Il badge della versione legge il tag `v*` più alto in ordine semver (`github/v/tag` di shields.io con `filter=v*&sort=semver`). Il badge `github/v/release` con `filter` non si usa: legge l'elenco delle release, dove i circa 100 tag delle release di dati non sono numeri di versione, e mostra "invalid".

Per lo stesso motivo il README chiede di attivare «Verifica l'etichetta 'Latest'» in Obtainium. Senza l'opzione Obtainium sceglie la release più recente con un APK tra le ultime 100, e con abbastanza release di dati la release dell'app può uscire da quella finestra.

## Modelli dell'assistente

I modelli si pubblicano a mano con `tools/data-pipeline/scripts/upload_hf.py`, mai dalla pipeline automatica. Il repository su Hugging Face nasce privato e diventa pubblico solo con un'opzione esplicita. Lo script rifiuta di pubblicare pesi addestrati su testi con licenza non verificata.
