# Spec Delta

## Purpose

Legt die Laufzeit- und Bereitstellungsarchitektur fest, damit der MVP lokal reproduzierbar startet und spätere Änderungen keine unnötige Infrastruktur voraussetzen.

## ADDED Requirements

### Requirement: PA-01 Anwendung nutzt einen modularen Monolithen
Die Anwendung SHALL als modularer Monolith mit Java 25 LTS, Spring Boot, Maven Wrapper, Vue 3, TypeScript, Vite, PostgreSQL, Flyway und einer REST-API geplant werden. Eigenimplementierungen und zusätzliche Dienste SHALL nur bei begründetem Bedarf eingeführt werden.

#### Scenario: Architektur wird umgesetzt
- **GIVEN** ein M1- oder späterer Anwendungsslice
- **WHEN** seine Architektur festgelegt wird
- **THEN** bleibt er innerhalb des modularen Monolithen oder begründet jede zusätzliche Laufzeitkomponente gegenüber der einfacheren Lösung

### Requirement: PA-02 Versionen sind reproduzierbar und aktuell festgelegt
Abhängigkeiten SHALL die neuesten kompatiblen stabilen GA-Versionen verwenden; ältere Versionen benötigen eine dokumentierte Kompatibilitäts- oder Betriebsbegründung. Java 25 LTS bleibt verbindlich. Versionen und Lockfiles SHALL festgeschrieben sowie Patchupdates einfach möglich sein; konkrete Versionen SHALL spätestens vor M1 anhand offizieller Dokumentation geprüft werden.

#### Scenario: M1-Versionen werden freigegeben
- **GIVEN** die Implementierung von M1 steht bevor
- **WHEN** das Versionsset festgelegt wird
- **THEN** sind stabile kompatible Versionen samt Prüfdatum dokumentiert und Rebuilds verwenden dieselben festgeschriebenen Versionen

### Requirement: PA-03 Lokaler Anwendungsstart erfolgt vollständig mit Compose
Der vollständige lokale Anwendungsstart SHALL über Docker Compose möglich sein, ohne lokal installiertes Maven, Node.js oder PostgreSQL vorauszusetzen.

#### Scenario: Frische Entwicklungsmaschine startet den MVP
- **GIVEN** eine Maschine mit Docker und Docker Compose, aber ohne Maven, Node.js oder PostgreSQL
- **WHEN** die dokumentierte Compose-Startprozedur ausgeführt wird
- **THEN** starten Anwendung und Datenbank vollständig und die Anwendung ist erreichbar

### Requirement: PA-04 Deployment bleibt portierbar ohne Kubernetes-Vorgriff
Container und Konfiguration SHALL klar getrennte, portable Dienste und externe Konfiguration verwenden. Kubernetes-Manifeste oder Kubernetes-Betrieb SHALL nicht Teil von M0 oder M1 sein.

#### Scenario: Späterer Plattformwechsel wird geprüft
- **GIVEN** ein künftiger Bedarf für Kubernetes
- **WHEN** die bestehende Anwendung dafür bewertet wird
- **THEN** sind Anwendungscontainer und Konfiguration übertragbar, ohne dass M0/M1 Kubernetes-spezifische Komponenten vorausgesetzt haben

### Requirement: PA-05 M1 liefert einen begrenzten technischen MVP
M1 SHALL einen fest definierten Testhaushalt und eine Liste mit Anzeigen, Hinzufügen, Abhaken und Wiederöffnen sowie PostgreSQL-Persistenz liefern. Haushalts-, Listen- und Eintrags-IDs bleiben über Neustarts stabil. Google OIDC, Rollen, Offlinebetrieb und Synchronisation werden in M1 nicht implementiert.

#### Scenario: Technischer MVP wird abgenommen
- **GIVEN** der M1-MVP läuft über Compose
- **WHEN** der festgelegte Testhaushalt die Liste verwendet und die Anwendung neu gestartet wird
- **THEN** bleiben Einträge erhalten und können angezeigt, hinzugefügt, abgehakt und wieder geöffnet werden

### Requirement: PA-06 M1-Daten und API bleiben minimal und zurücksetzbar
Der M1-Datensatz SHALL nur Haushalt, eine Liste und Listeneinträge mit stabilen IDs, Text und Status erfordern. Die REST-API SHALL nur Haushalt/Liste/Einträge lesen, Einträge anlegen und Titel/Status ändern. Testdaten SHALL gezielt zurücksetzbar sein; normale Neustarts SHALL Daten erhalten.

#### Scenario: MVP-Daten bleiben stabil und gezielt zurücksetzbar
- **GIVEN** der MVP wurde mit dem fest definierten Testdatensatz gestartet
- **WHEN** die Anwendung normal neu startet und anschließend ein expliziter Testdaten-Reset erfolgt
- **THEN** bleiben IDs und Daten beim Neustart erhalten und der gezielte Reset setzt nur den Testdatensatz zurück

### Requirement: PA-07 Nicht authentifizierter M1-Zugriff ist technisch isoliert
Da M1 keine Authentifizierung enthält, SHALL der Anwendungszugriff auf die lokale Entwicklungsmaschine begrenzt und von produktiven Netzen und Daten isoliert sein.

#### Scenario: M1 läuft ohne Anmeldung
- **GIVEN** der M1-Dienst ist ohne Authentifizierung gestartet
- **WHEN** ein Client außerhalb der lokalen Entwicklungsmaschine zugreifen will
- **THEN** ist der Dienst nicht erreichbar und es werden keine produktiven Daten verwendet

### Requirement: PA-08 M1-CI bleibt auf drei Prüfungen begrenzt
Die GitHub-Actions-CI in M1 SHALL ausschließlich Backend-Build, Frontend-Build und Frontend-Tests ausführen.

#### Scenario: M1-CI läuft
- **GIVEN** ein Commit wird durch die minimale M1-CI geprüft
- **WHEN** der Workflow abgeschlossen ist
- **THEN** enthält er Backend-Build, Frontend-Build und Frontend-Tests, aber keine weiteren Pipeline-Stufen
