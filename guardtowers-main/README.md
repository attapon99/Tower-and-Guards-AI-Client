# GUARD AND TOWERS

<!-- ----------------------------------------------------------- -->
<!-- -------------- Informationen zur Ausführung --------------- -->
<!-- ----------------------------------------------------------- -->

## Projekt bauen

### Mit Tests

Um das Projekt zu bauen und alle Tests auszuführen, verwende:

```bash
mvn clean install
```

### Ohne Tests

Falls du das Projekt bauen möchtest, ohne die Tests auszuführen, verwende:

```bash
mvn clean install -Dmaven.test.skip=true
```

### JAR-Datei erstellen

Um eine ausführbare JAR-Datei (inklusive aller Abhängigkeiten) zu bauen, verwende:

```bash
mvn clean package -DskipTests
```

Die JAR-Datei findest du anschließend im `target/`-Verzeichnis, z.B. `guardtowers-1.0,jar`.

### JAR-Datei ausführen

Starte das Programm mit:

```bash
java -jar /pfad/zur/jar/<jar-name>.jar <host> <port>
```

**Beispiel:**

```bash
java -jar ./target/guardtowers-1.0.jar game.guard-and-towers.com 35001
```

oder, wenn du die JAR verschoben hast:

```bash
java -jar guardtowers-1.0.jar game.guard-and-towers.com 35001
```

Ersetze `/pfad/zur/jar/<jar-name>.jar`, `<host>` und `<port>` durch die passenden Werte.

---

## Projekt ausführen

### AIClient ausführen

Um den `AIClient` auszuführen, verwende den folgenden Befehl. Du musst Host und Port als Argumente übergeben:

```bash
mvn exec:java -Dexec.mainClass="com.boardgame.client.GameClient" -Dexec.args="<host> <port>"
```

#### Beispiele:

```bash
mvn exec:java -Dexec.mainClass="com.boardgame.client.GameClient" -Dexec.args="localhost 5555"
mvn exec:java -Dexec.mainClass="com.boardgame.client.GameClient" -Dexec.args="game.guard-and-towers.com 35000"
```

---

## Einzelne Tests ausführen

```bash
mvn -Dtest=MoveGeneratorBenchmarkTest test
mvn -Dtest=AlphaBetaBenchmarkTest test
mvn -Dtest=MiniMaxBenchmarkTest test
mvn -Dtest=EvaluateBenchmarkTest test
```

## EvolutionaryTrainer 

Um den `EvolutionaryTrainer` auszufühern stelle die Gewünschten größen in der datei EvolutionaryTrainer ein (POPULATION_SIZE, GENERATIONS , GAMES_PER_MATCH,  MUTATION_RATE , MUTATION_STEP) und führe den folgenden Befehl aus 

```bash
mvn --% clean compile -Dexec.mainClass=com.boardgame.ai.EvolutionaryTrainer exec:java"
```

<!-- ----------------------------------------------------------- -->
<!-- ----------------------- Benchmarks ------------------------ -->
<!-- ----------------------------------------------------------- -->

# BENCHMARKS

## Rechnerkonfiguration

- **Modell**: MacBook Air M3 (2024)
- **Prozessor**: Apple M3 Chip, 8 Kerne
- **RAM**: 8 GB
- **Betriebssystem**: macOS Ventura 14.0

## Ergebnisse

### MoveGenerator

| Verbesserungen | Gesamtzeit (ms) | Durchschnittliche Zeit pro Stellung (ms) |
| -------------- | --------------- | ---------------------------------------- |
| **Standard**   | **187.20 ms**   | **2.88 ms**                              |

### AlphaBeta

| Verbesserungen                 | Gesamtzeit (ms) | Durchschnittliche Zeit pro Stellung (ms) |
| ------------------------------ | --------------- | ---------------------------------------- |
| **Standard**                   | **8765,92 ms**  | **134,86 ms**                            |
| **Zugsortierung V1**           | **4313,57 ms**  | **66,36 ms**                             |
| **Transposition table**        | **4025,02 ms**  | **61,92 ms**                             |
| **Principal Variation Search** | **3589,74 ms**  | **55,23 ms**                             |
| **Zugsortierung V2**           | **3536,64 ms**  | **54,41 ms**                             |

### MiniMax

| Verbesserungen | Gesamtzeit (ms)  | Durchschnittliche Zeit pro Stellung (ms) |
| -------------- | ---------------- | ---------------------------------------- |
| **Standard**   | **153681,07 ms** | **2364,32 ms**                           |

### Evaluate

| Verbesserungen | Gesamtzeit (ms) | Durchschnittliche Zeit pro Stellung (ms) |
| -------------- | --------------- | ---------------------------------------- |
| **Standard**   | **19,16 ms**    | **0,29 ms**                              |
| **V2**         | **77,77 ms**    | **1,20 ms**                              |

## Verbesserungen

- **Zugsortierung V1**  
  Heuristik-basierte Bewertung aller Züge (Gewinnzüge, Schlagzüge, Stackhöhe, Zentrum, Vorwärtsbewegung)

- **Zugsortierung V2**  
  Wie V1, zusätzlich mit **BestMove aus der Transposition Table** für noch bessere Sortierung

- **Transposition Table**  
  Zwischenspeichern bereits bewerteter Stellungen zur Vermeidung doppelter Berechnungen

- **Principal Variation Search (PVS)**  
  Optimierte Alpha-Beta-Suche mit Nullfenster für alle Folgezüge außer dem ersten

- **Bonus-System in der Bewertungsfunktion**  
  Erweiterte Bewertung für bestimmte strategische Stellungen:

  - **KillerBonus**  
    Bonus für:

    - 1er-Türme, wenn sie 1 Feld Abstand zum Gegener haben
    - 2er-Türme, wenn sie 2 Felder Abstand zum Gegener haben
    - 3er-Türme, wenn sie 3 Felder Abstand zum Gegener haben

  - **ShortMiddleBonus**  
    Bonus für:

    - 2er- und 3er-Türme in zentraler Spielfeldposition

  - **LongEdgeBonus**  
    Bonus für:

    - 6er- und 7er-Türme, die am Rand stehen

  - **DefenseBonus**  
    Bonus für:

    - Türme, die einen eigenen Guard im 3×3-Umfeld schützen (auf 3 Türme begrenzt)

  - **OffenseBonus**  
    Bonus für:
    - Türme, die sich in derselben Reihe oder Spalte wie ein gegnerischer Guard befinden (gilt für Türme im 5x5 Umfeld beim gegnerischen Guard)
