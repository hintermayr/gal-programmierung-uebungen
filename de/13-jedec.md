# Die Sprache, die der Brenner versteht — Übungen

1. Was bedeuten die Marken `*QF`, `*F` und `*G` im Kopf einer JEDEC-Datei?
2. Eine JEDEC-Datei enthält nur wenige `*L`-Zeilen, obwohl der Chip Tausende Fuses hat. Warum fehlen die meisten — und wie weiß der Brenner trotzdem ihren Wert?
3. Wozu dienen die **zwei** Prüfsummen am Dateiende, und was geschieht, wenn beim Übertragen ein Bit kippt?
4. Warum sollten Sie das **Security-Bit** (`*G1`) beim Lernen *nicht* setzen?

<details>
<summary>Lösung anzeigen</summary>

1. `*QF` = Gesamtzahl der Fuses, `*F` = Default-Zustand aller Fuses (meist 0), `*G` = Security-Bit (0 = aus). — 2. Weil `*F0` schon sagt, dass alle Fuses 0 sind; nur die Abweichungen werden als `*L`-Zeilen aufgelistet — das hält die Datei kurz. — 3. `*C` ist die Fuse-Prüfsumme, die zweite Zahl die Datei-Prüfsumme über STX…ETX; kippt ein Bit, stimmen sie nicht mehr, und ein ordentlicher Brenner schlägt Alarm. — 4. Ein gesetztes Security-Bit verhindert das Auslesen — Sie verlieren die Möglichkeit, dem Chip in die Karten zu schauen.

</details>
