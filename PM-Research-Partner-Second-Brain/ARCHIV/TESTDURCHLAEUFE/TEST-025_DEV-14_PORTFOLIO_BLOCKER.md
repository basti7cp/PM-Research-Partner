# TEST-025 · DEV-14 · APL-Verfügbarkeit bei offener Portfoliofrage

**Regression bestätigt am 15.12.2026.** Bastian bestätigte im GitHub Codespace **455 bestandene Unit-Tests** und **193 bestandene Offline-Preflight-Prüfungen**. Der geprüfte Stand liegt auf `dev/DEV-14-portfolio-blocker`. [Implementierungscommit 6f1313f](https://github.com/basti7cp/pm-research-partner-copilot/commit/6f1313f3778dd049de12dc37a9e739544a1d0519)

## Ausgangslage und Entscheidung

Im archivierten KROHNE-Lauf waren vier OPTIFLUX-Modelle als Ethernet-APL-fähig geprüft. Die offene Frage zu **34 identifizierten Modellen gegenüber 38 Kategorieeinträgen** sperrte zuvor die gesamte MID-Zelle.

Eine offene Prüfung der Modellliste erhält `scope: portfolio`. Ein geprüfter Produktclaim genügt für den Status „verfügbar“. Die Frage zur Portfolioabdeckung bleibt im Prüfstand und hält den Lauf im Teilstand. Prüffragen zu einem konkreten Claim lassen weitere gültige Produktnachweise wirksam. Für ältere Prüfanfragen ohne `scope` gilt die bisherige Zuordnung anhand vorhandener Referenzen.

## Erwartung und beobachtetes Ergebnis

| Prüfung | Erwartung | Ergebnis |
|---|---|---|
| Archivierter KROHNE-Lauf, Kopie mit klassifizierter Portfoliofrage | MID zeigt Ethernet-APL als verfügbar. Die Portfoliofrage bleibt offen. | Lokal bestätigt. Alle vier OPTIFLUX-Nachweise flossen in die Bewertung ein. |
| Review-Übergabe | Die Portfoliofrage erscheint im Prüfstand. Der Excel-Export bleibt ein Teilstand. | Im Regressionstest bestätigt. |
| Gesamtsuite und Offline-Preflight | Bestehende Prüfungen und DEV-14-Fälle bestehen. | Lokal und im GitHub Codespace jeweils 455 Unit-Tests und 193 Preflight-Prüfungen bestanden. |

Die Überprüfung des archivierten KROHNE-Laufs erfolgte mit vorhandenen Laufdaten. Für den geprüften Entwicklungsstand ist die Regression im Codespace bestätigt. Der Merge ins Implementierungsrepo steht aus.

**Nachtrag 17.12.2026.** DEV-14 wurde über [PR #27](https://github.com/basti7cp/pm-research-partner-copilot/pull/27) nach `main` gemergt. Die ursprüngliche Testbeobachtung gilt für den im Protokoll genannten Entwicklungsstand.
