# Traceability-Matrix – Wäschetrockner v1.0

Diese Matrix stellt die Rückverfolgbarkeit zwischen den Anforderungen, den implementierenden Klassen und den zugehörigen Testfällen her.  
Die relevanten Dateien und Klassen sind als Klartext aufgeführt.

| ID      | Anforderung / Testfall                                  | Implementierende Klasse(n) / Datei(en)                                                                                                   | Test(s) / Datei(en)                                                                                 | Status      |
|---------|--------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------|-------------|
| REQ-001 | Programmauswahl über GUI                               | ProgramSelectionScene, RunningScene, ProgramManager, Main                                          | ProgramSelectionSceneTest                                     | ✔️ Abgedeckt |
| REQ-002 | Sicherheit: Start nur bei geschlossener Tür            | SafetyModule, ProgramManager, DryerSimulation, ProgramSelectionScene                               | SafetyModuleTest, DryerSimulationTest                         | ✔️ Abgedeckt |
| REQ-003 | Überhitzungsschutz                                     | SafetyModule, DryerSimulation, DryerState                                                          | SafetyModuleTest, DryerSimulationTest                         | ✔️ Abgedeckt |
| REQ-004 | Anzeige Restlaufzeit, Status, Temperatur, Feuchte      | RunningScene, DryerState, DryerSimulation                                                          | RunningSceneTest, DryerSimulationTest                         | ✔️ Abgedeckt |
| REQ-005 | Feuchtesensorintegration, dynamische Restlaufzeit      | DryerSimulation, DryerState                                                                        | DryerSimulationTest                                           | ✔️ Abgedeckt |
| REQ-006 | Programmabbruch durch Benutzer                         | RunningScene, ProgramManager, DryerSimulation                                                      | RunningSceneTest, DryerSimulationTest                         | ✔️ Abgedeckt |
| REQ-009 | Logging aller wichtigen Ereignisse                     | DryerState, SafetyModule, DryerSimulation                                                          | DryerStateTest, SafetyModuleTest                              | ✔️ Abgedeckt |
| REQ-010 | Neue Wäsche nach Programmende einlegen                 | ProgramManager, DryerSimulation, ProgramSelectionScene                                             | DryerSimulationTest, ProgramSelectionSceneTest                | ✔️ Abgedeckt |
| REQ-011 | Traceability/Logger                                    | DryerState                                                                                         | DryerStateTest                                                | ✔️ Abgedeckt |
| REQ-012 | Abkühlfunktion, Türöffnung erst unter 40°C             | SafetyModule, DryerSimulation, ProgramManager, ProgramSelectionScene                               | SafetyModuleTest, DryerSimulationTest                         | ✔️ Abgedeckt |
| TC-001  | Programmauswahl                                        | ProgramSelectionScene, DryerSimulation                                                             | ProgramSelectionSceneTest, DryerSimulationTest                | ✔️ Bestanden |
| TC-002  | Start-/Stop-Logik, Türverriegelung                     | SafetyModule, DryerSimulation                                                                      | SafetyModuleTest, DryerSimulationTest                         | ✔️ Bestanden |
| TC-003  | Überhitzungsschutz                                     | SafetyModule, DryerSimulation                                                                      | SafetyModuleTest, DryerSimulationTest                         | ✔️ Bestanden |
| TC-004  | Anzeige Restlaufzeit                                   | DryerSimulation, RunningScene                                                                      | DryerSimulationTest, RunningSceneTest                         | ✔️ Bestanden |
| TC-005  | Feuchtesensorintegration                               | DryerSimulation                                                                                    | DryerSimulationTest                                           | ✔️ Bestanden |
| TC-006  | Programmabbruch durch Benutzer                         | RunningScene                                                                                       | RunningSceneTest                                              | ✔️ Bestanden |
| TC-007  | Neue Wäsche einlegen                                   | DryerSimulation, ProgramSelectionScene                                                             | DryerSimulationTest, ProgramSelectionSceneTest                | ✔️ Bestanden |
| TC-009  | Abkühlfunktion, Türöffnung erst unter 40°C             | SafetyModule, DryerSimulation                                                                      | SafetyModuleTest, DryerSimulationTest                         | ✔️ Bestanden |

---

**Weitere Änderungen und Ergänzungen in Iteration 3:**
- Logger/Traceability: Einführung von Event-Log und File-Logging in DryerState.
- Neue Wäsche einlegen: Über ProgramManager.loadNewLaundry() und die GUI kann nach Programmende neue Wäsche geladen werden.
- Abkühlfunktion: Statuswechsel in COOLING und Türöffnung erst unter SafetyModule.SAFE_DOOR_TEMPERATURE.
- Türsteuerung: Türöffnung nur bei sicherer Temperatur und nicht verriegelt, Logik gekapselt in SafetyModule.
- Testbarkeit: JUnit-Tests für alle Kernmodule, siehe Testklassen oben.

---

**Hinweis:**  
Alle Anforderungen und Testfälle sind mit Stand v1.0 vollständig implementiert und getestet.