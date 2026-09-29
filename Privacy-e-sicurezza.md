# Privacy e sicurezza

## Niente account, niente dati raccolti

L'app non ha un server suo: scarica file pubblici e basta. Non ci sono account, statistiche d'uso o pubblicità.

## Documenti

Le copie di passaporti e biglietti sono **cifrate** (AES-GCM) con una chiave che si sblocca solo con la biometria del telefono (impronta o volto, livello "forte"). La chiave sbloccata resta **solo in memoria** e viene scartata quando esci dalla schermata dei documenti o l'app va in background; ruotare il telefono non la scarta. Se aggiungi o togli un'impronta, Android invalida la chiave: i documenti salvati non si possono più aprire e la schermata propone di reimpostare la cassaforte (che li cancella). Le foto non passano mai in chiaro dai file temporanei.

## Note personali

Le note (prenotazioni, indirizzi, itinerario) sono cifrate con una chiave di Android Keystore che non richiede la biometria: così l'assistente IA può usarle per rispondere senza chiedere ogni volta l'impronta. Restano solo sul telefono. Per i dati più delicati, come il passaporto, c'è la sezione Documenti con lo sblocco biometrico.

## Nazionalità e lingua

La nazionalità (per mostrare ambasciate, consolati e fonti ufficiali del proprio paese) e la lingua dell'app si scelgono al primo avvio e restano sul telefono: non vengono inviate da nessuna parte.

## Posizione

La posizione serve solo alla navigazione (dalla versione 0.9.0): il permesso si chiede la prima volta che si apre "Indicazioni" o quando si attiva "Indicazioni per arrivare nei posti", ed è solo in primo piano (nessun accesso in background). Si usa il GPS del telefono mentre la schermata di navigazione è aperta. Con il permesso già dato, l'ultima posizione nota al telefono (senza accendere il GPS) serve anche a proporre le reti dei mezzi pubblici vicine; il paese si ricava dai confini già nell'app, senza servizi esterni. La posizione non esce dal telefono.

## Chiave dell'assistente online

La chiave API personale è cifrata con Android Keystore e resta sul telefono. Le domande vanno direttamente al servizio scelto dall'utente.

## Download

Ogni file scaricato viene controllato con la sua impronta sha256 prima di essere usato. L'app accetta solo indirizzi di un elenco fisso (GitHub, Protomaps, BRouter) e solo in HTTPS; l'unica eccezione è un catalogo locale in chiaro nelle build di debug, per le prove.
