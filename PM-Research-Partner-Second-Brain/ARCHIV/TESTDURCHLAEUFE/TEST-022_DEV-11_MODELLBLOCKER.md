# DEV-11 · Modellbezogene Blocker und Abnahme

**Abnahme am 09.12.2026.** Bastian bestätigte den erfolgreichen Regressionstest im Codespace und den manuellen Merge. [Geprüfter Entwicklungscommit](https://github.com/basti7cp/pm-research-partner-copilot/commit/16e5ee7b7fd7496199273665167659e4229f5cfa) · [Merge auf main](https://github.com/basti7cp/pm-research-partner-copilot/commit/7209912) · [PR #20](https://github.com/basti7cp/pm-research-partner-copilot/pull/20)

## Fachliche Entscheidung und Umsetzung

- Alle Modelle im beauftragten Portfolio werden untersucht. Für „verfügbar“ genügt ein geprüfter Ethernet-APL-Nachweis für ein konkretes Gerät oder eine Variante.
- Bleibt Modell B offen, zeigt die Matrix weiterhin die durch Modell A belegte Verfügbarkeit. Im Prüfstand stehen Modell B, Hinweis oder dessen Fehlen, der fehlende Nachweis, URL und konkrete menschliche Prüffrage. Die übrigen Modellprüfungen laufen weiter.
- Betrifft die offene Frage den einzigen tragenden Beleg oder die gesamte Coverage, bleibt die Zellbewertung offen und trägt die Blocker-Markierung. Die Markierung beschreibt den Bearbeitungsstand. Ein zusätzlicher Fachstatus „unbelegt“ wurde verworfen.
- Über `human_review_requests` werden einzelne Fragen erfasst. Eine signierte, an den Snapshot gebundene menschliche Prüfung löst die einzeln benannten Fragen über `human_review_resolutions` auf. Evidenzentscheidungen und Portfolioabschluss werden weiterhin separat geprüft. Historische Snapshots mit einer einzelnen Prüfanfrage behalten ihre bisherige Zelllogik.

## Regression

- Lokal bestanden 445 Unit-Tests einschließlich sechs neuer DEV-11-Tests und 193 Offline-Preflight-Prüfungen. Der Regressionstest im Codespace wurde vom Nutzer als erfolgreich bestätigt.
- Die synthetischen Fälle decken unter anderem den unabhängigen Nachweis mit offenem Modell-Blocker, den Blocker am einzigen tragenden Nachweis, die selektive Auflösung und den Excel-Export ab. Eine Praxisprüfung mit realen Herstellerquellen ist separat zu dokumentieren.
