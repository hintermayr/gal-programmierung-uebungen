# Who's being addressed? The address decoder — Exercises

1. For which address-bit setting of `A15 A14 A13 A12` does `/CS2` go active? Remember: for active-LOW, active means **0**.
2. What does the slash in `/CS0` mean, and which level does the attached memory expect at its `/CE` input?
3. How many chip selects could you drive with *three* lower address bits instead of two?
4. What happens to all four chip selects when `A15 = 0`, and why?

<details>
<summary>Show solution</summary>

1. `A15=1, A14=0, A13=1, A12=0`; then `/CS2` falls to 0. — 2. The slash means active-LOW; the memory expects a **0** at `/CE` in order to wake up. — 3. Eight ($2^3 = 8$). — 4. None goes active — every equation contains `A15` as an AND factor, and without `A15=1` the whole addressed range is not meant.

</details>
