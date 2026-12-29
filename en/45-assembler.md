# From Word to Chip: the Assembler — Exercises

1. Translate into words what this little program does: `LDA 3` / `XOR 3` / `HLT`. What value does the accumulator have at the end?
2. What is a **label**, and what tiresome work does it relieve you of?
3. Which procedure from Part I does GALedit employ to make the ROM output functions small enough for a GAL22V10 — and why is that necessary?
4. Write an endless loop in three lines of assembly (one label and one jump suffice).

<details>
<summary>Show solution</summary>

1. It loads 3, combines it by XOR with 3 (`3 ⊕ 3 = 0`) and halts; the accumulator is **0** at the end. — 2. A label is a named jump point (`weiter:`); it spares you the counting of addresses. — 3. **Quine-McCluskey** (minimization); without it some ROM functions exceeded the GAL's product-term budget. — 4. E.g.: `start:` / `NOP` / `JMP start`.

</details>
