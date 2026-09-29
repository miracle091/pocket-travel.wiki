# Pubblicazione

Tre workflow di GitHub Actions:

| Workflow | Quando | Cosa fa |
|---|---|---|
| `android-ci.yml` | a ogni push | compila, lint, test dell'app e della pipeline, controlli sul calendario delle regioni |
| `publish-apk.yml` | a ogni nuova versione su `main` | firma l'APK, crea la release `vX.Y.Z` con le note dal CHANGELOG, aggiorna `app-status.json` (così l'app sa che c'è un aggiornamento) |
| `publish-regions.yml` | ogni notte | rigenera un settimo delle regioni e un trentesimo delle celle dei civici, le guide in italiano e in inglese e, per ogni regione, le città nelle due lingue; unisce il catalogo, lo valida e lo pubblica su GitHub Pages |

## Controlli prima di pubblicare i dati

- Il catalogo viene **validato** (indirizzi consentiti, sha256, zoom, riquadri).
- Se il nuovo catalogo **perde regioni** rispetto al precedente, la pubblicazione si ferma: è quasi sempre un errore, non una scelta.
- Se i dati richiedono una **versione dell'app non ancora rilasciata**, la pubblicazione si ferma.
- Se il job delle celle dei civici fallisce, resta pubblicato l'indice delle celle della notte prima.
- Se la parte inglese di guide o città fallisce, quella italiana si pubblica comunque e resta la versione inglese della notte prima.
- Ogni job ha **solo i permessi che gli servono**.

## Limite di 6 ore

GitHub interrompe un job dopo 6 ore, e un job interrotto non consegna niente: il 28 settembre 2026 una rigenerazione completa si è fermata dopo 258 regioni su 355, senza pubblicarne nessuna. Per questo:

- ogni gruppo di regioni (shard) non ne inizia altre dopo 290 minuti: pubblica quelle fatte e **rimanda** le altre;
- il job di pubblicazione **rilancia da solo** le regioni rimandate in una nuova esecuzione, al massimo quattro volte di fila (le guide, la mappa del mondo e i civici non si rifanno nelle continuazioni);
- una sola regione non può durare più di 45 minuti (la più lenta misurata, il Tibet alla prima generazione, ne ha presi 34);
- il peso delle regioni per dividerle tra gli shard è il tempo dell'ultima generazione completa; per quelle mai misurate si stimano 50 secondi per tile.

## Fonti Overture dei civici

A ogni nuovo rilascio di Overture la pipeline confronta tutte le fonti del rilascio con l'elenco di quelle riviste. Se ce ne sono di nuove o con la licenza cambiata (che resterebbero fuori in silenzio) apre una issue con etichetta `overture-licenze` e la tabella delle fonti da rivedere. Non blocca la pubblicazione. Dopo un cambio dell'elenco si possono rigenerare subito le celle toccate, invece di aspettare il loro turno di 30 giorni (input `address_cells`).

## Versioni

[Semantic Versioning](https://semver.org/lang/it/). Ogni modifica visibile va nel `CHANGELOG.md`, nella sezione "Non rilasciato"; al rilascio la sezione prende il numero di versione e diventa le note della release.

## Modelli dell'assistente

Si pubblicano a mano con `tools/data-pipeline/scripts/upload_hf.py`, mai dalla pipeline automatica: il repository nasce privato e diventa pubblico solo con un'opzione esplicita, e lo script rifiuta di pubblicare pesi addestrati su testi con licenza non verificata.
