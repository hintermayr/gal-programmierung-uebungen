# Under the Mammoth's Hood — Exercises

1. Which part of the GAL is **programmable** and which **hard-wired**: the AND array or the OR? Why does precisely this division fit the SOP form?
2. One output of your circuit needs **15 product terms** after minimization. Onto which pins of a GAL22V10 may you place it — and onto which not? (Consult Appendix B if needed.)
3. Name the four settings of the OLMC. Which of them decides whether an output has a **memory**?
4. Why is each input available to the AND array in **two** forms, and what does that spare the circuit?

<details>
<summary>Show solution</summary>

1. Programmable is the **AND array** (via the fuses); the OR is fixed. Because an SOP is "OR of several AND terms", only the AND stage needs to be freely configurable. — 2. 15 terms fit only on pins with a budget of ≥15: on the GAL22V10 that means solely the two "fattest" pins **18 and 19** (16 terms each); even pin 17 and 20 (14 each) aren't enough. — 3. Polarity, combinational/registered, tristate, feedback; via **combinational/registered** the output gains a memory. — 4. As `I` and `/I` (true and inverted); this way no product term needs a NOT gate of its own to negate an input.

</details>
