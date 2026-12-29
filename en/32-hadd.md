# How a Chip Learns to Compute: the Half Adder — Exercises

1. Read the two outputs `C S` of the half adder at `A=1, B=1` as a two-digit binary number. What decimal number does that give?
2. Which two gates form the sum and the carry — and why precisely these?
3. Why is the circuit called a "*half* adder"? What can it not do that a full adder can?
4. Fill in the missing row: at `A=0, B=1`, `S = ?` and `C = ?`.

<details>
<summary>Show solution</summary>

1. `C S = 10` binary = **2** (the chip computes 1+1). — 2. `S = A ⊕ B` (XOR, since the sum is 1 for differing bits) and `C = A & B` (AND, carry only when both are 1). — 3. It cannot process an **incoming** carry from a previous column; the full adder adds three bits. — 4. `S = 1`, `C = 0`.

</details>
