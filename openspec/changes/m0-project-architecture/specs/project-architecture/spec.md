# Spec Delta

## Purpose

Legt die überprüfbaren Architekturleitplanken fest, damit die Anwendung als kleine, wartbare und kompatible Lösung entsteht und technische Entscheidungen vor Implementierung nachvollziehbar sind.

## ADDED Requirements

### Requirement: Architektur bleibt dem Produktumfang angemessen
Die Architektur SHALL als modularer Monolith mit einer Vue-PWA, einem Spring-Backend und PostgreSQL geplant werden und SHALL keine nicht begründeten verteilten Dienste oder produktiven Live-Sync-Komponenten voraussetzen.

#### Scenario: Architekturentscheidung wird festgehalten
- **GIVEN** ein Architekturvorschlag für M1 oder später
- **WHEN** er zusätzliche Laufzeitkomponenten einführt
- **THEN** dokumentiert die Entscheidung den konkreten Bedarf und den Vergleich zur einfacheren vorhandenen Lösung

### Requirement: Kompatible unterstützte Versionen werden gewählt
Framework- und Laufzeitversionen SHALL zum Entscheidungszeitpunkt stabil, unterstützt und miteinander kompatibel sein; Auswahl und Supportgrundlage SHALL belegbar festgehalten werden.

#### Scenario: Version wird für Implementierung festgelegt
- **GIVEN** die M0-Kandidaten für Java, Spring Boot, Vue und Build-Werkzeuge
- **WHEN** die Auswahl freigegeben wird
- **THEN** sind stabile Versionen, Kompatibilitätsmatrix und Wartungs-/Supportstatus dokumentiert und keine unbestätigten Snapshot- oder `latest`-Tags vorgeschrieben

### Requirement: Zusätzliche Bibliotheken werden begründet
Jede zusätzliche Bibliothek SHALL vor Aufnahme anhand Nutzwert, bestehender Standardlösung, Lizenz, Wartung und Sicherheitsrisiko geprüft werden; kostenlose geeignete Optionen SHALL Vorrang haben.

#### Scenario: Bibliothek ist vorgeschlagen
- **GIVEN** eine Funktion kann mit Plattform- oder Frameworkmitteln oder einer Drittbibliothek umgesetzt werden
- **WHEN** die Bibliothek in den Stack aufgenommen werden soll
- **THEN** dokumentiert die Entscheidung den konkreten Mehrwert und prüft Lizenz, Aktivität und Sicherheitslage

### Requirement: Oberfläche bleibt zugänglich und mobile-first
Die UI-Planung SHALL mobile Bedienbarkeit, responsive Darstellung und Barrierearmut berücksichtigen und SHALL Google-Stitch-Design erst nach M0 als Designreferenz verwenden.

#### Scenario: Designphase beginnt
- **GIVEN** M0 ist abgeschlossen
- **WHEN** die UI-Designphase startet
- **THEN** werden zentrale Ansichten und relevante Zustände für mobile und responsive Nutzung in Google Stitch gestaltet, bevor breite UI-Implementierung beginnt

### Requirement: Datenschutz und Betrieb sind Architekturgrenzen
Haushaltsdaten, Bilder, Datenbank und Secrets SHALL vor unberechtigtem oder öffentlichem Zugriff geschützt bleiben; produktive Bereitstellung SHALL manuell erfolgen.

#### Scenario: Architektur- oder Betriebsänderung wird vorgeschlagen
- **GIVEN** eine neue externe Datenverarbeitung, öffentliche Exposition oder Deployment-Automatisierung
- **WHEN** sie Teil der Lösung werden soll
- **THEN** ist eine dokumentierte Datenschutz-/Sicherheitsprüfung und erforderliche Freigabe vorhanden und ein automatisches Produktivdeployment ist ausgeschlossen
