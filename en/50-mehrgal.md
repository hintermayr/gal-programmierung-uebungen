# Many Chips, One System — Exercises

1. How do the **Device view** and the **System view** differ? With which concept from Part II can the System view be compared?
2. What is an **instance**, and what happens to all instances when you change their device type?
3. State the "iron law" of wiring in one sentence. How, then, can a bus share several sources?
4. A system consists of four GALs. How many JEDEC files do you burn, and where does the wiring between the chips arise?

<details>
<summary>Show solution</summary>

1. The Device view designs *one* GAL (gates, flip-flops, pins), the System view the *interplay* of whole GALs; it is like a **macro**, only one storey higher. — 2. A concrete specimen of a device type within the system; a change to the type affects **all** of its instances at once. — 3. **One net, one driver** — several drivers are a short circuit; a bus permits several sources only when exactly one drives at a time and the others fall silent via **tristate**. — 4. **Four** JEDEC files (one per chip); the wiring arises not inside the chip, but on the **breadboard/circuit board**.

</details>
