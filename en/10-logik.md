# The Language Made of Two Words — Exercises

1. How many different combinations can a word of **6 bits** take on? And how many of **10 bits**?
2. Set up the **truth table** for a NAND gate with two inputs and derive from it the **sum of products**.
3. To which simple operation is the expression `/a # /b` equivalent? (Hint: it is a compound gate from this chapter.)
4. Decide for each circuit whether it is **combinational** or **sequential**: (a) a full adder, (b) a seconds counter, (c) a 7-segment decoder, (d) a traffic-light controller.

<details>
<summary>Show solution</summary>

1. $2^6 = 64$ and $2^{10} = 1024$ respectively. — 2. NAND is 0 only at `a=1, b=1`; it is therefore 1 in the three other rows: `/a & /b # /a & b # a & /b` (shorter: `/a # /b`). — 3. NAND, since by De Morgan `/a # /b = /(a & b)`. — 4. combinational: (a), (c); sequential: (b), (d) — they have a memory.

</details>
