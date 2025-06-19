# Testplan – Trockenprogrammsteuerung

Dieser Testplan dokumentiert die vorgesehenen Tests zur Verifikation der funktionalen und nicht-funktionalen Anforderungen.

---

## Übersicht

| Test-ID | Anforderung | Testbeschreibung | Status | Letzte Durchführung |
|---------|-------------|------------------|--------|---------------------|
| TC-001  | REQ-001     | Programmauswahl  | Bestanden | 13.06.2025 |
| TC-002  | REQ-002     | Start- und Stop-Logik | Bestanden | 13.06.2025 |
| TC-003  | REQ-003     | Überhitzungsschutz | Bestanden | 13.06.2025 |
| TC-004  | REQ-004     | Anzeige Restlaufzeit | Teilweise bestanden | 13.06.2025 |
| TC-005  | REQ-005     | Feuchtesensorintegration | Nicht durchgeführt | - |
| TC-006  | REQ-006     | Programmabbruch durch Benutzer | Bestanden | 13.06.2025 |

---

## Detaillierte Testfälle

### TC-001: Programmauswahl

**Beschreibung:** Test der Programmauswahlschnittstelle  
**Anforderung:** REQ-001  
**Vorbedingung:** System ist im Auswahlmodus  
**Testschritte:**
1. Auswählen des Programms "Baumwolle"
2. Zurück zur Auswahl navigieren
3. Auswählen des Programms "Synthetik"
4. Zurück zur Auswahl navigieren
5. Auswählen des Programms "Wolle"

**Erwartetes Ergebnis:**
- Jedes Programm wird korrekt ausgewählt und angezeigt
- Navigation zwischen Programmauswahl und Detailansicht funktioniert

**Status:** Bestanden  
**Bemerkungen:** Alle Programme können ausgewählt werden, UI-Feedback ist klar und verständlich

---

### TC-002: Start- und Stop-Logik

**Beschreibung:** Test der Start- und Stop-Funktionalität mit Türsensor  
**Anforderung:** REQ-002  
**Vorbedingung:** System ist betriebsbereit, Programm wurde ausgewählt  
**Testschritte:**
1. Versuch, Programm bei geöffneter Tür zu starten
2. Tür schließen und Programm starten
3. Tür während des Betriebs öffnen

**Erwartetes Ergebnis:**
- Programm startet nicht bei geöffneter Tür
- Programm startet normal bei geschlossener Tür
- Programm pausiert/stoppt bei Türöffnung während des Betriebs

**Status:** Bestanden  
**Bemerkungen:** Sicherheitsabschaltung funktioniert zuverlässig

---

### TC-003: Überhitzungsschutz

**Beschreibung:** Test des Überhitzungsschutzes  
**Anforderung:** REQ-003  
**Vorbedingung:** System ist im Betriebsmodus  
**Testschritte:**
1. Simulieren einer normalen Betriebstemperatur (<85°C)
2. Simulieren einer Überhitzung (>85°C)

**Erwartetes Ergebnis:**
- Normaler Betrieb bei Temperaturen unter 85°C
- Automatische Abschaltung und Fehleranzeige bei Temperaturen über 85°C

**Status:** Bestanden  
**Bemerkungen:** Sicherheitsmodul reagiert korrekt auf simulierte Überhitzung

---

### TC-004: Anzeige Restlaufzeit

**Beschreibung:** Test der Restlaufzeitanzeige  
**Anforderung:** REQ-004  
**Vorbedingung:** Programm läuft  
**Testschritte:**
1. Starten eines Programms und Beobachten der Restlaufzeitanzeige
2. Vergleichen der angezeigten Zeit mit der tatsächlichen Programmlaufzeit

**Erwartetes Ergebnis:**
- Restlaufzeit wird kontinuierlich aktualisiert
- Angezeigte Zeit entspricht ungefähr der tatsächlichen Restlaufzeit

**Status:** Teilweise bestanden  
**Bemerkungen:** Die Anzeige funktioniert, zeigt aber einen festen Timer an, der nicht die tatsächliche (oft kürzere) Restlaufzeit berücksichtigt. Dies muss in Iteration 3 korrigiert werden.

---

### TC-005: Feuchtesensorintegration

**Beschreibung:** Test der Feuchtesensorintegration  
**Anforderung:** REQ-005  
**Vorbedingung:** System ist im Betriebsmodus mit verschiedenen Feuchtigkeitsgraden  
**Testschritte:**
1. Programm mit hoher simulierter Feuchtigkeit starten
2. Programm mit niedriger simulierter Feuchtigkeit starten
3. Beobachten der Anpassung der Programmlaufzeit

**Erwartetes Ergebnis:**
- Programmlaufzeit verlängert sich bei höherer Feuchtigkeit
- Programmlaufzeit verkürzt sich bei geringerer Feuchtigkeit

**Status:** Nicht durchgeführt  
**Bemerkungen:** Feature noch nicht implementiert, Test für Iteration 3 geplant

---

### TC-006: Programmabbruch durch Benutzer

**Beschreibung:** Test des manuellen Programmabbruchs  
**Anforderung:** REQ-006  
**Vorbedingung:** Programm läuft  
**Testschritte:**
1. Programm starten
2. Abbruchbutton betätigen

**Erwartetes Ergebnis:**
- Programm wird sofort beendet
- System kehrt in einen sicheren Zustand zurück
- UI zeigt korrekten Abbruchstatus

**Status:** Bestanden  
**Bemerkungen:** Abbruchfunktion arbeitet zuverlässig, UI-Feedback ist klar

---

### TC-007: Zurücksetzen der Simulationswerte

**Beschreibung:** Test des zurücksetzens der Simulationswerte nach Programmdurchlauf
**Vorbedingung:** Ein Programm vorher abgeschlossen
**Testschritte:**
1. Programm starten
2. Programm abschließen
3. Neues Programm starten

**Erwartetes Ergebnis:**
- Programm startet
- UI Sensorwerte sind wieder in Ausgangssituation

**Grund:** Fehler entdeckt in Iteration 3

**Status:** Offen  
**Bemerkungen:** 

---

## Teststrategie für Iteration 3

Für die finale Iteration sind folgende Testaktivitäten geplant:

1. **Korrektur von TC-004:** Implementierung und Test der korrekten Restlaufzeitberechnung
2. **Implementierung von TC-005:** Sobald die Feuchtesensorintegration abgeschlossen ist
3. **Integrationstests:** Überprüfung des Zusammenspiels aller Komponenten
4. **Usability-Tests:** Bewertung der Benutzerfreundlichkeit

---

## Testumgebung

- Simulationsumgebung für Trocknungsprozesse
- Mock-Sensoren für Temperatur und Feuchtigkeit
- Automatisierte UI-Tests für die Benutzeroberfläche

---

## Verantwortlichkeiten

- Testplanung und -dokumentation: Projektteam
- Testdurchführung: Entwicklungsteam
- Abnahme: Projektleitung

---

Letzte Aktualisierung: 19.06.2025 (Iteration 3)
