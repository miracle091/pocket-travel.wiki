# Accessibilità e voce

Italiano · [[English|Accessibility-and-voice]]

Questa pagina spiega le scelte per chi usa l'app con TalkBack, con il testo grande o in sedia a rotelle, e le funzioni con la voce: guida vocale del Navigatore, vibrazione a piedi, domanda dettata e lettura ad alta voce. Le scelte sulla privacy di microfono e voci sono in [[Privacy e sicurezza|Privacy-e-sicurezza#microfono]].

## Accessibilità dell'app

### TalkBack e semantica

TalkBack è il lettore dello schermo di Android: legge ad alta voce l'elemento toccato e si comanda con i gesti. In Compose quello che TalkBack legge viene dalla semantica, cioè le informazioni che ogni elemento passa ai servizi di accessibilità: testo, ruolo, stato, titolo.

Un'icona senza testo ha una content description, il testo che TalkBack legge al suo posto. Le icone accanto a un testo che dice già la stessa cosa hanno la descrizione vuota (`contentDescription = null`), perché TalkBack non la ripeta.

I titoli delle schermate e delle sezioni sono segnati come intestazioni (`semantics { heading() }`). Con TalkBack si salta così da una sezione all'altra senza scorrere ogni riga.

Alcuni elementi si leggono come una frase sola (`clearAndSetSemantics`). Un giorno del meteo dice giorno, tempo, massima, minima e probabilità di pioggia. Una riga della tabella climatica dice il mese con i suoi valori, e l'intestazione della tabella, solo visiva, si salta. L'indicatore del primo avvio dice "Passo X di Y".

