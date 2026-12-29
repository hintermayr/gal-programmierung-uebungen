# The First Awakening: XOR — Exercises

1. For which of the four input combinations is the XOR output **0**?
2. Attach a **NOT** to the output of the XOR (graphically or in the text). What function does this create, and when is its output 1?
3. Using the Karnaugh map from Part I, explain why XOR needs exactly **two** product terms and cannot be simplified any further.
4. A colleague claims that `O0 = I0 # I1` is the same as XOR. Refute it with a single input combination.

<details>
<summary>Show solution</summary>

1. At `00` and `11` (equal inputs). — 2. **XNOR**; its output is 1 when the inputs are *equal* (`00` and `11`). — 3. The two ones lie diagonally and form no shared block — two separate terms remain. — 4. At `I0=1, I1=1`, `I0 # I1 = 1`, but XOR is `0`.

</details>
