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

## Versioni

[Semantic Versioning](https://semver.org/lang/it/). Ogni modifica visibile va nel `CHANGELOG.md`, nella sezione "Non rilasciato"; al rilascio la sezione prende il numero di versione e diventa le note della release.

## Modelli dell'assistente

Si pubblicano a mano con `tools/data-pipeline/scripts/upload_hf.py`, mai dalla pipeline automatica: il repository nasce privato e diventa pubblico solo con un'opzione esplicita, e lo script rifiuta di pubblicare pesi addestrati su testi con licenza non verificata.
