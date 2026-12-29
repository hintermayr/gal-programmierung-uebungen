# Der Prüfer, der mitdenkt — Übungen

1. Ordnen Sie den drei DRC-Stufen ✗/⚠/ℹ zu: (a) „übersetzt nicht", (b) „harmloser Fingerzeig", (c) „wahrscheinlich nicht gewollt".
2. Die DRC meldet „Ausgang Q nutzt 7/8 Produktterme (nahe am Limit)". Ist das ein Fehler? Was könnten Sie tun, wenn der Ausgang noch einen Term mehr bräuchte?
3. Was ist eine **kombinatorische Rückkopplungsschleife**, warum ist sie gefährlich, und mit welchem einfachen Mittel behebt man sie meist?
4. Sie haben beim GAL22V10 ein `AR = …` formuliert, aber keinen registrierten Ausgang. Was sagt die DRC, und warum?

<details>
<summary>Lösung anzeigen</summary>

1. (a) ✗ Fehler, (b) ℹ Hinweis, (c) ⚠ Warnung. — 2. Nein, nur ein Hinweis; braucht der Ausgang mehr, minimiert man die Gleichung oder legt ihn auf einen Pin mit größerem Budget. — 3. Ein kombinatorischer Ausgang hängt über Umwege ohne Takt von sich selbst ab; er kann schwingen oder latchen. Meist hilft es, den Ausgang zu **registrieren** (`.R`) — ein Takt bricht die Schleife. — 4. „AR/SP gesetzt, aber kein registrierter Ausgang – bleibt ohne Wirkung", weil es gar keine Register zum Zurücksetzen gibt.

</details>
