# Traceability Matrix – Trockenprogrammsteuerung

Diese Matrix stellt die Nachverfolgbarkeit der Anforderungen zu den entsprechenden Implementierungen und Testfällen sicher.

---

| Requirement-ID | Beschreibung                   | Code-Referenz                                             | Test-ID | Status   | Version |
| -------------- | ------------------------------ | --------------------------------------------------------- | ------- | -------- | ------- |
| REQ-001        | Programmauswahl                | [clothdryer/scenes/ProgramSelectionScene.java](src/main/java/clothdryer/scenes/ProgramSelectionScene.java) | TC-001  | Erledigt | v0.1    |
| REQ-002        | Start- und Stop-Logik          | [clothdryer/ProgramManager.java](src/main/java/clothdryer/ProgramManager.java), [clothdryer/DryerSimulation.java](src/main/java/clothdryer/DryerSimulation.java) | TC-002  | Erledigt | v0.1    |
| REQ-003        | Überhitzungsschutz             | [clothdryer/SafetyModule.java](src/main/java/clothdryer/SafetyModule.java), [clothdryer/DryerSimulation.java](src/main/java/clothdryer/DryerSimulation.java) | TC-003  | Erledigt | v0.1    |
| REQ-004        | Anzeige Restlaufzeit           | [clothdryer/scenes/RunningScene.java](src/main/java/clothdryer/scenes/RunningScene.java), [clothdryer/DryerSimulation.java](src/main/java/clothdryer/DryerSimulation.java) | TC-004  | Erledigt | v0.1    |
| REQ-006        | Programmabbruch durch Benutzer | [clothdryer/scenes/RunningScene.java](src/main/java/clothdryer/scenes/RunningScene.java) | TC-006  | Erledigt | v0.1    |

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