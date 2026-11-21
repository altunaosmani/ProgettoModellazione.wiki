**model.entity**

`GameCharacter`: base astratta di giocatore e NPC. Ha id, nome, descrizione e luogo corrente.

`Player`: il protagonista. Gestisce l'inventario (massimo 20 oggetti) e le statistiche, e calcola il valore effettivo di un attributo come base più bonus degli oggetti.

`NPC`: personaggio con un dialogo.

`QuestNPC`: un NPC il cui dialogo cambia quando una `Condition` è soddisfatta. È usato per Mira, Aldren, Rowan ed Elara.

`Item`: base astratta degli oggetti. L'uguaglianza è sull'id. Ha `examine()` e `isPortable()`.

`GenericItem`: oggetto semplice.

`DocumentItem`: oggetto leggibile (libro, lettera), raccoglibile oppure no.

`KeyItem`: chiave associata a un meccanismo. Implementa `MechanismKey`.

`BonusItem`: dà un bonus a un attributo finché è nell'inventario. Implementa `AttributeModifier`.

`EnigmaPieceItem`: frammento di frase con una posizione, usato dall'enigma a sequenza.

`ItemCatalog`: registro di tutti gli oggetti per id, usato durante il caricamento.

`Attribute`: enum degli attributi.

`CharacterStats`: valori base degli attributi.

`MechanismKey`, `AttributeModifier`: contratti per chiavi e bonus passivi.

***

**model.world**


`Location`: un luogo, con oggetti, NPC, uscite, meccanismi e dettagli condizionali.

`Exit`: collegamento monodirezionale tra luoghi, eventualmente protetto da una `Lockable`.

`Lockable`: qualsiasi cosa che può essere bloccata o sbloccata.

`Mechanism`: elemento interattivo (cancello, statua, varco). Nasce bloccato e si sblocca con la sua `UnlockCondition`. Può avere una ricompensa e un indizio condizionale.

`UnlockCondition`, `KeyUnlockCondition`, `PuzzleUnlockCondition`: le strategie con cui un meccanismo si apre (chiave posseduta oppure enigma risolto).

`UnlockAttempt`: i dati di un tentativo di sblocco.

`AttributeReward`: bonus dato al primo sblocco.

`Level`: un livello, con luoghi, meccanismi, luogo iniziale e missione.

`LevelManager`: la sequenza dei livelli e il livello corrente.

***

**model.interaction**

`Puzzle`, `AbstractPuzzle`: contratto e base degli enigmi.

`ChoicePuzzle`: scelta tra più opzioni.

`ItemPuzzle`: risolto se il giocatore possiede un certo oggetto.

`SequencePuzzle`: ordinare dei frammenti. Mescola le opzioni in modo deterministico.

`PuzzleAnswer`: la risposta del giocatore.

`Dialogue`: grafo di nodi, validato in costruzione.

`DialogueNode`, `DialogueChoice`: un nodo con le sue battute e le scelte, con eventuale effetto e requisito.

`DialogueSession`: macchina a stati che esegue un dialogo.

`DialogueContext`: giocatore e progressi, passati agli effetti.

`DialogueEffect`, `SetFlagEffect`, `ModifyAttributeEffect`, `CompositeEffect`: gli effetti di una scelta.

`Condition`: predicato sullo stato del gioco.

`AttributeCondition`, `FlagCondition`, `HasItemCondition`, `PuzzleSolvedCondition`, `AllOfCondition`: le condizioni disponibili, componibili tra loro.

`ConditionalText`: testo visibile solo se una condizione è vera (dettagli e indizi).

`Quest`: obiettivo di un livello, con la condizione di completamento.

***

**model.state**

`GameState`: stato di una partita (giocatore, livelli, progressi, fine partita).

`StoryProgress`: enigmi risolti e flag narrativi.

`GameSetup`: tutto ciò che serve per avviare o ripristinare una partita.

`IntroScreen`, `EndingScreen`: testi del prologo e dei finali.

`EndingCatalog`: sceglie il finale valutando le varianti in ordine.

***

**controller**

`GameController`: la facciata verso la UI.

`ExplorationController`, `DialogueController`, `ProgressController`, `PersistenceController`, `CharacterController`: le cinque interfacce che compongono la facciata.

`DefaultGameController`: coordina regole, dialoghi, persistenza, mapper e tracker delle statistiche.

`GameSessionService`, `GameManager`: le regole di gioco (movimento, raccolta, sblocco, missioni, NPC).

`DialogueFlow`: la conversazione in corso, gli attributi guadagnati e il completamento della missione durante un dialogo.

`ViewMapper`, `DefaultViewMapper`: conversione da entità a DTO, filtrando i contenuti condizionali.

`StatsTracker`, `StatsChangeReporter`: rilevano e descrivono gli aumenti di attributo.

`ErrorMessages`: da eccezione a messaggio per l'utente.

***

**view**

`ActionResult`, `LocationView`, `ItemView`, `NpcView`, `ExitView`, `MechanismView`, `PuzzleView`, `DialogueView`, `StatsView`, `IntroView`, `EndingView`, `LevelInfoView`, `GameStatus`. Sono tutti record immutabili.

***

**persistence**

`GamePersistence`, `SaveService`: contratto e implementazione del salvataggio, da `GameState` a `SaveData` e ritorno.

`SaveRestorer`: valida un salvataggio rispetto al mondo e solo dopo lo applica.

`SaveData`: DTO serializzabile, fatto solo di id e tipi semplici.

`SaveRepository`, `JsonSaveRepository`: lo storage fisico, su file JSON con Gson.

`SaveContributor`: punto di estensione per aggiungere una sezione al salvataggio.

***

**content**

`GameFactory`: crea una partita nuova partendo dai `LevelBuilder`.

`LevelBuilder`, `ForestLevelBuilder`, `CastleLevelBuilder`, `LakeLevelBuilder`: costruiscono un livello ciascuno.

`ForestDialogues`, `CastleDialogues`, `LakeDialogues`: i dialoghi dei personaggi.

`StoryIds`: costanti condivise tra i livelli.

`StoryIntros`, `StoryEndings`: prologo e finali.

***

**ui**

`GameApp`, `AppNavigator`: avvio di JavaFX e navigazione tra le schermate.

`MainMenuPage`, `IntroPage`, `GameScreen`, `EndingPage`: le schermate.

`AppMenuBar`: barra dei menu.

`LocationPane`, `InventoryPane`, `StatsPane`, `CompletionBanner`: i pannelli della schermata di gioco.

`NpcCard`, `ItemCard`: le card di personaggi e oggetti.

`DialogueDialog`, `PuzzleDialog`, `ItemDetailsDialog`: le finestre modali.

`ImageProvider`, `ClasspathImageProvider`, `ImageKind`, `IconFactory`: caricamento delle immagini e fallback sull'iniziale.

`PageStyle`: stile condiviso delle pagine.

***

**main**

`Main`: composition root. Crea `GameFactory`, `JsonSaveRepository`, `DefaultGameController` e `ClasspathImageProvider`, poi avvia `GameApp`.