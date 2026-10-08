# Assistente IA

## Come risponde

L'assistente non "sa" le cose da solo: **cerca nella guida del paese, nelle guide delle sue città e nelle note personali** (ricerca full-text nel database, ordinata per pertinenza: le parole rare contano di più e il titolo della sezione conta tre volte; il nome della regione non entra nella ricerca perché comparirebbe ovunque), mette fino a 3 sezioni, più una nota se pertinente, nella domanda al modello e gli chiede di rispondere solo con quelle, in massimo 3 frasi, dicendo chiaramente quando la guida non basta. È un RAG semplice: niente vettori, niente server.

Dettagli della ricerca (`TravelAssistant`, `FtsRanking`):

- **Punteggio**: BM25 sulle statistiche sommate della guida della nazione e di quelle delle città. Se la domanda nomina una città installata si cerca solo fra le sue sezioni, altrimenti la guida della nazione viene prima. Le sezioni lunghe non vincono solo perché ripetono le parole della domanda; Storia e Clima (da Wikipedia, citata come fonte) pesano poco se la domanda non parla di storia o di clima; di una sezione troppo lunga per il contesto entrano i paragrafi che contengono le parole della domanda, non solo l'inizio.
- **Query**: le parole della domanda di almeno 4 lettere, senza il nome della regione e senza le parole interrogative e di servizio ("quali", "della", "posso", "what", "which": `questionStopwords`), che compaiono in quasi ogni sezione e non dicono di cosa si parla; "cosa", "dove" e "come" restano, perché sono nei titoli ("Cosa vedere", "Dove mangiare"). L'indice non ha radici: le parole di almeno 5 lettere si cercano per prefisso ("mangia" diventa `mangi*` e trova "Dove mangiare"), di 6 lettere dalle parole di 8 ("passaporto" diventa `passap*`, non `passa*` che troverebbe "passare").
- **Città nominata**: il suo nome esce dalla query, perché le sezioni candidate sono già solo sue e, raro nella tabella, peserebbe più della domanda; le sue sezioni vengono prima di quelle della nazione. Se nessuna sua sezione contiene le parole della domanda si cerca di nuovo con il nome. Una domanda sulla distanza tra due città ("quanto dista Siena da Firenze?") cerca nelle guide di entrambe (`namedCities`); un nome compreso in uno più lungo già trovato non conta ("Porto" in "Porto Santo").
- **Città omonime**: il nome di una città di una sola parola conta solo con l'iniziale maiuscola o dopo una preposizione di luogo ("a Forlì", "to Porto"): "mobile data", "a nice beach" o "mi sento male" non portano più la ricerca su Mobile, Nice o Male.
- **"Qui vicino" e mezzi**: per le domande su cosa c'è vicino o sui mezzi il contesto ha anche i punti di interesse e le prossime partenze attorno all'ultima posizione recente. "La farmacia più vicina a Roma" o "nearest pharmacy to the station" **non** sono "vicino a me": non aggiungono i punti attorno alla posizione dell'utente; "vicino a me" e "near me" sì.
- **Distanza tra due città**: se la domanda nomina due città della regione e chiede la distanza ("quanto dista", "è distante", "quanti km", "how far") o il tempo del viaggio ("quanto ci vuole", "quanto tempo serve per andare", "how long does it take"), il contesto si apre con la distanza calcolata sul telefono: in linea d'aria dalle coordinate delle città (Wikidata, in `cities.db`) e, con la rete stradale della regione scaricata, lunghezza e tempo del percorso in auto calcolati da BRouter, come nel Navigatore ("Torino e Milano distano 126 km in linea d'aria. In auto il percorso è di 142 km, circa 1 h 35 min."). Il percorso ha al massimo 30 secondi; dopo, o se BRouter non lo trova, resta la sola linea d'aria con "Su strada la distanza è maggiore.". Per il solo tempo del viaggio senza percorso in auto il blocco non c'è, e quanto restare in un posto ("quanto tempo serve per visitare") non conta come viaggio. Le guide riportano i km solo per alcune coppie, spesso non fra le grandi città: senza coordinate (città pubblicate prima che la pipeline le aggiungesse) la risposta resta quella della guida, o il rifiuto. Le coordinate di Wikidata sono a volte arrotondate al primo d'arco: BRouter aggancia allora il punto a una strada che l'auto non collega al resto (a Balzers, nel Liechtenstein) e l'assistente dà la sola linea d'aria. `feature:ai` non vede `feature:map`: il percorso passa dall'interfaccia `CarRouteCalculator` di `core:data`, implementata in `feature:map` con BRouter. BRouter calcola un percorso alla volta; chi aspetta il proprio turno smette di aspettare quando viene annullato, così il tempo massimo vale anche con il Navigatore che sta calcolando.
- **Vaccini**: quando la domanda parla di vaccini il contesto contiene l'esito del calcolo delle vaccinazioni; con Hajj o Umrah il viaggio si calcola con quello scopo (prima l'assistente diceva che non serviva nessun certificato, senza il vaccino contro il meningococco obbligatorio).
- **Fonti citate**: solo quelle delle sezioni che sono davvero entrate nel contesto: se lo spazio finisce, le ultime sezioni restano fuori e non si citano.
- **Misura**: `eval_retrieval.py` replica la ricerca in Python e la misura sulle guide pubblicate (italiano e inglese), dalla versione successiva alla 0.9.0 anche sulle domande di distanza tra due città della stessa regione. Le parole escluse dalla query sono le stesse in `generate_sft_dataset.py`, così il contesto degli esempi di addestramento coincide con quello dell'app. Con la ricerca della 0.9.0 le domande pratiche sulle città trovate erano passate dal 3% al 72%, Storia e Clima dall'8% al 71%, mentre la guida della nazione era rimasta al 68%. Va aggiornato insieme alla ricerca dell'app.

