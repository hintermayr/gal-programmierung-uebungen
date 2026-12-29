# Die Schaltung zum Leben erwecken — Übungen

1. Warum zeigt der Simulation-Reiter bei einer **kombinatorischen** Schaltung eine Wahrheitstabelle, bei einer **registrierten** aber nicht?
2. Sie wollen einem Zähler beim Zählen über viele Takte zusehen. Welchen Reiter wählen Sie, und welches **Muster** geben Sie dem Takteingang?
3. Was bedeutet das Stimulus-Muster `Reset: 1 0 0 0` — was tut `Reset` über die ersten vier Schritte und danach?
4. Wozu dient ein **Bus** in der Wellenform, und warum ist er bei einem 4-Bit-Zähler nützlich?

<details>
<summary>Lösung anzeigen</summary>

1. Bei kombinatorischer Logik hängt der Ausgang nur von den Eingängen ab — die Tabelle ist vollständig; bei registrierter hängt er auch vom gespeicherten Zustand ab, eine simple Tabelle wäre sinnlos. — 2. Den **Wellenform**-Reiter; dem Takt gibt man einen Taktteiler, z. B. `÷2`. — 3. `Reset` ist im ersten Schritt 1, dann 0 — und der **letzte Wert wird gehalten**, bleibt also ab Schritt 4 weiter 0. — 4. Ein Bus fasst mehrere Bits zu **einer Zahl** zusammen; so liest man den Zählerstand direkt, statt vier Linien im Kopf zu addieren.

</details>
