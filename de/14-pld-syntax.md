# Schaltungen in Worten — Übungen

1. Übersetzen Sie in galasm: „Der Ausgang `Y` ist 1, wenn `A` und `B` gesetzt sind, oder wenn `C` nicht gesetzt ist."
2. Welches Suffix braucht ein Ausgang, der seinen Wert erst bei der Taktflanke übernehmen soll? Und welche zwei Gleichungen gehören zu einem Tristate-Ausgang?
3. In einer fremden `.pld`-Datei steht `Q0 = A * B + /C`. Funktioniert das in GALedit, und wie würde GALedit dieselbe Gleichung selbst schreiben?
4. Eine Pinzeile beginnt mit `CLK I0 I1 …`. An welchem physischen Pin liegt `I1`, und warum ist die Reihenfolge der Namen entscheidend?

<details>
<summary>Lösung anzeigen</summary>

1. `Y = A & B # /C`. — 2. `.R` für registriert; ein Tristate-Ausgang braucht `Y.T = …` (Datenterm) und `Y.E = …` (Freigabe). — 3. Ja, GALedit liest `*` und `+`; es *schreibt* dieselbe Gleichung als `Q0 = A & B # /C`. — 4. `I1` ist der dritte Name, also **Pin 3**; die Position in der Pinzeile legt den physischen Pin fest — verrutscht ein Name, verrutscht die ganze Zuordnung.

</details>
