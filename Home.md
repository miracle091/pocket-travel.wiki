# Pocket Travel – scelte tecniche

Italiano · [[English|Technical-choices]]

Questa wiki spiega **perché** Pocket Travel è fatta così: le scelte tecniche, le alternative scartate e i limiti noti. Per **come** si usa il codice (compilare, provare, pubblicare) c'è la [guida per sviluppatori](https://github.com/miracle091/pocket-travel/blob/main/docs/GUIDA.md).

## L'idea di fondo

Un'app di viaggio che funziona **senza connessione** e **senza un server del progetto**. Tutto quello che serve si scarica prima, da file statici pubblicati su GitHub, e poi vive sul dispositivo. Da questa idea discendono quasi tutte le scelte descritte qui.

## Pagine

### L'app

- [[Architettura dell'app|Architettura]] – moduli, librerie, database e migrazioni, primo avvio, come sono collegati.
- [[Schermata Guida|Schermata-Guida]] – i riquadri della Guida: meteo, allerte, vaccinazioni, ambasciate, consigli di viaggio, tasso di cambio.
- [[Mappa|Mappa]] – mappa offline, mappa d'insieme, mappa delle nazioni, Navigatore e navigazione passo passo.
- [[Mezzi pubblici|Mezzi-pubblici]] – orari offline, partenze, tempo reale e viaggi con i mezzi pubblici.
- [[Assistente IA|Assistente-IA]] – i due motori, la configurazione e i limiti, con tre pagine di dettaglio:
  - [[Ricerca del contesto|Assistente-IA-ricerca-del-contesto]] – come l'assistente sceglie le parti della guida da usare;
  - [[Motore Online|Assistente-IA-motore-online]] – servizi, dati inviati, filtri ed errori;
  - [[Modelli e addestramento|Assistente-IA-modelli-e-addestramento]] – modelli sul dispositivo, addestramento e misure.
- [[Traduzione|Traduzione]] – traduzione sul dispositivo con bergamot-translator e traduzione delle guide nella pipeline.
- [[Accessibilità e voce|Accessibilita-e-voce]] – TalkBack, contrasto, testo grande, sedia a rotelle, guida vocale, dettatura e lettura ad alta voce.
- [[Privacy e sicurezza|Privacy-e-sicurezza]] – niente account, documenti cifrati, posizione, catalogo firmato, chiavi.

### Dati e pubblicazione

- [[Dati e pacchetti|Dati-e-pacchetti]] – da dove vengono guide, mappe, punti di interesse e numeri civici, e come arrivano sul dispositivo.
- [[Pubblicazione|Pubblicazione]] – workflow di GitHub, controlli, firma del catalogo, impronte dei modelli, versioni.

### Riferimento

- [[Limiti noti|Limiti-noti]] – cosa l'app e la pipeline non fanno, e perché.
- [[Glossario|Glossario]] – i termini tecnici usati nella wiki.

## In breve

| Tema | Scelta | Perché |
|---|---|---|
| Backend | nessuno: GitHub Pages + release | zero costi e zero dati degli utenti |
| Dati | pacchetti separati per regione | si scarica solo quello che serve |
| Numeri civici | celle da circa 10 MB condivise tra regioni | i dati crescono senza ridisegnare le regioni |
| Mappa | PMTiles estratto sul dispositivo | nessun server di tile, file unico |
| Assistente | llama.cpp con modelli GGUF da 0,5–3 GB | funziona offline, anche su dispositivi di fascia media |
| Aggiornamenti | pipeline settimanale automatica | dati sempre recenti senza lavoro manuale |
| Lingue | italiano e inglese: interfaccia, guide, città, assistente | inglese di default per tutti i dispositivi non in italiano |

## Contribuire

Come segnalare un errore, preparare una modifica e aprire una pull request è spiegato nelle [linee guida per contribuire](https://github.com/miracle091/pocket-travel/blob/main/CONTRIBUTING.md) ([linee guida in inglese](https://github.com/miracle091/pocket-travel/blob/main/CONTRIBUTING.en.md)).

Chi partecipa al progetto rispetta il [codice di condotta](https://github.com/miracle091/pocket-travel/blob/main/CODE_OF_CONDUCT.md) ([codice di condotta in inglese](https://github.com/miracle091/pocket-travel/blob/main/CODE_OF_CONDUCT.en.md)).

Le licenze di software, modelli e dati sono nella [pagina delle licenze](https://miracle091.github.io/pocket-travel/licenses.html), rigenerata a ogni pubblicazione dei dati. Il README è in [italiano](https://github.com/miracle091/pocket-travel/blob/main/README.md) e in [inglese](https://github.com/miracle091/pocket-travel/blob/main/README.en.md).
