# Dati e pacchetti

## Da dove vengono

| Dato | Fonte | Licenza |
|---|---|---|
| Guide | Wikivoyage in italiano | CC BY-SA 4.0 |
| Mappe | OpenStreetMap, nella build giornaliera di Protomaps | ODbL |
| Punti di interesse e civici | OpenStreetMap | ODbL |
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
- **numeri civici**;
- **percorsi** – segmenti di BRouter ritagliati sulla regione (Lussemburgo da 415 a 6 MB);
- **anteprima** – una mappa leggera (al massimo 10 MB) che arriva sempre con la regione.

Le **guide** invece sono un pacchetto unico per tutto il mondo: pesano poco (circa 1,5 MB compresse) e così si può leggere la guida di qualunque paese.

Perché separati: l'Italia completa pesa gigabyte, ma a chi serve solo la guida e i ristoranti bastano pochi megabyte.

## Compressione

Guide, punti di interesse e civici si scaricano compressi in **xz** (le guide da 6,3 a 1,5 MB). Sul Wi-Fi cambia poco, ma su rete mobile e in roaming conta. Il catalogo dice sia il file compresso sia l'impronta (sha256) di quello decompresso: l'app li controlla entrambi.

## Aggiornamenti settimanali

Una pipeline in `tools/data-pipeline`, lanciata ogni notte da GitHub Actions, rifà a turno un settimo delle regioni. Rigenera solo quello che è cambiato: se le tile di una regione non sono cambiate, la mappa resta la stessa versione e gli utenti non la riscaricano.

## Compatibilità con le versioni vecchie dell'app

Il catalogo porta `minAppVersionCode`: se i dati richiedono un'app più recente, l'app non prova a scaricarli e mostra "Aggiorna l'app" invece di un errore. La pipeline, a sua volta, si rifiuta di pubblicare dati che richiedono un'app non ancora rilasciata.
