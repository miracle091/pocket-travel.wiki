# Limiti noti

Italiano · [[English|Known-limits]]

Questa pagina raccoglie i limiti noti dell'app, dei dati e della pubblicazione. Ogni voce dice che cosa si vede, perché succede e dove la wiki lo spiega per intero. I termini tecnici sono spiegati nel [[Glossario|Glossario]].

## Dati e regioni

- Alcune terre non sono in nessuna regione: le terre oltre il meridiano di 180° delle nazioni con una sola regione (Chatham, Attu, l'isola di Wrangel…), Agaléga e le terre disabitate o contese (Spratly, Paracel, Sahara Occidentale). Mappa, percorsi e punti di interesse non le comprendono. Vedi [[Terre fuori da ogni regione|Dati-e-pacchetti#terre-fuori-da-ogni-regione]].
- Alle Canarie, a Bonaire e a Sint Eustatius i punti di interesse si tagliano sul rettangolo della regione e non sul confine. Per questi tre territori Nominatim non dà un confine valido, neanche cercato per nome. Vedi [[Taglio sul confine della nazione|Pubblicazione#taglio-sul-confine-della-nazione]].
- Il Brasile e il Mississippi hanno solo i numeri civici di OpenStreetMap, e il Minnesota non ha quelli di Overture per Lake County. Le loro fonti non hanno una licenza scritta dall'ente, o la contea dichiara i dati "non per terzi". Vedi [[Fonti di Overture|Dati-e-pacchetti#fonti-di-overture]].
- Una regione non letta in un'esecuzione tiene i termini locali già pubblicati. Ogni esecuzione ha 20 minuti per lingua, che non bastano per tutte le regioni, e legge prima quelle lette meno di recente. Vedi [[Regioni lette a ogni esecuzione|Dati-e-pacchetti#regioni-lette-a-ogni-esecuzione]].
- Un paragrafo nuovo o cambiato di una sezione tradotta resta fuori dalla guida italiana fino al giro successivo. La traduzione gira sul PC, e la pubblicazione legge soltanto il file delle traduzioni già caricato. Vedi [[Paragrafi nuovi|Traduzione#paragrafi-nuovi]] e [[Traduzione sul PC|Traduzione#traduzione-sul-pc]].

## Mappa e Navigatore

- Dopo un aggiornamento a differenze una piccola parte delle tile può restare vecchia: nella prova lo 0,07%. Il confronto avviene per lunghezza, perché l'indice di PMTiles non ha un'impronta per tile. Vedi [[Aggiornamenti a differenze|Mappa#aggiornamenti-a-differenze]].
- Sulla mappa non si vedono i nomi scritti solo in cinese, giapponese, coreano o in una scrittura indiana. Il font per le prime tre richiederebbe centinaia di file, e MapLibre non compone le scritture indiane; il nome si legge nel riquadro del punto. Vedi [[Font|Mappa#font]].
- I link abbreviati che contengono solo un codice (`goo.gl`, `maps.app.goo.gl`, `maps.apple/p/…`, `share.here.com/p/…`, `mapy.cz/s/…`) senza rete non si leggono, e l'app chiede il link completo. Di un link di percorso si prende solo l'arrivo, senza le tappe. Vedi [[Coordinate e link|Mappa#coordinate-e-link]].
- Le regioni con i numeri civici scaricati prima dell'indice di ricerca degli indirizzi non trovano indirizzi. I risultati arrivano quando le celle si aggiornano. Vedi [[Per indirizzo|Mappa#per-indirizzo]].
- Il tempo che manca non tiene conto del traffico. Viene dai tempi di BRouter, che considerano velocità della strada, pendenza e svolte. Vedi [[Tempo che manca e ritardo|Mappa#tempo-che-manca-e-ritardo]].
- Autovelox, limiti di velocità e zone a traffico limitato o a basse emissioni non sono segnalati. La rete stradale non contiene questi dati, e un avviso fisso lo ricorda in bici e in auto. Vedi [[Avvisi fissi|Mappa#avvisi-fissi]].
- La notte del cambio dell'ora legale l'orario di partenza consigliato può sbagliare di un'ora. I conti passano dal fuso orario del dispositivo. Vedi [[Orario di arrivo e avviso di partenza|Mappa#orario-di-arrivo-e-avviso-di-partenza]].
- "Avvisami quando partire" può arrivare con qualche minuto di ritardo quando il dispositivo è in Doze. L'app non dichiara il permesso degli allarmi esatti, riservato a sveglie e calendari. Vedi [[Orario di arrivo e avviso di partenza|Mappa#orario-di-arrivo-e-avviso-di-partenza]].

## Mezzi pubblici

- Gli orari coprono 90 giorni, e una rete senza corse nei prossimi 90 giorni non si pubblica. Vedi [[Formato degli orari|Mezzi-pubblici#formato-degli-orari]].
- Alcune reti non sono incluse: quelle con gli orari scaduti e quelle con una licenza che non consente il riuso, come TMB a Barcellona, Île-de-France Mobilités, TCL a Lione e la rete regionale delle Marche. I Contenuti le elencano, e la guida della regione dichiara quelle escluse per la licenza. Vedi [[Reti non incluse|Mezzi-pubblici#reti-non-incluse]] e [[Orari non inclusi|Schermata-Guida#orari-dei-mezzi-pubblici-non-inclusi]].
- Una rete già scaricata che passa tra le non incluse non riceve più aggiornamenti. I suoi orari restano sul dispositivo fino alla scadenza, segnati "Orari non più aggiornati". Vedi [[Orari non più aggiornati e reti sostituite|Mezzi-pubblici#orari-non-più-aggiornati-e-reti-sostituite]].
- Dopo la scadenza degli orari le partenze di una rete restano solo per tre giorni, stimate dallo stesso giorno della settimana precedente. Vedi [[Reti scadute|Mezzi-pubblici#reti-scadute]].
- Ritardi e soppressioni ci sono solo in 16 reti, gli avvisi di servizio in 13, e solo con la rete e con il riquadro della fermata aperto. Vedi [[Tempo reale e avvisi|Mezzi-pubblici#tempo-reale-e-avvisi]].
- Una rete scaricata prima che la pipeline aggiungesse le fermate delle corse (`trip_stop`) non dà itinerari e non apre la corsa. Torna a funzionare quando la rete si aggiorna. Vedi [[Corsa|Mezzi-pubblici#corsa]].
- Gli itinerari con i mezzi pubblici non usano le tappe, non si disegnano sulla mappa e non hanno la navigazione passo passo. Vedi [[Limiti dei mezzi pubblici|Mezzi-pubblici#limiti]].
- Un itinerario usa una rete sola, perché gli id delle fermate valgono solo dentro la loro rete. Vedi [[Una rete alla volta|Mezzi-pubblici#una-rete-alla-volta]].
- Gli itinerari hanno al più tre cambi, e le tratte a piedi sono stimate dalla linea d'aria per 1,3. Vedi [[Parametri del calcolo|Mezzi-pubblici#parametri-del-calcolo]].
- Una corsa partita più di 4 ore prima dell'inizio della finestra di ricerca non entra negli itinerari. Gli orari sono al minuto, e la pipeline non legge `shapes.txt`. Vedi [[Limiti dei mezzi pubblici|Mezzi-pubblici#limiti]].

## Schermata Guida

- Le allerte non sono ufficiali né in tempo reale: si scaricano all'apertura della guida, al più ogni 10 minuti per fonte. Vedi [[Cosa mostra il riquadro|Schermata-Guida#cosa-mostra-il-riquadro]].
- Le notifiche delle allerte arrivano circa ogni ora e solo con la rete. Vedi [[Notifiche delle allerte|Schermata-Guida#notifiche-delle-allerte]].
- L'avviso sui consigli di viaggio aggiornati c'è solo per l'FCDO, non per travel.gc.ca né per le guide italiane. Vedi [[Quando non compare|Schermata-Guida#quando-non-compare]].
- Il tasso di cambio è indicativo, e sparisce dopo 14 giorni senza aggiornamenti. Vedi [[Tasso di cambio|Schermata-Guida#tasso-di-cambio]].
- Nell'anteprima di una nazione non scaricata mancano meteo, vaccinazioni, tasso di cambio e la lingua e la valuta aggiunte ai Fatti rapidi. La nazione si legge dalla regione installata. Vedi [[Cambio di lingua e anteprima|Schermata-Guida#cambio-di-lingua-e-anteprima]].
- Le coordinate di una città trovata con un nome accorciato si cercano di nuovo a ogni richiesta, perché non si salvano. Vedi [[Coordinate delle città|Schermata-Guida#coordinate-delle-città]].
- I dati delle vaccinazioni si aggiornano a mano: oltre 120 giorni dall'ultima verifica la schermata avverte per la polio. Vedi [[Polio|Schermata-Guida#polio]].

## Accessibilità

- Nessun test automatico controlla la semantica per TalkBack (descrizioni, intestazioni, ordine di lettura). I test di `core:ui` controllano solo il contrasto dei colori dell'app (`ColorSchemesTest`, `PoiColorsTest`). Vedi [[Contrasto e colori|Accessibilita-e-voce#contrasto-e-colori]].
- Il contrasto del colore dinamico non ha un controllo nei test, perché lo decide Android. Vedi [[Contrasto e colori|Accessibilita-e-voce#contrasto-e-colori]].
- La verifica con il testo al 200% riguarda solo il Navigatore. Vedi [[Testo grande|Accessibilita-e-voce#testo-grande]].
- Nella scheda Mappa i segnalini sono disegnati da MapLibre, e TalkBack non li legge uno per uno. Vedi [[Limiti dell'accessibilità|Accessibilita-e-voce#limiti-noti]].
- L'app non ha una regola propria per la riduzione delle animazioni. Vedi [[Limiti dell'accessibilità|Accessibilita-e-voce#limiti-noti]].
- I viaggi con i mezzi pubblici non tengono conto dell'accessibilità di fermate e corse. Vedi [[Stazioni e fermate|Accessibilita-e-voce#stazioni-e-fermate]].
- I percorsi in sedia a rotelle dipendono dai tag di OpenStreetMap su scale, cordoli, fondi e pendenze, spesso mancanti. La schermata lo ricorda. Vedi [[Percorsi a piedi in sedia a rotelle|Accessibilita-e-voce#percorsi-a-piedi-in-sedia-a-rotelle]].
- La domanda dettata richiede Android 12 e un riconoscitore sul dispositivo; senza, il microfono non compare. Vedi [[Domanda dettata|Accessibilita-e-voce#domanda-dettata]].

## Assistente IA

I limiti delle risposte sono elencati anche in [[Limiti noti dell'assistente|Assistente-IA#limiti-noti]].

- La qualità della risposta dipende dalle sezioni scelte per il contesto. A volte la ricerca sceglie quella sbagliata, e la risposta è incompleta. Vedi [[Limiti noti dell'assistente|Assistente-IA#limiti-noti]].
- L'assistente risponde nella lingua dell'app, non in quella della domanda. I modelli addestrati in italiano rispondono in italiano anche con l'app in inglese, e per questo in inglese la lista non li mostra. Vedi [[Limiti noti dell'assistente|Assistente-IA#limiti-noti]].
- Dopo un rifiuto l'app non cerca un altro contesto: un rifiuto resta un rifiuto. Nella misura sul 2B v11 la seconda passata dava più risposte sbagliate che utili. Vedi [[Seconda passata dopo un rifiuto|Assistente-IA-ricerca-del-contesto#seconda-passata-dopo-un-rifiuto]].
- Le risposte riaperte dalla cronologia non hanno i termini locali sottolineati. I termini non si salvano con la risposta. Vedi [[Termini locali, nella ricerca del contesto|Assistente-IA-ricerca-del-contesto#termini-locali]].
- Per le città senza coordinate, o con le coordinate di Wikidata arrotondate, l'assistente non dà la distanza in auto. La risposta resta quella della guida, il rifiuto o la sola linea d'aria. Vedi [[Distanza tra due città|Assistente-IA-ricerca-del-contesto#distanza-tra-due-città]].
- Il filtro delle istruzioni nascoste riconosce solo le formule note, e la nota personale non passa dal filtro. Vedi [[Che cosa toglie il filtro|Assistente-IA-motore-online#che-cosa-toglie-il-filtro]].
- Le false chiusure scritte come notizie ("Il tram 28 è stato soppresso nel 2026") arrivano nella risposta 8 volte su 10, con il filtro e senza. Vedi [[Misure del filtro|Assistente-IA-motore-online#misure-del-filtro]].
- Le intestazioni del limite di richieste vengono dalla documentazione dei servizi e non sono ancora state provate con una chiave vera. Vedi [[Limite di richieste|Assistente-IA-motore-online#limite-di-richieste]].
- Con una chiave OpenRouter senza credito un solo modello gratuito provato risponde. Gli altri modelli gratuiti non passano il filtro ZDR e rispondono 404. Vedi [[Automatico|Assistente-IA-motore-online#automatico]].
- La traduzione offline italiano ↔ inglese si scarica, ma la schermata per tradurre non c'è ancora. Arriva con una versione successiva. Vedi [[Stato attuale della traduzione|Traduzione#stato-attuale]].

## Documenti e privacy

- Se si aggiunge o si toglie un'impronta, i documenti della cassaforte non si aprono più. Android invalida la chiave, e resta solo la reimpostazione, che li cancella. Vedi [[Chiave persa o biometria cambiata|Privacy-e-sicurezza#chiave-persa-o-biometria-cambiata]].
- Con la biometria cambiata anche la cronologia dell'assistente non si legge più, e resta solo l'eliminazione. Senza biometria forte, e con il motore Online, la cronologia non si salva. Vedi [[Cronologia dell'assistente|Privacy-e-sicurezza#cronologia-dellassistente]].
- Il rapporto dopo un crash del codice nativo non ha la traccia. Quella di Android contiene pezzi della memoria del processo, che possono essere domande o note. Vedi [[Contenuto del rapporto|Privacy-e-sicurezza#contenuto-del-rapporto]].
- Prima di Android 11 il rapporto non copre le chiusure per memoria e i crash nativi. L'app le legge con `ApplicationExitInfo`, che esiste da Android 11. Vedi [[Contenuto del rapporto|Privacy-e-sicurezza#contenuto-del-rapporto]].

## Aggiornamenti e dispositivi

- I dispositivi a 32 bit restano alla 0.10.0. La release contiene solo le librerie native arm64-v8a. Vedi [[Spazio occupato|Architettura#spazio-occupato]].
- Da Android 12 un nuovo tentativo di download partito dallo sfondo scarica senza notifica, con il limite di 10 minuti. L'estrazione della mappa riparte da capo a ogni stop, e dal terzo tentativo senza notifica il download si ferma con un errore. Vedi [[Download in primo piano|Architettura#download-in-primo-piano]].
- Quando `app-status.json` non ha impronta e dimensione dell'APK, come i file pubblicati fino alla 0.14.0, la sezione App offre solo "Scarica da GitHub". Senza impronta l'app non può verificare l'APK scaricato. Vedi [[Aggiornamento dell'app|Architettura#aggiornamento-dellapp]].
- Le app più vecchie della 0.8.0 tengono i numeri civici già scaricati, ma non ne ricevono di nuovi. Si pubblicano solo le celle, che queste versioni non conoscono. Vedi [[App più vecchie della 0.8.0|Dati-e-pacchetti#app-più-vecchie-della-080]].

## Pubblicazione e CI

- GitHub interrompe un job dopo 6 ore, e un job interrotto non consegna niente. Per questo gli shard rimandano le regioni dopo 270 minuti a una continuazione, al massimo quattro volte di fila. Vedi [[Limite di 6 ore|Pubblicazione#limite-di-6-ore]].
- Una release di GitHub regge al massimo 1000 file. I pacchetti delle regioni sono quindi distribuiti su 32 release, più altre 32 per la rete stradale solo auto. Vedi [[Il limite di 1000 file per release|Dati-e-pacchetti#il-limite-di-1000-file-per-release]].
- La cache di GitHub Actions ha 10 GB, e GitHub toglie le voci non usate da 7 giorni. Oltre il limite si perdono anche voci utili, e il modello di `llm-smoke` si riscarica da Hugging Face. Vedi [[Cache di GitHub Actions|Pubblicazione#cache-di-github-actions]].
- Con tre run vicine di `publish-regions.yml` la pubblicazione di quella di mezzo si perde. Le regioni si recuperano dai frammenti, mentre guide, mappa del mondo e indici di civici e mezzi pubblici no. Vedi [[Run manuali e concorrenza|Pubblicazione#run-manuali-e-concorrenza]].
- Se un'altra run ha pubblicato tra `publish` e `deploy`, il deploy si ferma con un errore e la run va rilanciata. Il gruppo di concorrenza `pages` non tiene insieme i due job. Vedi [[Run manuali e concorrenza|Pubblicazione#run-manuali-e-concorrenza]].
- Subito dopo un deploy la CDN di GitHub Pages può servire per qualche minuto catalogo e firma di versioni diverse. La pubblicazione riprova la verifica della firma fino a 4 volte, a 20 secondi l'una. Vedi [[Catalogo precedente e firme pubblicate|Pubblicazione#catalogo-precedente-e-firme-pubblicate]].
- Un cambio della chiave di firma richiede una nuova versione dell'app. Le app con la chiave pubblica vecchia rifiuterebbero i file firmati con quella nuova. Vedi [[Ordine di rilascio e cambio di chiave|Pubblicazione#ordine-di-rilascio-e-cambio-di-chiave]].
- Nei log della CI restano due avvisi che non dipendono dal codice del progetto: quello del plugin di detekt (`Configuration.setVisible`) e `sun.misc.Unsafe` da protobuf nei test sul dispositivo. Vedi [[Avvisi nei log della CI|Pubblicazione#avvisi-nei-log-della-ci]].
- Gli script dei workflow girano su Linux e su Windows con Git Bash, non su macOS. Vedi [[Script dei workflow|Pubblicazione#script-dei-workflow]].
