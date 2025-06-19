# Iterationen – Trockenprogrammsteuerung

Dieses Dokument dokumentiert die iterative Entwicklung der Trockenprogrammsteuerung gemäß REQ-008.

---

## Übersicht der Iterationen

| Iteration | Zeitraum            | Status      | Hauptfokus                                          | Version |
|-----------|---------------------|-------------|-----------------------------------------------------|---------|
| 1         | 01.05 - 23.05.2025  | Abgeschlossen | UI-Prototyp mit Basis-Funktionalitäten             | v0.1    |
| 2         | 24.05 - 13.06.2025  | Abgeschlossen | Implementierung aller geplanten Module             | v0.2    |
| 3         | 14.06 - 20.06.2025  | Abgeschlossen | Feinschliff und abschließende Optimierungen         | v1.0    |

---

## Iteration 1: UI-Prototyp

**Zeitraum:** 23.05.2025  
**Status:** Abgeschlossen  
**Version:** v0.1

### Implementierte Features:
- Benutzeroberfläche mit Programmauswahl (REQ-001, teilweise)
- Mockup der Laufzeit-Darstellung (REQ-004, teilweise)
- Grundlegende Navigationsstruktur der Anwendung

### Deliverables:
- Lauffähiger UI-Prototyp mit eingeschränkter Funktionalität
- Basis-GUI mit Programmauswahl
- Mockup der Statusanzeige ohne echte Simulation

### Ergebnisse:
Die erste Iteration lieferte einen funktionsfähigen UI-Prototypen, der die grundlegende Benutzerinteraktion demonstrierte. Die eigentliche Funktionalität wurde durch Mockups simuliert, ohne tatsächliche Implementierung der Kernfunktionen.

---

## Iteration 2: Vollständige Implementierung

**Zeitraum:** 24.05 - 13.06.2025  
**Status:** Abgeschlossen  
**Version:** v0.2

### Implementierte Requirements:
- **REQ-001:** Vollständige Implementierung der Programmauswahl (Baumwolle, Synthetik, Wolle)
- **REQ-002:** Start- und Stop-Logik mit Türsensorintegration
- **REQ-003:** Überhitzungsschutz durch implementiertes Sicherheitsmodul
- **REQ-004:** Echte Anzeige der Restlaufzeit basierend auf Simulation
- **REQ-006:** Programmabbruch durch Benutzer
- **REQ-009:** Traceability durch verknüpfte Dokumentation

### Deliverables:
- Vollständig lauffähige Wäschetrockner-Simulation
- Implementiertes Sicherheitsmodul für Überhitzungsschutz
- Reale Berechnung und Anzeige der Programmlaufzeiten
- Erweiterte Dokumentation mit Traceability-Matrix

### Ergebnisse:
Die zweite Iteration lieferte eine vollständige Implementation aller geplanten Module. Der Wäschetrockner wird jetzt realistisch simuliert, das Sicherheitsmodul überwacht die Betriebstemperatur, und die Benutzeroberfläche ist voll funktionsfähig. Alle ursprünglich geplanten Features wurden erfolgreich umgesetzt.

---

## Iteration 3: Feinschliff

**Status:** Abgeschlossen

**Zeitraum:** 14.06 - 19.06.2025

**Ziele:**
- Optimierung der Benutzeroberfläche und Benutzererfahrung
- Umfassende Tests und Fehlerbehebung
- Finalisierung der Dokumentation
- Vorbereitung für die Auslieferung gemäß REQ-007

**Ergebnisse:**
- Alle geplanten Features wurden implementiert.
- Alle kritischen Bugs wurden behoben.
- Die Anwendung wurde erfolgreich getestet.
- Die Dokumentation ist auf dem aktuellen Stand.

**Deliverables:**
- Finaler Quellcode
- Abgeschlossene Projektdokumentation
- Testprotokolle

**Bemerkungen:**
- Iteration 3 legte noch mehrere Probleme an den Tag
- Unittests wurden erweitert und verbessert
- Neue Funktionen wie neue Wäsche einlegen, Logger, und Abkühlfunktion wurden hinzugefügt (siehe angepasste Anforderungen)
- Das Projekt ist damit abgeschlossen.

---

## Hinweise

- Nach jeder Iteration wird ein funktionsfähiges Produktinkrement präsentiert
- Die Traceability-Matrix wird nach jeder Iteration aktualisiert
- Git-Tags werden für jede abgeschlossene Iteration erstellt (v0.1, v0.2, v1.0)

# Zusammenfassung

Alle drei Iterationen wurden erfolgreich abgeschlossen. Das Projekt befindet sich im finalen Zustand.