# Anforderungen – Trockenprogrammsteuerung

Dieses Dokument beschreibt die funktionalen und nicht-funktionalen Anforderungen an die Software zur Steuerung von Trockenprogrammen in einem Wäschetrockner.

---

## Übersicht

| ID       | Titel                           | Typ              | Priorität | Status     |
|----------|----------------------------------|------------------|-----------|------------|
| REQ-001  | Programmauswahl                 | Funktional       | Muss      | Offen      |
| REQ-002  | Start- und Stop-Logik           | Funktional       | Muss      | Offen      |
| REQ-003  | Überhitzungsschutz              | Nicht-Funktional | Muss      | Offen      |
| REQ-004  | Anzeige Restlaufzeit            | Funktional       | Soll      | Offen      |
| REQ-005  | Feuchtesensorintegration        | Funktional       | Soll      | Offen      |

---

## Anforderungen im Detail

### Funktion 1: Programmauswahl

#### REQ-001: Programmauswahl
**Typ:** Funktional  
**Priorität:** Muss  
**Beschreibung:** Das System muss dem Benutzer ermöglichen, zwischen den Trockenprogrammen "Baumwolle", "Synthetik" und "Wolle" auszuwählen.  
**Akzeptanzkriterium:** Der Benutzer kann über die UI das gewünschte Programm auswählen und starten. Die Auswahl ist im Display ersichtlich.

---

### Funktion 2: Start- und Stop-Logik

#### REQ-002: Start- und Stop-Logik
**Typ:** Funktional  
**Priorität:** Muss  
**Beschreibung:** Das System muss einen Programmstart nur bei geschlossener Tür erlauben. Bei Türöffnung während des Betriebs muss das Programm gestoppt werden.  
**Akzeptanzkriterium:** Programm lässt sich nur bei geschlossener Tür starten. Bei Türöffnung während des Betriebs wird das Programm pausiert oder gestoppt.

---

### Funktion 3: Überhitzungsschutz

#### REQ-003: Überhitzungsschutz
**Typ:** Nicht-Funktional  
**Priorität:** Muss  
**Beschreibung:** Das System muss sich bei einer gemessenen Temperatur > 85 °C automatisch abschalten.  
**Akzeptanzkriterium:** Bei Tests mit erhöhter Temperatur schaltet das System korrekt ab und zeigt einen Fehlercode an.

---

### Funktion 4: Anzeige Restlaufzeit

#### REQ-004: Anzeige Restlaufzeit
**Typ:** Funktional  
**Priorität:** Soll  
**Beschreibung:** Während des Trockenvorgangs soll die verbleibende Laufzeit auf dem Display angezeigt werden.  
**Akzeptanzkriterium:** Anzeige ist korrekt synchronisiert mit der tatsächlichen Programmlaufzeit und wird regelmäßig aktualisiert.

---

### Funktion 5: Feuchtesensorintegration

#### REQ-005: Feuchtesensorintegration
**Typ:** Funktional  
**Priorität:** Soll  
**Beschreibung:** Das System soll die Feuchtigkeit der Wäsche regelmäßig messen und die Laufzeit des Programms entsprechend anpassen.  
**Akzeptanzkriterium:** Bei unterschiedlicher Restfeuchte verändert sich die Restlaufzeit dynamisch.

---

## Änderungs- und Versionsverfolgung
Alle Änderungen an diesem Dokument sind über Git und Pull Requests nachvollziehbar. Änderungen an Requirements sollen mit nachvollziehbaren Commits dokumentiert werden.
