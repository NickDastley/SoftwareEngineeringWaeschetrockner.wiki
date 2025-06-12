# Softwarearchitektur – Trockenprogrammsteuerung

Dieses Dokument beschreibt die Softwarearchitektur der Trockenprogrammsteuerung im Rahmen des Software Engineering Projekts. Es basiert auf den erarbeiteten Requirements und stellt die konzeptionelle Strukturierung des Systems dar.

---
<<<<<<< HEAD
![Wäschetrocknungsprogramm_Grobentwurf](https://github.com/user-attachments/assets/36fc368c-f956-4eb1-889c-0125e2ad2596)
![Grobentwurf](Wäschetrocknungsprogramm_GrobentwurfV2.png)
---
=======
>>>>>>> 3385563fd4db63b0dd7e8358541393202849c77c

## 1. Komponentenübersicht

Das System ist in folgende Hauptkomponenten unterteilt:

- **UI**: Interaktive Bedienoberfläche für Programmwahl, Start/Stop und Statusanzeige
- **Controller**: Vermittelt zwischen UI und Programmlogik, verarbeitet Benutzerinteraktionen
- **Programmlogik**: Steuert den Ablauf der Trockenprogramme, inklusive Phasen und Zeitsteuerung
- **Zustandsverwaltung**: Hält aktuellen Zustand des Systems (z. B. laufend, pausiert, Restzeit, Sensorwerte)
- **Simulation**: Modelliert das physikalische Verhalten des Trockners (z. B. Feuchteverlauf, Temperatur) und liefert simulierte Sensorwerte (Feuchtigkeit, Temperatur)
- **Sensorik**: (Wurde mit Simulation verschmolzen)
- **Sicherheitsmodul**: Prüft sicherheitsrelevante Bedingungen (z. B. Türstatus, Überhitzung)

---

## 2. Architekturdiagramm

Das folgende Blockdiagramm zeigt die Struktur und Beziehungen zwischen den Komponenten:

![Wäschetrocknungsprogramm_Grobentwurf](https://github.com/user-attachments/assets/36fc368c-f956-4eb1-889c-0125e2ad2596)
![Grobentwurf](Wäschetrocknungsprogramm_Grobentwurf.png)

Verbindungen zwischen Komponenten stellen **Abhängigkeiten oder Informationsaustausch** dar. Pfeilrichtungen wurden weggelassen – Beziehungen sind bidirektional interpretierbar, sofern nicht anders spezifiziert.

---

## 3. Schnittstellenbeschreibung

### Programmlogik ↔ Zustandsverwaltung
- Zugriff auf aktuellen Programmzustand
- Setzen von Laufzeit, Status, Fehlerzuständen

### Programmlogik ↔ Sensorik
- (Fällt weg, da Sensorik in Simulation integriert wurde, siehe Änderungen unten)

### Programmlogik ↔ Sicherheitsmodul
- Anfragen zur Betriebserlaubnis unter aktuellen Bedingungen

### Programmlogik ↔ Simulation
- Steuerung des Trocknungsszenarios (z. B. Heizen aktivieren)

### UI ↔ Zustandsverwaltung
- Anzeige von Restzeit, aktuellem Status, Programmname

### UI ↔ Controller
- Verarbeitung von Benutzerinteraktionen (Button-Clicks etc.)

### Controller ↔ Programmlogik
- Benutzerinteraktion ausführen

---

## 4. Systemgrenzen

- **Innerhalb des Systems**: UI, Controller, Logik, Simulation, Sensorik, Sicherheit, Zustandsverwaltung
- **Außerhalb**: Benutzer (manuelle Eingabe), reale Hardware (ersetzt durch Simulation)

---

## 5. Architekturmuster

Es wird eine **modulare komponentenbasierte Architektur mit Schichtentrennung** verwendet:
- Präsentationsschicht: UI, Controller
- Logikschicht: Programmlogik, Sicherheit, Zustand
- Umgebungsschicht: Sensorik, Simulation

---

## 6. Technologiewahl

| Aspekt            | Technologie    | Begründung                                                                 |
|-------------------|----------------|---------------------------------------------------------------------------|
| Sprache           | Java           | Plattformunabhängig, vertraut, gute GUI- und Testbibliotheken             |
| GUI-Framework     | JavaFX         | Moderne GUI mit FXML, gut strukturierbar, geeignet für Desktop-Anwendungen |
| Buildsystem       | Gradle         | Flexibles Buildsystem mit guter IDE-Integration                           |
| Testframework     | JUnit 5        | Standard für Unit- und Modultests                                         |

---

## 7. Testbarkeit und Modularisierung

- Durch klare Trennung von Logik, UI und Simulation sind Unit-Tests einfach möglich.
- Simulation erlaubt kontrollierte Testszenarien ohne echte Hardware.

---

## 8. Erweiterbarkeit

- Neue Programme, Sensoren oder Sicherheitsregeln können durch modulare Struktur leicht ergänzt werden.
- UI-Anpassungen betreffen nur Controller und UI, nicht die Logik.

---

## 9. Fazit

Die Architektur ist modular, nachvollziehbar und klar strukturiert. Sie bildet die Grundlage für die nächste Phase: das Softwaredesign, in dem Klassen und Abläufe detailliert spezifiziert werden.

## Änderungen
- **2025-06-12**: Sensorik-Modul entfernt. Die Funktionalität wurde vollständig in das Simulationsmodul integriert.
