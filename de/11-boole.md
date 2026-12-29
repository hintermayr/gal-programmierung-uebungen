# Die Kunst des Weglassens — Übungen

1. Vereinfachen Sie von Hand so weit wie möglich: `y = a & b # a & /b # /a & b`. (Tipp: erst `a` ausklammern, wo es geht.)
2. Formen Sie `/(a # b # c)` mit De Morgan in eine Form ohne äußere Negation um.
3. Setzen Sie korrekt die Klammern entsprechend der Rangfolge: Was bedeutet `a # b & c`? Und wie müsste man klammern, damit stattdessen *erst* `a # b` gilt?
4. Zeichnen Sie das KV-Diagramm für `y = 1` in den Zeilen `a=0,b=0` und `a=1,b=0`. Lässt sich die Funktion zu einem einzigen Produktterm zusammenfassen? Zu welchem?

<details>
<summary>Lösung anzeigen</summary>

1. `a & b # a & /b = a & (b # /b) = a`; es bleibt `y = a # /a & b`, und das vereinfacht sich weiter zu `a # b`. — 2. `/(a # b # c) = /a & /b & /c`. — 3. `a # b & c` bedeutet `a # (b & c)`, da `&` stärker bindet; für „erst `a # b`" schreibt man `(a # b) & c`. — 4. Beide Einsen liegen in der Spalte `b=0`, also ein waagerechter Zweierblock: `y = /b`.

</details>
