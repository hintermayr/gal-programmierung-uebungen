# The Decoder That Understands Instructions — Exercises

1. What is an **opcode**, and what is an **instruction set**?
2. Which four control signals does the instruction decoder produce, and what does each do?
3. For which opcodes is `LE` active, and why not for `NOP` or `HLT`?
4. Name the basic rhythm that *every* CPU runs through on each instruction.

<details>
<summary>Show solution</summary>

1. The **opcode** is the number that encodes an instruction; the **instruction set** is the mapping of all numbers to their meanings. — 2. `OP1 OP0` (ALU function), `LE` (accumulator write enable), `HLT` (halt). — 3. For `0001` (LDA), `0010` (AND), `0011` (ORA), `0100` (XOR) — all instructions that write the accumulator; `NOP`/`HLT` are precisely *not* meant to change it. — 4. **Fetch – decode – execute – move on.**

</details>
