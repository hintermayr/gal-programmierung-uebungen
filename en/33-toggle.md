# The First Thought: a Flip-Flop That Remembers — Exercises

1. Why would `Q = /Q` be nonsensical as a **combinational** equation — and what makes `Q.R = /Q` sensible?
2. The clock runs at 8 Hz. At what frequency does the output `Q` of the toggle flip-flop change its state?
3. You chain three toggle flip-flops one after another (each clocking the next). What frequency does the last output have at an 8 Hz input clock — and what is this circuit called?
4. Over which pin does the clock come on the GAL22V10, and must it be named in the equation?

<details>
<summary>Show solution</summary>

1. Combinationally it would be a contradiction (Q both itself and its opposite); the `.R` separates *now* from *in a moment* — Q takes on the *current* value of /Q at the clock. — 2. 4 Hz — the toggle halves the frequency. — 3. 1 Hz ($8 \to 4 \to 2 \to 1$); it is a **frequency divider**, or 3-bit binary counter. — 4. Over **pin 1** (common clock); it need not be named.

</details>
