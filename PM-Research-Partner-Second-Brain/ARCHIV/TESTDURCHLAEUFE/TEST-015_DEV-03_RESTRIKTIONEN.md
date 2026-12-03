# TEST-015 · DEV-03 – Restriktionen | Verbindliche technische Anforderungen implementieren

Am 03.12.2026 nach manueller Prüfung im GitHub Codespace in `main` übernommen. DEV-02 definiert den Rechercheauftrag. DEV-03 setzt beim Bearbeiten, Prüfen und Exportieren des Auftrags technische Grenzen durch.

## Was sich für einen Rechercheauftrag ändert

| Situation | Verhalten der Python-Pipeline |
|---|---|
| Copilot legt einen operativen Lauf an | Der Auftrag dokumentiert den Zugang zu Web, PDF-Sichtprüfung, Python und Schreibfunktionen samt Begründung. Fehlende Angaben gelten als ungeprüft. |
| Copilot schreibt Ergebnisse | Schreibende CLI-Befehle prüfen die beauftragte Run-ID und den Zielpfad unter `data/runs/<run_id>/`. |
| Eine Aussage hängt von einer Tabelle im PDF ab | Für eine erforderliche Sichtprüfung braucht der Beleg die betrachtete Seite oder Tabelle, die Zugriffsart und die Grundlage der Beobachtung. Ein reiner Textauszug reicht dafür nicht. |
| Ein externer Prüfer bestätigt eine Runde | Python prüft dessen Signatur gegen die vom Betreiber hinterlegten öffentlichen Schlüssel. Die Bestätigung gilt für genau diesen Auftrag, diese Runde und diese Reviewdatei. Ohne gültigen Nachweis bleibt die externe Freigabe offen. |
| Ein Offline-Test erzeugt eine Excel-Datei | Der Export kennzeichnet die simulierten Entscheidungen. Das Manifest führt `operational_release=false`. |

## Erwartung und tatsächlicher Verlauf

Erwartet wurde, dass die bestehenden Arbeitsabläufe und die neuen Restriktionstests im Codespace gemeinsam bestehen.

| Prüfung | Beobachtung |
|---|---|
| Erster Unit-Testlauf auf `444e06f` | 418 Tests ausgeführt, ein Fehler beim Signieren mit dem temporären Testschlüssel (ERR-020). |
| Separater Offline-Preflight vor der Testkorrektur | 193 Prüfungen bestanden. |
| Retest auf `9f997be` | Nach Korrektur der Dateirechte alle 418 Unit-Tests im Codespace bestanden. |
| Abschluss | Manueller Merge über PR #13, Merge-Commit `e473482`. |

**Bewertung:** Technische Regression bestanden. Der Test verwendet einen temporären Schlüssel. Für einen operativen externen Review muss der Betreiber die vertrauenswürdigen Prüfer auf dem Prüfhost hinterlegen.

[Merge und Änderungen](https://github.com/basti7cp/pm-research-partner-copilot/pull/13) · [Betriebsregeln am Merge-Stand](https://github.com/basti7cp/pm-research-partner-copilot/blob/e473482/docs/workflow.md) · [Korrektur am Signaturtest](https://github.com/basti7cp/pm-research-partner-copilot/commit/9f997be)
