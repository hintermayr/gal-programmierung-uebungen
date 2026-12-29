# Bringing the Circuit to Life — Exercises

1. Why does the Simulation tab show a truth table for a **combinational** circuit, but not for a **registered** one?
2. You want to watch a counter count across many clocks. Which tab do you choose, and which **pattern** do you give the clock input?
3. What does the stimulus pattern `Reset: 1 0 0 0` mean — what does `Reset` do over the first four steps and after that?
4. What is a **bus** in the waveform for, and why is it useful with a 4-bit counter?

<details>
<summary>Show solution</summary>

1. With combinational logic the output depends only on the inputs — the table is complete; with registered logic it also depends on the stored state, so a simple table would be pointless. — 2. The **Waveform** tab; the clock gets a clock divider, e.g. `÷2`. — 3. `Reset` is 1 on the first step, then 0 — and the **last value is held**, so it stays 0 from step 4 on. — 4. A bus gathers several bits into **one number**; this way you read the count directly instead of adding four lines in your head.

</details>
