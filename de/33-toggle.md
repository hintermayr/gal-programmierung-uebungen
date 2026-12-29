# Der erste Gedanke: ein Flipflop, das sich erinnert — Übungen

1. Warum wäre `Q = /Q` als **kombinatorische** Gleichung unsinnig — und was macht `Q.R = /Q` sinnvoll?
2. Der Takt läuft mit 8 Hz. Mit welcher Frequenz wechselt der Ausgang `Q` des Toggle-Flipflops seinen Zustand?
3. Sie schalten drei Toggle-Flipflops hintereinander (jedes taktet das nächste). Welche Frequenz hat der letzte Ausgang bei 8 Hz Eingangstakt — und wie nennt man diese Schaltung?
4. Über welchen Pin kommt beim GAL22V10 der Takt, und muss er in der Gleichung genannt werden?

<details>
<summary>Lösung anzeigen</summary>

1. Kombinatorisch wäre es ein Widerspruch (Q zugleich es selbst und sein Gegenteil); das `.R` trennt *jetzt* von *gleich* — Q übernimmt beim Takt den *aktuellen* Wert von /Q. — 2. 4 Hz — das Toggle halbiert die Frequenz. — 3. 1 Hz ($8 \to 4 \to 2 \to 1$); es ist ein **Frequenzteiler** bzw. 3-Bit-Binärzähler. — 4. Über **Pin 1** (gemeinsamer Takt); er muss nicht genannt werden.

</details>
