# Der Dekoder, der Befehle versteht — Übungen

1. Was ist ein **Opcode**, und was ein **Befehlssatz**?
2. Welche vier Steuersignale erzeugt der Befehlsdekoder, und was bewirkt jedes?
3. Für welche Opcodes ist `LE` aktiv, und warum nicht für `NOP` oder `HLT`?
4. Nennen Sie den Grundrhythmus, den *jede* CPU bei jedem Befehl durchläuft.

<details>
<summary>Lösung anzeigen</summary>

1. Der **Opcode** ist die Zahl, die einen Befehl kodiert; der **Befehlssatz** ist die Zuordnung aller Zahlen zu ihren Bedeutungen. — 2. `OP1 OP0` (ALU-Funktion), `LE` (Akku-Schreibfreigabe), `HLT` (Halt). — 3. Für `0001` (LDA), `0010` (AND), `0011` (ORA), `0100` (XOR) — alle Befehle, die den Akku beschreiben; `NOP`/`HLT` sollen ihn gerade *nicht* verändern. — 4. **Holen – dekodieren – ausführen – weiterrücken.**

</details>
