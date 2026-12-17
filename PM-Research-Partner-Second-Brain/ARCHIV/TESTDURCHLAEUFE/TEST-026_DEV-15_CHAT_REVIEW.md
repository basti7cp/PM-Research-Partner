# TEST-026 · DEV-15 · Excel vor und nach dem Chat-Review

- **Dokumentationsstand** 16.12.2026
- **Codebranch** [dev/DEV-15-chat-review](https://github.com/basti7cp/pm-research-partner-copilot/tree/dev/DEV-15-chat-review)
- **Geprüfter Commit** [`e371d3e`](https://github.com/basti7cp/pm-research-partner-copilot/commit/e371d3eefb6bcdb7b337b788ead6fa1e7f8b35aa)
- **Status** DEV-15-Tests und Preflight bestanden. Copilot-Praxistest und Merge offen.

## Anlass und Verhalten

Bei konkreten offenen Prüffragen arbeitet Copilot die übrigen ausführbaren Rechercheaufgaben ab. Sobald der erste Teilstand technisch gültig ist und keine bearbeitbaren Aufgaben mehr übrig sind, gibt Copilot Excel und Prüfbericht aus. Die betroffenen Zellen zeigen „Review erforderlich“, wenn die Zellbewertung offen ist. Bei einer unabhängig belegten APL-Verfügbarkeit bleibt „verfügbar“ sichtbar und die offene Portfoliofrage erscheint im Prüfstand. Das setzt DEV-14 fort.

Im Modus `self_allowed` kann dieselbe Person, die den Lauf gestartet hat, ausdrücklich benannte Befunde im Chat bestätigen oder Rechercheeinschränkungen akzeptieren. Copilot erfasst die Entscheidung je Request-ID und bindet sie an Lauf, Runde und Snapshot. Python validiert den Eintrag und erzeugt eine neue Excel-Version. Die ursprüngliche Excel bleibt erhalten. Unbeantwortete Prüffragen bleiben offen. Eine akzeptierte Rechercheeinschränkung bleibt in Excel und Prüfbericht sichtbar und gibt die betroffene Position nicht als vollständig aus.

Die Fachbewertung folgt weiterhin den Evidenzregeln. Python prüft die gespeicherte Erklärung formal. Identität und Chatnachricht werden dabei nicht unabhängig verifiziert. `human_required`, `independent_required` und die ausdrückliche Baseline-Freigabe behalten ihre bisherigen Anforderungen.

## Testnachweis

| Umgebung | Prüfung | Ergebnis |
|---|---|---|
| Entwicklungsumgebung | Gesamte Unit-Suite | 460 von 460 bestanden |
| Entwicklungsumgebung | Preflight | 193 Checks bestanden |
| Windows, lokaler Git-Klon | Gesamte Unit-Suite | 460 ausgeführt, 459 ohne Fehler, 1 DEV-03-Fehler |
| Windows, lokaler Git-Klon | DEV-15 gezielt | 5 von 5 bestanden |
| Windows, lokaler Git-Klon | Preflight | 193 Checks bestanden |
| Copilot Chat in VS Code | Live-Ablauf mit echter Chatentscheidung | Offen |

Der DEV-03-Test `test_redirected_output_and_wrong_directory` scheitert unter Windows beim Erstellen des Test-Symlinks mit `WinError 1314`. Die drei DEV-12-Fehler aus dem vorherigen ZIP-Test traten im Git-Klon nicht mehr auf. Diese Tests benötigen die Git-Historie, um den Commit der Ausgabe zu protokollieren.

Die automatisierten DEV-15-Tests prüfen die erste Excel mit offenem Prüfpunkt, die Folgeausgabe nach einer Bestätigung, den unveränderten ersten Export, die Behandlung weiterer offener Fragen und akzeptierter Einschränkungen sowie die Ablehnung ungültiger oder in strengeren Review-Modi unzulässiger Bestätigungen.

## Offener Copilot-Praxistest

- Prüfen, ob Copilot im lokalen Git-Klon die erste Excel und den Prüfbericht bereitstellt, bevor er um eine Entscheidung bittet.
- Einen eindeutig benannten Prüfpunkt im Chat entscheiden. Prüfen, ob Copilot eine neue Excel bereitstellt, die ursprüngliche Datei erhält und weitere offene Fragen sichtbar lässt.

**Nachtrag 17.12.2026.** DEV-15 wurde über [PR #28](https://github.com/basti7cp/pm-research-partner-copilot/pull/28) nach `main` gemergt. Die ursprüngliche Testbeobachtung gilt für den im Protokoll genannten Entwicklungsstand.
