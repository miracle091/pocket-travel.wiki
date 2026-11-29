# Assistente IA

Italiano · [[English|AI-assistant]]

L'assistente risponde alle domande di viaggio con le guide scaricate, con un modello sul dispositivo o con un servizio online. Questa pagina è la panoramica; i dettagli sono in tre pagine:

- [[Ricerca del contesto|Assistente-IA-ricerca-del-contesto]] – come si scelgono le sezioni delle guide, città e nazioni, guida generale, clima, distanze, emergenze, allerte, previsioni, fonti e misure della ricerca.
- [[Motore Online|Assistente-IA-motore-online]] – servizi, privacy dei dati inviati, filtro delle istruzioni nascoste, errori e quote, Automatico, streaming, elenco dei modelli online, foto online.
- [[Modelli e addestramento|Assistente-IA-modelli-e-addestramento]] – modelli sul dispositivo, download, foto sul dispositivo, codice nativo, addestramento, GPU, dataset e modelli v11 e v12.

## Come risponde

L'assistente non "sa" le cose da solo. Cerca nella guida della nazione, nelle guide delle sue città e nelle note personali, con una ricerca a testo pieno nel database ordinata per pertinenza. Mette fino a 3 sezioni, più una nota se pertinente, nella domanda al modello. Poi gli chiede di rispondere solo con quelle, in massimo 3 frasi, dicendo chiaramente quando la guida non basta.

Il percorso di una domanda, uguale per i due motori:

```mermaid
flowchart LR
    accTitle: Percorso di una domanda all'assistente
    accDescr: La domanda passa dalla ricerca a testo pieno nella guida della nazione, nelle guide delle città e nelle note; fino a tre sezioni e una nota entrano nella richiesta al modello, sul dispositivo o online; la risposta mostra le fonti usate.
    q["Domanda"] --> search["Ricerca a testo pieno<br/>guide e note"]
    search --> ctx["Fino a 3 sezioni<br/>e una nota"]
    ctx --> local["Modello sul dispositivo"]
    ctx --> online["Servizio online<br/>con la chiave dell'utente"]
    local --> ans["Risposta con le fonti"]
    online --> ans
```

È una scelta del contesto a testo pieno: niente vettori, niente server. Le regole della ricerca e le misure che le giustificano sono in [[Ricerca del contesto|Assistente-IA-ricerca-del-contesto]].

## Due motori

- **Sul dispositivo**: un modello scaricato sul dispositivo, che funziona offline. I modelli sono Qwen in formato GGUF, eseguiti da llama.cpp, uno per fascia di RAM (vedi [[Modelli e addestramento|Assistente-IA-modelli-e-addestramento]]).
- **Online**: una chiave API personale dell'utente. Le domande vanno direttamente al servizio scelto, mai a un server del progetto (vedi [[Motore Online|Assistente-IA-motore-online]]).

<img src="https://raw.githubusercontent.com/miracle091/pocket-travel/main/docs/images/ai.png" width="270" alt="Assistente IA online: scelta del servizio, con i servizi divisi in base a cosa fanno delle domande (qui il gruppo «Domande non conservate») e il modello automatico di ognuno" />

## Configurazione e scheda IA

### Impostazioni

L'assistente si configura in **Altro → Impostazioni → Assistente IA**. Lì si scelgono il motore, i modelli da scaricare o eliminare, oppure servizio, chiave API e modello online. Compaiono solo i motori che il dispositivo regge: sotto i 3 GB di RAM solo Online. Le Impostazioni usano la stessa logica della chat (lo stesso ViewModel): fuori da una regione la configurazione funziona, e la regione conta solo quando si fa una domanda.

### Quando compare la scheda IA

La scheda **IA** nella pagina di una regione compare solo quando l'assistente è utilizzabile (`AiAvailability`). Serve una chiave API salvata, oppure almeno un modello scaricato tra quelli visibili per la RAM del dispositivo e la lingua delle guide. Un modello addestrato in italiano, con le guide in inglese, non conta.

Chi non ha configurato nulla non vede una scheda vuota. Il riepilogo del primo avvio dice dove attivare l'assistente, e la prima volta che si apre la scheda un suggerimento spiega i due motori. Lo stato si ricalcola subito quando si salva o si toglie la chiave, quando si scarica o si elimina un modello e quando cambia la lingua. Se la scheda IA era aperta e l'assistente non è più disponibile, si torna alla Guida.

### Selettore del motore e menu