Due modalità:

- **Sul dispositivo** – un modello scaricato sul telefono, funziona offline.
- **Online** – con una chiave API personale dell'utente; le domande vanno direttamente al servizio scelto, mai a un server nostro. Se il servizio risponde che il modello scelto non esiste (HTTP 404, o 400 con `model_not_found`) l'app mostra un messaggio apposito che invita a correggerne il nome o a scegliere Automatico. Se rifiuta la chiave (HTTP 401 o 403: scaduta o revocata) il messaggio lo dice, con il pulsante "Rimuovi chiave" per inserirne una nuova. Gli altri errori restano generici.

### "Portami a…": navigazione dall'assistente

Una domanda che comincia con un comando di navigazione ("portami al Colosseo a piedi", "indicazioni per Via Roma 12", "come arrivo all'aeroporto in macchina", "take me to the station by bike", "how do I get to the Louvre") non va al modello: la riconoscono regole fisse sul telefono (`parseNavigationRequest`), che tolgono il comando, il mezzo e preposizioni e articoli davanti alla meta. Tolgono anche i verbi di visita ("vedere", "visitare", "see", "visit") e il momento del giorno in fondo ("domani mattina", "stasera", "tomorrow morning", "tonight"), solo se scritti in minuscolo: con la maiuscola fanno parte del nome ("Bar Stasera", "See Hotel"). Il Navigatore cerca subito la meta corta e intanto controlla se quella con il momento del giorno è il nome di un posto: se sì, e la ricerca non è stata cambiata, usa quella ("portami al bar stasera" trova Bar Stasera). Il Navigatore si apre con il mezzo chiesto e la ricerca della meta già compilata: si sceglie il risultato e si preme **Avvia**, che fa da conferma. Vale in tutte e due le modalità e senza modello, e in modalità Online la richiesta non va al servizio: meta e posizione non escono dal telefono. "Come arrivare a…" e "come si arriva" restano domande per la guida (la sezione "Come arrivare" di Wikivoyage), non comandi.

## Configurazione e scheda IA

L'assistente si configura in **Altro → Impostazioni → Assistente IA**: il modo (solo quelli che il telefono regge: sotto i 4 GB di RAM solo Online), i modelli da scaricare o eliminare, oppure servizio, chiave API e modello online. È la stessa logica (lo stesso ViewModel) della chat: fuori da una regione basta, la regione conta solo quando si fa una domanda.

