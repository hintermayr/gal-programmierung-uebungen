# A Switch for Signals: the Multiplexer — Exercises

1. In the 2:1 multiplexer: which input does `O` output when `S=0`? And at `S=1`?
2. Using the equation `O = S & B # /S & A`, show why `B` has **no** effect when `S=0`.
3. How many select inputs does a **4:1** multiplexer need, and why? (The crucial number from Part I!)
4. Design, in your head, a 2:1 MUX that switches between the constants `0` and `1` instead of `A`/`B`. What simple function of `S` does this produce?

<details>
<summary>Show solution</summary>

1. At `S=0`, `O` outputs input `A`; at `S=1`, input `B`. — 2. At `S=0` the first term `S & B = 0` (regardless of `B`), leaving only `/S & A = A`. — 3. Two select inputs, since $2^2 = 4$ sources. — 4. `O = S & 1 # /S & 0 = S` — the MUX becomes a simple pass-through of `S`.

</details>
