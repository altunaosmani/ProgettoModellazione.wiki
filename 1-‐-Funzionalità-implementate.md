**Struttura del gioco**

Tre livelli collegati, ciascuno con una missione (`Quest`). Quando la missione è completa si può passare al livello successivo, senza tornare indietro. Dopo l'ultimo livello la partita termina con la vittoria.
Prologo iniziale e schermata finale con l'esito.

***

**Esplorazione**

Luoghi collegati da **uscite monodirezionali**. Un'uscita può essere bloccata da un meccanismo.

**Oggetti e inventario**: massimo 20 oggetti, senza duplicati. Ci sono oggetti generici, documenti leggibili (alcuni solo da leggere sul posto), chiavi, frammenti di enigma e oggetti bonus che aumentano un attributo finché restano nell'inventario.

**Dettagli condizionali**: alcuni luoghi mostrano una frase in più solo se il giocatore ha abbastanza di un certo attributo (per esempio Percezione).

***

**Enigmi e meccanismi**

Cancello che si apre con la chiave giusta.

**Enigma a scelta** (per esempio il sentiero giusto al bivio).

**Enigma a oggetto**: si risolve se si possiede un certo oggetto (il medaglione davanti alla statua).

**Enigma a sequenza**: si ricompone la frase della luna con tre frammenti da ordinare.

Alcuni meccanismi danno un bonus di attributo al primo sblocco e possono mostrare un indizio solo a chi ha abbastanza Sapienza o Percezione. L'enigma resta comunque risolvibile senza indizio.

***

**Dialoghi**

**Dialoghi ramificati** con scelte ed effetti (impostare un flag, aumentare un attributo).

Scelte visibili solo con certi attributi.

Alcuni personaggi cambiano dialogo dopo il primo incontro, così le ricompense non si ripetono.

Elara, nell'ultimo livello, ha una battuta in più se il giocatore aveva creduto ad Aldren.

***

**Attributi e finali**

**Tre attributi**: Sapienza, Persuasione, Percezione.

Il valore effettivo è il valore base più i bonus degli oggetti posseduti.

**Quattro finali**, scelti in base agli attributi e alle scelte fatte:
guardiano, con Sapienza almeno 2 e Persuasione almeno 1;
dubbio, se si è creduto ad Aldren;
persuasione, con Persuasione almeno 1;
predefinito, negli altri casi.
Vince la prima variante la cui condizione è soddisfatta, nell'ordine indicato.

*** 

**Salvataggio**

**Salvataggio e caricamento in JSON** dal menu o dal menu principale («Continua»).
Un salvataggio non valido viene rifiutato e la partita in corso resta intatta.

***

**Interfaccia JavaFX**

Menu principale, prologo, schermata di gioco (luogo, statistiche, inventario, banner del livello), schermata finale.
Finestre per dialoghi, enigmi e dettagli degli oggetti.
Se manca un'immagine si mostra l'iniziale del nome.