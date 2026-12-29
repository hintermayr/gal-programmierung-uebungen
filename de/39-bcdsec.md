# Das Herz der Uhr: ein Zähler bis neun — Übungen

1. Bei welchem Zählerstand wird das Übertragssignal `TC = Q0 & Q3` aktiv? Rechnen Sie nach, welche Binärzahl das ist.
2. Warum springt der Zähler schon bei **9** zurück und nicht erst bei 15, wie es ein einfacher 4-Bit-Zähler täte?
3. Ist der Reset dieses Zählers **synchron** oder **asynchron**? Woran erkennt man das in den Gleichungen?
4. Wozu dient `TC`, wenn man mehrere Zählstellen zu einer Uhr verbinden will?

<details>
<summary>Lösung anzeigen</summary>

1. `TC` ist 1, wenn `Q3` und `Q0` beide gesetzt sind — das ist `1001` = **9**. — 2. Zusätzliche Bedingungen (z. B. `/Q3` in `Q1.R`) lenken den Zähler nach 9 zurück auf 0, statt zu 10 weiterzugehen; die verbotenen BCD-Werte 10–15 werden gemieden. — 3. Synchron: `/RST` steht *in* den Gleichungen und wirkt mit dem Takt (nicht sofort). — 4. `TC` gibt die nächste Zählstelle frei (an deren `CE`), sobald diese Stelle von 9 auf 0 überläuft.

</details>
