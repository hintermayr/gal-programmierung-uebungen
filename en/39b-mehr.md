# Six Building Blocks to Build On — Exercises

1. On the full adder, set `A=1, B=1, CIN=1`. Read `COUT SUM` as a two-digit binary number — what decimal value does `1+1+1` give?
2. Which setting of `S1 S0` switches input `D2` to `Y` on the 4:1 multiplexer?
3. Why is *no* output active on the 2:4 decoder when `EN=0`, whatever the address?
4. On the priority encoder, `I1` and `I2` are asserted at the same time. Which number `A1 A0` appears — and why not that of `I1`?
5. You push `DIN=1,0,0,0` through the shift register (four clocks). Where does the 1 sit after the fourth clock?

<details>
<summary>Show solution</summary>

1. `COUT SUM = 11` binary = **3**. — 2. `S1=1, S0=0` (the number `10` points at `D2`). — 3. `EN` is a factor in *every* product term; if it is 0, every term becomes 0. — 4. `A1 A0 = 10`, i.e. **2** (= `I2`): `A1 = I3 # I2` is already set by `I2`, and `A0 = I3 # /I2 & I1` stays 0 because `/I2` is false — the higher priority of `I2` masks `I1`. — 5. After four clocks the 1 has travelled from `Q0` to `Q3` and sits in `Q3` (after that it drops off the end).

</details>
