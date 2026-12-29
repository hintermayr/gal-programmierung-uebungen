# Der Sprung: ein Computer, der entscheidet — Übungen

1. Was ist ein **ROM**, und warum lässt er sich als GAL realisieren?
2. Nennen Sie die drei Sprungbefehle und sagen Sie, welcher **unbedingt** und welche **bedingt** springen.
3. Wie erkennt die CPU, ob sie einen bedingten Sprung (`JZ`/`JNZ`) ausführen soll? Welches Signal spielt die Hauptrolle, und woher kommt es?
4. Die Rangfolge des ladbaren Programmzählers lautet RST > LD > HOLD > Zählen. Was passiert, wenn `RST` und `LD` gleichzeitig 1 sind?

<details>
<summary>Lösung anzeigen</summary>

1. Ein Festwertspeicher: zu jeder Adresse ein fester Befehl — das ist eine kombinatorische Tabelle (SOP), die in einen GAL passt. — 2. `JMP` springt **unbedingt**; `JZ` und `JNZ` springen **bedingt** (abhängig vom Akku). — 3. Über das Signal `Z` (= Akku ist 0), das der Dekoder aus den rückgeführten Akku-Bits bildet. — 4. `RST` gewinnt: Der Zähler wird auf 0 gesetzt, der Sprung kommt nicht zum Zug.

</details>
