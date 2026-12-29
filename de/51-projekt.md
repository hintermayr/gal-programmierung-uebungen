# Ihr erstes eigenes Werk — Übungen

1. Nennen Sie die sechs Stationen des Entwurfswegs in der richtigen Reihenfolge.
2. Warum lautet die Gleichung des unteren Bits schlicht `Q0.R = /Q0 & /RST`? Welches Bauteil aus Teil III steckt dahinter?
3. Welche Rolle spielt der Eingang `DIR` in der Gleichung von `Q1` — und welchem Bauteil entspricht diese Rolle?
4. Warum sind beim eigenen Entwurf gerade die **Ränder** (Überlauf 3→0, Unterlauf 0→3) die wichtigsten Testfälle?

<details>
<summary>Lösung anzeigen</summary>

1. **Idee in Worte → Übergangstabelle → Gleichungen → eingeben → simulieren → prüfen → brennen**. — 2. Das untere Bit kippt bei jedem Takt — das ist ein **Toggle-Flipflop** (Teil III); `/RST` erzwingt zusätzlich die 0. — 3. `DIR` *wählt* zwischen Aufwärts- (`Q1 XOR Q0`) und Abwärtszählen (`Q1 XOR /Q0`) — die Rolle des Auswahleingangs eines **Multiplexers**. — 4. An den Rändern schlägt das Zählmuster um; dort verstecken sich Fehler, die bei geradliniger Nutzung unsichtbar bleiben.

</details>
