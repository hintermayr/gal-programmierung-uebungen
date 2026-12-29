# The heart of the clock: a counter up to nine — Exercises

1. At which counter value does the carry signal `TC = Q0 & Q3` become active? Work out which binary number that is.
2. Why does the counter jump back already at **9** and not only at 15, as a simple 4-bit counter would?
3. Is the reset of this counter **synchronous** or **asynchronous**? How can you tell from the equations?
4. What is `TC` for when you want to connect several counting digits into a clock?

<details>
<summary>Show solution</summary>

1. `TC` is 1 when `Q3` and `Q0` are both set — that is `1001` = **9**. — 2. Additional conditions (e.g. `/Q3` in `Q1.R`) steer the counter back to 0 after 9 instead of advancing to 10; the forbidden BCD values 10–15 are avoided. — 3. Synchronous: `/RST` stands *in* the equations and acts with the clock (not immediately). — 4. `TC` enables the next counting digit (at its `CE`) as soon as this digit overflows from 9 to 0.

</details>
