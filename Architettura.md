# Architettura dell'app

## Moduli

L'app è divisa in moduli Gradle con una regola semplice: **ogni `feature` dipende solo dai moduli `core`, mai da un'altra `feature`**. Così una schermata non può rompere le altre, e ogni parte si compila e si prova da sola.

| Modulo | Cosa fa |
|---|---|
| `app` | navigazione, schermate principali (elenco regioni, impostazioni, onboarding) |
| `core:data` | database Room, file dei pacchetti sul disco, cifratura |
| `core:sync` | catalogo, download e installazione dei pacchetti (WorkManager) |
| `core:poi` | categorie dei punti di interesse (Kotlin puro, usato anche dalla pipeline) |
| `core:content` | lettura dei testi di Wikivoyage (usato dalla pipeline) |
| `core:ui` | tema Material 3, icone, componenti comuni |
| `feature:guide`, `feature:map`, `feature:ai`, `feature:vault`, `feature:sources` | le singole funzioni |

`core:poi` e `core:content` sono Kotlin puro apposta: la stessa logica serve sia all'app sia alla pipeline che prepara i dati, e non deve divergere.

## Librerie principali

- **Jetpack Compose + Material 3** per l'interfaccia, con layout adattivo per telefono e tablet.
- **Hilt** per collegare le parti senza passarsi gli oggetti a mano.
- **Room** (SQLite) per regioni installate, guide con ricerca full-text (FTS4) e punti di interesse.
- **WorkManager** per download e aggiornamenti: sopravvivono alla chiusura dell'app e ai riavvii, e possono aspettare il Wi-Fi.
- **MapLibre** per la mappa, **BRouter** per i percorsi, **llama.cpp** per l'assistente: i sorgenti di BRouter e llama.cpp sono copiati in `third-party/`, per avere build riproducibili.

## Database

Un solo database, `region.db`. Le guide di tutto il mondo sono una tabella con indice full-text; i punti di interesse sono per regione. Ogni cambio di schema ha la sua migrazione, verificata da test sul dispositivo (niente "cancella e ricrea": si perderebbero i dati scaricati).

## Alternative scartate

- **Un modulo unico**: più semplice all'inizio, ma ogni modifica ricompilava tutto e le dipendenze si intrecciavano.
- **Room per la mappa**: le tile stanno meglio in un file PMTiles, letto direttamente da MapLibre.