La scheda **IA** nella pagina di una regione compare solo quando l'assistente è utilizzabile (`AiAvailability`): una chiave API salvata, oppure almeno un modello scaricato tra quelli visibili per la RAM del telefono e la lingua delle guide (un modello addestrato in italiano, con le guide in inglese, non conta). Chi non ha configurato nulla non vede una scheda vuota; il riepilogo del primo avvio dice dove attivarlo, e la prima volta che si apre la scheda un suggerimento spiega le due modalità. Lo stato si ricalcola subito quando si salva o si toglie la chiave, quando si scarica o si elimina un modello e quando cambia la lingua; se la scheda IA era aperta e l'assistente non è più disponibile si torna alla Guida.

Nella scheda IA restano il selettore del modo e il menu ⋮ (eliminazione del modello o della chiave; nelle build di debug anche misura della velocità, confronto dei modelli e task manager). Due casi intermedi hanno un riquadro apposito:

- **chiave salvata, ma modo "Sul dispositivo" senza modello**: la scheda c'è grazie alla chiave, quindi propone "Usa online" o "Rimuovi chiave" (se è scaduta);
- **scaricato un modello diverso da quello scelto**: propone "Usa <modello scaricato>" o "Scarica <modello scelto>".

La chiave è cifrata e resta sul telefono (vedi [[Privacy e sicurezza|Privacy-e-sicurezza]]); cambiando servizio si cancella, perché vale solo per il suo servizio.

## Modelli sul telefono

