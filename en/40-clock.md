# Five chips become a clock — Exercises

1. Of how many GAL instances does the clock consist, and which counting ranges do the ones-of-seconds, the tens-of-seconds and the hours have?
2. Explain the **TC → CE** chain: when does the tens-of-seconds digit count one further?
3. What distinguishes an **instance** from a **device type** in the System view?
4. What is the **⧉ Expand** button for, and when is it useful?

<details>
<summary>Show solution</summary>

1. Five instances; ones-of-seconds/minutes count 0–9, tens-of-seconds/minutes 0–5, the hours 0–23. — 2. The carry `TC` of one digit goes to the `CE` (count enable) of the next; the tens-of-seconds count onward exactly when the seconds overflow from 9 to 0. — 3. A **device type** is the GAL designed once; an **instance** is a concrete copy of it placed into the system (several are possible). — 4. It opens all GAL instances and shows their inner logic at once — good for understanding the whole system.

</details>
