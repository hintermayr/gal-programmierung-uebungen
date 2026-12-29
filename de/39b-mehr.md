# Sechs Bausteine zum Weiterbauen — Übungen

1. Setzen Sie beim Volladdierer `A=1, B=1, CIN=1`. Lesen Sie `COUT SUM` als zweistellige Binärzahl — welche Dezimalzahl ergibt `1+1+1`?
2. Welche Belegung von `S1 S0` schaltet beim 4:1-Multiplexer den Eingang `D2` auf `Y`?
3. Warum ist beim 2:4-Dekoder bei `EN=0` *kein* Ausgang aktiv, egal welche Adresse anliegt?
4. Beim Prioritätsenkoder liegen `I1` und `I2` gleichzeitig an. Welche Nummer `A1 A0` erscheint — und warum nicht die von `I1`?
5. Durch das Schieberegister schieben Sie bei `DIN=1,0,0,0` (vier Takte). Wo steht die 1 nach dem vierten Takt?

<details>
<summary>Lösung anzeigen</summary>

1. `COUT SUM = 11` binär = **3**. — 2. `S1=1, S0=0` (die Zahl `10` zeigt auf `D2`). — 3. `EN` steht als Faktor in *jedem* Produktterm; ist es 0, wird jeder Term 0. — 4. `A1 A0 = 10`, also die **2** (= `I2`): `A1 = I3 # I2` ist durch `I2` schon gesetzt, und `A0 = I3 # /I2 & I1` bleibt 0, weil `/I2` falsch ist — die höhere Priorität von `I2` verdeckt `I1`. — 5. Nach vier Takten ist die 1 von `Q0` bis `Q3` durchgewandert und steht in `Q3` (danach fällt sie hinten heraus).

</details>
