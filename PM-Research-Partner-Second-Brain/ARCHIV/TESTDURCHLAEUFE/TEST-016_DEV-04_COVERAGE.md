# TEST-016 · DEV-04 – Steuerung offener Recherchepositionen

Am 07.12.2026 bestätigte Bastian die erwarteten Testergebnisse und den Merge. DEV-04 ist mit [Pull Request #14](https://github.com/basti7cp/pm-research-partner-copilot/pull/14) in `main` integriert (Merge-Commit `3f0ef5f`).

## Was sich im Recherchelauf ändert

Nach der Initialisierung und nach jeder gespeicherten Änderung ruft Copilot die Arbeitsliste ab. Python liest Auftrag und Arbeitsstand und gibt als JSON aus, welche Position als Nächstes bearbeitet werden kann. Der Abruf verändert keine Laufdateien. Die Gruppen `research`, `freeze`, `review` und `blocked` unterscheiden Recherchearbeit, das Festhalten eines Prüfstands, anstehende Prüfungen und blockierte Positionen.

Bei der Recherche hat Ethernet-APL Vorrang. Innerhalb einer Technologie kommt begonnene Arbeit zuerst, danach gilt die Reihenfolge der Hersteller und Kategorien im Auftrag. Nach einer Unterbrechung kann Copilot die Liste erneut abrufen. Eine frühere Prüfentscheidung gilt nur für den passenden Arbeitsstand.

## Wenn ein Mensch prüfen muss

Beispiel: Eine Bestelltabelle nennt Ethernet-APL und enthält zwei Gerätevarianten. Die Zuordnung zur beauftragten Variante bleibt offen.

1. Copilot erfasst an der betroffenen Position in `research.json` den Grund und die konkrete Frage in `human_review_request`. Eine verfügbare Fundstelle wird über Quelle und Belegstelle verknüpft.
2. Die Position bleibt für die menschliche Prüfung offen. Copilot kann die übrigen bearbeitbaren Positionen weiter recherchieren. Bei einer Statusausgabe im aktiven Chat soll Copilot offene Fragen mit Position, Grund und vorhandener Fundstelle zusammenfassen. Es gibt keine automatische Push-Nachricht.
3. Im deutschen Excel-Entwurf trägt die betroffene Matrixposition den Hinweis **Blocker · menschliche Prüfung erforderlich**. Das Blatt **Prüfstand** enthält die Einzelheiten zur Coverage-ID. Eine gesperrte Herstellerseite wird separat als Zugriffsproblem erfasst. Der fachliche Marktstatus bleibt eigenständig.
4. Eine externe Prüfentscheidung wird für die Prüfrunde signiert. Solange erforderliche Arbeit offen ist, bleibt der finale Export gesperrt.

## Technische Abnahme

| Prüfung | Bestätigtes Ergebnis |
|---|---|
| Gezielte DEV-04-Tests | 8 bestanden |
| Gesamte Unit-Test-Suite einschließlich DEV-04 | 426 bestanden |
| Offline-Preflight | 193 Prüfungen bestanden |

Die Bestätigung stammt vom Anwender nach seinem Testlauf. Die Befehle zum Wiederholen und das JSON-Beispiel stehen in der [Entwicklungsdokumentation zum Merge-Stand](https://github.com/basti7cp/pm-research-partner-copilot/blob/3f0ef5f/docs/dev/dev-04-coverage.md).
