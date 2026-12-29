# Into Reality: From Design to Breadboard — Exercises

1. List the seven stations from design to tested chip.
2. Which three things are read off first from the IO overview, and why is pin 1 so important?
3. Why may you not skip **Verify** when burning, and why do you switch the voltage off when re-plugging?
4. An open input behaves differently on the breadboard than in the simulation. How — and what follows from that for the wiring?

<details>
<summary>Show solution</summary>

1. **Design → Generate → Simulate → Check → Pin → Burn → Wire/Test**. — 2. **Pin 1** (notch), **GND/VCC** and the **clock**; pin 1 is the reference point for the whole wiring — miscount there, and everything sits wrong. — 3. **Verify** confirms that the computed fuses really stand in the chip; plugging a chip in or out under power easily destroys it, so power off. — 4. GALedit simulates an open input as **0**; on the breadboard it takes on arbitrary, flickering values — so every unused input must be tied through a resistor to GND or VCC.

</details>
