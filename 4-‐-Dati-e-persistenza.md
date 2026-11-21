**Organizzazione dei dati**

Il mondo di gioco (livelli, luoghi, enigmi, dialoghi) non viene salvato: `GameFactory` lo ricostruisce ogni volta. Si salva solo ciò che cambia durante la partita, e lo si salva per identificativi.

Lo snapshot è un oggetto `SaveData` che contiene:

`version`: versione del formato (attuale 2, minima supportata 1);

`currentLevelId` e `currentLocationId`: dove si trova il giocatore;

`completedLevelIds`: i livelli la cui missione è completata;

`inventoryItemIds`: gli oggetti posseduti;

`solvedPuzzleIds` e `unlockedMechanismIds`: enigmi risolti e meccanismi aperti;

`flags`: i flag narrativi, come coppie chiave-valore;

`attributes`: i valori base degli attributi;

`gameEnded` e `won`: stato di fine partita;

`extensions`: una sezione per ogni `SaveContributor`.

***

**Dove si salva**

Il file è `~/.the-lost-elf/savegame.json`, nella cartella home dell'utente. Il formato è JSON, scritto con Gson.

***

**Come è garantita la persistenza**

**Salvataggio**

 `SaveService` costruisce il `SaveData` e `JsonSaveRepository` lo scrive. La scrittura passa da un file temporaneo che poi sostituisce quello vero con uno spostamento atomico. Un errore a metà non lascia quindi un file danneggiato.

**Caricamento**

 Il controller costruisce una partita nuova da `GameFactory` e prova a ripristinarla. Lo stato e il catalogo degli oggetti vengono dalla stessa partita, quindi gli id salvati si risolvono sugli oggetti reali.

**Validazione prima del ripristino**
`SaveRestorer` controlla tutto prima di modificare qualcosa:

* la versione del formato;

* l'esistenza del livello e del luogo salvati;

* i livelli completati e i meccanismi sbloccati;

* l'inventario: nessun id vuoto, nessun oggetto sconosciuto, nessun duplicato, non oltre 20 oggetti;

* gli attributi: nomi esistenti e valori non negativi;

* gli enigmi risolti e i flag: nessun id, chiave o valore vuoto;

* le sezioni di estensione, tramite `SaveContributor.prepareRestore`.

Solo se tutto è valido il ripristino viene applicato. Se qualcosa non va, l'utente vede un messaggio di errore e la partita in corso resta intatta.

**Errori di file**

File mancante, illeggibile o corrotto producono un messaggio, non un crash. L'opzione «Continua» è attiva solo se esiste un salvataggio.
Oggetti raccolti. Dopo il ripristino gli oggetti dell'inventario vengono tolti dai luoghi, così non compaiono due volte.

***

**Cambiare storage**

Per salvare altrove (un database, il cloud) basta implementare `SaveRepository`: il resto del salvataggio non cambia. Per far salvare dati a una nuova funzionalità si implementa `SaveContributor`, senza toccare il formato base.