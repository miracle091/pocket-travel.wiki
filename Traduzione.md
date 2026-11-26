# Traduzione

Italiano · [[English|Translation]]

Pocket Travel traduce in due punti distinti, con motori diversi. Sul dispositivo un traduttore offline traduce tra italiano e inglese. Nella pipeline dei dati un modello sul PC traduce in italiano parti delle guide inglesi prima della pubblicazione. I comandi sono nella [guida per sviluppatori](https://github.com/miracle091/pocket-travel/blob/main/docs/GUIDA.md) e nel [README della pipeline](https://github.com/miracle091/pocket-travel/blob/main/tools/data-pipeline/README.md).

## Traduzione sul dispositivo

### Perché bergamot-translator

Il modulo `core:translate` usa bergamot-translator, il motore di Firefox Translations di Mozilla. bergamot-translator è una libreria C++ costruita su Marian, un framework in C++ per la traduzione automatica con reti neurali (il sorgente è marian-dev). Traduce sul dispositivo, senza rete.

Il progetto non usa Google Play Services. La CI controlla che gli APK non contengano classi di Google Play Services, Firebase, librerie Play o ML Kit (vedi [[Pubblicazione|Pubblicazione#android-ciyml]]). Per questo il traduttore di ML Kit non è un'opzione.

bergamot-translator e i modelli di Firefox Translations hanno la licenza MPL-2.0. La schermata Licenze la mostra per entrambi, con il link al sorgente e gli avvisi delle librerie compilate nell'app (Marian, SentencePiece, ruy, PCRE2, zlib, Zstandard e altre). bergamot-translator non ha un AAR ufficiale: si compila da sorgente con l'NDK e CMake.

### Un modello per direzione

`BergamotTranslator` carica un modello per una direzione di traduzione, per esempio da italiano a inglese. Le due direzioni sono due modelli separati. Ogni modello ha tre file: il modello quantizzato (`.bin`), il vocabolario (`.spm`) e la lista di parole per la traduzione (`lex…bin`). Il vocabolario è lo stesso nelle due direzioni: Firefox pubblica due file identici, e l'app ne tiene uno.

Marian sceglie il formato dal suffisso del file e con un suffisso diverso si ferma: `BergamotTranslator` controlla i suffissi prima del caricamento. Il caricamento fa subito una traduzione di prova. Così un file rotto fallisce al caricamento e non alla prima traduzione, e la memoria misurata dopo il caricamento è quella reale.

Le traduzioni girano una alla volta, fuori dal thread chiamante. Il ponte JNI fa lanciare a Marian un'eccezione al posto di `std::abort()`, e nessuna eccezione C++ attraversa il confine JNI: un errore torna a Kotlin come fallimento, con il motivo nel log. I testi e i percorsi passano come byte UTF-8, perché le funzioni UTF di JNI rompono le emoji. I caricamenti e i rilasci dei modelli vanno uno alla volta, perché toccano registri comuni a tutto il processo.

### Modelli e download

I modelli sono la coppia italiano ↔ inglese di Firefox Translations, versione 3.0, variante base-memory. Vengono dalla CDN di Firefox e sono descritti nella collezione Remote Settings `translations-models-v2`. La versione è fissata in `BergamotModels` e non si legge dal registro all'avvio. Un modello nuovo arriva con un rilascio dell'app, dopo la prova sul telefono.

In Impostazioni, sotto i modelli dell'assistente, «Scarica la traduzione» scarica i sei file della coppia: 50 MB compressi, 73 MB sul dispositivo. Il download è un lavoro di WorkManager (`BergamotModelDownloadWorker`). I file vanno in `translate/`, dentro la cartella dei modelli IA.

Ogni file si controlla con due sha256 pubblicati da Firefox: quello del file compresso e quello del file decompresso. In Spazio di archiviazione la sezione «Traduzione offline» mostra lo spazio occupato e «Elimina». Se Android limita la rete dell'app, il download si ferma con lo stesso messaggio dei modelli IA (vedi [[Rete limitata da Android|Assistente-IA-modelli-e-addestramento#rete-limitata-da-android]]).

### Decompressore zstd

zstd (Zstandard) è un formato di compressione senza perdita, e Firefox pubblica i modelli come file `.zst`. La stessa libreria JNI di bergamot-translator contiene il decompressore zstd 1.5.7 (licenza BSD-3-Clause, classe `Zstd`). Si compilano solo le parti comuni e la decompressione, senza assembly, thread e formati vecchi. Il build scarica il sorgente una volta e ne controlla lo sha256.

### Build

bergamot-translator è il submodule `third-party/bergamot-translator`, fermo al commit `9271618` del 12 mag 2024. Il tag v0.4.5 non gira su ARM, e dopo quel commit il progetto non ha più rilasci. I submodule interni (marian-dev, ssplit-cpp e le librerie di Marian) si scaricano solo se il build li usa: gli altri pesano centinaia di MB. L'origine dei submodule e delle patch è descritta in [[Submodule e patch|Architettura#submodule-e-patch]].

Il submodule resta uguale all'upstream. Il CMake di `core:translate` compila una copia in `core/translate/.cache/cxx/bergamot-src`, con le patch del progetto applicate in ordine di nome. La copia viene dai commit dei submodule (`git archive`), non dai file del checkout. Con `core.autocrlf=true` i file avrebbero i ritorni a capo di Windows, e le patch non si applicherebbero. La copia si rifà solo quando cambiano i commit, le patch o il CMake. Un lock impedisce che le due ABI la rifacciano insieme.

La LGPL (GNU Lesser General Public License) è una licenza copyleft: chi distribuisce una libreria LGPL compilata nell'app deve permettere di sostituirla. La copia esclude i file `nonbreaking_prefixes` di ssplit-cpp, che sono LGPL-2.1. Senza quei file il motore scrive un avviso e funziona lo stesso. Eigen si compila con `EIGEN_MPL2_ONLY`: nessun suo header LGPL entra nel build.

ssplit-cpp scaricherebbe PCRE2 da GitHub durante la compilazione, senza controllo dell'impronta e con le due ABI nella stessa cartella. Il CMake scarica invece PCRE2 10.39 una volta, con lo sha256.

La release compila solo arm64-v8a, il debug anche x86_64 per l'emulatore. Su arm64 il calcolo delle matrici usa ruy, su x86_64 intgemm. Su x86_64 serve `USE_WASM_COMPATIBLE_SOURCE`, perché senza Marian non ha un sgemm in virgola mobile e si ferma durante l'esecuzione. Senza simboli di debug (`-g0`) le librerie pesano decine di MB in meno. I simboli delle librerie statiche restano interni a `libbergamot-jni.so`.

Una patch che non si applica fa fallire il build con il suo nome. `git apply` esce senza errore anche quando salta tutti i file: il CMake controlla che esista `git_revision.h`, un file che solo la patch 0006 crea. La CI controlla prima del build che le patch si applichino e avvisa, senza fallire, quando una patch risulta già nel submodule.

### Patch

Le patch di bergamot-translator sono undici, in `third-party/patches/bergamot-translator`. Ogni patch dice nella descrizione la PR o l'issue upstream («Upstream:») e quando si toglie («Da togliere quando:»). marian-dev e bergamot-translator non hanno commit dal 12 mag 2024, ssplit-cpp dal 7 ago 2023. Dove la tabella dice «nessuna», la ricerca su GitHub del 17 nov 2026 non ha trovato PR o issue.

| Patch | Cosa cambia | Upstream | Da togliere quando |
|---|---|---|---|
| `0001-marian-faiss-pmmintrin` | Aggiunge `<pmmintrin.h>` in `faiss/VectorTransform.cpp`, dove c'è SSE: con il clang dell'NDK 29 su x86_64 non compila | issue 113 di browsermt/marian-dev, aperta, senza correzione | marian-dev include l'header, o il build non usa più faiss |
| `0002-marian-pathie-api26` | pathie-cpp usa iconv e `glob()`, che l'NDK ha solo da API 28; il minSdk è 26. Sotto API 28 la conversione restituisce la stringa com'è e `glob` un elenco vuoto | nessuna | il minSdk sale ad API 28, o pathie-cpp non usa più iconv e `glob()` |
| `0003-sentencepiece-constexpr` | In `trainer_interface.cc` un `constexpr` fuori dall'intervallo dell'enum diventa `const`: con il clang dell'NDK 29 non compila | nessuna su google/sentencepiece; marian-dev usa un sentencepiece vecchio | marian-dev passa a un sentencepiece che compila con l'NDK in uso |
| `0004-ssplit-pcre2-generatore` | Passa al progetto figlio di PCRE2 il generatore Ninja del genitore: senza, su Windows prende Visual Studio e la compilazione per Android fallisce | nessuna su browsermt/ssplit-cpp | `FindPCRE2.cmake` passa il generatore, o il build non usa più PCRE2 interno |
| `0005-marian-senza-git-submodule` | Toglie il `git submodule update` lanciato a ogni configurazione: dalla copia git risale al repository del progetto e, con due ABI in parallelo, fallisce sul lock | nessuna | marian-dev non aggiorna più i submodule da CMake, o il build compila da una copia con `.git` |
| `0006-marian-senza-git-revision` | Sostituisce la generazione di `git_revision.h` con un valore fisso: la copia non ha `.git`. Il file serve anche a controllare che le patch siano applicate | nessuna | marian-dev non richiede `.git` per la versione, o il build compila da una copia con `.git` |
| `0007-marian-tensor-allocator-grow` | Fa crescere il workspace a blocchi da 1 MB invece che da 128 MB, e il picco di memoria scende. Mozilla lo fa solo per WASM | commit 724fc93 di mozilla/translations (PR 1135), solo con WASM | marian-dev riduce il blocco anche per Android, o il picco non conta più |
| `0008-marian-logger-riusabili` | Riusa i logger `general` e `valid` se esistono già: un secondo modello nello stesso processo fermava il processo | la stessa modifica in tetherto/qvac-ext-marian-dev; nessuna PR aperta dal progetto | marian-dev riusa i logger registrati, o il progetto carica un solo modello per processo |
| `0009-memoria-al-caricamento` | Libera la copia del modello dopo il caricamento. Mozilla misura da 99 MB in meno con il modello tiny a 323 MB in meno con il base | commit 724fc93 di mozilla/translations (PR 1135) | marian-dev include i byte condivisi e `clearItems()`, o la memoria al caricamento non conta più |
| `0010-marian-version-nella-build-dir` | Scrive `project_version.h` nella cartella di build di ogni ABI e non nella copia dei sorgenti, che le due ABI condividono | nessuna | marian-dev scrive il file nella cartella di build, o la copia non è più condivisa tra le ABI |
| `0011-marian-niente-gestori-di-errore` | Su Android non installa i gestori di `SIGSEGV`, `SIGFPE` e `set_terminate` di Marian: un crash di llama.cpp o MapLibre diventerebbe un blocco o un `SIGABRT` fuorviante | nessuna | marian-dev non installa i gestori dalla libreria, o Marian non gira più nel processo dell'app |

La patch 0009 ha un costo. Dopo il primo caricamento la copia del modello letta dal file non c'è più, e un secondo backend dello stesso modello non si crea. Il progetto usa un solo backend per modello (`BlockingService`). La patch 0009 non riprende dal commit di Mozilla i log di debug, `MemoryBundle::clear()` (liberava due volte la stessa memoria) e lo script di build per WASM.

### Stato attuale

Il codice di `main`, non ancora in una release, contiene il download e l'eliminazione della coppia di modelli e le voci della schermata Licenze. Nessuna schermata dell'app usa ancora `BergamotTranslator`: lo usa solo il test sul dispositivo di `core:translate`. La schermata per tradurre arriva con una versione successiva.

«Traduci» nel foglio di Chiedi all'assistente non usa bergamot-translator. La domanda va al modello dell'assistente (vedi [[Chiedi all'assistente da altre app|Assistente-IA#chiedi-allassistente-da-altre-app]]).

### Alternative scartate

- ML Kit: è una libreria di Google, e la CI rifiuta gli APK con le sue classi.
- Il tag v0.4.5 di bergamot-translator: non gira su ARM.
- La versione dei modelli letta dal registro di Firefox all'avvio: un modello nuovo non provato arriverebbe sui telefoni senza un rilascio dell'app.
- Le modifiche dentro il submodule: con le patch a parte il build resta riproducibile, e un aggiornamento è un cambio di commit.

### Limiti della traduzione sul dispositivo

- Non c'è ancora una schermata per tradurre.
- Le lingue sono solo italiano e inglese.
- La traduzione è automatica e può contenere errori, come dice la nota della schermata Licenze.
- Un modello ha un solo backend, per la patch 0009.
- Senza i file `nonbreaking_prefixes` il motore scrive un avviso.
- La release contiene la libreria solo per arm64-v8a.

## Traduzione delle guide nella pipeline

### Cosa si traduce

Le guide inglesi contengono i consigli di viaggio del Governo del Canada da travel.gc.ca (vedi [[Consigli di viaggio nelle guide inglesi|Dati-e-pacchetti#consigli-di-viaggio-nelle-guide-inglesi]]). `translate_guides.py` traduce in italiano, paragrafo per paragrafo, le quattro sezioni per tutti della guida inglese che la passata `en` pubblica. Le sezioni sono Sicurezza, Leggi e cultura, Catastrofi naturali e clima, Salute, ognuna con «(Governo del Canada)» nel titolo.

Le sezioni per i soli canadesi non si traducono: requisiti d'ingresso, indirizzi e numeri restano nella guida inglese (vedi [[Sezioni per una sola nazionalità|Dati-e-pacchetti#sezioni-per-una-sola-nazionalità]]). Le sezioni di Wikipedia non si traducono mai: vengono dalla voce nella lingua della guida.

`generateGuides` aggiunge le sezioni tradotte in fondo alla guida italiana, dopo le sezioni di Wikivoyage. I titoli sono fissi, perché il modello fuori contesto li sbaglia. Le sezioni tradotte hanno `translated = 1`, una colonna che le app vecchie ignorano. L'app copia la colonna in `region.db` (versione 24 dello schema). Nelle Fonti della guida scrive «tradotta automaticamente» accanto al sito della pagina da cui viene la sezione. La schermata Licenze ha una nota sulle sezioni tradotte e nomina il modello.

### Index-Translate-9B

Il modello è Index-Translate-9B, con licenza Apache 2.0, in formato GGUF quantizzato Q4_K_M. GGUF è il formato dei modelli di llama.cpp. Il modello gira su llama-server, il server HTTP di llama.cpp, sulla GPU del PC.

La scelta viene da una revisione cieca del 31 ott 2026, su testo misto di Wikivoyage e del Governo del Canada. Index-Translate-9B ha avuto lo 0,3% di frasi con difetti gravi. Il prompt chiede il registro impersonale e porta regione e categoria. llama-server traduce più blocchi di paragrafi insieme, con una cache KV comune.

Ogni sezione tradotta registra in `translatedBy` l'id del modello che l'ha tradotta. Il campo dice quale modello ha scritto un testo, come chiede l'AI Act. Le guide si ripubblicano anche quando cambia solo il modello che ha tradotto una sezione.

Il generatore del dataset di addestramento dell'assistente accetta solo le sezioni tradotte da un modello con una licenza verificata: opus-mt, Gemma 4 e Index-Translate. Restano fuori Gemma 3 e TranslateGemma: con i Gemma Terms of Use (1.1(e)(iii)) un modello addestrato sui loro testi diventa un derivato. Restano fuori anche le sezioni senza `translatedBy`, tradotte prima del campo, il cui modello è ignoto. Il dataset è descritto in [[Modelli e addestramento|Assistente-IA-modelli-e-addestramento#dataset]].

### MarianMT

MarianMT è il nome dei modelli di traduzione di Helsinki-NLP costruiti con Marian. La pipeline usa `opus-mt-tc-big-en-it` e `opus-mt-tc-big-it-en` (CC BY 4.0), eseguiti con CTranslate2 in int8 sulla CPU. Fino a Index-Translate i consigli canadesi si traducevano con MarianMT.

Una revisione a campione del 9 ott 2026 ha controllato una per una 1786 frasi tradotte dall'inglese, per omissioni, aggiunte, numeri e senso. Con MarianMT il 21% delle frasi delle sezioni di Wikivoyage aveva errori critici o gravi, contro il 5,8% di quelle del Governo del Canada. Gli errori vengono dalle parole ambigue: «Muggings» diventava «I muggini», «tip» diventava «consigliare».

Con MarianMT il confronto con le sezioni di Wikivoyage resta spento (`WIKIVOYAGE_SECTIONS`), nelle due direzioni e per le città. Il motore di Index-Translate traduce solo le guide dall'inglese all'italiano.

### Dichiarazione della traduzione automatica

L'AI Act è il regolamento europeo sull'intelligenza artificiale. L'articolo 50(4) chiede di dichiarare su ogni contenuto, non solo nelle Fonti, un testo su sicurezza, salute e leggi pubblicato da un'IA. L'obbligo vale finché il testo non ha una revisione umana completa con responsabilità editoriale; i controlli a campione non bastano. Sotto il titolo di ogni sezione tradotta compare quindi «Tradotta automaticamente con un modello IA, con revisione parziale».

### Controlli delle traduzioni

- Il registro si controlla con Morph-it!, un lessico morfologico dell'italiano. Una traduzione che dà del tu o del voi al lettore torna al modello per la forma impersonale. La riscrittura resta solo se cambia poco oltre alle parole segnalate.
- Il 9 ott 2026 sono state rivedute una per una le 495 frasi più frequenti, circa metà del testo. `translation-corrections.en-it.tsv` contiene le 268 che andavano corrette. Queste traduzioni prevalgono sul modello e non passano dal controllo automatico.
- Il controllo automatico scarta le frasi con « ⁇ », il segno di un carattere che il modello non conosce (cirillico, simboli di valuta, alcune lettere accentate). Così quelle frasi non escono mai storpiate.
- Un paragrafo con numeri diversi dall'originale o con una lunghezza fuori misura non si salva. Il controllo dei numeri accetta le forme italiane: gli orari («8 p.m.» e «20:00»), «24/7» come «24 ore su 24, 7 giorni su 7», i secoli («19th century» e «XIX secolo» o «Ottocento»), i decenni («1990s» e «anni '90»), le migliaia scritte in altro modo e i numeri fino a 12 in lettere.
- Le frasi non si dividono dopo abbreviazioni come «U.S.» e «St.». La regola vale nella traduzione, nel filtro dei consigli della guida inglese e nel dataset SFT tradotto.

### Sezioni di Wikivoyage tradotte

Dove la guida inglese è più ricca, la sezione inglese tradotta con Index-Translate prende il posto della categoria italiana. È più ricca quando la sezione italiana è assente, sotto 300 caratteri o lunga meno della metà. Le sezioni tradotte usano i titoli che le guide italiane hanno già: «Get in» diventa «Come arrivare».

Si confrontano solo le sezioni di Wikivoyage, non Wikipedia né i consigli dei governi. Le Frasi utili inglesi si traducono quando sono prosa su lingue e dialetti. Un elenco di frasi resta fuori, perché la pronuncia è scritta per chi parla inglese. I Fatti rapidi inglesi non si traducono: la pipeline li costruisce da quelli italiani. Le sezioni compaiono quando l'asset delle traduzioni le contiene.

Le guide inglesi non hanno sezioni tradotte dall'italiano: vengono dalle pagine di Wikivoyage in inglese (vedi [[Due lingue|Dati-e-pacchetti#due-lingue]]).

### Traduzione sul PC

La traduzione gira sul PC, sotto `gpu_lock.py`, che lascia alla GPU un lavoro alla volta (vedi [[Un lavoro alla volta sulla GPU|Assistente-IA-modelli-e-addestramento#un-lavoro-alla-volta-sulla-gpu]]). Non parte se un altro processo, per esempio l'emulatore Android, occupa più del 10% della memoria della GPU; l'opzione `--max-vram-held` alza la soglia. I comandi sono nel README di `tools/data-pipeline`, sezione «Città, guide e dataset di addestramento».

publish-regions gira sui runner `ubuntu-24.04` di GitHub, che non hanno una GPU. Il primo giro sui consigli canadesi ha richiesto più di tre ore anche con la GPU. Il workflow quindi non traduce: legge le traduzioni fatte sul PC.

Ogni paragrafo va sul disco appena tradotto. Un'interruzione non perde il lavoro fatto, e la stessa chiamata riprende da dove era arrivata. Un blocco che non riesce non ferma gli altri. Sul PC la traduzione non ha un tetto di tempo.

### Tempi misurati

- Il primo giro sui consigli canadesi: 18.752 paragrafi in 206,5 minuti su RX 7700 XT, con Vulkan e un blocco alla volta.
- Su 752 paragrafi di prova quattro blocchi insieme impiegano 3,5 minuti invece di 8–9, uguale con ROCm e con Vulkan. Le traduzioni cambiano poco tra le prove: per lo più l'ordine della frase o una forma impersonale diversa.

### Asset `guide-translations`

Il file delle traduzioni ha una riga JSON per paragrafo: la chiave (sha1 della direzione e del paragrafo inglese), la traduzione, il modello e la versione del prompt. Un file contiene le traduzioni di un solo modello. Lo stesso file fa da cache per i giri successivi sul PC.

Il file va a mano, compresso, nell'asset `guide-translations.en-it.jsonl.xz` della release `guide-translations`. publish-regions lo scarica e lo applica alle sezioni di travel.gc.ca che la passata inglese pubblica, quindi dopo le guide inglesi. Lo stesso asset porta le sezioni di Wikivoyage tradotte. Il lato del workflow è descritto in [[Traduzione delle guide, in Pubblicazione|Pubblicazione#traduzione-delle-guide]].

Tutto gira con la variabile del repository `TRANSLATE_GUIDES` uguale a `true`, oggi accesa. Il passo non è mai bloccante: senza motore, modello o tempo la guida esce com'è. Spegnendo la variabile, i consigli tradotti già pubblicati restano, senza aggiornamenti.

### Paragrafi nuovi

I paragrafi che il file non traduce ancora finiscono nell'artifact `guide-translations-missing` del job, cioè in un file allegato all'esecuzione. Sono i paragrafi inglesi nuovi o cambiati dopo l'ultimo giro sul PC, e le traduzioni scartate dal controllo dei numeri, che vanno rilette a mano.

Una categoria con un paragrafo senza traduzione non usa la traduzione nuova. Per i consigli canadesi resta la traduzione già pubblicata; la prima volta la categoria resta fuori dalla guida italiana. Per le sezioni di Wikivoyage resta la sezione italiana. La traduzione nuova entra quando il paragrafo si traduce sul PC e l'asset si ricarica.

### Città

publish-regions prepara MarianMT anche per le guide delle città (azione `setup-translation`), con un tetto di 120 secondi per ogni `cities.db` e di 40 minuti per shard. Con il confronto delle sezioni di Wikivoyage spento per MarianMT, oggi le città non ricevono sezioni tradotte. Una città si abbina alla pagina nell'altra lingua con l'elemento Wikidata comune, perché il titolo cambia spesso (Venezia, Venice).

### Limiti della traduzione delle guide

- Le traduzioni vanno solo dall'inglese all'italiano.
- Un paragrafo nuovo o cambiato entra nella guida italiana solo dopo un giro sul PC e il caricamento a mano dell'asset.
- La revisione umana è parziale: 268 frasi corrette su 495 rivedute, circa metà del testo.
- Le guide delle città non hanno sezioni tradotte.
- Le Frasi utili in forma di elenco non si traducono.
