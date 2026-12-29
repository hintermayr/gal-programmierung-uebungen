# Elf Chips und ein Leuchten: die Nixie-Uhr — Übungen

1. Aus welchen zwei Gruppen von GALs besteht die Nixie-Uhr, und wie viele Chips sind es insgesamt?
2. Warum braucht eine Nixie-Röhre einen **BCD→1-aus-10**-Dekoder und nicht die vier BCD-Bits direkt?
3. Wie viele Kathoden hat eine Nixie-Röhre, und wie viele davon leuchten zu einem Zeitpunkt?
4. Warum genügen **fünf** Zähler für **sechs** Ziffernröhren?

<details>
<summary>Lösung anzeigen</summary>

1. Fünf Zähler-GALs (die Uhr aus Kapitel 16) und sechs Dekoder-GALs — zusammen **elf**. — 2. Eine Röhre hat zehn getrennte Kathoden; sie braucht genau *eine* aktive Leitung, nicht vier kodierte Bits. — 3. Zehn Kathoden (0–9), von denen immer genau **eine** leuchtet. — 4. Der Stunden-GAL liefert beide Stundenziffern zugleich (Einer *und* Zehner), speist also zwei Dekoder.

</details>
