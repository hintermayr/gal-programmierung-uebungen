# Wer ist gemeint? Der Adressdekoder — Übungen

1. Bei welcher Adressbit-Belegung von `A15 A14 A13 A12` wird `/CS2` aktiv? Erinnern Sie sich: aktiv heißt bei aktiv-LOW **0**.
2. Was bedeutet der Schrägstrich in `/CS0`, und welchen Pegel erwartet der angeschlossene Speicher an seinem `/CE`-Eingang?
3. Wie viele Chip-Selects könnte man mit *drei* statt zwei unteren Adressbits ansteuern?
4. Was geschieht mit allen vier Chip-Selects, wenn `A15 = 0` ist, und warum?

<details>
<summary>Lösung anzeigen</summary>

1. `A15=1, A14=0, A13=1, A12=0`; dann fällt `/CS2` auf 0. — 2. Der Schrägstrich bedeutet aktiv-LOW; der Speicher erwartet an `/CE` eine **0**, um aufzuwachen. — 3. Acht ($2^3 = 8$). — 4. Keiner wird aktiv — alle Gleichungen enthalten `A15` als UND-Faktor, und ohne `A15=1` ist der ganze adressierte Bereich nicht gemeint.

</details>
