# The Jump: a Computer That Decides — Exercises

1. What is a **ROM**, and why can it be realized as a GAL?
2. Name the three jump instructions and say which one jumps **unconditionally** and which jump **conditionally**.
3. How does the CPU recognize whether it should carry out a conditional jump (`JZ`/`JNZ`)? Which signal plays the leading role, and where does it come from?
4. The priority order of the loadable program counter is RST > LD > HOLD > counting. What happens when `RST` and `LD` are both 1 at the same time?

<details>
<summary>Show solution</summary>

1. A read-only memory: a fixed instruction for each address — that is a combinational table (SOP) that fits into a GAL. — 2. `JMP` jumps **unconditionally**; `JZ` and `JNZ` jump **conditionally** (depending on the accumulator). — 3. Via the signal `Z` (= accumulator is 0), which the decoder forms from the fed-back accumulator bits. — 4. `RST` wins: the counter is set to 0, the jump does not get its turn.

</details>
