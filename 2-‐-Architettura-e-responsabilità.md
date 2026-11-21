L'architettura è a strati e le dipendenze vanno in una sola direzione: `ui → controller → model`. 
Il modello non conosce né la UI né il formato di salvataggio.

***

**I package e il loro compito**

`model`: regole e stato del dominio (entità, mondo, enigmi, dialoghi, condizioni, progressi della storia). Non dipende da JavaFX né da Gson.

`controller`: i casi d'uso offerti alla UI. Traduce le eccezioni di dominio in `ActionResult` e le entità in DTO.

`view`: DTO immutabili (record) che il controller passa alla UI.

`persistence`: conversione dello stato in `SaveData` e viceversa, e storage su file JSON.

`content`: il contenuto della storia (livelli, dialoghi, finali, prologo). 
È l'unico package che conosce la trama: il modello è generico.

`ui`: interfaccia JavaFX. Parla solo con `GameController` e con i DTO.

`main`: la composition root. Crea le implementazioni concrete e le collega.

***

**Come sono applicati i principi SOLID**

**Single Responsibility**

Ogni classe ha un compito preciso:

`GameManager` applica le regole del gioco;

`DialogueFlow` gestisce la conversazione in corso;

`DefaultViewMapper` converte il modello in DTO;

`StatsChangeReporter` descrive gli aumenti di attributo;

`SaveService` crea lo snapshot e `SaveRestorer` valida e ripristina;

`GameFactory` assembla una partita nuova.

**Open/Closed**

Il comportamento si estende aggiungendo classi, senza modificare quelle esistenti. 
I punti di estensione sono `Puzzle`, `Condition`, `DialogueEffect`, `UnlockCondition`, `LevelBuilder`, `SaveRepository`, `SaveContributor` e `ImageProvider` (vedi [Estendere il gioco](https://github.com/altunaosmani/ProgettoModellazione/wiki/5-%E2%80%90-Estendere-il-gioco)).

**Liskov Substitution**
 
Le sottoclassi rispettano il contratto della base: `NPC` e `QuestNPC`, `Item` e i suoi derivati, le diverse implementazioni di `Puzzle`, `Condition` e `UnlockCondition`.

**Interface Segregation**

 `GameController` è la somma di cinque interfacce piccole: `ExplorationController`, `DialogueController`, `ProgressController`, `PersistenceController` e `CharacterController`. Le finestre dei dialoghi dipendono solo da `DialogueController`. 

Anche gli oggetti espongono capacità separate: `MechanismKey` per le chiavi e `AttributeModifier` per i bonus.

**Dependency Inversion** 

Le dipendenze sostituibili di `DefaultGameController`(`GamePersistence`, `ViewMapper`, `StatsTracker`, fornitore di partite) sono iniettate come
astrazioni nel costruttore completo. `GameManager` e `DialogueFlow` sono invece creatiinternamente, perché sono legati alla partita in corso; il costruttore di comodo usa le implementazioni predefinite. La UI dipende solo da `GameController` e `ImageProvider`; le classi concrete sono scelte in `Main`.

***

**Scelte di progetto da conoscere**

**DTO duplicati** 

`IntroScreen` ed `EndingScreen` (nel modello) hanno un gemello in `IntroView` ed `EndingView` (nella vista). È voluto: il modello non deve dipendere dal package `view`, e il mapper fa da traduttore.

**Campi statici in `GameApp`**

 `Application.launch` crea lui l'istanza dell'applicazione, quindi controller e image provider vengono passati attraverso campi statici impostati da `GameApp.run(...)`. `Main` resta separata da `GameApp` anche per permettere l'avvio da JAR.

Il mondo non è nel salvataggio. Livelli, luoghi ed enigmi vengono ricostruiti da `GameFactory`. Si salva solo ciò che cambia durante la partita.

**Facciata del controller**

 `GameScreen` usa l'intera interfaccia `GameController`. Le sottointerfacce servono a chi ne usa solo una parte e a rendere chiaro il contratto.