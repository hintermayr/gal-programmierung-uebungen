# Zwei Welten, ein Entwurf — Übungen

1. Tippen Sie in den PLD-Reiter `Y = A & B # /C` und drücken Sie **Text → Grafik**. Welche Bausteine erwarten Sie im erzeugten Schaltbild?
2. Sie haben eine Schaltung gezeichnet und wollen prüfen, ob alle Drähte sitzen. Welchen der beiden Verwandlungsknöpfe nutzen Sie, und warum?
3. Welche Darstellung — Grafik oder Text — eignet sich besser, um (a) viele Gleichungen schnell einzugeben, (b) den Signalfluss zu verstehen, (c) einen fremden Entwurf zu durchschauen?
4. Richtig oder falsch: Grafik und Text sind zwei getrennte Dateien, die man von Hand synchron halten muss. Begründen Sie.

<details>
<summary>Lösung anzeigen</summary>

1. Eingänge für `A`, `B`, `C`; ein NOT an `C`; ein UND (`A & B`) und ein ODER zum Ausgang `Y`. — 2. **Grafik → Text**: Der erzeugte galasm-Text lügt nicht; stimmt eine Gleichung nicht, fehlt ein Draht. — 3. (a) Text, (b) Grafik, (c) Text (dann → Grafik). — 4. Falsch: Es sind **zwei Ansichten desselben Entwurfs**; GALedit hält sie konsistent, man wandelt nur hin und her.

</details>
