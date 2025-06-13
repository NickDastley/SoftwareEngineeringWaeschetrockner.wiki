# Testplan – Trockenprogrammsteuerung

Dieser Testplan dokumentiert die vorgesehenen Tests zur Verifikation der funktionalen und nicht-funktionalen Anforderungen.

---

## Übersicht

| Test-ID | Requirement-ID | Titel                             | Testtyp     | Status     |
|---------|------------------|---------------------------------|-------------|------------|
| TC-001  | REQ-001          | Test der Programmauswahl        | Funktional  | Erledigt      |
| TC-002  | REQ-002          | Start nur bei geschlossener Tür | Funktional  | Erledigt      |
| TC-003  | REQ-003          | Überhitzungsschutztest          | Sicherheit  | Erledigt      |
| TC-004  | REQ-004          | Anzeige der Restlaufzeit        | UI/Logik    | Erledigt      |
| TC-005  | REQ-005          | Türsicherheitsmechanismus       | Sicherheit  | Erledigt      |
| TC-006  | REQ-006          | Programmabbruch durch Benutzer  | Funktional  | Erledigt      |
---

## Testfälle im Detail

### TC-001: Test der Programmauswahl
**Requirement:** REQ-001  
**Beschreibung:** Prüft, ob der Benutzer zwischen verschiedenen Programmen (Baumwolle, Synthetik, Wolle) auswählen kann.  
**Testmethode:** Automatisiert über UI-Simulation mit TestFX  
**Erwartetes Ergebnis:** Auswahl wird korrekt im Display angezeigt und gespeichert.  
**Status:** Erledigt (ProgramSelectionTest.java implementiert die Tests für alle Programmtypen)

---

### TC-002: Start nur bei geschlossener Tür
**Requirement:** REQ-002  
**Beschreibung:** Testet, ob ein Programm nur bei geschlossener Tür startet und bei Türöffnung pausiert wird.  
**Testmethode:** Unit-Test mit SafetyModule  
**Erwartetes Ergebnis:** Start nur bei geschlossener Tür möglich; Stop bei Türöffnung  
**Status:** Erledigt (SafetyModuleTest.testOperationAllowedOnlyWithClosedDoor)

---

### TC-003: Überhitzungsschutztest
**Requirement:** REQ-003  
**Beschreibung:** Testet die automatische Erkennung von Überhitzung bei Temperaturen über dem Schwellenwert.  
**Testmethode:** Unit-Test mit simulierten Sensorwerten  
**Erwartetes Ergebnis:** Überhitzung wird korrekt erkannt  
**Status:** Erledigt (SafetyModuleTest.testOverheatingDetection)

---

### TC-004: Anzeige der Restlaufzeit
**Requirement:** REQ-004  
**Beschreibung:** Testet, ob die verbleibende Laufzeit korrekt im Display angezeigt wird.  
**Testmethode:** Vergleich Soll-Ist über Logik / Timer in der Simulation  
**Erwartetes Ergebnis:** Anzeige passt zur tatsächlichen Laufzeit und aktualisiert sich  
**Status:** Erledigt (RunningScene implementiert Anzeige und Aktualisierung der Restlaufzeit)

---

### TC-005: Türsicherheitsmechanismus
**Requirement:** REQ-005  
**Beschreibung:** Prüft, ob die Tür während des Programmablaufs verriegelt wird und bei hohen Temperaturen nicht geöffnet werden kann.  
**Testmethode:** Unit-Tests für Verriegelung und Temperaturprüfung  
**Erwartetes Ergebnis:** Tür verriegelt sich bei laufendem Programm und kann bei hohen Temperaturen nicht geöffnet werden  
**Status:** Erledigt (SafetyModuleTest.testDoorLocksWhenProgramIsRunning und testDoorCanBeOpenedWhenTemperatureBelowThreshold)

---

### TC-006: Programmabbruch durch Benutzer
**Requirement:** REQ-006  
**Beschreibung:** Testet, ob der Benutzer ein laufendes Trockenprogramm manuell abbrechen kann und das System daraufhin in einen sicheren Zustand übergeht.  
**Testmethode:** UI-Test mit TestFX  
**Erwartetes Ergebnis:** Das Programm stoppt sofort, die Anzeige wechselt zurück zur Programmauswahl.  
**Status:** Erledigt (RunningSceneTest.testCancelButtonReturnsToProgramSelection)

---

## Hinweise
- Alle Tests werden in jeder Iteration mindestens einmal durchgeführt.
- Testergebnisse werden dokumentiert, z. B. in separaten Testprotokollen oder automatisierten Test-Reports.
- Unit-Tests mit JUnit 5 decken Kernfunktionalitäten ab, UI-Tests mit TestFX prüfen die Benutzerinteraktion.
