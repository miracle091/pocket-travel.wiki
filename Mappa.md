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

## Navigazione (dalla prossima versione)

Nella scheda di un punto di interesse c'è **Indicazioni**: apre una schermata con la prossima svolta (freccia, nome della strada, distanza), la mappa con il percorso e la posizione, le svolte successive con la distanza tra l'una e l'altra, e quanto manca in distanza e tempo. Si sceglie il mezzo (a piedi, in bici, in auto); il percorso lo calcola **BRouter** sul telefono, con i segmenti del pacchetto Percorsi.

- **Solo con il GPS acceso.** Senza permesso di posizione, con il GPS spento o senza una posizione negli ultimi 10 secondi la guida non parte, e si ferma se il GPS si spegne. Si usa solo il GPS del telefono (`LocationManager`), niente rete e niente Google Play Services.
- **Avviso fisso**: autovelox, limiti di velocità e zone a traffico limitato o a basse emissioni non sono segnalati, perché i dati di percorso non li hanno.
- **Fuori percorso** (più di 40 m dalla strada) si ricalcola, al massimo ogni 10 secondi. Finché il punto più vicino è l'inizio del percorso non si è fuori strada: si sta raggiungendo la strada da cui parte (partenza in una zona pedonale).
- **Nomi delle strade**: i segmenti di BRouter non li hanno. Si prendono dalla mappa scaricata (livello `roads`): per ogni svolta, la strada più vicina (entro 15 m) a metà del tratto subito dopo. Solo per le svolte le cui tile sono già caricate, cioè vicine alla parte visibile.
- **Calcoli lunghi**: Milano-Roma in auto (575 km) richiede 45-48 secondi sull'emulatore, un telefono è più lento. Tempo massimo 3 minuti, poi "destinazione troppo lontana". Durante il calcolo una barra mostra una stima dell'avanzamento (vedi Architettura).
- **Pacchetto Percorsi**: non è nel download normale di una regione (l'Italia pesa 840 MB). Se manca, la schermata lo scarica con un tocco e poi calcola da sola; chi attiva "Indicazioni per arrivare nei posti" (primo avvio o Altro) lo riceve con ogni regione.

## Problemi risolti (da ricordare)

- **MapLibre tiene in memoria l'intestazione di un file PMTiles per tutta la vita dell'app**: se il file viene sostituito, legge dati sbagliati e si chiude. Soluzione: ogni versione del file ha un percorso diverso (`.v-<nome>-<data>/../file.pmtiles`). Collegamenti al file (link) non si possono usare: Android li vieta alle app.
- **Leggere le strade della mappa prima che sia disegnata** (`querySourceFeatures`) manda in crash MapLibre (SIGSEGV nel renderer). Per i nomi delle strade la ricerca parte solo a mappa ferma e disegnata (`OnDidBecomeIdle`), non alla fine del movimento della camera.
- **Svolte di BRouter**: i profili hanno `turnInstructionMode = 1`, che vuol dire "decide chi chiede"; senza `timode` nella richiesta BRouter non calcola le svolte. L'arrivo lo aggiungiamo noi: BRouter lo toglie. Per le rotonde percorse a sinistra (paesi con guida a sinistra) il numero dell'uscita arriva negativo.
- **Cambio di stile con i simboli ancora attivi**: con il plugin delle annotazioni di MapLibre il gestore dei simboli andava chiuso *prima* di cambiare stile, altrimenti l'app andava in crash. Dalla prossima versione i segnalini sono un livello normale dello stile (una sorgente GeoJSON con un livello di simboli), senza il plugin, che non riceve più aggiornamenti: il problema non esiste più.
