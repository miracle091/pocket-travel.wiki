# Assistente IA

## Come risponde

L'assistente non "sa" le cose da solo: **cerca nella guida del paese, nelle guide delle sue città e nelle note personali** (ricerca full-text nel database, ordinata per pertinenza: le parole rare contano di più e il titolo della sezione conta tre volte; il nome della regione non entra nella ricerca perché comparirebbe ovunque), mette fino a 3 sezioni, più una nota se pertinente, nella domanda al modello e gli chiede di rispondere solo con quelle, in massimo 3 frasi, dicendo chiaramente quando la guida non basta. È un RAG semplice: niente vettori, niente server.

Due modalità:

- **Sul dispositivo** – un modello scaricato sul telefono, funziona offline.
- **Online** – con una chiave API personale dell'utente; le domande vanno direttamente al servizio scelto, mai a un server nostro.

## Modelli sul telefono

- Motore: **llama.cpp** compilato nell'app (JNI), modelli in formato **GGUF** quantizzati a circa 4 bit.
- Un modello per **fascia di memoria**: 0,8B con 4 GB di RAM, 2B con 8 GB, 4B con 12 GB. Sotto i 4 GB resta solo la modalità online.
- Solo modelli **non gated** (Apache 2.0 o MIT): si scaricano senza account né token. Per questo niente Gemma.
- Due gruppi: **Ufficiali** (Qwen come li pubblicano gli autori) e **Addestrati da noi** (predefiniti), pubblicati su [huggingface.co/pockettravel](https://huggingface.co/pockettravel).

## Addestramento

- LoRA con Unsloth su una GPU AMD, poi unito al modello e convertito in GGUF Q4_K_M con una matrice d'importanza calcolata sulle domande di viaggio.
- Dataset di circa 7.300 esempi costruiti da Wikivoyage e Wikipedia in italiano, un quarto sono rifiuti ("il contesto non contiene informazioni…").
- Valutazione su 11 regioni mai viste in addestramento, con domande scritte a mano.

| Modello | Rifiuta quando la guida non risponde | Rifiuta per sbaglio domande legittime |
|---|---|---|
| Base (ufficiale) | 8-58% sulle domande riformulate | 1-9% |
| Addestrato da noi | 96-100% | 3-6% |

I modelli pubblicati (dal 28 settembre 2026, con la versione 0.8.0) sono addestrati su 12.677 esempi, con anche le pagine delle città di Wikivoyage e domande fuori tema più varie. Rispetto ai precedenti, addestrati su circa 7.300 esempi, rifiutano come prima le domande a cui la guida non risponde, anche quelle sulle città (100%). Sulle città rispondono molto più vicino alla guida (somiglianza con la risposta attesa 0,74-0,81 contro 0,44-0,56). Sui paesi il 4B migliora (0,72 contro 0,66), il 2B resta simile e lo 0,8B perde un poco (0,67 contro 0,70): per lui è prevista una prova con un addestramento più lungo.

## In inglese

Dalla prossima versione, con l'app in inglese, istruzioni al modello, testo di ripiego e citazioni sono in inglese e il contesto viene dalle guide inglesi. I modelli addestrati da noi sono tarati sull'italiano: il catalogo sa in che lingua risponde ognuno, e **in inglese la lista mostra solo quelli con supporto all'inglese**. Finché non ci saranno tre modelli addestrati in inglese (previsti, come quelli italiani) si vedono solo gli **Ufficiali**, e il predefinito è quello della stessa fascia di memoria. Chi aveva scelto un modello addestrato in italiano passa a quello; il file resta sul telefono e si elimina da Spazio di archiviazione. Il prompt italiano resta identico, carattere per carattere, a quello usato per l'addestramento (c'è un test che lo controlla).

## Licenze

I pesi addestrati sono **CC BY-SA 4.0**, perché possono ripetere frasi di Wikivoyage e Wikipedia. L'elenco delle pagine usate (`ATTRIBUTION.tsv`) è pubblicato accanto a ogni modello. I testi di Viaggiare Sicuri (Farnesina) sono esclusi dai pesi pubblici: la loro licenza non è verificata.

## Limiti noti

- La qualità dipende da quale sezione trova la ricerca: a volte sceglie quella sbagliata e la risposta è incompleta.
- Con l'app in italiano risponde in italiano anche alle domande in inglese; con l'app in inglese i modelli addestrati da noi rispondono comunque in italiano (per questo in inglese il predefinito è un modello ufficiale).
