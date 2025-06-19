# Projekt: Trockenprogrammsteuerung – Wäschetrockner

Willkommen im offiziellen Wiki zur Trockenprogrammsteuerung für einen Wäschetrockner.  
Dieses Projekt entstand im Rahmen eines Software-Engineering-Prozesses und dokumentiert alle Phasen von der Anforderung bis zur fertigen, getesteten Anwendung.

---

## Voraussetzungen

- **Java-Laufzeitumgebung:**  
  Es wird **OpenJDK 17** benötigt.  
  Installation auf Debian-basierten Systemen:
  ```
  sudo apt install openjdk-17-jdk
  ```

---

## Überblick

- **Technologien:**  
  - Java 17  
  - JavaFX für die Benutzeroberfläche  
  - JUnit 5 & TestFX für Unit- und UI-Tests  
  - Modularer Aufbau (Simulation, Safety, State, GUI)  
  - Logging (automatische Logdateien, Event-Historie)

- **Projektstruktur:**  
  - Simulation realistischer Trockenprogramme (Baumwolle, Synthetik, Wolle)  
  - Sicherheitsmodul (Türverriegelung, Überhitzungsschutz, Abkühlphase)  
  - Dynamische Restlaufzeit und Feuchtesensorik  
  - Bedienung über eine grafische Oberfläche  
  - Nachvollziehbare Dokumentation und Testabdeckung

---

## Bedienung

1. **Start:**  
   Anwendung starten mit  
   ```
   ./gradlew run
   ```
2. **Tests ausführen:**  
   ```
   ./gradlew test
   ```
3. **Programm wählen:**  
   Baumwolle, Synthetik oder Wolle auswählen (nur bei geschlossener Tür).
4. **Tür öffnen/schließen:**  
   Über die UI steuerbar, Tür ist während des Betriebs verriegelt.
5. **Neue Wäsche:**  
   Nach Programmende kann bei geöffneter Tür neue Wäsche eingelegt werden.
6. **Abbruch:**  
   Laufende Programme können jederzeit abgebrochen werden.
7. **Statusanzeige:**  
   Restlaufzeit, Temperatur und Feuchte werden live angezeigt.

---

## Entwicklung & Qualitätssicherung

- **Iteratives Vorgehen:**  
  Entwicklung in drei abgeschlossenen Iterationen mit jeweils lauffähiger Software.
- **Testabdeckung:**  
  Umfassende Unit- und UI-Tests (siehe Testplan), automatische und manuelle Tests.
- **Traceability:**  
  Jede Anforderung ist mit Testfällen und Implementierung verknüpft.
- **Dokumentation:**  
  Architektur, Anforderungen, Testplan und Iterationsfortschritt sind im Wiki nachvollziehbar dokumentiert.

---

## KI-Unterstützung

Für viele Aufgaben wie Dokumentation, Testfallerstellung, Architekturberatung und Code-Reviews wurde KI (LLMs) assistierend eingesetzt.  
Die Verantwortung für Inhalte, Code und Qualität lag jedoch stets beim Projektteam.

---

> Änderungen und Versionierung erfolgen über das Git-Repository.

