# Glossario

Italiano · [[English|Glossary]]

I termini tecnici usati nella wiki, in ordine alfabetico. Ogni voce rimanda alla pagina in cui il termine si usa di più. I nomi dell'interfaccia (nazione, regione, zona, contenuto…) sono nella tabella "Terminologia" di [`docs/STYLE.md`](https://github.com/miracle091/pocket-travel/blob/main/docs/STYLE.md).

## A

**actionlint**: programma che controlla i file YAML dei workflow di GitHub Actions e trova errori di sintassi e di logica. Vedi [[Script dei workflow|Pubblicazione#script-dei-workflow]].

**AI Act**: regolamento europeo sull'intelligenza artificiale; l'articolo 50(4) chiede di dichiarare i testi pubblicati da un'IA. Vedi [[Dichiarazione della traduzione automatica|Traduzione#dichiarazione-della-traduzione-automatica]].

**ANR**: (Application Not Responding) blocco dell'app, segnalato da Android quando il thread principale non risponde per alcuni secondi. Vedi [[Rapporto dopo una chiusura inattesa|Privacy-e-sicurezza#rapporto-dopo-una-chiusura-inattesa]].

**artifact**: file che un job di GitHub Actions lascia alla run, perché lo leggano gli altri job della stessa run. Vedi [[Pubblicazione|Pubblicazione]].

**asset**: file allegato a una release di GitHub, scaricabile dall'app. Vedi [[Pulizia degli asset|Pubblicazione#pulizia-degli-asset]].

## B

**baseline profile**: elenco delle classi e dei metodi usati all'avvio, che Android compila in anticipo per aprire l'app più in fretta. Vedi [[Baseline profile|Architettura#baseline-profile]].

**bergamot-translator**: libreria C++ di Mozilla, il motore di Firefox Translations, che traduce sul dispositivo senza rete; nell'app è un submodule. Vedi [[Perché bergamot-translator|Traduzione#perché-bergamot-translator]].

**BM25**: formula di pertinenza della ricerca a testo pieno, che dà più peso alle parole rare e non premia i testi lunghi solo perché ripetono una parola. Vedi [[Punteggio|Assistente-IA-ricerca-del-contesto#punteggio]].

**BRouter**: motore di calcolo dei percorsi offline in Java, incluso nell'app come submodule, che calcola sulla rete stradale scaricata. Vedi [[Calcolo del percorso|Mappa#calcolo-del-percorso]].

## C

**CAP**: (Common Alerting Protocol) formato standard dei messaggi di allerta, usato dai centri tsunami del NOAA e nei feed di Meteoalarm. Vedi [[Fonti per tutto il mondo|Dati-e-pacchetti#fonti-per-tutto-il-mondo]].

**CDN**: (Content Delivery Network) rete di server che distribuisce le copie di un sito, qui GitHub Pages e i file di Hugging Face. Vedi [[Catalogo precedente e firme pubblicate|Pubblicazione#catalogo-precedente-e-firme-pubblicate]].

**ChatML**: formato dei turni di una conversazione per i modelli Qwen, con i marcatori `<|im_start|>` e `<|im_end|>`. Vedi [[Prompt identico all'app|Assistente-IA-ricerca-del-contesto#prompt-identico-allapp]].

**Compose**: (Jetpack Compose) libreria di Android con cui si scrive l'interfaccia dell'app in Kotlin, al posto dei layout XML. Vedi [[Librerie principali|Architettura#librerie-principali]].

**content description**: testo che TalkBack legge al posto di un'icona senza testo. Vedi [[TalkBack e semantica|Accessibilita-e-voce#talkback-e-semantica]].

**continuazione**: nuova run di `publish-regions.yml` che il workflow lancia da solo per le regioni rimandate dagli shard. Vedi [[Limite di 6 ore|Pubblicazione#limite-di-6-ore]].

## D

**divergenza KL**: misura di quanto le probabilità dei token del modello quantizzato si scostano da quelle del modello a precisione piena. Vedi [[Quantizzazione mista|Assistente-IA-modelli-e-addestramento#quantizzazione-mista]].

**DPO**: (Direct Preference Optimization) addestramento su coppie di risposte alla stessa domanda, una preferita e una scartata, perché il modello preferisca la prima. Vedi [[DPO|Assistente-IA-modelli-e-addestramento#dpo]].

## E

**ECCC**: (Environment and Climate Change Canada) servizio meteorologico del Canada, una delle fonti delle allerte. Vedi [[Servizi nazionali|Dati-e-pacchetti#servizi-nazionali]].

**EMMA_ID**: codice con cui Meteoalarm identifica le aree di allerta. Vedi [[Meteoalarm in Europa|Dati-e-pacchetti#meteoalarm-in-europa]].

**ETag**: intestazione HTTP che identifica una versione di un file. Con l'ETag della copia salvata il server risponde 304 se il file non è cambiato, e il file non si riscarica. Vedi [[Copie salvate ed ETag|Privacy-e-sicurezza#copie-salvate-ed-etag]].

## F

**FCDO**: (Foreign, Commonwealth & Development Office) ministero degli esteri britannico, che pubblica i consigli di viaggio sulla GOV.UK Content API. Vedi [[Consigli di viaggio aggiornati|Schermata-Guida#consigli-di-viaggio-aggiornati]].

**FLAG_SECURE**: opzione di una finestra Android che impedisce screenshot, registrazioni dello schermo e la miniatura nelle app recenti. Vedi [[Niente screenshot|Privacy-e-sicurezza#niente-screenshot]].

**frammento**: pezzo di catalogo di una sola regione, salvato nella release `region-fragments` appena la regione è pronta. Vedi [[Regioni indipendenti|Pubblicazione#regioni-indipendenti]].

**FTS**: (Full-Text Search) indice di SQLite delle parole di un testo, che permette la ricerca a testo pieno ordinata per pertinenza. Vedi [[Ricerca a testo pieno|Assistente-IA-ricerca-del-contesto#ricerca-a-testo-pieno]].

## G

**Gated DeltaNet**: tipo di strato a memoria ricorrente di dimensione fissa, che nei modelli Qwen3.5 sostituisce in parte l'attenzione. Vedi [[Stima della RAM di ogni modello|Assistente-IA-modelli-e-addestramento#stima-della-ram-di-ogni-modello]].

**GBNF**: formato di grammatica di llama.cpp, che obbliga il modello a scrivere solo testo valido secondo la grammatica. Vedi [[Grammatica provata e scartata|Assistente-IA#grammatica-provata-e-scartata]].

**GDACS**: (Global Disaster Alert and Coordination System) sistema che segnala le catastrofi in tutto il mondo, una delle fonti delle allerte. Vedi [[Fonti per tutto il mondo|Dati-e-pacchetti#fonti-per-tutto-il-mondo]].

**geocoding**: ricerca delle coordinate di un luogo dal suo nome; la Guida usa quello di Open-Meteo per le città. Vedi [[Coordinate delle città|Schermata-Guida#coordinate-delle-città]].

**Geofabrik**: servizio che pubblica gli estratti di OpenStreetMap ritagliati per nazione o regione. Vedi [[Punti di interesse dagli estratti Geofabrik|Pubblicazione#punti-di-interesse-dagli-estratti-geofabrik]].

**GGUF**: formato di file dei modelli eseguiti da llama.cpp, con i pesi di solito quantizzati (per esempio Q5_K_M). Vedi [[llama.cpp e GGUF|Assistente-IA-modelli-e-addestramento#llamacpp-e-gguf]].

**greedy**: decodifica che sceglie sempre il token più probabile, così la stessa domanda dà sempre la stessa risposta. Vedi [[Greedy nei test, campionamento nell'app|Assistente-IA-modelli-e-addestramento#greedy-nei-test-campionamento-nellapp]].

**GTFS**: (General Transit Feed Specification) formato standard degli orari dei mezzi pubblici: fermate, linee, corse e calendari. Vedi [[Formato degli orari|Mezzi-pubblici#formato-degli-orari]].

**GTFS-RT**: (GTFS Realtime) formato dei ritardi, delle soppressioni e degli avvisi di servizio in corso, pubblicato da alcuni enti accanto al GTFS. Vedi [[Tempo reale e avvisi|Mezzi-pubblici#tempo-reale-e-avvisi]].

## H

**Hilt**: libreria di dependency injection per Android, che collega le parti dell'app senza passarsi gli oggetti a mano. Vedi [[Librerie principali|Architettura#librerie-principali]].

**Holm-Bonferroni**: correzione dei valori p quando si fanno più test statistici insieme, per non trovare differenze per caso. Vedi [[Confronto tra due modelli|Assistente-IA-modelli-e-addestramento#confronto-tra-due-modelli]].

## I

**imatrix**: (matrice d'importanza) statistiche delle attivazioni del modello su testi d'esempio, che dicono alla quantizzazione quali pesi conservare meglio. Vedi [[LoRA e conversione in GGUF|Assistente-IA-modelli-e-addestramento#lora-e-conversione-in-gguf]].

**impronta sha256**: codice di 64 cifre esadecimali calcolato dal contenuto di un file, che cambia se cambia anche un solo byte. Vedi [[app-status.json e impronte dei modelli|Pubblicazione#app-statusjson-e-impronte-dei-modelli]].

## J

**JMA**: (Japan Meteorological Agency) servizio meteorologico del Giappone, l'unica fonte delle allerte meteo giapponesi. Vedi [[Servizi nazionali|Dati-e-pacchetti#servizi-nazionali]].

## K

**KSP**: (Kotlin Symbol Processing) strumento di compilazione che genera codice dalle annotazioni, qui per Hilt e Room. Vedi [[Cache di GitHub Actions|Pubblicazione#cache-di-github-actions]].

**KTO**: (Kahneman-Tversky Optimization) addestramento su risposte singole etichettate come desiderate o indesiderate, senza bisogno di coppie. Vedi [[KTO sugli errori del modello|Assistente-IA-modelli-e-addestramento#kto-sugli-errori-del-modello]].

## L

**LGPL**: (GNU Lesser General Public License) licenza copyleft per librerie: chi distribuisce una libreria LGPL compilata nell'app deve permettere di sostituirla. Vedi [[Build|Traduzione#build]].

**lista bianca**: regola per cui si pubblica solo ciò che è nell'elenco, qui i punti di interesse con una categoria precisa. Vedi [[Categorie: una lista bianca|Dati-e-pacchetti#categorie-una-lista-bianca]].

**Live Update**: notifica di Android 16 che mostra un'attività in corso con un chip nella barra di stato, qui la navigazione. Vedi [[GPS e navigazione in background|Mappa#gps-e-navigazione-in-background]].

**llama.cpp**: libreria in C++ che esegue i modelli GGUF sulla CPU del dispositivo, compilata nell'app come submodule. Vedi [[llama.cpp e GGUF|Assistente-IA-modelli-e-addestramento#llamacpp-e-gguf]].

**lookups**: tabella di BRouter (`lookups.dat`) che traduce i tag di OpenStreetMap nei codici dei segmenti della rete stradale. Vedi [[Rete stradale, in Dati e pacchetti|Dati-e-pacchetti#rete-stradale]].

**LoRA**: (Low-Rank Adaptation) addestramento di pochi pesi aggiuntivi sopra il modello base, che resta fermo. Vedi [[LoRA e conversione in GGUF|Assistente-IA-modelli-e-addestramento#lora-e-conversione-in-gguf]].

## M

**MapLibre**: libreria open source che disegna la mappa vettoriale sul dispositivo e legge direttamente i file PMTiles. Vedi [[Mappa offline in PMTiles|Mappa#mappa-offline-in-pmtiles]].

**Marian**: framework in C++ per la traduzione automatica con reti neurali, su cui è costruito bergamot-translator (il sorgente è marian-dev). Vedi [[Perché bergamot-translator|Traduzione#perché-bergamot-translator]].

**MarianMT**: modelli di traduzione di Helsinki-NLP costruiti con Marian (`opus-mt`), usati dalla pipeline sulla CPU. Vedi [[MarianMT|Traduzione#marianmt]].

**McNemar**: test statistico che confronta due modelli sulle stesse domande, contando solo le domande in cui uno risponde bene e l'altro no. Vedi [[Confronto tra due modelli|Assistente-IA-modelli-e-addestramento#confronto-tra-due-modelli]].

**micro-cella**: pezzetto di una tile `.rd5`, l'unità con cui `Rd5Merger` unisce le reti stradali di due regioni. Vedi [[Unione dei segmenti|Mappa#unione-dei-segmenti]].

**mmproj**: file che traduce un'immagine in una forma che il modello di testo sa leggere; nell'app si chiama "file per le foto". Vedi [[File per le foto|Assistente-IA-modelli-e-addestramento#file-per-le-foto]].

**Mobility Database**: archivio pubblico dei feed GTFS, da cui la pipeline scarica gran parte delle reti. Vedi [[Pubblicazione dei dati|Mezzi-pubblici#pubblicazione-dei-dati]].

**Morph-it!**: lessico morfologico dell'italiano, usato per controllare il registro delle traduzioni. Vedi [[Controlli delle traduzioni|Traduzione#controlli-delle-traduzioni]].

## N

**NAP**: (National Access Point) portale nazionale dei dati di trasporto; nella wiki è quello spagnolo, con le sue condizioni d'uso. Vedi [[Da dove vengono|Dati-e-pacchetti#da-dove-vengono]].

**ngram, decodifica speculativa**: tecnica che propone come ipotesi token ricopiati da sequenze già comparse nel testo, e il modello le verifica tutte in un solo passo. Vedi [[Decodifica speculativa ngram|Assistente-IA-modelli-e-addestramento#decodifica-speculativa-ngram]].

**Nominatim**: servizio di ricerca di OpenStreetMap per nome, usato dalla pipeline per trovare il confine di nazioni e suddivisioni. Vedi [[Taglio sul confine della nazione|Pubblicazione#taglio-sul-confine-della-nazione]].

**NUTS3**: livello della classificazione statistica europea delle regioni che corrisponde alle province; il feed francese di Meteoalarm lo usa al posto di EMMA_ID. Vedi [[Meteoalarm in Europa|Dati-e-pacchetti#meteoalarm-in-europa]].

**NWS**: (National Weather Service) servizio meteorologico degli Stati Uniti, una delle fonti delle allerte. Vedi [[Servizi nazionali|Dati-e-pacchetti#servizi-nazionali]].

## O

**OpenStreetMap (OSM)**: mappa del mondo libera, scritta dai volontari, da cui vengono mappa, rete stradale, punti di interesse e parte dei numeri civici. Vedi [[Da dove vengono|Dati-e-pacchetti#da-dove-vengono]].

**OSV**: (Open Source Vulnerabilities) banca dati delle vulnerabilità note delle librerie open source, consultata dalla CI a ogni push. Vedi [[Dipendenze controllate|Architettura#dipendenze-controllate]].

**Overpass**: API di interrogazione di OpenStreetMap, usata quando gli estratti di Geofabrik non sono usabili. Vedi [[Errori di Geofabrik e ripiego su Overpass|Pubblicazione#errori-di-geofabrik-e-ripiego-su-overpass]].

**Overture Maps**: fondazione che pubblica dati geografici aperti uniti da più fonti, tra cui i registri ufficiali degli indirizzi. Vedi [[Fonti di Overture|Dati-e-pacchetti#fonti-di-overture]].

## P

**PAGER**: sistema dello USGS che stima l'impatto di un terremoto; un'allerta PAGER tiene il terremoto tra le allerte. Vedi [[Allerte scelte sul dispositivo|Schermata-Guida#allerte-scelte-sul-dispositivo]].

**pattern**: in `transit.db`, sequenza di fermate comune a più corse, salvata una volta sola. Vedi [[Versione del contenuto|Mezzi-pubblici#versione-del-contenuto]].

**PMTiles**: formato di un solo file che contiene tutte le tile vettoriali di una mappa, con un indice per leggerle senza un server di tile. Vedi [[Mappa offline in PMTiles|Mappa#mappa-offline-in-pmtiles]].

**profilo BRouter**: file `.brf` che dà a ogni strada un costo secondo il modo, per esempio vieta le scale in sedia a rotelle. Vedi [[Calcolo del percorso|Mappa#calcolo-del-percorso]].

**PSS**: (Proportional Set Size) memoria di un processo, con le pagine condivise divise fra i processi che le usano. Vedi [[Stima della RAM di ogni modello|Assistente-IA-modelli-e-addestramento#stima-della-ram-di-ogni-modello]].

## Q

**QLoRA**: variante di LoRA che addestra sopra il modello base caricato a 4 bit, con meno memoria della GPU. Vedi [[QLoRA|Assistente-IA-modelli-e-addestramento#qlora]].

**quota adattiva**: regioni in più che uno shard prende quando ha finito quelle del giorno e la stima dei tempi sta ancora nel limite. Vedi [[Limite di 6 ore|Pubblicazione#limite-di-6-ore]].

## R

**R8**: strumento della build di release di Android che toglie codice e risorse non usati e ottimizza le classi. Vedi [[R8|Architettura#r8]].

**RAPTOR**: (Round-bAsed Public Transit Optimized Router) algoritmo per gli orari dei mezzi pubblici che lavora a turni, uno per ogni numero di cambi, e trova gli itinerari che arrivano prima con meno cambi. Vedi [[Calcolo con RAPTOR|Mezzi-pubblici#calcolo-con-raptor]].

**.rd5**: formato dei file della rete stradale di BRouter, in tile di 5×5 gradi con la rete già pronta per il calcolo. Vedi [[Rete stradale, in Mappa|Mappa#rete-stradale]].

**redirect**: in Wikipedia, titolo alternativo che porta alla stessa voce. In HTTP, risposta del server che rimanda a un altro indirizzo. Vedi [[Da dove vengono i termini|Dati-e-pacchetti#da-dove-vengono-i-termini]].

**regione live**: elemento che TalkBack rilegge da solo quando il suo testo cambia. Vedi [[Testi che cambiano|Accessibilita-e-voce#testi-che-cambiano]].

**Room**: libreria di Android per i database SQLite, con le query controllate alla compilazione e le migrazioni tra versioni. Vedi [[Room|Architettura#room]].

## S

**semantica**: in Compose, le informazioni che ogni elemento passa ai servizi di accessibilità (testo, ruolo, stato, titolo), da cui legge TalkBack. Vedi [[TalkBack e semantica|Accessibilita-e-voce#talkback-e-semantica]].

**shard**: gruppo di regioni che un job di `publish-regions.yml` genera in parallelo agli altri. Vedi [[Limite di 6 ore|Pubblicazione#limite-di-6-ore]].

**shellcheck**: programma che controlla gli script di shell e trova errori comuni, come variabili senza virgolette. Vedi [[Script dei workflow|Pubblicazione#script-dei-workflow]].

**sitelink**: collegamento che Wikidata tiene tra le voci dello stesso argomento nei vari siti Wikimedia (Wikipedia, Wikivoyage). Vedi [[Storia e clima delle città|Dati-e-pacchetti#storia-e-clima-delle-città]].

**slug**: nome di una pagina nel suo indirizzo, per esempio il nome del paese nelle pagine FCDO di GOV.UK. Vedi [[Il controllo|Schermata-Guida#il-controllo]].

**SPARQL**: linguaggio di interrogazione dei dati di Wikidata. Vedi [[Nella pipeline|Dati-e-pacchetti#nella-pipeline]].

**SSE**: (Server-Sent Events) flusso HTTP di righe `data: {…}`, con cui i servizi online mandano la risposta mentre il modello la scrive. Vedi [[Streaming|Assistente-IA-motore-online#streaming]].

**stile di MapLibre**: file che dice come disegnare ogni strato della mappa: colori, spessori, etichette, filtri. Vedi [[Stile della mappa|Mappa#stile-della-mappa]].

**StrictMode**: strumento di Android che segnala nel log letture e scritture su disco e chiamate di rete sul thread principale, e le risorse non chiuse; nell'app è acceso solo nell'APK di debug. Vedi [[StrictMode nell'APK di debug|Architettura#strictmode-nellapk-di-debug]].

## T

**TalkBack**: lettore dello schermo di Android, che legge ad alta voce l'elemento toccato e si comanda con i gesti. Vedi [[TalkBack e semantica|Accessibilita-e-voce#talkback-e-semantica]].

**tile vettoriale**: quadrato della mappa che contiene strade ed edifici come forme e non come immagini. Vedi [[Mappa offline in PMTiles|Mappa#mappa-offline-in-pmtiles]].

**transit.db / transit.json**: `transit.db` è il database degli orari di una rete, ricavato dal suo GTFS; `transit.json` è l'indice firmato delle reti pubblicate, accanto al catalogo. Vedi [[Formato degli orari|Mezzi-pubblici#formato-degli-orari]] e [[Pubblicazione dei dati|Mezzi-pubblici#pubblicazione-dei-dati]].

**TTS**: (text-to-speech) sintesi vocale, il motore di Android che trasforma un testo in voce. Vedi [[Guida vocale|Accessibilita-e-voce#guida-vocale]].

## U

**USGS**: (U.S. Geological Survey) servizio geologico degli Stati Uniti, fonte dei terremoti tra le allerte. Vedi [[Fonti per tutto il mondo|Dati-e-pacchetti#fonti-per-tutto-il-mondo]].

## W

**WAL**: (Write-Ahead Log) file di SQLite in cui le modifiche si scrivono prima di passare al database con il checkpoint. Vedi [[Cronologia dell'assistente|Privacy-e-sicurezza#cronologia-dellassistente]].

**WCAG**: (Web Content Accessibility Guidelines) linee guida del W3C sull'accessibilità; il livello AA chiede un contrasto di almeno 4,5:1 per il testo e 3:1 per gli elementi grafici. Vedi [[Contrasto e colori|Accessibilita-e-voce#contrasto-e-colori]].

**Wikidata**: banca dati libera di Wikimedia, da cui vengono ambasciate e consolati, coordinate e popolazione delle città. Vedi [[Ambasciate e consolati da Wikidata|Dati-e-pacchetti#ambasciate-e-consolati-da-wikidata]].

**wikitext**: testo sorgente delle pagine wiki, con la sintassi per titoli, link e tabelle. Vedi [[Pulizia del testo delle guide|Dati-e-pacchetti#pulizia-del-testo-delle-guide]].

**Wikivoyage**: guida di viaggio libera di Wikimedia, da cui vengono le guide delle nazioni e delle città. Vedi [[Guide: un pacchetto per tutto il mondo|Dati-e-pacchetti#guide-un-pacchetto-per-tutto-il-mondo]].

**WorkManager**: libreria di Android per i lavori in background che devono finire anche se l'app si chiude, come i download. Vedi [[WorkManager|Architettura#workmanager]].

## X

**X-Linked-ETag**: intestazione HTTP con cui Hugging Face dà l'impronta sha256 di un file grande senza scaricarlo. Vedi [[Al rilascio|Pubblicazione#al-rilascio]].

**xz**: formato di compressione dei pacchetti di guide, punti di interesse e numeri civici. Vedi [[Compressione|Dati-e-pacchetti#compressione]].

## Z

**ZDR**: (Zero Data Retention) fornitori che non conservano le domande; OpenRouter instrada la domanda solo a loro. Vedi [[OpenRouter e ZDR|Assistente-IA-motore-online#openrouter-e-zdr]].

**zstd**: (Zstandard) formato di compressione senza perdita, usato da Firefox per i modelli di traduzione. Vedi [[Decompressore zstd|Traduzione#decompressore-zstd]].
