# Eleven chips and a glow: the Nixie clock — Exercises

1. Of which two groups of GALs does the Nixie clock consist, and how many chips are there in all?
2. Why does a Nixie tube need a **BCD→1-of-10** decoder and not the four BCD bits directly?
3. How many cathodes does a Nixie tube have, and how many of them glow at one time?
4. Why do **five** counters suffice for **six** digit tubes?

<details>
<summary>Show solution</summary>

1. Five counter GALs (the clock from Chapter 16) and six decoder GALs — together **eleven**. — 2. A tube has ten separate cathodes; it needs exactly *one* active line, not four encoded bits. — 3. Ten cathodes (0–9), of which always exactly **one** glows. — 4. The hours GAL delivers both hour digits at once (ones *and* tens), so it feeds two decoders.

</details>
