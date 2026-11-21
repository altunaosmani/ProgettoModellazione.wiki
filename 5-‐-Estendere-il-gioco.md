Quasi ogni estensione si fa aggiungendo classi; l'unico codice esistente da toccare sono i punti di registrazione (`GameFactory`, `StoryEndings`, `Main`).

***

## Contenuto della storia

* Un nuovo livello: si scrive un `LevelBuilder` che crea luoghi, meccanismi, collegamenti, oggetti e personaggi, e lo si aggiunge alla lista di `GameFactory`. Il modello non conosce la storia, quindi non serve altro.
* Un nuovo finale: si aggiunge una `EndingCatalog.Variant` in `StoryEndings`, con la condizione che lo attiva. Vince la prima variante soddisfatta.
* Un nuovo dialogo: si costruisce un `Dialogue` con i suoi nodi. Se il personaggio deve cambiare dialogo dopo un evento si usa un `QuestNPC` con una `Condition`.

***

## Meccaniche

* Un nuovo tipo di enigma: si estende `AbstractPuzzle` (o si implementa `Puzzle`) e lo si usa dentro un `PuzzleUnlockCondition`.
* Un nuovo modo di sbloccare un meccanismo: si implementa `UnlockCondition`.
* Una nuova condizione: si implementa `Condition`. È un'interfaccia funzionale, a volte basta una lambda.
* Un nuovo effetto di una scelta: si implementa `DialogueEffect`.
* Un nuovo tipo di oggetto: si estende `Item`. Per una chiave si implementa anche `MechanismKey`, per un bonus `AttributeModifier`.
* Un nuovo attributo: si aggiunge un valore a `Attribute`. Statistiche, interfaccia e salvataggio lo gestiscono già.

***

## Persistenza
Un altro formato o luogo di salvataggio: si implementa `SaveRepository`.
Dati di una nuova funzionalità nel salvataggio: si implementa `SaveContributor` e lo si passa a `SaveService`. La sua sezione finisce in `extensions` e il formato base non cambia.

***

## Interfaccia

Un'altra interfaccia (mobile, web, console): si usa `GameController` e i DTO del package `view`. Il modello e il controller non importano nulla di JavaFX.
Immagini da un'altra fonte: si implementa `ImageProvider`.
Un controller diverso: `GameController` è un'interfaccia, quindi se ne può scrivere un'altra implementazione senza toccare la UI.

***

## Test

Il progetto ha test sul modello, sui controller e sul salvataggio. Per un nuovo livello conviene controllare che `WorldValidationTest` continui a passare: verifica che le uscite portino a luoghi esistenti, che ogni luogo sia raggiungibile, che ogni oggetto sia registrato e che ogni chiave apra un meccanismo.

***

## Limiti noti e sviluppi futuri

- **Contenuto nel codice**: Livelli e dialoghi sono costruiti da classi Java. Un'evoluzione naturale
  è un `LevelBuilder` che legga la storia da file JSON, senza toccare il modello.
- **Un solo modulo**: Per più dispositivi si dividerebbe il progetto in `core` (model, controller,
  view, persistence, content) e un modulo per ogni interfaccia (`ui-desktop`, web, mobile).
- **Controller con stato**: `DefaultGameController` gestisce una sola partita: un'app web
  richiederebbe un controller per sessione.
- **Un solo slot di salvataggio**: `SaveRepository` si può estendere con slot multipli.