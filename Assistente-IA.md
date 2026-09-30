# Assistente IA

## Come risponde

L'assistente non "sa" le cose da solo: **cerca nella guida del paese, nelle guide delle sue città e nelle note personali** (ricerca full-text nel database, ordinata per pertinenza: le parole rare contano di più e il titolo della sezione conta tre volte; il nome della regione non entra nella ricerca perché comparirebbe ovunque), mette fino a 3 sezioni, più una nota se pertinente, nella domanda al modello e gli chiede di rispondere solo con quelle, in massimo 3 frasi, dicendo chiaramente quando la guida non basta. È un RAG semplice: niente vettori, niente server.

Due modalità:

- **Sul dispositivo** – un modello scaricato sul telefono, funziona offline.
- **Online** – con una chiave API personale dell'utente; le domande vanno direttamente al servizio scelto, mai a un server nostro. Se il servizio risponde che il modello scelto non esiste (HTTP 404, o 400 che parla del modello) l'app mostra un messaggio apposito che invita a correggerne il nome o a scegliere Automatico; gli altri errori restano generici.

## Modelli sul telefono

- Motore: **llama.cpp** compilato nell'app (JNI), modelli in formato **GGUF** quantizzati a circa 4 bit. Un test sul dispositivo (`LlamaEngineDeviceTest`) carica un modello vero, genera testo e verifica il recupero dopo un file non valido: il modello (~530 MB) non sta nel repository e va copiato a mano.
- Un modello per **fascia di memoria**: 0,8B con 4 GB di RAM, 2B con 8 GB, 4B con 12 GB. Sotto i 4 GB resta solo la modalità online.
- Solo modelli **non gated** (Apache 2.0 o MIT): si scaricano senza account né token. Per questo niente Gemma.
- Due gruppi: **Ufficiali** (Qwen come li pubblicano gli autori) e **Addestrati da noi** (predefiniti), pubblicati su [huggingface.co/pockettravel](https://huggingface.co/pockettravel).

## Addestramento

- LoRA con Unsloth (i modelli pubblicati sono addestrati su una GPU AMD), poi unito al modello e convertito in GGUF Q4_K_M con una matrice d'importanza calcolata sulle domande di viaggio.
- Dataset di circa 7.300 esempi costruiti da Wikivoyage e Wikipedia in italiano, un quarto sono rifiuti ("il contesto non contiene informazioni…").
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

## In inglese

Dalla versione 0.9.0, con l'app in inglese, istruzioni al modello, testo di ripiego e citazioni sono in inglese e il contesto viene dalle guide inglesi. I modelli addestrati da noi sono tarati sull'italiano: il catalogo sa in che lingua risponde ognuno, e **in inglese la lista mostra solo quelli con supporto all'inglese**. Finché non ci saranno tre modelli addestrati in inglese (previsti, come quelli italiani) si vedono solo gli **Ufficiali**, e il predefinito è quello della stessa fascia di memoria. Chi aveva scelto un modello addestrato in italiano passa a quello; il file resta sul telefono e si elimina da Spazio di archiviazione. Il prompt italiano resta identico, carattere per carattere, a quello usato per l'addestramento (c'è un test che lo controlla).

## Licenze

I pesi addestrati sono **CC BY-SA 4.0**, perché possono ripetere frasi di Wikivoyage e Wikipedia. L'elenco delle pagine usate (`ATTRIBUTION.tsv`) è pubblicato accanto a ogni modello. I testi di Viaggiare Sicuri (Farnesina) sono esclusi dai pesi pubblici: la loro licenza non è verificata.

## Limiti noti

- La qualità dipende da quale sezione trova la ricerca: a volte sceglie quella sbagliata e la risposta è incompleta.
- Con l'app in italiano risponde in italiano anche alle domande in inglese; con l'app in inglese i modelli addestrati da noi rispondono comunque in italiano (per questo in inglese il predefinito è un modello ufficiale).
