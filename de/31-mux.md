# Eine Weiche für Signale: der Multiplexer — Übungen

1. Beim 2:1-Multiplexer: Welchen Eingang gibt `O` aus, wenn `S=0` ist? Und bei `S=1`?
2. Zeigen Sie an der Gleichung `O = S & B # /S & A`, warum bei `S=0` der Eingang `B` **keine** Wirkung hat.
3. Wie viele Auswahleingänge braucht ein **4:1**-Multiplexer, und warum? (Hauptzahl aus Teil I!)
4. Entwerfen Sie in Gedanken einen 2:1-MUX, der statt `A`/`B` die Konstanten `0` und `1` umschaltet. Welche einfache Funktion von `S` entsteht dabei?

<details>
<summary>Lösung anzeigen</summary>

1. Bei `S=0` gibt `O` den Eingang `A` aus, bei `S=1` den Eingang `B`. — 2. Bei `S=0` ist der erste Term `S & B = 0` (unabhängig von `B`), es bleibt nur `/S & A = A`. — 3. Zwei Auswahleingänge, denn $2^2 = 4$ Quellen. — 4. `O = S & 1 # /S & 0 = S` — der MUX wird zum simplen Durchreichen von `S`.

</details>
