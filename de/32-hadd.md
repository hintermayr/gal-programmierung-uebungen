# Wie ein Chip rechnen lernt: der Halbaddierer — Übungen

1. Lesen Sie die beiden Ausgänge `C S` des Halbaddierers bei `A=1, B=1` als zweistellige Binärzahl. Welche Dezimalzahl ergibt das?
2. Welche beiden Gatter bilden Summe und Übertrag — und warum gerade diese?
3. Warum heißt die Schaltung „*Halb*addierer"? Was kann sie nicht, das ein Volladdierer kann?
4. Füllen Sie die fehlende Zeile: Bei `A=0, B=1` ist `S = ?` und `C = ?`.

<details>
<summary>Lösung anzeigen</summary>

1. `C S = 10` binär = **2** (der Chip rechnet 1+1). — 2. `S = A ⊕ B` (XOR, denn die Summe ist 1 bei verschiedenen Bits) und `C = A & B` (UND, Übertrag nur wenn beide 1). — 3. Er kann keinen **hereinkommenden** Übertrag aus einer vorherigen Spalte verarbeiten; der Volladdierer addiert drei Bits. — 4. `S = 1`, `C = 0`.

</details>
