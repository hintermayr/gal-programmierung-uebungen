# Eine Ampel lernt die Reihenfolge — Übungen

1. Wie viele registrierte Bits braucht ein Automat mit **vier** Zuständen? Und wie viele für **sechs** Zustände?
2. Welche Phase gehört zum Zustand `Q1 Q0 = 11`, und welche Lampen leuchten dort?
3. Teilen Sie die fünf Gleichungen in zwei Gruppen: Welche bilden das **Zustandsregister** (Gedächtnis), welche die **Lampen** (kombinatorisch)? Woran erkennt man das?
4. Vereinfachen Sie `Q0.R = /Q0 & /Q1 # /Q0 & Q1`. Was fällt Ihnen auf?

<details>
<summary>Lösung anzeigen</summary>

1. Vier Zustände → 2 Bit; sechs Zustände → 3 Bit (denn $2^2=4$ reicht nicht, $2^3=8$). — 2. `11` ist **ROT+GELB**; `gelb` und `rot` leuchten gemeinsam. — 3. Die beiden `.R`-Gleichungen (`Q1.R`, `Q0.R`) sind das Zustandsregister; `gruen`, `gelb`, `rot` (ohne Suffix) sind kombinatorisch — erkennbar am `.R`. — 4. `/Q0 & (/Q1 # Q1) = /Q0`; das untere Bit ist ein schlichtes Toggle.

</details>
