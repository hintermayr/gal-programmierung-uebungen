# The Checker That Thinks Along — Exercises

1. Match the three DRC degrees ✗/⚠/ℹ to: (a) "does not translate", (b) "harmless pointer", (c) "probably not intended".
2. The DRC reports "Output Q uses 7/8 product terms (near the limit)". Is this an error? What could you do if the output needed one more term?
3. What is a **combinational feedback loop**, why is it dangerous, and by what simple means is it usually fixed?
4. You have formulated an `AR = …` on the GAL22V10, but no registered output. What does the DRC say, and why?

<details>
<summary>Show solution</summary>

1. (a) ✗ Error, (b) ℹ Note, (c) ⚠ Warning. — 2. No, only a note; if the output needs more, minimize the equation or place it on a pin with a larger budget. — 3. A combinational output depends on itself by a roundabout path without a clock; it may oscillate or latch. Usually it helps to **register** the output (`.R`) — a clock breaks the loop. — 4. "AR/SP set, but no registered output – has no effect", because there are no registers at all to be reset.

</details>