Nella scheda IA restano il selettore del motore e il menu ⋯ (Altre azioni). Il menu ha l'eliminazione del modello o della chiave e «Nuova conversazione». Nelle build di debug ha anche misura della velocità, confronto dei modelli e task manager (vedi [[Modelli e addestramento|Assistente-IA-modelli-e-addestramento]], «Strumenti delle build di debug»).

Due casi intermedi hanno un riquadro apposito:

- **chiave salvata, ma motore "Sul dispositivo" senza modello**: la scheda c'è grazie alla chiave, quindi propone "Usa online" o "Rimuovi chiave" (se è scaduta);
- **scaricato un modello diverso da quello scelto**: propone "Usa <modello scaricato>" o "Scarica <modello scelto>".

### Risposta generata da un modello IA

Sotto ogni risposta, anche mentre arriva, una riga dice "Generata da un modello IA", con il nome del modello. Toccando il nome si apre la pagina del modello:

- per i modelli Ufficiali, la pagina dell'autore (Qwen) su Hugging Face, non il repository di Unsloth da cui si scarica il file;
- per i modelli addestrati sulle guide, la pagina di pockettravel su Hugging Face;
- per i modelli online, la pagina dei modelli del servizio.

Anche la schermata vuota dell'assistente dice che le risposte sono generate da un modello IA. L'articolo 50 del regolamento europeo sull'intelligenza artificiale (AI Act) chiede di dire a chi usa l'app che parla con un sistema di IA e di segnare i testi che genera.

### Fonti sotto la risposta

Sotto la risposta le fonti occupano una riga sola, chiusa: "Fonti", con tra parentesi il numero delle fonti citate. Toccandola si apre l'elenco completo, con la sezione della guida e l'indirizzo della pagina. Sempre aperto, l'elenco occuperebbe spesso più spazio della risposta.

### Conversazioni e cronologia

I turni precedenti della conversazione aperta restano visibili sopra l'ultimo. "Nuova conversazione" nel menu ⋯ (Altre azioni) ne avvia una nuova. Una domanda di seguito si unisce alla precedente, perché i modelli del catalogo rispondono a un turno alla volta (vedi [[Ricerca del contesto|Assistente-IA-ricerca-del-contesto]], «Seguito di una domanda»). Lo stato della conversazione (regione, città, destinazione, ultima domanda) si ricava dai turni e si ripristina alla ripresa.

Solo con il motore "Sul dispositivo" ogni conversazione si salva nella cronologia, nelle tabelle `conversations` e `conversation_turns` (la cifratura è in [[Privacy e sicurezza|Privacy-e-sicurezza]]). Con il motore "Online" non si salva nulla.

L'icona nell'intestazione dell'assistente apre la cronologia e chiede sempre l'impronta o il volto. L'elenco mostra titolo (la prima domanda), regione e data. Toccando una conversazione i turni tornano sullo schermo, e la domanda successiva la continua, anche dopo il riavvio dell'app, nella regione della conversazione. Se la regione non è più installata la conversazione si apre in sola lettura: un avviso al posto del campo della domanda lo dice e offre "Nuova conversazione".

In cima all'elenco, "Cerca nelle conversazioni" trova le conversazioni che contengono tutte le parole scritte, ognuna come inizio di parola ("sciare inv" trova "Dove posso sciare in inverno?"), senza badare ad accenti e maiuscole. Le parole devono stare nello stesso testo: una risposta, il titolo o una domanda; le fonti non si cercano. Prima le conversazioni trovate in una risposta, poi quelle trovate nel titolo o in una domanda; in ogni gruppo prima quelle con più parole trovate, poi le più recenti. Ogni conversazione compare una volta, con una riga che dice dove sono le parole ("Nella risposta", "Nel titolo", "Nella domanda") e un pezzo del testo di circa 40 caratteri per parte con le parole evidenziate; toccandola si riapre come dall'elenco. Senza conversazioni trovate compare "Nessun risultato"; se la ricerca non riesce (conversazioni non leggibili) compare "Ricerca non riuscita", con l'invito a riprovare.

Ogni conversazione si elimina dal suo menu ⋮ (Altre azioni). L'intera cronologia si elimina da **Altro → Impostazioni → Assistente IA** ("Cronologia: N conversazioni", "Elimina la cronologia"), con conferma e senza sblocco. Le conversazioni non usate da 30 giorni, contati dall'ultimo turno, si eliminano all'avvio dell'app.

Senza biometria forte configurata non si salva nulla, e la cronologia lo spiega. Se la biometria cambia (impronta aggiunta o rimossa) la cronologia non è più leggibile e si può solo eliminare.

