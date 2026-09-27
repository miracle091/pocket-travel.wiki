# Privacy e sicurezza

## Niente account, niente dati raccolti

L'app non ha un server suo: scarica file pubblici e basta. Non ci sono account, statistiche d'uso o pubblicità.

## Documenti

Le copie di passaporti e biglietti sono **cifrate** (AES-GCM) con una chiave che si sblocca solo con la biometria del telefono (impronta o volto, livello "forte"). La chiave sbloccata resta **solo in memoria** e viene scartata quando esci dalla schermata dei documenti; ruotare il telefono non la scarta. Le foto non passano mai in chiaro dai file temporanei.

## Chiave dell'assistente online

La chiave API personale è cifrata con Android Keystore e resta sul telefono. Le domande vanno direttamente al servizio scelto dall'utente.

## Download

Ogni file scaricato viene controllato con la sua impronta sha256 prima di essere usato. L'app accetta solo indirizzi di un elenco fisso (GitHub, Protomaps, BRouter) e solo in HTTPS; l'unica eccezione è un catalogo locale in chiaro nelle build di debug, per le prove.