- Motore: **llama.cpp** compilato nell'app (JNI), modelli in formato **GGUF** quantizzati a circa 4 bit. Il motore è al tag v0.5.0. Un test sul dispositivo (`LlamaEngineDeviceTest`) carica un modello vero, genera testo e verifica il recupero dopo un file non valido: il modello (~530 MB) non sta nel repository e va copiato a mano.
- Un modello per **fascia di memoria**: 0,8B con 4 GB di RAM, 2B con 8 GB, 4B con 12 GB. Sotto i 4 GB resta solo la modalità online.
- Solo modelli **non gated** (Apache 2.0 o MIT): si scaricano senza account né token. Per questo niente Gemma.
- Due gruppi: **Ufficiali** (Qwen come li pubblicano gli autori) e **Addestrati da noi** (predefiniti), pubblicati su [huggingface.co/pockettravel](https://huggingface.co/pockettravel).
- **Aggiornamenti dei modelli**: dopo l'installazione l'app salva lo sha256 del modello e lo confronta con quello del catalogo remoto: chi ha una versione precedente (per esempio la v7) riceve l'avviso quando ne esce una migliorata, anche se il nome del file non cambia. Un modello già in memoria si ricarica se il file cambia. I download interrotti (`.part`) abbandonati si tolgono e non occupano più spazio nascosto, e un `.part` già completo si verifica con lo sha256 senza riscaricarlo.
- **Impronte da `app-status.json`**: il download si verifica con sha256 e dimensione pubblicati nel file firmato `app-status.json` quando la voce ha lo stesso id e lo stesso nome file del catalogo dell'APK (`withPublishedFingerprint`); senza rete o senza una firma valida restano quelle dell'APK. Così un modello ricaricato su HuggingFace con lo stesso nome si scarica senza rilasciare l'app: `upload_hf.py --push --update-app-status` controlla le impronte su HuggingFace e lancia `publish-apk.yml` per aggiornarle (vedi [[Pubblicazione|Pubblicazione]]). Le versioni fino alla 0.9.0 conoscono solo le impronte del proprio APK: ricevono l'avviso di un modello ricaricato ma ne rifiutano il download.
- **Download dei modelli**: l'avanzamento si scrive solo quando cambia la percentuale (al massimo 101 scritture nel database di WorkManager, non una per MB). Si interrompe appena supera la dimensione attesa dal catalogo (contando anche la parte già scaricata di un download ripreso), invece di riempire il disco fino alla fine della risposta. Accanto al `.part` un file `<nome>.part.sha256` ricorda per quale versione del modello è stato iniziato: se nel frattempo il file è stato ricaricato con lo stesso nome (impronta nuova in `app-status.json`), il parziale della versione vecchia si cancella e il download riparte da zero, invece di fallire una volta il controllo d'integrità. Un `.part` iniziato da una versione dell'app senza questo file si riprende come prima.
- **Dimensione e spazio richiesto**: l'elenco dei modelli mostra la dimensione pubblicata in `app-status.json` quando la voce ha lo stesso id e lo stesso nome file, e lo spazio libero richiesto prima del download è quello; senza rete restano quelli dell'APK.

### Risposta mentre il modello scrive

`TravelAssistant.ask` è un flusso di `AssistantProgress`: sul dispositivo testi parziali (il testo accumulato, al massimo uno ogni 80 ms, circa 12 al secondo) e alla fine la risposta con fonti e banner; online solo la risposta finale. `OnDeviceLlmEngine.generateStream` tiene il lock del modello finché il flusso è in corso: cancellare chi lo raccoglie ferma la generazione. Azzerare la conversazione, cambiare o eliminare il modello interrompe la domanda in corso, così il parziale non ricompare dopo. La schermata segue la fine del testo mentre cresce; la risposta è una regione live di TalkBack solo quando è completa, per non rileggere ogni aggiornamento. Un errore a metà scarta il parziale.

### Task manager (build di debug)

Nelle build di debug il menu ⋮ della scheda IA apre un task manager dei modelli: spazio dei modelli e spazio libero, memoria del processo (PSS totale e nativa, heap nativo; "Non disponibile" quando Android restituisce 0, come per la memoria nativa su Android 17), RAM disponibile, CPU e thread del processo, stato del modello, tempo di caricamento e, dell'ultima generazione, token del prompt e generati, contesto occupato, tempo al primo token, durata e velocità. Il motore nativo espone i contatori con `contextUsageNative`; "Esporta i log" salva un file di testo con un'intestazione, le letture e le generazioni in CSV e il logcat del processo. Nelle versioni pubblicate il menu ha solo l'eliminazione, e anche il benchmark compare solo nelle build di debug.

### Robustezza del motore nativo

- **Contesto**: 4096 token nativi.
- **Prompt senza rientro**: il prompt su cui sono addestrati i modelli non ha rientri. Il sorgente Kotlin applicava `trimIndent()` dopo l'interpolazione e, con un contesto di più righe senza rientro, il rientro minimo era 0: il prompt arrivava con 16 spazi davanti a ogni riga, diverso da quello di addestramento e con risposte meno precise. Ora il prompt è composto da stringhe esplicite, con un test su un contesto di più righe (prima falliva).
- **Prompt troppo lungo**: si taglia l'inizio del contenuto della domanda (il contesto della guida), tenendo l'apertura del turno utente e la coda del template (`<|im_start|>assistant` in poi), tokenizzate a parte: i token speciali fanno da confine. Tagliare la coda, come prima, toglieva l'apertura del turno dell'assistente e il modello rispondeva in modo incoerente. Vale solo per il formato ChatML, l'unico usato.
- **Shift del contesto**: scarta metà dei token più vecchi, ma sul primo turno preserva l'apertura del turno utente; se lo shift non è possibile la generazione si ferma come al limite dei token, con cache e posizioni coerenti.
- **Errori di decodifica**: arrivano a Kotlin come errore, non come fine della generazione (prima una risposta troncata sembrava finita).
- **UTF-8**: un carattere spezzato tra due token resta in attesa (al più 3 byte) fino al token dopo; le sequenze non valide diventano U+FFFD subito.
- **Libreria nativa non caricabile** (ABI non supportata, file mancante): l'errore porta il motore in uno stato di errore definitivo invece di far terminare il processo o lasciarlo bloccato in inizializzazione.

## Addestramento

- LoRA con Unsloth (i modelli pubblicati sono addestrati su una GPU AMD), poi unito al modello e convertito in GGUF Q4_K_M con una matrice d'importanza calcolata sulle domande di viaggio. `convert_gguf.py` lancia matrice d'importanza e quantizzazione nella cartella temporanea con nomi relativi: llama-quantize scrive nei metadati del GGUF i percorsi che riceve, che altrimenti rivelerebbero quelli del computer.
- Dataset di circa 7.300 esempi (prima versione) costruiti da Wikivoyage e Wikipedia in italiano, un quarto sono rifiuti ("il contesto non contiene informazioni…"); le versioni successive sono descritte più sotto.
- Valutazione su 11 regioni mai viste in addestramento, con domande scritte a mano.

| Modello | Rifiuta quando la guida non risponde | Rifiuta per sbaglio domande legittime |
|---|---|---|
| Base (ufficiale) | 8-58% sulle domande riformulate | 1-9% |
| Addestrato da noi | 96-100% | 3-6% |

### GPU AMD e NVIDIA

Il training parte da un unico script, `train_auto.py`, sia con AMD (ROCm) sia con NVIDIA (CUDA), su Windows o Linux: sceglie la GPU dedicata con più memoria, usa Unsloth se è installato (altrimenti peft) e controlla che la memoria video non sia già occupata da altri programmi. `run_train_nvidia.sh` è solo un wrapper per Linux/WSL.

Prova del 30 settembre 2026 su una **GTX 1660 SUPER** (6 GB, Windows, Qwen3-0.6B, pochi passi per configurazione):

| Configurazione | Secondi per passo |
|---|---|
| Unsloth fp32 | 52-55 |
| Unsloth fp16 | 98-100 |
| Unsloth 4 bit (QLoRA) | circa 99 |
| peft fp16 | 116-120 |

- **Sulle GTX 16xx si allena in fp32**: misurato circa 1,8 volte più veloce di fp16 con Unsloth. Vale solo con Unsloth e senza 4 bit (le altre combinazioni non sono state misurate in fp32 e restano in fp16). Le schede recenti (Ampere e successive, e le AMD) usano bf16 come prima.
- La memoria della scheda arriva a circa 5,8 GB su 6 in tutte le configurazioni (batch 4, compresi circa 0,6 GB usati da altri programmi).
- Il compositore del desktop di Windows (`dwm`) occupa sempre un po' di memoria sulla scheda collegata al monitor: non si può chiudere, quindi non conta come "memoria occupata da altri" nel controllo prima del training.
- **Su WSL2** (Ubuntu, stessa scheda) funziona con peft: 2 passi di training, controllo a campione e salvataggio del LoRA. Lì però `dwm` non si vede tra i processi della GPU, e il desktop di Windows occupa circa il 16% della memoria video, sopra il limite predefinito del 10%: serve `--max-vram-held 25`. Leggere repository e dataset da `/mnt/c` rallenta molto (6 minuti e mezzo per due passi più la valutazione).
- **Con 4 bit (QLoRA) niente NaN**: in una prova di 18 passi la loss resta normale (0,36, 0,33 e 0,42 ai passi 5, 10 e 15), a circa 97 secondi per passo. Su AMD invece il 4 bit resta escluso, per un problema noto di bitsandbytes.

I modelli pubblicati (dal 28 settembre 2026, con la versione 0.8.0) sono addestrati su 12.677 esempi, con anche le pagine delle città di Wikivoyage e domande fuori tema più varie. Rispetto ai precedenti, addestrati su circa 7.300 esempi, rifiutano come prima le domande a cui la guida non risponde, anche quelle sulle città (100%). Sulle città rispondono molto più vicino alla guida (somiglianza con la risposta attesa 0,74-0,81 contro 0,44-0,56). Sui paesi il 4B migliora (0,72 contro 0,66), il 2B resta simile e lo 0,8B perde un poco (0,67 contro 0,70): per lui è prevista una prova con un addestramento più lungo.

### Modelli v8 e dataset v9 e v10

I tre modelli italiani nel catalogo sono la versione v8: riaddestrati su guide pulite come nell'app, con fatti rapidi e note personali, con lo stesso peso dei precedenti; i file sono negli stessi repository di [huggingface.co/pockettravel](https://huggingface.co/pockettravel), con lo sha256 verificato dopo il caricamento. Le schede dei modelli riportano i risultati sul test esteso da 428 domande, confrontati con la versione precedente rimisurata sullo stesso test. Il **dataset v9** si genera con lo stesso generatore in italiano e in inglese (`generate_sft.py --lang it|en`: stesse fonti, stessa composizione, stessi tipi di domanda) e con `--vaccinations` aggiunge domande sui vaccini, con il riassunto che l'app mette nel contesto. Il **v10** (`--nearby` e `--distances`) aggiunge esempi con i blocchi "Punti di interesse entro…" e "Prossime partenze…" che l'app inserisce per le domande su cosa c'è vicino e sui mezzi (dati sintetici, circa un quarto di rifiuti) e, con `--distances` insieme a `--cities`, domande sulla distanza tra due città con le sezioni "Come arrivare" e "Come spostarsi" di entrambe nel contesto. Le coppie sono per metà città che una guida collega con km o tempi, per metà città che si nominano senza. Con le coordinate di Wikidata, scaricate durante la generazione, circa sei esempi su dieci hanno in testa al contesto la distanza calcolata, con lo stesso testo dell'app (un test lo confronta con quello di `TravelAssistantLogicTest`): la linea d'aria è vera, il percorso in auto è sintetico (la linea d'aria per 1,15–1,45, a 55–95 km/h), perché il modello deve solo riportare i numeri del contesto. Negli altri la risposta è la frase della guida con i km, o il rifiuto se manca. Il v10 ha anche, accese di default, tre correzioni al v9: `--city-daily-life` fa domande di Vita quotidiana dalle sezioni "Informazioni utili" / "Cope" delle città (nel v9 la categoria aveva solo i paesi e quasi tanti rifiuti quanti positivi), `--balanced-negatives` tiene i rifiuti di ogni categoria in proporzione ai positivi, e `--clear-questions` toglie le domande a cui ogni sezione risponde ("Quali informazioni pratiche mi servono…") e quelle sui vaccini tra le domande sulla salute, perché nell'app portano il riassunto delle vaccinazioni. `generate-sft.sh` fa il v10 di default; con `--old` rifà la ricetta del v9, senza le opzioni nuove (`v9-rigenerato`: le fonti sono cambiate, quindi non è identico al v9 dei training). I test estesi hanno in fondo le righe `pos_near`/`neg_near` e `pos_dep`/`neg_dep` su quegli stessi blocchi, con domande, nomi e seme diversi da quelli del training. I modelli in catalogo sono addestrati sul v8; i dataset v9 e v10 servono ai prossimi addestramenti, compresi i modelli in inglese, ancora previsti.

## In inglese

Dalla versione 0.9.0, con l'app in inglese, istruzioni al modello, testo di ripiego e citazioni sono in inglese e il contesto viene dalle guide inglesi. I modelli addestrati da noi sono tarati sull'italiano: il catalogo sa in che lingua risponde ognuno, e **in inglese la lista mostra solo quelli con supporto all'inglese**. Finché non ci saranno tre modelli addestrati in inglese (previsti, come quelli italiani) si vedono solo gli **Ufficiali**, e il predefinito è quello della stessa fascia di memoria. Chi aveva scelto un modello addestrato in italiano passa a quello; il file resta sul telefono e si elimina da Spazio di archiviazione. Il prompt italiano resta identico, carattere per carattere, a quello usato per l'addestramento (c'è un test che lo controlla).

## Licenze

I pesi addestrati sono **CC BY-SA 4.0**, perché possono ripetere frasi di Wikivoyage e Wikipedia. L'elenco delle pagine usate (`ATTRIBUTION.tsv`) è pubblicato accanto a ogni modello. I testi di Viaggiare Sicuri (Farnesina) sono esclusi dai pesi pubblici: la loro licenza non è verificata.

## Limiti noti

- La qualità dipende da quale sezione trova la ricerca: a volte sceglie quella sbagliata e la risposta è incompleta.
- Con l'app in italiano risponde in italiano anche alle domande in inglese; con l'app in inglese i modelli addestrati da noi rispondono comunque in italiano (per questo in inglese il predefinito è un modello ufficiale).
