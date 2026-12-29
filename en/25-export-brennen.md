# The Spark Jumps Across — Exercises

1. Which three things should you keep from a finished design, and how do they differ (`.jed`, `.pld`, project file)?
2. Name the seven steps of the burn instructions in the correct order.
3. Why does GALedit **not** drive the programming device itself? Name the main reason.
4. Two moves during burning often decide between a sound or a destroyed chip. Which?

<details>
<summary>Show solution</summary>

1. The `.jed` (fuse file for burning), the `.pld` (readable source text for going on working), and the **project file** (contains *everything*: graphic, text, pins, testbench). — 2. Select Device → Load JEDEC → insert chip (pin 1!) → Blank Check → Program → Verify → (optional Security). — 3. Because a faulty burn protocol could damage a real chip; GALedit delivers the bit-exact file and leaves the burning to the proven programmer software. — 4. **Align pin 1 correctly** and do not skip **Verify**.

</details>
