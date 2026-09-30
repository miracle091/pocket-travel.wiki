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

## Regioni indipendenti

Il lavoro fatto non si perde, anche se una regione fallisce o un job muore:

- dopo ogni regione, il suo pezzo di catalogo (frammento) si salva subito su una release apposita (`region-fragments`), non solo alla fine del job;
- la pubblicazione di **qualunque** esecuzione, anche quella notturna, recupera i frammenti rimasti in sospeso da esecuzioni annullate o interrotte, se sono più recenti di quanto è pubblicato e non più vecchi di 7 giorni;
- ogni regione si controlla da sola: un frammento non valido si scarta con un avviso e le altre regioni si pubblicano;
- le regioni fallite (con il motivo: tempo scaduto, upload, errore) si riprovano una volta nella prima continuazione;
- il riepilogo dell'esecuzione dice l'esito di ogni frammento (pubblicato, recuperato, scartato, superato).

## Mezzi pubblici

Un job a parte pubblica gli orari delle reti di `tools/data-pipeline/transit-feeds.tsv` (solo reti con una licenza aperta confermata dal catalogo dell'ente): scarica la copia del feed GTFS dal Mobility Database, la converte in un piccolo database con 90 giorni di orari (`transit.db`, compresso con xz) e scrive l'indice `transit.json` accanto al catalogo. Una rete si ricostruisce solo se il feed è cambiato o dopo 7 giorni; se fallisce, resta quella pubblicata.

## Tempi

Quasi tre quarti del tempo di una generazione completa erano le richieste dei punti di interesse ai server Overpass pubblici (molti tentativi e attese). Ora i punti di interesse arrivano dagli estratti giornalieri di Geofabrik (gli stessi dati OpenStreetMap, filtrati con osmium in pochi secondi), e Overpass resta il ripiego se qualcosa va storto. Degli estratti Geofabrik si prendono solo le "foglie" che toccano il riquadro, scartando quelli che ne contengono altri: un estratto composto può avere il confine in comune con la foglia (`us` e `us-pacific` con `us/alaska`), quindi un punto sul bordo conta come dentro. Prima il Yukon scaricava tutti gli Stati Uniti e superava il tempo della regione. Tra i punti di interesse presi anche come aree (non solo come punti) ci sono stazioni, autostazioni, terminal dei traghetti, parcheggi e, dal 30 settembre 2026, i porti turistici. Regioni vicine dello stesso gruppo riusano gli estratti già filtrati e le parti già scaricate dei segmenti di percorso. Alcune cose si fanno una volta sola: i dump di Wikivoyage stanno nella cache di GitHub Actions per tutto il mese, e l'anteprima di una regione riparte dallo zoom già pubblicato invece di rifare ogni volta le estrazioni troppo grandi.

## Fonti Overture dei civici

A ogni nuovo rilascio di Overture la pipeline confronta tutte le fonti del rilascio con l'elenco di quelle riviste. Se ce ne sono di nuove o con la licenza cambiata (che resterebbero fuori in silenzio) apre una issue con etichetta `overture-licenze` e la tabella delle fonti da rivedere. Non blocca la pubblicazione. Dopo un cambio dell'elenco si possono rigenerare subito le celle toccate, invece di aspettare il loro turno di 30 giorni (input `address_cells`).

## Versioni

[Semantic Versioning](https://semver.org/lang/it/). Ogni modifica visibile va nel `CHANGELOG.md`, nella sezione "Non rilasciato"; al rilascio la sezione prende il numero di versione e diventa le note della release.

## Modelli dell'assistente

Si pubblicano a mano con `tools/data-pipeline/scripts/upload_hf.py`, mai dalla pipeline automatica: il repository nasce privato e diventa pubblico solo con un'opzione esplicita, e lo script rifiuta di pubblicare pesi addestrati su testi con licenza non verificata.

## Parti che non fermano una regione

- **Anteprima**: tre tentativi di estrazione da build.protomaps.com; se non risponde la regione esce con l'anteprima già pubblicata (o senza), invece di perdere punti di interesse e percorsi già costruiti.
- **Punti di interesse**: se alcune richieste a Overpass (usato solo quando gli estratti Geofabrik non ci sono) falliscono e la regione ha già punti di interesse pubblicati, la regione fallisce e restano quelli pubblicati, invece di sostituirli con un elenco parziale. Lo stesso per le guide quando quelle pubblicate non si riescono a leggere.
- **Numeri civici**: una cella che nell'indice pubblicato è già divisa in celle più piccole passa subito a quelle, senza essere ricostruita a ogni giro.
