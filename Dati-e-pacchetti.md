# Dati e pacchetti

## Da dove vengono

| Dato | Fonte | Licenza |
|---|---|---|
| Guide | Wikivoyage in italiano | CC BY-SA 4.0 |
| Mappe | OpenStreetMap, nella build giornaliera di Protomaps | ODbL |
| Punti di interesse | OpenStreetMap | ODbL |
| Numeri civici | OpenStreetMap e i registri ufficiali degli indirizzi di decine di paesi, raccolti da Overture Maps | ODbL per OpenStreetMap; per gli altri la licenza di ogni registro (per lo più CC BY 4.0, Licence Ouverte o pubblico dominio), elencata nella schermata Licenze |
| Percorsi | segmenti di BRouter (da OpenStreetMap) | ODbL |
| Numeri di emergenza | tabella fissa costruita da fonti governative (Canada, Regno Unito) e confrontata con Wikipedia, Wikidata e Wikivoyage | varie (Open Government Licence, CC BY-SA, CC0) |

## Niente server: file statici

Tutto è pubblicato come file statici su GitHub: il catalogo (`manifest.json`) su GitHub Pages, i pacchetti come allegati delle release del repository. Non c'è niente da mantenere acceso e nessun dato degli utenti passa da noi.

Limite di cui tenere conto: una release di GitHub regge al massimo 1000 file. Per questo i pacchetti sono divisi in più release (per continente o per paese grande) e i file vecchi vengono tolti quando né il catalogo nuovo né quello precedente li usano più (così chi sta scaricando durante l'aggiornamento non resta a metà).

## Pacchetti separati

Ogni regione ha pacchetti che si scaricano e si aggiornano da soli:

- **mappa** – estratta sul telefono dalla build di Protomaps, solo per il riquadro della regione;
- **punti di interesse** e **punti di interesse extra** (fontanelle, tavoli da picnic… facoltativi), in un formato compatto: categorie come codici, coordinate come numeri interi;
- **guide delle città** – le pagine delle città della regione, dal dump settimanale di Wikivoyage;
- **numeri civici** – composti sul telefono da celle condivise tra regioni (vedi sotto);
- **percorsi** – segmenti di BRouter ritagliati sulla regione (Lussemburgo da 415 a 6 MB);
- **anteprima** – una mappa leggera (al massimo 10 MB) che arriva sempre con la regione.

Le **guide** invece sono un pacchetto unico per tutto il mondo: pesano poco (circa 1,5 MB compresse) e così si può leggere la guida di qualunque paese.

Perché separati: l'Italia completa pesa gigabyte, ma a chi serve solo la guida e i ristoranti bastano pochi megabyte.

## Numeri civici a celle

I civici non sono pubblicati per regione ma in **celle** di una griglia: ogni cella è un file intero di al massimo circa 10 MB compressi. Dove i civici sono tanti la cella si divide in quattro, fino a riquadri di pochi chilometri; dove sono pochi una cella copre un territorio grande. L'app scarica le celle che coprono la regione e le unisce in un solo file; agli aggiornamenti riscarica solo le celle cambiate. Per un viaggio servono pochi file: Roma 1, Lazio 5, Italia 109, Stati Uniti continentali 474.

Perché così:

- con Overture i civici sono molti di più (Roma circa 8 volte quelli di OpenStreetMap) e crescono di rilascio in rilascio: con le celle una zona che cresce si divide da sola, senza ridisegnare le regioni;
- scartato: dividere i paesi più grandi in macro-aree, che risolve il peso di oggi ma non la crescita;
- scartato: leggere a pezzi un file grande dalle release di GitHub, come si fa per la mappa con Protomaps, per non rischiare i limiti di richieste di GitHub. Ogni cella è un download normale, controllato con sha256.

Le fonti di Overture sono state lette una per una: entrano solo quelle di un elenco nel repository (`tools/data-pipeline/overture-address-sources.tsv`), e una fonte nuova o con la licenza cambiata resta fuori finché non la si rivede. I doppioni si tolgono prima di pubblicare: un civico di Overture si scarta se entro 30 metri c'è già lo stesso numero in OpenStreetMap.

I civici per regione (solo OpenStreetMap) non si pubblicano più: le app più vecchie della 0.8.0, che non conoscono le celle, tengono quelli già scaricati ma non ne ricevono di nuovi. È un sacrificio scelto apposta, per avere un solo modo di pubblicare i civici da mantenere.

## Compressione

Guide, punti di interesse e civici si scaricano compressi in **xz** (le guide da 6,3 a 1,5 MB). Sul Wi-Fi cambia poco, ma su rete mobile e in roaming conta. Il catalogo dice sia il file compresso sia l'impronta (sha256) di quello decompresso: l'app li controlla entrambi.

## Aggiornamenti settimanali

Una pipeline in `tools/data-pipeline`, lanciata ogni notte da GitHub Actions, rifà a turno un settimo delle regioni. Le celle dei civici hanno un turno più lungo: ogni notte se ne rifà un trentesimo. Rigenera solo quello che è cambiato: se le tile di una regione non sono cambiate, la mappa resta la stessa versione e gli utenti non la riscaricano.

## Compatibilità con le versioni vecchie dell'app

Il catalogo porta `minAppVersionCode`: se i dati richiedono un'app più recente, l'app non prova a scaricarli e mostra "Aggiorna l'app" invece di un errore. La pipeline, a sua volta, si rifiuta di pubblicare dati che richiedono un'app non ancora rilasciata.
