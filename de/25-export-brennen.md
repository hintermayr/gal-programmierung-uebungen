# Der Funke springt über — Übungen

1. Welche drei Dinge sollten Sie von einem fertigen Entwurf aufbewahren, und worin unterscheiden sie sich (`.jed`, `.pld`, Projektdatei)?
2. Nennen Sie die sieben Schritte der Brenn-Anleitung in der richtigen Reihenfolge.
3. Warum steuert GALedit das Programmiergerät **nicht** selbst an? Nennen Sie den Hauptgrund.
4. Zwei Handgriffe beim Brennen entscheiden oft über einen heilen oder zerstörten Chip. Welche?

<details>
<summary>Lösung anzeigen</summary>

1. Die `.jed` (Fuse-Datei zum Brennen), die `.pld` (lesbarer Quelltext zum Weiterarbeiten) und die **Projektdatei** (enthält *alles*: Grafik, Text, Pins, Testbench). — 2. Select Device → Load JEDEC → Chip einlegen (Pin 1!) → Blank Check → Program → Verify → (optional Security). — 3. Weil ein fehlerhaftes Brenn-Protokoll einen echten Chip beschädigen könnte; GALedit liefert die bit-genaue Datei und überlässt das Brennen der bewährten Programmer-Software. — 4. **Pin 1 richtig ausrichten** und **Verify** nicht überspringen.

</details>
