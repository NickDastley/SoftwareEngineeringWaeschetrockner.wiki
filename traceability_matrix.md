# Traceability Matrix – Trockenprogrammsteuerung

Diese Matrix stellt die Nachverfolgbarkeit der Anforderungen zu den entsprechenden Implementierungen und Testfällen sicher.

---

| Requirement-ID | Beschreibung                 | Code-Referenz                  | Test-ID  | Status     | Version |
|----------------|------------------------------|-------------------------------|----------|------------|---------|
| REQ-001        | Programmauswahl              | `programmwahl.py`             | TC-001   | Offen      | v0.1    |
| REQ-002        | Start- und Stop-Logik        | `startstop.py`                | TC-002   | Offen      | v0.1    |
| REQ-003        | Überhitzungsschutz           | `safety.py`                   | TC-003   | Offen      | v0.1    |
| REQ-004        | Anzeige Restlaufzeit         | `display.py`                  | TC-004   | Offen      | v0.1    |
| REQ-005        | Feuchtesensorintegration     | `sensor.py`                   | TC-005   | Offen      | v0.1    |

---

## Hinweise zur Pflege
- Diese Matrix wird nach jeder Iteration aktualisiert.
- Änderungen an Requirements, Code oder Tests müssen hier eingetragen werden.
- Version entspricht dem Git-Tag, in dem die Implementierung enthalten ist.

---

## Legende
- **Status:** Offen, In Arbeit, Erledigt
- **Code-Referenz:** Datei oder Modul, das die Implementierung enthält
- **Test-ID:** Entspricht der ID im Testplan oder Testfallbeschreibung