Misure sull'emulatore (`ConversationHistoryDeviceTest`): circa 10 KB per una conversazione di 6 turni, circa 0,5 s per aprire un elenco di 500 conversazioni. Con la ricerca, sulle stesse 500 conversazioni tutte trovate: circa 1 s per la prima ricerca dopo lo sblocco, che decifra i turni, e circa 50 ms per le ricerche dopo, che rileggono solo le conversazioni cambiate.

### Domande suggerite

Sotto l'ultima risposta finita compaiono fino a tre domande da toccare, una per argomento che la guida del luogo ha e la risposta non ha citato: come ci si sposta, dove si dorme, dove si mangia, che cosa vedere, usi e costumi, sicurezza. Un esempio è «Firenze: dove si mangia?». Il luogo è la prima città nominata, altrimenti la nazione.

Le domande vengono da modelli fissi in `strings.xml` (`suggestedQuestions` in `SuggestedQuestionTopic.kt`), senza generare token, quindi valgono con tutti e due i motori. Non compaiono con un testo selezionato né per la domanda appena fatta. Toccandone una, parte come una domanda scritta. Gli argomenti si salvano nel turno della cronologia (campo facoltativo del JSON cifrato, nessuna migrazione) e tornano alla ripresa. Le conversazioni salvate prima di questo campo non li hanno.

### Domanda dettata

Il microfono nel campo ("Detta la domanda") usa il riconoscimento vocale sul dispositivo (`SpeechRecognizer.createOnDeviceSpeechRecognizer` in `VoiceInput.kt`), da Android 12, con entrambi i motori. Il microfono compare solo se `isOnDeviceRecognitionAvailable` è vero. Il testo riconosciuto si aggiunge nel campo e si invia a mano.

Il permesso `RECORD_AUDIO` si chiede al primo tocco. Se è negato con «Non chiedere più», accanto al messaggio sotto il campo compare «Impostazioni», che apre la pagina dell'app. Se manca il pacchetto della lingua, da Android 13 il telefono propone il download con la sua finestra.

Le scelte sull'accessibilità della domanda dettata sono in [[Accessibilità e voce|Accessibilita-e-voce#domanda-dettata]].

### Lunghezza della domanda

La domanda ha al massimo 300 caratteri (`MAX_QUESTION_CHARS`), scritti, incollati o dettati. Il resto si taglia senza spezzare un'emoji. Da 250 caratteri sotto il campo compare il conteggio ("280/300"). Nel dataset v11 le domande hanno una mediana di 39 caratteri e al massimo 165. Il limite lascia spazio a domande lunghe e tiene il prompt dentro il contesto di 4096 token del modello sul dispositivo.

### Lettura ad alta voce

"Ascolta" sotto ogni risposta la legge con la voce di sistema del dispositivo (`ReadAloud`, implementato da `SystemReadAloud` con `TextToSpeech`, nel modulo `core:speech`), nella lingua delle guide, con entrambi i motori. Una risposta alla volta: "Ferma", una nuova domanda, il microfono o l'uscita dalla schermata la interrompono.

L'opzione **Voci online per Ascolta** (Impostazioni) è spenta all'inizio. Spenta, l'app sceglie solo voci installate sul dispositivo, quindi la lettura funziona senza rete e il testo resta sul telefono (`VoiceSelection`). Ogni voce si prova prima con una sillaba, dalla migliore, e si usa la prima che parla, perché una voce data per installata può non aprirsi. Accesa, la voce la sceglie il motore di sintesi; se la voce è online, riceve il testo della risposta.

`speechChunks` toglie i segni che la voce pronuncerebbe (asterischi, cancelletti dei titoli, trattini degli elenchi, link Markdown). Mette un punto in fondo alle righe che non ne hanno, perché la voce faccia una pausa tra le voci di un elenco. Divide il testo tra le frasi entro il limite del motore (`getMaxSpeechInputLength`).

Il manifest di `core:speech` dichiara `TTS_SERVICE` in `<queries>`: da Android 11, senza la dichiarazione, l'app non vede il motore. Se la voce installata della lingua manca, sotto il pulsante compare dove aggiungerla. Se c'è solo una voce online, compare come installarne una o attivare l'opzione. Se il motore di sintesi si ferma a metà, la lettura finisce con un errore.

