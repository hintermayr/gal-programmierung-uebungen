# Vom Wort zum Chip: der Assembler — Übungen

1. Übersetzen Sie in Worte, was dieses kleine Programm tut: `LDA 3` / `XOR 3` / `HLT`. Welchen Wert hat der Akku am Ende?
2. Was ist ein **Label**, und welche lästige Arbeit nimmt es Ihnen ab?
3. Welches Verfahren aus Teil I setzt GALedit ein, um die ROM-Ausgangsfunktionen klein genug für einen GAL22V10 zu machen — und warum ist das nötig?
4. Schreiben Sie eine Endlosschleife in drei Zeilen Assembler (eine Marke und ein Sprung genügen).

<details>
<summary>Lösung anzeigen</summary>

1. Es lädt 3, verknüpft es per XOR mit 3 (`3 ⊕ 3 = 0`) und hält an; der Akku ist am Ende **0**. — 2. Ein Label ist ein benannter Sprungpunkt (`weiter:`); es erspart das Zählen von Adressen. — 3. **Quine-McCluskey** (Minimierung); ohne sie überschritten manche ROM-Funktionen das Produktterm-Budget des GAL. — 4. Z. B.: `start:` / `NOP` / `JMP start`.

</details>
