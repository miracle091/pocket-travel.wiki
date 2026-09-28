# Mappa

## PMTiles sul telefono

La mappa è un file **PMTiles**: un solo file con tutte le tile vettoriali, letto direttamente da MapLibre (`pmtiles://`). Niente server di tile e niente migliaia di file piccoli.

Il telefono non scarica una mappa preparata da noi: legge dalla build giornaliera di Protomaps **solo le tile del riquadro della regione** (richieste HTTP a intervalli) e le scrive in un file suo. Le tile uguali, come il mare, si salvano una volta sola.

## Filtri e nomi

- I **filtri** stanno nel pulsante in basso a destra, in un foglio diviso in gruppi (Hotel e ristoranti, Visite e tempo libero, Salute ed emergenze…), con un numero sul pulsante per le categorie nascoste. Prima erano una fila di chip sopra la mappa, che con più di 20 categorie copriva la mappa e ne mostrava tre o quattro alla volta. Il foglio elenca solo le categorie presenti nella regione.
- I **nomi** di località e strade seguono la lingua dell'app (`name:it` → `name:en` → nome locale in italiano, `name:en` → nome locale in inglese); nella mappa del mondo i nomi dei paesi in inglese vengono dal codice del paese. Il font della mappa copre solo l'alfabeto latino: un nome solo in caratteri non latini non si vede sulla mappa (si vede nella scheda).

## Cosa si vede quando la mappa non c'è

La scheda Mappa non è mai vuota:

1. **mappa completa** se è scaricata;
2. altrimenti l'**anteprima** della regione (strade principali e confini, zoom 0-9, al massimo 10 MB), che arriva con ogni download della regione;
3. altrimenti, se c'è rete, la **mappa del mondo online** (zoom 0-8), un file nostro pubblicato su GitHub e letto a pezzi;
4. altrimenti uno sfondo che dice che la mappa manca, con il pulsante per scaricarla.

I punti di interesse si vedono sempre. Una barra ricorda che i dettagli delle strade e i percorsi richiedono la mappa scaricata.

## Problemi risolti (da ricordare)

- **MapLibre tiene in memoria l'intestazione di un file PMTiles per tutta la vita dell'app**: se il file viene sostituito, legge dati sbagliati e si chiude. Soluzione: ogni versione del file ha un percorso diverso (`.v-<nome>-<data>/../file.pmtiles`). Collegamenti al file (link) non si possono usare: Android li vieta alle app.
- **Cambio di stile con i simboli ancora attivi**: con il plugin delle annotazioni di MapLibre il gestore dei simboli andava chiuso *prima* di cambiare stile, altrimenti l'app andava in crash. Dalla prossima versione i segnalini sono un livello normale dello stile (una sorgente GeoJSON con un livello di simboli), senza il plugin, che non riceve più aggiornamenti: il problema non esiste più.
