# Testplan – Trockenprogrammsteuerung

Dieser Testplan dokumentiert die vorgesehenen Tests zur Verifikation der funktionalen und nicht-funktionalen Anforderungen.

---

## Übersicht

| Test-ID | Requirement-ID | Titel                             | Testtyp     | Status     |
|---------|------------------|---------------------------------|-------------|------------|
| TC-001  | REQ-001          | Test der Programmauswahl        | Funktional  | Erledigt      |
| TC-002  | REQ-002          | Start nur bei geschlossener Tür | Funktional  | Offen      |
| TC-003  | REQ-003          | Überhitzungsschutztest          | Sicherheit  | Offen      |
| TC-004  | REQ-004          | Anzeige der Restlaufzeit        | UI/Logik    | Offen      |
| TC-005  | REQ-005          | Dynamische Restzeitregelung über Feuchtesensor | Funktional | Offen |
| TC-006  | REQ-006          | Programmabbruch durch Benutzer  | Funktional  | Offen      |
---

## Testfälle im Detail

### TC-001: Test der Programmauswahl
**Requirement:** REQ-001  
**Beschreibung:** Prüft, ob der Benutzer zwischen verschiedenen Programmen (Baumwolle, Synthetik, Wolle) auswählen kann.  
**Testmethode:** Manuell oder automatisiert über UI-Simulation  
**Erwartetes Ergebnis:** Auswahl wird korrekt im Display angezeigt und gespeichert.  
**Status:** Offen

---

### TC-002: Start nur bei geschlossener Tür
**Requirement:** REQ-002  
**Beschreibung:** Testet, ob ein Programm nur bei geschlossener Tür startet und bei Türöffnung pausiert wird.  
**Testmethode:** Simulation Türsensor  
**Erwartetes Ergebnis:** Start nur bei geschlossener Tür möglich; Stop bei Türöffnung  
**Status:** Offen

---

### TC-003: Überhitzungsschutztest
**Requirement:** REQ-003  
**Beschreibung:** Testet die automatische Abschaltung bei Temperatur > 85 °C.  
**Testmethode:** Sensorwert simulieren  
**Erwartetes Ergebnis:** Abschaltung und Fehlermeldung erfolgt korrekt  
**Status:** Offen

---

### TC-004: Anzeige der Restlaufzeit
**Requirement:** REQ-004  
**Beschreibung:** Testet, ob die verbleibende Laufzeit korrekt im Display angezeigt wird.  
**Testmethode:** Vergleich Soll-Ist über Logik / Timer  
**Erwartetes Ergebnis:** Anzeige passt zur tatsächlichen Laufzeit und aktualisiert sich  
**Status:** Offen

---

### TC-005: Dynamische Restzeitregelung über Feuchtesensor
**Requirement:** REQ-005  
**Beschreibung:** Prüft, ob das Programm die Laufzeit an die gemessene Restfeuchte anpasst.  
**Testmethode:** Sensorwerte simulieren mit variierender Feuchte  
**Erwartetes Ergebnis:** Laufzeit wird dynamisch verkürzt oder verlängert  
**Status:** Offen

---

### TC-006: Programmabbruch durch Benutzer
**Requirement:** REQ-006  
**Beschreibung:** Testet, ob der Benutzer ein laufendes Trockenprogramm manuell abbrechen kann und das System daraufhin in einen sicheren Zustand übergeht.  
**Testmethode:** Manueller Abbruch während des Betriebs über die UI  
**Erwartetes Ergebnis:** Das Programm stoppt sofort, die Anzeige wechselt auf "Abbruch" und zeigt ggf. Restfeuchte oder Abschlussmeldung an.  
**Status:** Offen

---

## Hinweise
- Alle Tests werden in jeder Iteration mindestens einmal durchgeführt.
- Testergebnisse werden dokumentiert, z. B. in separaten Testprotokollen oder automatisierten Test-Reports.
