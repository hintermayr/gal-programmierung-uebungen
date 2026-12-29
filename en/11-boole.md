# The Art of Leaving Out — Exercises

1. Simplify by hand as far as possible: `y = a & b # a & /b # /a & b`. (Hint: first factor out `a` where you can.)
2. Transform `/(a # b # c)` with De Morgan into a form without an outer negation.
3. Place the parentheses correctly according to precedence: what does `a # b & c` mean? And how would you have to parenthesize so that `a # b` applies *first* instead?
4. Draw the K-map for `y = 1` in the rows `a=0,b=0` and `a=1,b=0`. Can the function be combined into a single product term? Into which?

<details>
<summary>Show solution</summary>

1. `a & b # a & /b = a & (b # /b) = a`; this leaves `y = a # /a & b`, which simplifies further to `a # b`. — 2. `/(a # b # c) = /a & /b & /c`. — 3. `a # b & c` means `a # (b & c)`, since `&` binds more tightly; for "`a # b` first" you write `(a # b) & c`. — 4. Both ones lie in the column `b=0`, so a horizontal block of two: `y = /b`.

</details>