La stessa sintesi vocale serve alla guida vocale del Navigatore: vedi [[Accessibilità e voce|Accessibilita-e-voce#lettura-ad-alta-voce]].

### Chiedi all'assistente da altre app

`ProcessTextActivity` riceve `ACTION_PROCESS_TEXT` (voce «Chiedi all'assistente» nel menu di selezione) e `ACTION_SEND` con `text/plain` (Condividi). Apre sopra l'app di partenza un `ModalBottomSheet` (`SelectedTextSheet`) con:

- il testo modificabile, al massimo 1000 caratteri (`MAX_SELECTED_TEXT_CHARS`);
- tre domande pronte («Cosa significa?», «Traduci», «Spiegami»), che mandano la domanda completa;
- il campo della domanda.

Il foglio usa il motore scelto e l'ultima regione aperta (`RecentRegionStore`). Senza un motore pronto il foglio lo dice, e «Apri le Impostazioni» apre `MainActivity` sulle Impostazioni.

Il testo selezionato non è la domanda. Sul dispositivo diventa l'unico contesto (`contextWithSelectedText`), senza sezioni della guida: con le sezioni lo 0,8B rispondeva dalla guida, e «Traduci» su «pour» diventava un volo. Online il testo va nel messaggio user prima della domanda, non nel system, perché viene da un'altra app. Il system ha la guida dell'ultima regione, senza posizione, vaccinazioni e nota (`personalSections`). Le virgolette «» nel testo si tolgono.

Nessuna richiesta parte senza un tocco. I seguiti sono spenti, domande e risposte non entrano nella cronologia (`onAnswered(save = false)`), e «portami a …» resta una domanda. «Ascolta» c'è e si ferma uscendo dal foglio.

## "/model": scegliere il modello dalla conversazione

`/model` (o `/modello`) nel campo della domanda non va al modello: lo riconosce l'app (`parseModelCommand`). Da solo risponde con il modello in uso e un pulsante per ogni altra scelta: Automatico, gli altri modelli proposti del servizio senza quelli con la quota finita, il modello sul dispositivo se è scaricato.

Con un nome il comando sceglie il modello: `/model automatico` (anche `auto`, `automatic`), `/model dispositivo` (anche `device`, `telefono`, `phone`) o il nome di un modello proposto, senza badare alle maiuscole (`matchModelChoice`). Un nome sconosciuto risponde con le scelte. Dopo la quota finita, `/model` con un nome vale come il pulsante: rifà la domanda rimasta senza risposta.

Senza altre scelte (motore sul dispositivo, nessuna chiave API) il messaggio dice che gli altri modelli si scelgono in Altro, Impostazioni, Assistente IA: `/model` non passa da un modello sul dispositivo a un altro. Passare dal motore Online a quello sul dispositivo, o il contrario, chiude la conversazione aperta, come dalle impostazioni.

Scrivendo `/` compare il menu dei comandi sopra il campo (`commandSuggestions`). Prima mostra i comandi che cominciano con quanto scritto, cioè `/model`. Dopo `/model ` mostra le scelte il cui nome contiene il testo scritto, da scegliere con un tocco.

## "Portami a…": navigazione dall'assistente

### Comandi di navigazione

Una domanda che comincia con un comando di navigazione non va al modello: "portami al Colosseo a piedi", "indicazioni per Via Roma 12", "come arrivo all'aeroporto in macchina", "take me to the station by bike", "how do I get to the Louvre". La riconoscono regole fisse sul dispositivo (`parseNavigationRequest`). Le regole tolgono il comando, il modo e preposizioni e articoli davanti alla destinazione.

Il Navigatore si apre con il modo chiesto e la ricerca della destinazione già compilata. Si sceglie il risultato e si preme **Avvia**, che fa da conferma. Il comando vale con tutti e due i motori e senza modello. Con il motore Online la richiesta non va al servizio: destinazione e posizione non escono dal dispositivo.

### Parole tolte dalla destinazione

Le regole tolgono anche i verbi di visita ("vedere", "visitare", "see", "visit") e il momento del giorno in fondo ("domani mattina", "stasera", "tomorrow morning", "tonight"), solo se scritti in minuscolo. Con la maiuscola fanno parte del nome ("Bar Stasera", "See Hotel"). Il Navigatore cerca subito la destinazione corta e intanto controlla se quella con il momento del giorno è il nome di un posto. Se lo è, e la ricerca non è stata cambiata, usa quella: "portami al bar stasera" trova Bar Stasera.

I verbi di movimento ("arrivare", "raggiungere", "reach", "get to") si tolgono come quelli di visita: "Indicazioni per arrivare a Roma" cerca Roma. Le regole riconoscono anche "camminando", "con la bici", "con la macchina", "vado a piedi", "I'm walking", "indicazioni stradali" e "subito".

### Frasi che restano domande

"Come arrivare a…" e "come si arriva" restano domande per la guida (la sezione "Come arrivare" di Wikivoyage), non comandi.

Anche una condizione dopo la destinazione fa della frase una domanda: «se», «quando», «perché», «mentre», «if», «when», «because» o «while» in minuscolo. Così "Come arrivo in centro se parcheggio al P1" va all'assistente, invece di far cercare al Navigatore il luogo «centro se parcheggio al P1».

Lo stesso vale per una partenza nella frase: «da», «dal», «dalla», «dall'» e le altre forme, o «from», in minuscolo. "Come arrivo da Barcellona?" e "Come vado dall'aeroporto al centro?" vanno all'assistente, che risponde con la sezione "Come arrivare" della guida. Con la maiuscola «Da» resta nel nome ("portami Da Mario").

"Percorso", "naviga", "indicazioni", "route", "directions" e "navigate" sono anche parole comuni. Valgono come comando solo se, tolto il modo, segue una preposizione di destinazione ("percorso a piedi per il Colosseo", "route to Termini"). Così "Percorso consigliato di 3 giorni a Roma?" o "Indicazioni sui vaccini?" restano domande.

Dopo "per", "for" o "to" non sono una destinazione un verbo di un elenco chiuso ("ottenere", "prenotare", "get a visa") e una durata ("per 3 giorni", "for 3 days"). L'elenco è chiuso perché la desinenza dell'infinito c'è anche nei nomi di luogo ("Torre del Greco", "Sestriere").

### Grammatica provata e scartata

È stato provato anche il modello sul dispositivo con una grammatica GBNF per ripulire la destinazione. GBNF è il formato di grammatica di llama.cpp che obbliga il modello a scrivere solo testo valido, qui JSON (`setGrammar` nel codice nativo). Su 34 frasi di prova in italiano e inglese (`NavigationGrammarDeviceTest`) il modello non ha fatto meglio delle sole regole: 32 su 34 con il modello 0,8B, 31 con il 2B, 32 con le regole. Per questo l'assistente usa solo le regole. La grammatica resta disponibile nel codice nativo.

## In inglese

Con l'app in inglese, istruzioni al modello, testo di ripiego e citazioni sono in inglese, e il contesto viene dalle guide inglesi. Il catalogo sa in che lingua risponde ogni modello (`language`). **In inglese la lista mostra solo i modelli con supporto all'inglese**: gli **Ufficiali** e i tre Addestrati sulle guide in inglese (0,8B, 2B e 4B, dataset v12, sulle guide inglesi e sui consigli di viaggio del Governo del Canada e del FCDO).

Con l'app in inglese il predefinito di ogni fascia è l'addestrato inglese, che rifiuta molto più spesso dell'Ufficiale le domande a cui la guida non risponde. Chi ha già scaricato un Ufficiale lo mantiene finché non sceglie l'altro. Le impronte degli addestrati inglesi sono nel catalogo dell'APK e in `app-status.json` (vedi [[Pubblicazione|Pubblicazione]]).

Un modello addestrato in italiano, scelto prima, non vale con l'app in inglese. L'app usa un modello già scaricato adatto alla lingua, altrimenti il predefinito della fascia (`selectedModelId`). Il file resta sul dispositivo e si elimina da Spazio di archiviazione.

Il prompt italiano resta identico, carattere per carattere, a quello usato per l'addestramento, e un test lo controlla.

## Licenze

I pesi addestrati sono **CC BY-SA 4.0**, perché possono ripetere frasi di Wikivoyage e Wikipedia. L'elenco delle pagine usate (`ATTRIBUTION.tsv`) è pubblicato accanto a ogni modello. I testi di Viaggiare Sicuri (Farnesina) sono esclusi dai pesi pubblici, perché la loro licenza non è verificata.

## Limiti noti

- La qualità dipende dalle sezioni scelte per il contesto: a volte la ricerca sceglie quella sbagliata e la risposta è incompleta.
- L'assistente risponde nella lingua dell'app, non in quella della domanda. Con l'app in italiano risponde in italiano anche alle domande in inglese. I modelli addestrati in italiano rispondono in italiano anche con l'app in inglese, e per questo in inglese la lista non li mostra.
- Dopo un cambio di lingua, se tra i modelli scaricati nessuno risponde nella lingua nuova e c'è un modello addestrato nell'altra, un foglio (`ModelLanguageNoticeHost` in `app`) propone il modello addestrato nella lingua nuova. È della stessa taglia se la RAM del dispositivo lo mostra nella lista, altrimenti è il predefinito (`LlmModelCatalog.defaultFor`). Il foglio non scarica niente da solo: «Scarica» sceglie il modello e avvia il download come la lista dei modelli. Una risposta, «Scarica» o «Non ora», vale per quella lingua fino al cambio successivo.
