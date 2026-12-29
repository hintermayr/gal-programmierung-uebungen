# Viele Chips, ein System — Übungen

1. Worin unterscheiden sich **Geräte-Sicht** und **System-Sicht**? Mit welchem Begriff aus Teil II lässt sich die System-Sicht vergleichen?
2. Was ist eine **Instanz**, und was geschieht mit allen Instanzen, wenn Sie ihren Gerätetyp ändern?
3. Formulieren Sie das „eiserne Gesetz" der Verdrahtung in einem Satz. Wie teilt sich dennoch ein Bus mehrere Quellen?
4. Ein System besteht aus vier GALs. Wie viele JEDEC-Dateien brennen Sie, und wo entsteht die Verdrahtung zwischen den Chips?

<details>
<summary>Lösung anzeigen</summary>

1. Die Geräte-Sicht entwirft *einen* GAL (Gatter, Flipflops, Pins), die System-Sicht das *Zusammenspiel* ganzer GALs; sie ist wie ein **Makro**, nur eine Etage höher. — 2. Ein konkretes Exemplar eines Gerätetyps im System; eine Änderung am Typ wirkt auf **alle** seine Instanzen zugleich. — 3. **Ein Netz, ein Treiber** — mehrere Treiber sind ein Kurzschluss; ein Bus erlaubt mehrere Quellen nur, wenn immer genau eine treibt und die anderen über **Tri-State** schweigen. — 4. **Vier** JEDEC-Dateien (eine je Chip); die Verdrahtung entsteht nicht im Chip, sondern auf dem **Steckbrett/der Platine**.

</details>
