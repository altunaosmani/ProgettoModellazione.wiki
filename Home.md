**The Lost Elf** è un gioco di ruolo testuale-grafico in Java 25 e JavaFX. 

Eren, giovane elfo del villaggio di Tanusha, segue le tracce della madre Elara attraverso tre livelli: la Foresta dei Sussurri, il Castello di Ardan e il Lago degli Specchi.

Progetto per Metodologie di Programmazione, AA 2025/26. Package base: `it.unicam.cs.mpgc.rpg130579`.

**Indice della Wiki**

1. Funzionalità implementate

2. Architettura e responsabilità

3. Classi e interfacce

4. Dati e persistenza

5. Estendere il gioco

6. Uso dell'AI

7. Crediti


**Esecuzione**
```
./gradlew build
./gradlew run
```
Su Windows si usa `gradlew.bat`.
Per avviare il wrapper serve una JDK 17 o superiore.

Il progetto richiede Java 25. Se non è installato, Gradle lo scarica da solo grazie al resolver foojay configurato in `settings.gradle`. Al primo avvio serve quindi la connessione a Internet.

`./gradlew build` compila il progetto ed esegue anche i test.

Il salvataggio è in `~/.the-lost-elf/savegame.json`, nella cartella home dell'utente.