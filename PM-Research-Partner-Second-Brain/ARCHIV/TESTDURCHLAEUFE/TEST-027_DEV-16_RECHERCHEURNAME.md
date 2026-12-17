# TEST-027 · DEV-16 · Rechercheurname in Excel

- **Dokumentationsstand** 16.12.2026
- **Codebranch** [dev/DEV-16-researcher-name](https://github.com/basti7cp/pm-research-partner-copilot/tree/dev/DEV-16-researcher-name)
- **Implementierungscommit** [`9d35e8b`](https://github.com/basti7cp/pm-research-partner-copilot/commit/9d35e8b1aa0402405d44c1e1d7bdc4804ae2c064)
- **Status** Schritt 5 vom Anwender als durchgeführt gemeldet. Automatisierte Nachprüfung bestanden. Das konkrete Ergebnis der Kontoerkennung in der Copilot-Sitzung ist noch nicht im Protokoll erfasst.

## Verhalten

In der Excel-Ausgabe steht auf Blatt 1 in A2 „Recherchiert von“ und in B2 der gespeicherte Name. Bei Folgerunden übernimmt der Export den Namen aus dem Lauf. Für ältere Aufträge ohne die Namensfelder bleibt der Export möglich.

Copilot übernimmt den Profilnamen, wenn das aktive Konto eindeutig zugeordnet ist. Kennt Copilot nur den belegten Login, prüft das Hilfsskript, ob das über die GitHub CLI angemeldete Konto denselben Login hat und einen Profilnamen liefert. Ist die Zuordnung unklar oder fehlt der Name, fragt Copilot einmal im Chat nach. `request.json` und `run.json` halten den Namen und seine Herkunft fest.

## Nachweis

| Prüfung | Ergebnis |
|---|---|
| Schritt 5 in der Nutzerumgebung | Durchführung bestätigt. Einzelresultate der Nutzersitzung liegen hier nicht vor. |
| Unit-Suite in der Linux-Arbeitskopie | 462 von 462 bestanden. Die sieben in DEV-16 geänderten Dateien stimmen bytegenau mit `9d35e8b` überein. |
| Offline-Preflight in derselben Arbeitskopie | 193 Prüfungen in fünf Szenarien bestanden. |
| Automatische Erkennung im aktiven Copilot-Konto | Ergebnis aus der Nutzersitzung noch nicht dokumentiert. |

Die automatisierten Tests prüfen den Namenseintrag in B2 über zwei Review-Runden, die Ausgabe auf Blatt 1 und den Profilabgleich bei passendem oder abweichendem Login. Der Profilabgleich verwendet im Test simulierte CLI-Antworten.

**Nachtrag 17.12.2026.** DEV-16 wurde über [PR #29](https://github.com/basti7cp/pm-research-partner-copilot/pull/29) nach `main` gemergt. Die ursprüngliche Testbeobachtung gilt für den im Protokoll genannten Entwicklungsstand.
