# Pocket Travel – scelte tecniche

Questa wiki spiega **perché** Pocket Travel è fatta così: le scelte tecniche, le alternative scartate e i limiti noti. Per **come** si usa il codice (compilare, provare, pubblicare) c'è la [guida per sviluppatori](https://github.com/miracle091/pocket-travel/blob/main/docs/GUIDA.md).

## L'idea di fondo

Un'app di viaggio che funziona **senza connessione** e **senza un server del progetto**: tutto quello che serve si scarica prima, da file statici pubblicati su GitHub, e poi vive sul dispositivo. Da questa idea discendono quasi tutte le scelte descritte qui.

## Pagine

- [[Architettura dell'app|Architettura]] – moduli, librerie, database e migrazioni, primo avvio, come sono collegati.
- [[Dati e pacchetti|Dati-e-pacchetti]] – da dove vengono guide, mappe, punti di interesse e numeri civici, e come arrivano sul dispositivo.
- [[Mappa|Mappa]] – mappa offline, mappa d'insieme, mappa del mondo online, Navigatore e navigazione passo passo.
- [[Assistente IA|Assistente-IA]] – modelli sul dispositivo, configurazione, scelta del contesto, addestramento.
- [[Privacy e sicurezza|Privacy-e-sicurezza]] – niente account, documenti cifrati, posizione, catalogo firmato, chiavi.
- [[Pubblicazione|Pubblicazione]] – workflow di GitHub, controlli, firma del catalogo, impronte dei modelli, versioni.

## In breve

| Tema | Scelta | Perché |
|---|---|---|
| Backend | nessuno: GitHub Pages + release | zero costi e zero dati degli utenti |
| Dati | pacchetti separati per regione | si scarica solo quello che serve |
| Numeri civici | celle da circa 10 MB condivise tra regioni | i dati crescono senza ridisegnare le regioni |
| Mappa | PMTiles estratto sul dispositivo | nessun server di tile, file unico |
| Assistente | llama.cpp con modelli GGUF da 0,5–2,5 GB | funziona offline, anche su dispositivi di fascia media |
| Aggiornamenti | pipeline settimanale automatica | dati sempre recenti senza lavoro manuale |
| Lingue | italiano e inglese: interfaccia, guide, città, assistente (dalla versione 0.9.0) | inglese di default per tutti i dispositivi non in italiano |

## Contribuire

Come segnalare un errore, preparare una modifica e aprire una pull request è spiegato nelle [linee guida per contribuire](https://github.com/miracle091/pocket-travel/blob/main/CONTRIBUTING.md) ([in inglese](https://github.com/miracle091/pocket-travel/blob/main/CONTRIBUTING.en.md)). Chi partecipa al progetto rispetta il [codice di condotta](https://github.com/miracle091/pocket-travel/blob/main/CODE_OF_CONDUCT.md) ([in inglese](https://github.com/miracle091/pocket-travel/blob/main/CODE_OF_CONDUCT.en.md)). Le licenze di software, modelli e dati sono nella [pagina delle licenze](https://miracle091.github.io/pocket-travel/licenses.html), rigenerata a ogni pubblicazione dei dati. Il README è in [italiano](https://github.com/miracle091/pocket-travel/blob/main/README.md) e in [inglese](https://github.com/miracle091/pocket-travel/blob/main/README.en.md).
