# TEST-019 · DEV-07 – Filter im Quellenverzeichnis

## Abnahme am 08.12.2026

**Stand: Regression bestanden, Merge offen.** Bastian bestätigte den erfolgreichen Regressionstest im Codespace. Der geprüfte DEV-Stand ist [Commit 64a1803](https://github.com/basti7cp/pm-research-partner-copilot/commit/64a18034ba03ea5c6350ebd90fa6e5c0e1810584) auf `dev/DEV-07-quellenfilter`. Bei der Dokumentation stand `main` auf `2b4f8cf`. Pull Request und Merge liegen bei Bastian.

## Änderung im Quellenverzeichnis

Die ersten drei Spalten bleiben Evidenz-ID, Kandidat-ID und Quelle-ID. Spalte D zeigt den Wettbewerber und Spalte E das Messprinzip. Quelle, Link und Fundstelle folgen in F bis H. Python ermittelt die Zuordnung für jede Belegzeile über den Kandidaten und seine Matrixposition. So kann das Team beispielsweise zuerst alle ABB-Belege filtern und die Auswahl anschließend auf Füllstand einschränken. Quellen ohne zugeordnete Evidenz behalten leere Filterfelder.

## Prüfergebnisse

- 433 Unit-Tests einschließlich des neuen Excel-Regressionstests bestanden.
- 193 Offline-Preflight-Prüfungen bestanden.
- Synthetischer Prüffall für Deutsch und Englisch: Zwei Fundstellen desselben Dokuments gehören zu ABB × Füllstand und ABB × Druck. Die Testdatei ordnet beide getrennt zu und lässt eine weitere Quelle ohne Belegzuordnung leer. Die ID-Spalten bleiben fixiert, der Filter reicht bis AQ.
- Die Implementierung betrifft den Excel-Export und zwei Testdateien. Die Recherche- und Freigabelogik bleibt fachlich unverändert.

## Übergabe

Nach dem manuellen Merge die Merge-Referenz ergänzen. Als nächster Themenblock der Phase 2.1 ist DEV-08 vorgesehen: Suchstrategie je Messprinzip bis zur Gerätevariante und Produktseite.
