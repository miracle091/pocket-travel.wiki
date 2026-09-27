# Mappa

## PMTiles sul telefono

La mappa è un file **PMTiles**: un solo file con tutte le tile vettoriali, letto direttamente da MapLibre (`pmtiles://`). Niente server di tile e niente migliaia di file piccoli.

Il telefono non scarica una mappa preparata da noi: legge dalla build giornaliera di Protomaps **solo le tile del riquadro della regione** (richieste HTTP a intervalli) e le scrive in un file suo. Le tile uguali, come il mare, si salvano una volta sola.

## Cosa si vede quando la mappa non c'è

La scheda Mappa non è mai vuota:

1. **mappa completa** se è scaricata;
2. altrimenti l'**anteprima** della regione (strade principali e confini, zoom 0-9, al massimo 10 MB), che arriva con ogni download della regione;
3. altrimenti, se c'è rete, la **mappa del mondo online** (zoom 0-8), un file nostro pubblicato su GitHub e letto a pezzi;
4. altrimenti uno sfondo che dice che la mappa manca, con il pulsante per scaricarla.

I punti di interesse si vedono sempre. Una barra ricorda che i dettagli delle strade e i percorsi richiedono la mappa scaricata.

## Problemi risolti (da ricordare)

- **MapLibre tiene in memoria l'intestazione di un file PMTiles per tutta la vita dell'app**: se il file viene sostituito, legge dati sbagliati e si chiude. Soluzione: ogni versione del file ha un percorso diverso (`.v-<nome>-<data>/../file.pmtiles`). Collegamenti al file (link) non si possono usare: Android li vieta alle app.
- **Cambio di stile con i simboli ancora attivi**: il gestore dei simboli va chiuso *prima* di cambiare stile, altrimenti l'app va in crash.
