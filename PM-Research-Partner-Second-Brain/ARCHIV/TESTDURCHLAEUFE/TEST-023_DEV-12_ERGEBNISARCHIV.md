# DEV-12 · Ergebnisarchiv und Baseline-Freigabe

**Abnahme am 09.12.2026.** Bastian bestätigte den Regressionstest im Codespace und den manuellen Merge. [Geprüfter Commit fefe7f5](https://github.com/basti7cp/pm-research-partner-copilot/commit/fefe7f512e30d3524af4660a3e1160095f8d2372) · [Merge f68e0de auf main](https://github.com/basti7cp/pm-research-partner-copilot/commit/f68e0ded71560f7afc56d605b645820a109a4b80) · [PR #21](https://github.com/basti7cp/pm-research-partner-copilot/pull/21)

## Umsetzung

- Nach einem operativen Export ruft Copilot gemäß Repo-Anweisung `scripts/publish_results.py archive` auf. Excel und Prüfbericht liegen unter `Output/Recherche_<Stichtag>/<Lauf-ID>/<Runde>/`. `Pruefdaten/` enthält unter anderem Manifest, Auftrag, Snapshot mit Receipt und die verfügbaren Reviewnachweise.
- Archivieren und Freigeben sind getrennt. Auch ein Entwurf kann ins Archiv. Nach ausdrücklicher menschlicher Bestätigung der verlinkten Version prüft `promote` Dateiprüfsummen, fachlichen Freigabestand und vollständigen Routenumfang. Excel, Freigabevermerk und der Eintrag mit Verweis auf die archivierte `final.json` werden gemeinsam registriert.
- Sobald der Stand auf dem Branch für Folgeaufträge liegt, wählt ein reguläres Update die jüngste zum Stichtag passende registrierte Baseline. Historische Baselines bleiben ausdrücklich auswählbar. GitHub-Schreibrechte und gegebenenfalls der menschliche Merge bestimmen, wann der Stand dort verfügbar ist.

## Nachgewiesene Tests und offener Praxistest

- Codespace bei `fefe7f5`: **449 Unit-Tests mit OK** und **193 bestandene Offline-Preflight-Prüfungen**, von Bastian bestätigt.
- Die Regression deckt wiederholte Veröffentlichung und Registrierung, manipulierte Excel-Dateien, unvollständigen Routenumfang und die Baseline-Auswahl ab. Der Git-Ablauf wurde zusätzlich mit einem lokalen Test-Remote geprüft.
- Der Ende-zu-Ende-Praxistest im tatsächlichen Enterprise-Repo steht aus. Dort den Publikationsbranch einmalig konfigurieren und die Kette vom Copilot-Export über die bestätigte Freigabe bis zur Auswahl im Folgelauf mit den tatsächlichen Schreib- und Merge-Rechten prüfen. [Betriebsanleitung](https://github.com/basti7cp/pm-research-partner-copilot/blob/f68e0ded71560f7afc56d605b645820a109a4b80/docs/copilot-operation.md)
