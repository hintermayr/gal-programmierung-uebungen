# A Traffic Light Learns the Sequence — Exercises

1. How many registered bits does a machine with **four** states need? And how many for **six** states?
2. Which phase belongs to the state `Q1 Q0 = 11`, and which lamps light up there?
3. Split the five equations into two groups: which form the **state register** (memory), which the **lamps** (combinational)? How do you tell them apart?
4. Simplify `Q0.R = /Q0 & /Q1 # /Q0 & Q1`. What do you notice?

<details>
<summary>Show solution</summary>

1. Four states → 2 bits; six states → 3 bits (since $2^2=4$ is not enough, $2^3=8$). — 2. `11` is **RED+YELLOW**; `gelb` and `rot` light up together. — 3. The two `.R` equations (`Q1.R`, `Q0.R`) are the state register; `gruen`, `gelb`, `rot` (without suffix) are combinational — recognizable by the `.R`. — 4. `/Q0 & (/Q1 # Q1) = /Q0`; the lower bit is a simple toggle.

</details>
