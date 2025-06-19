# Fazit & Lessons Learned

Dieses Dokument fasst die wichtigsten Erkenntnisse, Erfahrungen und Verbesserungspotenziale aus dem Projekt *Trockenprogrammsteuerung – Wäschetrockner* zusammen.

---

## Fazit

Das Projekt wurde erfolgreich abgeschlossen und alle geplanten Anforderungen wurden in drei Iterationen umgesetzt. Die Anwendung ist stabil, testbar und modular aufgebaut. Die Dokumentation, Testabdeckung und Nachvollziehbarkeit (Traceability) sind auf einem hohen Niveau, wie die [Traceability-Matrix](Traceability-Matrix.md) und der [Testplan](Testplan.md) zeigen.

Die iterative Vorgehensweise hat sich bewährt: Nach jeder Iteration lag ein funktionsfähiges Produktinkrement vor, das getestet und verbessert werden konnte. Die klare Trennung zwischen Logik, Simulation, Sicherheit und Benutzeroberfläche hat die Wartbarkeit und Erweiterbarkeit der Software erleichtert.

---

## Lessons Learned

### 1. Wert von Unit-Tests

Ein zentrales Learning war die Bedeutung von **ausführlichen Unit-Tests** während der Entwicklung. Sie haben es ermöglicht, Fehler und Seiteneffekte durch Änderungen sofort zu erkennen. Besonders bei Refactorings oder Erweiterungen war dies sehr hilfreich, um Regressionen zu vermeiden.

**Aber:**  
Der Aufwand für die Pflege der Tests ist nicht zu unterschätzen. Tests müssen bei jeder Änderung der Logik mitangepasst werden, was zusätzlichen Aufwand bedeutet. Dennoch überwiegt der Nutzen, da die Codequalität und Zuverlässigkeit deutlich steigen.

### 2. Architektur frühzeitig planen

Rückblickend wäre es sinnvoll gewesen, die **Software-Architektur** noch gründlicher von Anfang an zu durchdenken. Viele Designentscheidungen und Verbesserungen (z.B. Logger, Abkühlfunktion, Türlogik) entstanden erst im Verlauf der Entwicklung. Das führte zu mehrfachen Anpassungen und hat die Entwicklungszeit verlängert.

**Lektion:**  
Ein initiales Architektur-Review und das frühzeitige Skizzieren von Komponenten und Schnittstellen (z.B. mit UML-Diagrammen) helfen, spätere Umbaumaßnahmen zu minimieren.

### 3. Iteratives Vorgehen zahlt sich aus

Die Entscheidung für ein **iteratives Vorgehen** (siehe [Iterationen.md](Iterationen.md)) war richtig:  
- Risiken und Probleme wurden früh sichtbar.
- Feedback konnte schnell umgesetzt werden.
- Nach jeder Iteration gab es ein vorzeigbares, getestetes Produkt.

### 4. KI-Unterstützung

Der Einsatz von KI-Tools für Dokumentation, Testfallerstellung und Code-Reviews war hilfreich, hat aber die Verantwortung für die Qualität nicht ersetzt. Die finale Kontrolle und Entscheidung lag immer beim Projektteam.

---

## Was würde ich beim nächsten Mal anders machen?

- **Architektur- und Schnittstellenentwurf** noch früher und detaillierter durchführen.
- **Refactoring-Phasen** gezielt einplanen, um technische Schulden zu vermeiden.
- **Dokumentation** kontinuierlich pflegen, nicht nur am Ende der Iterationen.

---

## Zusammenfassung

Das Projekt hat gezeigt, wie wichtig Testabdeckung, Architekturplanung und iterative Entwicklung für die Qualität und Wartbarkeit einer Software sind. Die Erfahrungen aus diesem Projekt werden in zukünftigen Softwareprojekten einfließen und helfen, typische Fehler und Mehraufwände zu vermeiden.

> **Letzte Aktualisierung:** 19.06.2025