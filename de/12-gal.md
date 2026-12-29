# Unter der Haube des Mammuts — Übungen

1. Welcher Teil des GAL ist **programmierbar** und welcher **fest verdrahtet**: das UND-Feld oder das ODER? Warum passt gerade diese Aufteilung zur SOP-Form?
2. Ein Ausgang Ihrer Schaltung benötigt nach der Minimierung **15 Produktterme**. Auf welche Pins eines GAL22V10 dürfen Sie ihn legen — und auf welche nicht? (Sehen Sie bei Bedarf in Anhang B nach.)
3. Nennen Sie die vier Einstellungen der OLMC. Welche davon entscheidet, ob ein Ausgang ein **Gedächtnis** hat?
4. Warum steht jeder Eingang dem UND-Feld in **zwei** Formen zur Verfügung, und was erspart das der Schaltung?

<details>
<summary>Lösung anzeigen</summary>

1. Programmierbar ist das **UND-Feld** (über die Fuses); das ODER ist fest. Weil eine SOP „ODER aus mehreren UND-Termen" ist, muss nur die UND-Stufe frei konfigurierbar sein. — 2. 15 Terme passen nur auf Pins mit ≥15 Budget: beim GAL22V10 allein die beiden „dicksten" Pins **18 und 19** (je 16 Terme); schon Pin 17 und 20 (je 14) reichen nicht. — 3. Polarität, kombinatorisch/registriert, Tristate, Rückführung; über **kombinatorisch/registriert** bekommt der Ausgang ein Gedächtnis. — 4. Als `I` und `/I` (wahr und invertiert); so braucht kein Produktterm ein eigenes NICHT-Gatter, um einen Eingang zu verneinen.

</details>
