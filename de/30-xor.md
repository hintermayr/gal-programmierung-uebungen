# Das erste Erwachen: XOR — Übungen

1. Bei welchen der vier Eingangskombinationen ist der XOR-Ausgang **0**?
2. Hängen Sie (grafisch oder im Text) ein **NOT** an den Ausgang des XOR. Welche Funktion entsteht, und wann ist ihr Ausgang 1?
3. Begründen Sie mit dem KV-Diagramm aus Teil I, warum XOR genau **zwei** Produktterme braucht und sich nicht weiter vereinfachen lässt.
4. Ein Kollege behauptet, `O0 = I0 # I1` sei dasselbe wie XOR. Widerlegen Sie es mit einer einzigen Eingangskombination.

<details>
<summary>Lösung anzeigen</summary>

1. Bei `00` und `11` (gleiche Eingänge). — 2. **XNOR**; sein Ausgang ist 1, wenn die Eingänge *gleich* sind (`00` und `11`). — 3. Die beiden Einsen liegen diagonal und bilden keinen gemeinsamen Block — zwei getrennte Terme bleiben. — 4. Bei `I0=1, I1=1` ist `I0 # I1 = 1`, XOR aber `0`.

</details>
