# Copilot-Entwicklung und Betrieb

Stand 17.12.2026. Abgeglichen mit [`main` bei `5590aaa`](https://github.com/basti7cp/pm-research-partner-copilot/commit/5590aaaec2fef48411e951513944da6506cc0805). Die README-Überschrift „DEV-13.1“ ist älter als der über die Pull Requests bestätigte Stand. Die technische Regression von DEV-16 ist für die Entwicklungsarbeitskopie dokumentiert. Die Freigabe der Zielumgebung erfordert einen eigenen Praxisnachweis. [TEST-027](../ARCHIV/TESTDURCHLAEUFE/TEST-027_DEV-16_RECHERCHEURNAME.md)

## Entwicklung

| Phase | Ergebnis | Beleg |
|---|---|---|
| 1 · FIX-01 bis FIX-12 | Zwölf Korrekturen integriert. Der Nutzer bestätigte 407 Unit-Tests und 193 Offline-Preflight-Prüfungen im Codespace. Der exakte lokale HEAD ist in der damaligen Abnahme offen. | [Gesamtabnahme](https://github.com/basti7cp/pm-research-partner-copilot/blob/5590aaaec2fef48411e951513944da6506cc0805/docs/qa/phase1-final-acceptance.md) |
| 2 · DEV-01 bis DEV-06 | IST-Analyse, robuster Laufstart, Restriktionen, Coverage, Feedback und konsolidierte Anweisungen. DEV-06 ist in `main`. | [#16](https://github.com/basti7cp/pm-research-partner-copilot/pull/16) |
| Nach Phase 2 · DEV-07 bis DEV-16 | Quellenfilter, Portfolioabdeckung, Quellenabgleich, Review, Ergebnisablage und Excel-Zuordnung ausgebaut. DEV-16 liegt in `main`. DEV-09 ist als Projektregel dokumentiert. | [#29](https://github.com/basti7cp/pm-research-partner-copilot/pull/29) · [Testregister](04_TESTREGISTER.md) |
| Phase 3 · Praxistests | Abnahme in der vorgesehenen Copilot-/Enterprise-Umgebung, kleiner echter Quellenauftrag, danach kontrollierter Test im vollen Umfang und Qualitäts-/Effizienzvergleich. | [Prüfanleitung](https://github.com/basti7cp/pm-research-partner-copilot/blob/5590aaaec2fef48411e951513944da6506cc0805/docs/step8-enterprise-test.md) · [Roadmap](../PROJEKT/09_OFFENE_PUNKTE_UND_ROADMAP.md) |

### FIXs der Phase 1

| FIX | Problem und Ergebnis | Nachweis |
|---|---|---|
| FIX-01 | Kategorieplanung kann auf geprüften Kategoriebelegen beruhen. Produktmodelle und technische Varianten brauchen eigene Nachweise. | [#1](https://github.com/basti7cp/pm-research-partner-copilot/pull/1) |
| FIX-02 | Suchwege gezielt je Fragestellung wählen und tatsächliche Versuche nachvollziehbar protokollieren. | [#2](https://github.com/basti7cp/pm-research-partner-copilot/pull/2) |
| FIX-03 | Das Completion Gate hält unvollständige Läufe offen. Vorzeitiger Export ist als Teilstand erkennbar. | [#3](https://github.com/basti7cp/pm-research-partner-copilot/pull/3) |
| FIX-04 | Fehlversuche je Such- und Coverage-ID erhalten und mit geeigneten Alternativbelegen auflösen. | [#4](https://github.com/basti7cp/pm-research-partner-copilot/pull/4) |
| FIX-05 | Unklare Vergleiche bleiben `unclear`. „Unverändert“ setzt vergleichbare belegte Zustände voraus. | [#5](https://github.com/basti7cp/pm-research-partner-copilot/pull/5) |
| FIX-06 | Fachstatus, Recherchefortschritt und Review getrennt führen. Negative Aussagen setzen abgeschlossene Abdeckung voraus. | [#6](https://github.com/basti7cp/pm-research-partner-copilot/pull/6) |
| FIX-07 | Modelle, Varianten, Funktionen und Ereignisse nach belegtem Umfang abgrenzen. Historische Sammelzeilen mit Herkunft erhalten. | [#7](https://github.com/basti7cp/pm-research-partner-copilot/pull/7) |
| FIX-08 | Tragende, kontextuelle und widersprechende Quellen unterscheiden. Review-Freigaben binden konkrete Felder. | [#8](https://github.com/basti7cp/pm-research-partner-copilot/pull/8) |
| FIX-09 | Aktuellen Status, Baseline-Stichtag und tatsächliches Marktereignis getrennt prüfen. | [Testplan](https://github.com/basti7cp/pm-research-partner-copilot/blob/5590aaaec2fef48411e951513944da6506cc0805/docs/qa/fix-09-test-plan.md) |
| FIX-10 | Matrixdarstellung mit sichtbaren Profilen und eigenem Prüfstand für Fach- und Arbeitszustände. | [#9](https://github.com/basti7cp/pm-research-partner-copilot/pull/9) |
| FIX-11 | Management Summary und Change-Log auf strukturierte Kennzahlen und fachlich stabile Vergleiche stützen. | [#10](https://github.com/basti7cp/pm-research-partner-copilot/pull/10) |
| FIX-12 | Druckprofile, Filter und Layoutwarnungen für den Excel-Export. | [#11](https://github.com/basti7cp/pm-research-partner-copilot/pull/11) |

[Detailnachweise und Lessons Learned je FIX](https://github.com/basti7cp/pm-research-partner-copilot/blob/5590aaaec2fef48411e951513944da6506cc0805/knowledge/lessons-learned.md)

### DEVs

| DEV | In Umsetzung oder Abnahme dokumentiert | Beleg |
|---|---|---|
| DEV-01 | IST-Analyse trennt LLM-Aufgaben von Python-Prüfung und bewertet die Entwicklungslücken. | [IST-Analyse](https://github.com/basti7cp/pm-research-partner-copilot/blob/5590aaaec2fef48411e951513944da6506cc0805/docs/dev/dev-01-current-state.md) |
| DEV-02 | `define` prüft den maschinenlesbaren Auftrag und bindet Scope, Baseline und gelesene Pflichtdateien. | [#12](https://github.com/basti7cp/pm-research-partner-copilot/pull/12) |
| DEV-03 | Fehlende Fähigkeiten oder Zugriffe als Restriktionen je Aufgabe erfassen. Weiter bearbeitbare Positionen bleiben erreichbar. | [#13](https://github.com/basti7cp/pm-research-partner-copilot/pull/13) |
| DEV-04 | Priorisierte Arbeitsliste, zuständige KI-/Menschen-Prüfung und konkrete menschliche Prüfanfragen. | [#14](https://github.com/basti7cp/pm-research-partner-copilot/pull/14) |
| DEV-05 | `feedback` liefert zu Runde und Snapshot die nächsten Aufgaben, Prüfstatus und Ursachen. | [#15](https://github.com/basti7cp/pm-research-partner-copilot/pull/15) |
| DEV-06 | Copilot-Einstieg, Wiederaufnahme und Review über konsolidierte Prompts und Repo-Anweisungen. | [#16](https://github.com/basti7cp/pm-research-partner-copilot/pull/16) |
| DEV-07 | Quellenverzeichnis über Wettbewerber und Messprinzip filterbar. Der Pull Request nach `main` ging am 14.12. ein. | [#26](https://github.com/basti7cp/pm-research-partner-copilot/pull/26) |
| DEV-08 | Modellbezogene Portfolioabdeckung, inklusive Gerätevarianten und Beleggrenzen. | [#17](https://github.com/basti7cp/pm-research-partner-copilot/pull/17) |
| DEV-09 | Als Arbeitsregel bestätigt. Zugriffsbeschränkung dokumentieren, zulässige Alternativen prüfen und den offenen Punkt bei Bedarf zur menschlichen Prüfung geben. Der Zugriffsausfall ist kein Negativnachweis. Ein eigener Implementierungs-PR ist im Abgleich nicht belegt. | Chatbeschluss · [DEV-03](https://github.com/basti7cp/pm-research-partner-copilot/pull/13) · [TEST-022](../ARCHIV/TESTDURCHLAEUFE/TEST-022_DEV-11_MODELLBLOCKER.md) |
| DEV-10 | Übersichtslücke, tatsächlichen Quellenwiderspruch und Abrufblocker unterscheiden. Geprüfte Abweichungen für Summary und Chat ausgeben. | [#19](https://github.com/basti7cp/pm-research-partner-copilot/pull/19) · [TEST-021](../ARCHIV/TESTDURCHLAEUFE/TEST-021_DEV-10_QUELLENABGLEICH.md) |
| DEV-11 | Offene Prüffrage auf das betroffene Modell oder den Beleg begrenzen. Ein unabhängiger positiver APL-Nachweis kann weiter den Fachstatus tragen. | [#20](https://github.com/basti7cp/pm-research-partner-copilot/pull/20) · [TEST-022](../ARCHIV/TESTDURCHLAEUFE/TEST-022_DEV-11_MODELLBLOCKER.md) |
| DEV-12 | Versionierte Ergebnisablage in GitHub; Baseline-Freigabe nach ausdrücklicher menschlicher Bestätigung und technischen Prüfungen. | [#21](https://github.com/basti7cp/pm-research-partner-copilot/pull/21) · [TEST-023](../ARCHIV/TESTDURCHLAEUFE/TEST-023_DEV-12_ERGEBNISARCHIV.md) |
| DEV-13 | Ausführbare Arbeit vor Review-Übergabe erledigen. Danach gezielt markierten Teilstand mit Prüffrage ausgeben. | [#22](https://github.com/basti7cp/pm-research-partner-copilot/pull/22) · [TEST-024](../ARCHIV/TESTDURCHLAEUFE/TEST-024_DEV-13_REVIEWUEBERGABE.md) |
| DEV-13.1 | Testdateien mit explizitem UTF‑8 lesen und schreiben. Für lokale Wiederholungen eigene Preflight-Ausgabeordner verwenden. | [#24](https://github.com/basti7cp/pm-research-partner-copilot/pull/24) · [#25](https://github.com/basti7cp/pm-research-partner-copilot/pull/25) |
| DEV-14 | Offene Portfoliofrage und belegte APL-Verfügbarkeit bleiben gleichzeitig sichtbar. Portfolioabdeckung bleibt offen. | [#27](https://github.com/basti7cp/pm-research-partner-copilot/pull/27) · [TEST-025](../ARCHIV/TESTDURCHLAEUFE/TEST-025_DEV-14_PORTFOLIO_BLOCKER.md) |
| DEV-15 | Excel und Prüfbericht vor der Chatentscheidung veröffentlichen. Im zulässigen Reviewmodus konkrete Entscheidung an Runde und Snapshot binden und neue Excel-Version bauen. | [#28](https://github.com/basti7cp/pm-research-partner-copilot/pull/28) · [TEST-026](../ARCHIV/TESTDURCHLAEUFE/TEST-026_DEV-15_CHAT_REVIEW.md) |
| DEV-16 | Name in Blatt 1, Zelle B2, aus eindeutig zugeordnetem Copilot-Profil oder Chatangabe. Der gespeicherte Name gilt über Folgerunden. | [#29](https://github.com/basti7cp/pm-research-partner-copilot/pull/29) · [TEST-027](../ARCHIV/TESTDURCHLAEUFE/TEST-027_DEV-16_RECHERCHEURNAME.md) |

## Einen Recherchelauf durchführen

1. **Auftrag binden.** Commit, Oberfläche und Werkzeuge erfassen. Route, Master, Unternehmen, Kategorien, Technologie, Zeitraum, Baseline und Reviewpolicy festlegen. `define` validiert, `init` initialisiert. Vor dem Start unklare Pflichtangaben klären. Der Copilot-Scope kann vom Custom-GPT-Standardscope abweichen. Maßgeblich ist der gebundene Auftrag.
2. **Recherchieren.** Copilot sucht und dokumentiert Fundstellen, abgerufene Quellen, Versuche und Evidenz je Coverage-ID. Herstellerdaten zum exakten Modell und zur Variante priorisieren. Ethernet-APL ausdrücklich belegen. PoE, PoDL und Protokolle separat halten. Suchfehler und belegte Aussagen parallel erfassen.
3. **Prüfen und fortsetzen.** `freeze` sichert eine Runde. Review hält Art, Freigabeumfang und IDs fest. Python prüft Daten, Zuordnung und Vollständigkeit. `feedback` führt zur nächsten ausführbaren Aufgabe. Eine nicht erreichbare Quelle wird als konkrete Lücke behandelt.
4. **Excel erstellen und abnehmen.** Nach ausführbarer Recherche gilt der reguläre Build oder der markierte Review-Teilstand. Teilstand und neue Runde nach Review gemeinsam mit ihren Prüfberichten aufbewahren. Ausgabe technisch lesen, fachliche Stichproben ziehen und das Workbook visuell prüfen.
5. **Archivieren und Baseline freigeben.** Ergebnisse und Prüfdaten gehören zur eindeutigen Lauf-ID und Runde. Der registrierte Folgestand erfordert eine vollständige, fachlich freigegebene Matrix und ausdrückliche menschliche Bestätigung der konkreten Version.

[Workflow](https://github.com/basti7cp/pm-research-partner-copilot/blob/5590aaaec2fef48411e951513944da6506cc0805/docs/workflow.md) · [Copilot-Bedienung](https://github.com/basti7cp/pm-research-partner-copilot/blob/5590aaaec2fef48411e951513944da6506cc0805/docs/copilot-operation.md) · [Datenvertrag](https://github.com/basti7cp/pm-research-partner-copilot/blob/5590aaaec2fef48411e951513944da6506cc0805/docs/data-contract.md) · [Baseline-Register](https://github.com/basti7cp/pm-research-partner-copilot/blob/5590aaaec2fef48411e951513944da6506cc0805/config/baselines.json)

## DEV oder FIX abschließen

- Problem, erwartetes Sollverhalten und Reproduktionsmaterial erfassen. Geplante Änderung mit dem Nutzer abstimmen. Einen eigenen Branch vom geprüften Ausgangsstand anlegen und Änderungen mit der DEV- oder FIX-ID verbinden.
- Zuerst gezielt den Fehlerfall prüfen. Dann Gesamtsuite und Offline-Preflight aus dem Repository-Stamm mit der vorgesehenen Python-Umgebung durchführen. Commit, Branch, Umgebung, Ist-Zahlen, Fehler und Artefaktpfade sichern. Bei ZIP-Tests die fehlende Git-Historie berücksichtigen.
- Schritt 5 dokumentiert die technische Regression in der vereinbarten Testumgebung. Bei Funktionen, die Copilot, Webzugriff oder echte Benutzeraktionen erfordern, kommt ein eigener Praxisnachweis hinzu. Der PR folgt auf die vereinbarte Regression, der Nutzer prüft und mergt.
- Schritt 6 pflegt das Second Brain. Abnahmedetail ins Archiv, Testregister und Fortschritt nachführen. Erkenntnisse in bestehende Fachregister eintragen. Branch- und Integrationsstatus aus GitHub prüfen.

```bash
python3 -m unittest discover -s tests -v
python3 qa/step7/run_preflight.py --output-dir "data/runs/preflight-$(python3 -c 'from uuid import uuid4; print(uuid4().hex)')"
```

Der Preflight braucht einen neuen Zielordner und die für die Tests vorgesehene Umgebung mit `openpyxl`. Die 193 Checks sind der dokumentierte Stand der aktuellen Prüfung. Testzahlen immer zum ausgeführten Stand und zur Umgebung angeben. [Preflight-Anleitung](https://github.com/basti7cp/pm-research-partner-copilot/blob/5590aaaec2fef48411e951513944da6506cc0805/qa/step7/README.md)

## Übergabe und Zuständigkeiten

Das Arbeitsrepo hält Code, Prompts und aktive Prüfregeln. Das Second Brain hält Entscheidungen, Historie, Abnahmen und offene Arbeit. Das Übergabepaket führt die Nachfolge durch Start, Fortsetzung, Fachprüfung, Fehleranalyse und Weiterentwicklung. Die drei VS-Code-Rollen decken Entwicklung, Regression und Laufanalyse auf Nachfrage ab. Der verlinkte Übergabestand vom 14.12. referenziert `93b7b30`. Die praktische Durchführung und der tatsächlich freigegebene Commit in der Zielumgebung sind noch zu protokollieren. [Übergabepaket](https://github.com/basti7cp/pm-research-partner-handover)
