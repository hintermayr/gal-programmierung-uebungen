# Your First Own Creation — Exercises

1. Name the six stations of the design path in the correct order.
2. Why is the equation of the lower bit simply `Q0.R = /Q0 & /RST`? Which component from Part III lies behind it?
3. What role does the input `DIR` play in the equation of `Q1` — and which component does this role correspond to?
4. Why, in your own design, are precisely the **edges** (overflow 3→0, underflow 0→3) the most important test cases?

<details>
<summary>Show solution</summary>

1. **Idea into words → transition table → equations → enter → simulate → check → burn**. — 2. The lower bit flips on every clock — that is a **toggle flip-flop** (Part III); `/RST` additionally forces the 0. — 3. `DIR` *chooses* between counting up (`Q1 XOR Q0`) and counting down (`Q1 XOR /Q0`) — the role of the select input of a **multiplexer**. — 4. At the edges the counting pattern turns over; there hide the faults that remain invisible under straightforward use.

</details>
