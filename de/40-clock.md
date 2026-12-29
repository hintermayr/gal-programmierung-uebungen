# Fünf Chips werden eine Uhr — Übungen

1. Aus wie vielen GAL-Instanzen besteht die Uhr, und welche Zählbereiche haben die Sekunden-Einer, die Zehnersekunden und die Stunden?
2. Erklären Sie die **TC → CE**-Kette: Wann zählt die Zehnersekunden-Stelle eins weiter?
3. Was unterscheidet eine **Instanz** von einem **Gerätetyp** in der System-Sicht?
4. Wozu dient der Knopf **⧉ Aufklappen**, und wann ist er nützlich?

<details>
<summary>Lösung anzeigen</summary>

1. Fünf Instanzen; Sekunden-/Minuten-Einer zählen 0–9, Zehnersekunden/-minuten 0–5, die Stunden 0–23. — 2. Der Übertrag `TC` einer Stelle geht auf den `CE` (Zähl-Freigabe) der nächsten; die Zehnersekunden zählen genau dann weiter, wenn die Sekunden von 9 auf 0 überlaufen. — 3. Ein **Gerätetyp** ist der einmal entworfene GAL; eine **Instanz** ist ein konkret ins System gesetztes Exemplar davon (mehrere möglich). — 4. Er öffnet alle GAL-Instanzen und zeigt ihre innere Logik zugleich — gut zum Verstehen des ganzen Systems.

</details>
