# Two Worlds, One Design — Exercises

1. Type `Y = A & B # /C` into the PLD tab and press **Text → Graphic**. Which building blocks do you expect in the generated schematic?
2. You have drawn a circuit and want to check that all wires are in place. Which of the two transformation buttons do you use, and why?
3. Which representation — graphic or text — is better suited to (a) entering many equations quickly, (b) understanding the signal flow, (c) seeing through someone else's design?
4. True or false: graphic and text are two separate files that you have to keep in sync by hand. Justify your answer.

<details>
<summary>Show solution</summary>

1. Inputs for `A`, `B`, `C`; a NOT on `C`; an AND (`A & B`) and an OR to the output `Y`. — 2. **Graphic → Text**: the generated galasm text does not lie; if an equation is wrong, a wire is missing. — 3. (a) text, (b) graphic, (c) text (then → graphic). — 4. False: they are **two views of the same design**; GALedit keeps them consistent, you only convert back and forth.

</details>
