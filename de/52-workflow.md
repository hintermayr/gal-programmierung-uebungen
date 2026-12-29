# In die Wirklichkeit: vom Entwurf zum Steckbrett — Übungen

1. Zählen Sie die sieben Stationen vom Entwurf bis zum getesteten Chip auf.
2. Welche drei Dinge liest man als Erstes aus der IO-Übersicht ab, und warum ist Pin 1 so wichtig?
3. Warum darf man **Verify** beim Brennen nicht überspringen, und warum schaltet man beim Umstecken die Spannung ab?
4. Ein offener Eingang verhält sich am Steckbrett anders als in der Simulation. Wie — und was folgt daraus für die Verdrahtung?

<details>
<summary>Lösung anzeigen</summary>

1. **Entwerfen → Erzeugen → Simulieren → Prüfen → Bepinnen → Brennen → Verdrahten/Testen**. — 2. **Pin 1** (Kerbe), **GND/VCC** und der **Takt**; Pin 1 ist der Bezugspunkt für die ganze Verdrahtung — verzählt man sich dort, sitzt alles falsch. — 3. **Verify** bestätigt, dass im Chip wirklich die berechneten Fuses stehen; ein Chip unter Spannung ein- oder auszustecken zerstört ihn leicht, darum Strom aus. — 4. GALedit simuliert einen offenen Eingang als **0**; am Steckbrett nimmt er beliebige, flackernde Werte an — darum muss jeder unbenutzte Eingang über einen Widerstand auf GND oder VCC gelegt werden.

</details>
