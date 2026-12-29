# The Language the Burner Understands — Exercises

1. What do the markers `*QF`, `*F`, and `*G` mean in the header of a JEDEC file?
2. A JEDEC file contains only a few `*L` lines, although the chip has thousands of fuses. Why are most missing — and how does the burner know their value anyway?
3. What are the **two** checksums at the end of the file for, and what happens if a bit flips during transmission?
4. Why should you *not* set the **security bit** (`*G1`) while learning?

<details>
<summary>Show solution</summary>

1. `*QF` = total number of fuses, `*F` = default state of all fuses (usually 0), `*G` = security bit (0 = off). — 2. Because `*F0` already says that all fuses are 0; only the deviations are listed as `*L` lines — this keeps the file short. — 3. `*C` is the fuse checksum, the second number is the file checksum over STX…ETX; if a bit flips, they no longer match, and a proper burner raises the alarm. — 4. A set security bit prevents read-out — you lose the ability to look at the chip's cards.

</details>
