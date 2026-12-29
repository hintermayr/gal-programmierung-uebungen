# Die Sprache aus zwei Wörtern — Übungen

1. Wie viele verschiedene Kombinationen kann ein Wort aus **6 Bit** annehmen? Und wie viele aus **10 Bit**?
2. Stellen Sie die **Wahrheitstabelle** für ein NAND-Gatter mit zwei Eingängen auf und leiten Sie daraus die **Summe von Produkten** ab.
3. Zu welcher einfachen Verknüpfung ist der Ausdruck `/a # /b` gleichwertig? (Tipp: Es ist ein zusammengesetztes Gatter aus diesem Kapitel.)
4. Entscheiden Sie für jede Schaltung, ob sie **kombinatorisch** oder **sequenziell** ist: (a) ein Volladdierer, (b) ein Sekundenzähler, (c) ein 7-Segment-Dekoder, (d) eine Ampelsteuerung.

<details>
<summary>Lösung anzeigen</summary>

1. $2^6 = 64$ bzw. $2^{10} = 1024$. — 2. NAND ist 0 nur bei `a=1, b=1`; es ist also 1 in den drei anderen Zeilen: `/a & /b # /a & b # a & /b` (kürzer: `/a # /b`). — 3. NAND, denn nach De Morgan ist `/a # /b = /(a & b)`. — 4. kombinatorisch: (a), (c); sequenziell: (b), (d) — sie haben ein Gedächtnis.

</details>
