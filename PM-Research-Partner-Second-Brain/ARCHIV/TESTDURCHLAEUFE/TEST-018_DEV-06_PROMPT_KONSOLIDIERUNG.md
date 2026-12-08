# TEST-018 · DEV-06 – Prompt-Konsolidierung

## Abnahme am 08.12.2026

Bastian bestätigte im Codespace 432 bestandene Unit-Tests und 193 bestandene Offline-Preflight-Prüfungen. Anschließend führte er den Merge durch. Der geprüfte Entwicklungsstand ist `71e820e`. Der Merge-Commit auf `main` ist `2b4f8cf`. [Pull Request #16](https://github.com/basti7cp/pm-research-partner-copilot/pull/16)

## Was Copilot beim nächsten Auftrag liest

| Situation | Anweisung nach DEV-06 |
|---|---|
| Neuer Auftrag | Die Startvorlage führt von den tatsächlich gelesenen Dateien in `request.json` über `define` und `init` bis zur ersten Aufgabe aus `worklist`. |
| Wiederaufnahme | Vor der ersten Prüfrunde liefert `worklist` die nächste Aufgabe. Für eine vorhandene operative Runde liefert `feedback` Befund, Zuständigkeit und nächste Handlung. Bei geänderten Regeldateien benötigt ein alter Lauf seine ursprüngliche Projektversion oder einen neuen Lauf mit Herkunftsverweis. |
| Fachreview | Der Reviewer prüft Gerätevariante, Belegstelle, Widersprüche und Freigabeumfang am eingefrorenen Stand. Nach einer gespeicherten Entscheidung wird das Feedback für diese Runde erneut abgerufen. |

Die operative Schrittfolge steht in der [Workflow-Anleitung](https://github.com/basti7cp/pm-research-partner-copilot/blob/2b4f8cf/docs/workflow.md). Der gebundene Ethernet-Master enthält die ausführlichen fachlichen Regeln. Bei der Umsetzung wurden die drei Chatvorlagen geprüft und die ausgelagerten ausführlichen Passagen mit dem Master abgeglichen. Die elf Pflichtpfade und die Python-Pipeline blieben erhalten.

## Übergabe an Phase 3

Mit DEV-06 ist die geplante Entwicklungsfolge der Phase 2 abgeschlossen. Die Codespace-Regression bestätigt den technischen Stand. Als Nächstes ist TEST-01, die technische Gesamtabnahme der Phase 3, vorgesehen. Die praktische Befolgung der Vorlagen im Copilot-Chat und die fachliche Qualität echter Marktrecherchen sind noch offen. [Projektplan](https://github.com/basti7cp/pm-research-partner-copilot/blob/2b4f8cf/docs/qa/phase1-final-acceptance.md)