Le righe che si aprono (continenti nell'elenco delle nazioni, regioni di una nazione, gruppi di Spazio di archiviazione) dicono il loro stato, aperto o chiuso (`stateDescription`), e l'azione del tocco.

Nei filtri della mappa il testo "Mostra tutto" o "Nascondi tutto" resta come descrizione per TalkBack delle icone a occhio. Le partenze successive di una fermata ("10:50 +3") si leggono per esteso ("10:50 in ritardo di 3 minuti"), come descritto in [[Ritardi nel riquadro|Mezzi-pubblici#ritardi-nel-riquadro]].

### Testi che cambiano

Una regione live è un elemento che TalkBack rilegge da solo quando il suo testo cambia. L'app le usa dove un risultato compare lontano dal punto toccato: errori di download e di importazione dei modelli, rete stradale mancante, risultato del calcolo di un percorso, ricerca di altri percorsi.

La risposta dell'assistente è una regione live solo quando è completa. Durante la scrittura del testo TalkBack rileggerebbe ogni aggiornamento (vedi [[Testi parziali|Assistente-IA-modelli-e-addestramento#testi-parziali]]).

### Mappe nascoste a TalkBack

Nel pianificatore e nella navigazione passo passo la mappa è solo visiva: il percorso è anche nel testo delle svolte. La View di MapLibre è esclusa da TalkBack (`IMPORTANT_FOR_ACCESSIBILITY_NO_HIDE_DESCENDANTS`). Con il solo `clearAndSetSemantics` di Compose TalkBack la leggerebbe comunque, e per prima, prima dei campi di partenza e arrivo.

### Dimensione dei pulsanti

I componenti di Material 3 hanno già un'area di tocco di almeno 48×48 dp. Le righe e i pulsanti disegnati dall'app (riquadri delle allerte e del meteo, domande suggerite, link delle vaccinazioni, numeri di emergenza, fonte della tabella climatica) hanno la stessa misura minima (`heightIn(min = 48.dp)` o `size(48.dp)`).

### Contrasto e colori

WCAG (Web Content Accessibility Guidelines) sono le linee guida del W3C sull'accessibilità dei contenuti. Il livello AA chiede un contrasto di almeno 4,5:1 per il testo normale e di 3:1 per gli elementi grafici.

Il tema dell'app ha sei schemi di colori: chiaro e scuro, ognuno con contrasto standard, medio e alto. Da Android 14 l'app sceglie lo schema secondo il contrasto delle impostazioni di sistema (`UiModeManager.contrast`): alto da 0,66, medio da 0,33. I colori del sistema (colore dinamico, da Android 12) seguono già da soli quell'impostazione.

I test di `core:ui` controllano i colori dell'app a ogni build:

- in tutti e sei gli schemi, le coppie colore e testo sopra hanno almeno 4,5:1 (`ColorSchemesTest`);
- negli schemi ad alto contrasto, testo e superficie, e testo e sfondo, hanno almeno 7:1;
- il glifo bianco dei segnalini ha almeno 3:1 su ogni colore delle categorie (`PoiColorsTest`).

Verifica del 2 ott 2026: tutti i colori del Navigatore e dei distintivi superano il contrasto WCAG AA. Il distintivo blu scuro ha 6,6:1 sul fondo chiaro della mappa e 5,1:1 sull'acqua.

### Tema scuro

L'app segue il tema del dispositivo. L'interruttore "Tema scuro" (Impostazioni → Aspetto) la tiene sempre scura, anche con il dispositivo in tema chiaro. Le mappe usano lo stile scuro quando il tema è scuro, con la stessa regola in ogni schermata (la luminosità della superficie del tema).

### Testo grande

I testi usano la scala tipografica di Material 3, in `sp`, e crescono con la dimensione del carattere di Android. L'app non ha una regola propria per il testo grande.

<img src="https://raw.githubusercontent.com/wiki/miracle091/pocket-travel/images/testo-grande.png" width="270" alt="Guida di Monaco con il testo al 200%: i riquadri dei numeri di emergenza e delle ambasciate vanno a capo senza tagliare il testo, e le icone di telefono, sito ed email restano accanto all'indirizzo" />

Verifica del 2 ott 2026: con il testo al 200% il Navigatore (ricerca, pianificatore, foglio del percorso, navigazione passo passo) non taglia nulla di essenziale. Solo i nomi lunghi nei Recenti finiscono con "…".

## In sedia a rotelle

La casella "In sedia a rotelle" si sceglie al primo avvio o in Impostazioni → Modi di spostarsi. Vale in ogni modo di spostarsi, non solo a piedi.

### Mappa e filtri

Con la casella attiva:

- la mappa nasconde i posti che OpenStreetMap segna come non accessibili in sedia a rotelle (tag `wheelchair=no`);
- i posti accessibili hanno un distintivo sul segnalino: pieno se accessibili, vuoto se solo in parte (`wheelchair=limited`);
- nei filtri c'è "Solo posti accessibili"; con la categoria dei bagni diventa "bagni accessibili";
- compaiono i parcheggi per disabili (stalli con `parking_space=disabled` o `capacity:disabled`); senza la casella restano nascosti come gli altri stalli singoli.

Il distintivo è disegnato dentro l'icona del segnalino. Così, se MapLibre nasconde un segnalino sovrapposto, sparisce anche il distintivo.

Le scelte sui posti accessibili si applicano nella query, prima di scegliere i segnalini da mostrare (vedi [[Segnalini|Mappa#segnalini]]). Per lo stesso motivo i parcheggi per disabili non occupano celle.

### Stazioni e fermate

Nel riquadro di una stazione (treno, metropolitana, autobus, traghetto) l'accessibilità ha due righe, ognuna con la sua fonte:

- "Stazione", dal tag OSM `wheelchair`;
- "Fermata dei mezzi", dal GTFS della rete (`wheelchair_boarding`).

GTFS è il formato in cui gli enti pubblicano linee, fermate e orari dei mezzi pubblici. Le due fonti descrivono cose diverse e possono non coincidere. A Milano Sant'Ambrogio la stazione è accessibile e la rete segna la fermata come non accessibile. Gli altri posti hanno una riga sola.

La riga della fermata e quella di ogni partenza (`wheelchair_accessible` della corsa) compaiono solo con "In sedia a rotelle", e solo se la rete le indica. Le reti pubblicate prima che la pipeline aggiungesse queste colonne non le hanno.

### Percorsi a piedi in sedia a rotelle

Un profilo BRouter (file `.brf`) è lo script che dà a ogni strada un costo secondo il modo. A piedi con "In sedia a rotelle" il percorso usa un profilo apposito, `wheelchair.brf`, derivato da quello della distanza più breve a piedi:

- niente scale, salvo con una rampa per sedie a rotelle (`ramp:wheelchair=yes`);
- niente strade e nodi con `wheelchair=no`;
- niente tornelli, scalette e cancelli a passaggio stretto;
- costano di più sampietrini, ghiaia, fondi rovinati, sentieri senza un fondo compatto, pendenze oltre il 6% e cordoli alti.

La pendenza viene dal tag `incline` di OSM, non dai dati di elevazione.

Con "Consenti alcuni gradini" le scale sono molto penalizzate invece che vietate: una scalinata di 15 m vale come una deviazione di 300 m. È la variabile del profilo `allow_steps`, passata a BRouter come `profile:allow_steps=1`.

I dati OSM su scale, cordoli e fondi sono incompleti, e il percorso può comunque avere ostacoli. Sotto l'interruttore la schermata ricorda che, escludendo le scale, i percorsi possono risultare incompleti.

Con la rete stradale solo auto, in sedia a rotelle il Navigatore lo dice e propone di scaricare quella completa (vedi [[Rete stradale|Mappa#rete-stradale]]).

## Navigazione passo passo

La guida vocale, la vibrazione e gli annunci di TalkBack servono a seguire la navigazione senza guardare lo schermo. Il resto della navigazione è in [[Navigazione passo passo|Mappa#navigazione-passo-passo]].

### Guida vocale

La guida vocale si attiva in Impostazioni e con il pulsante con l'altoparlante accanto a "Termina"; è attiva di default. La sintesi vocale (TTS, text-to-speech) è il motore di Android che trasforma un testo in voce. La voce di sistema installata sul telefono dice le indicazioni nella lingua dell'app, senza rete, anche a schermo spento. Mentre parla abbassa la musica.

Il motore di sintesi resta acceso per tutta la navigazione, perché accenderlo a ogni frase costerebbe tempo. A fine navigazione si spegne dopo la frase in corso, così l'arrivo si sente anche se la navigazione si chiude subito.

Per ogni svolta ci sono al più due frasi:

| Frase | Esempio | A piedi | In bici | In auto |
|---|---|---|---|---|
| Preavviso | "Tra 200 metri, gira a sinistra in Via Roma" | 50 m | 100 m | circa 20 secondi prima, almeno 150 m |
| Svolta | "Gira a sinistra" | 10 m | 20 m | circa 4 secondi prima |

Se la svolta dopo è più vicina della distanza del preavviso, le due si dicono insieme ("Gira a sinistra, poi gira a destra") e la seconda non ha un suo preavviso. Se è entro la distanza della svolta, non ha nemmeno la sua frase.

Dopo una svolta, con la prossima lontana, la voce dice "Prosegui per 2 chilometri". All'arrivo dice "Destinazione raggiunta". Fuori percorso tace.

All'avvio della navigazione le voci installate si provano, dalla migliore, sintetizzando una sillaba in un file. Si usa la prima che parla. Senza questa prova una voce che Android dà per installata ma che non si apre lascerebbe la navigazione muta: sull'emulatore succede con la voce inglese migliore.

La navigazione usa solo voci installate, mai voci online. Senza una voce installata nella lingua dell'app che parli, compare un avviso sotto la svolta. Le voci si aggiungono nelle impostazioni della sintesi vocale di Android.

### Vibrazione a piedi

La vibrazione a piedi (Impostazioni, attiva di default) serve a seguire la navigazione con il dispositivo in mano senza guardarlo. Alla svolta dà:

- un impulso lungo per la sinistra;
- due brevi per la destra;
- uno breve per dritto, inversione e rotonda;
- tre brevi all'arrivo e a ogni tappa raggiunta.

La rotonda ha l'impulso breve perché la sua uscita non è un lato. In bici e in auto la vibrazione non c'è: lì non si sente o distrae.

La vibrazione usa gli attributi audio della navigazione. Senza, Android tratterebbe l'impulso breve come una risposta al tocco e lo silenzierebbe con le vibrazioni al tocco spente.

### TalkBack nella navigazione

La prossima svolta, con il nome della strada, è un'intestazione e una regione live: TalkBack la legge quando cambia.

La distanza dalla svolta si annuncia solo al passaggio di una soglia: ogni 100 m, poi 50, 40, 30, 20 e 10 m. Sotto i 10 m si annuncia "Ora". Le soglie si allargano con la velocità reale (per 2 in bici, per 5 in auto in città, per 10 su strada veloce), così l'annuncio arriva con un anticipo simile in secondi.

I riquadri del ritardo si annunciano solo quando cambiano stato, non a ogni minuto.

## Domanda dettata

Il microfono nel campo dell'assistente ("Detta la domanda") usa il riconoscimento vocale sul dispositivo (`SpeechRecognizer.createOnDeviceSpeechRecognizer`), da Android 12, con entrambi i motori. Il riconoscimento sul dispositivo funziona senza internet, e l'audio resta al servizio di sistema: l'app riceve solo il testo.

Il microfono compare solo se il telefono ha un riconoscitore sul dispositivo (`isOnDeviceRecognitionAvailable`). Il testo riconosciuto si aggiunge nel campo e si invia a mano.

Il permesso del microfono si chiede al primo tocco. I dettagli di permesso, pacchetto della lingua e lunghezza della domanda sono in [[Domanda dettata|Assistente-IA#domanda-dettata]]; quelli sulla privacy in [[Microfono|Privacy-e-sicurezza#microfono]].

## Lettura ad alta voce

"Ascolta" sotto ogni risposta dell'assistente la legge con la voce di sistema del dispositivo, nella lingua delle guide, con entrambi i motori. Il modulo `core:speech` dà la stessa sintesi vocale all'assistente (`ReadAloud`) e al Navigatore (`NavigationVoice`). Le due voci si scelgono con la stessa prova della sillaba.

L'opzione "Voci online per Ascolta" (Impostazioni) è spenta all'inizio. Spenta, la lettura usa solo voci installate: funziona senza rete e il testo resta sul telefono. Accesa, la voce la sceglie il motore di sintesi, e una voce online riceve il testo della risposta.

Prima della lettura l'app toglie i segni che la voce pronuncerebbe (asterischi, cancelletti dei titoli, trattini degli elenchi, link Markdown). Mette un punto in fondo alle righe che non ne hanno, perché la voce faccia una pausa tra le voci di un elenco.

Il funzionamento di "Ascolta" (interruzione, limite del motore, voci mancanti) è in [[Lettura ad alta voce|Assistente-IA#lettura-ad-alta-voce]]. Che cosa riceve una voce online è in [[Log e lettura ad alta voce|Privacy-e-sicurezza#log-e-lettura-ad-alta-voce]].

## Limiti noti

- Nessun test automatico controlla la semantica per TalkBack (descrizioni, intestazioni, ordine di lettura): i test automatici controllano solo il contrasto dei colori dell'app.
- I colori del sistema non hanno un controllo del contrasto nei test, perché li decide Android.
- La verifica con il testo al 200% del 2 ott 2026 riguarda solo il Navigatore.
- Nella scheda Mappa i segnalini sono disegnati da MapLibre: TalkBack non li legge uno per uno.
- L'app non ha una regola propria per la riduzione delle animazioni.
- I viaggi con i mezzi pubblici non tengono conto dell'accessibilità di fermate e corse.
- Il percorso in sedia a rotelle dipende dai tag OSM su scale, cordoli, fondi e pendenze, spesso mancanti.
- La domanda dettata richiede Android 12 e un riconoscitore sul dispositivo; sotto, il microfono non compare.
