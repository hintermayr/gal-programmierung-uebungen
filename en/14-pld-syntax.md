# Circuits in Words — Exercises

1. Translate into galasm: "The output `Y` is 1 when `A` and `B` are set, or when `C` is not set."
2. Which suffix does an output need if it is to take on its value only at the clock edge? And which two equations belong to a tristate output?
3. A foreign `.pld` file contains `Q0 = A * B + /C`. Does that work in GALedit, and how would GALedit itself write the same equation?
4. A pin line begins with `CLK I0 I1 …`. At which physical pin does `I1` lie, and why is the order of the names decisive?

<details>
<summary>Show solution</summary>

1. `Y = A & B # /C`. — 2. `.R` for registered; a tristate output needs `Y.T = …` (data term) and `Y.E = …` (enable). — 3. Yes, GALedit reads `*` and `+`; it *writes* the same equation as `Q0 = A & B # /C`. — 4. `I1` is the third name, so **pin 3**; the position in the pin line fixes the physical pin — if a name slips, the whole assignment slips.

</details>
