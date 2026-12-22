# Spec Delta

## Purpose

Sichert einen schlanken, nachvollziehbaren Spezifikations- und Entwicklungsprozess, in dem Anforderungen vor Umsetzung geklärt und kleine Changes unabhängig geprüft werden.

## ADDED Requirements

### Requirement: OpenSpec ist die verbindliche Change-Quelle
Jede fachliche Änderung SHALL vor Implementierung ein OpenSpec-Proposal, Anforderungen mit IDs und überprüfbaren Szenarien, eine technische Planung und Tasks besitzen; nach Umsetzung und Review SHALL die Spezifikation synchronisiert und der Change archiviert werden.

#### Scenario: Feature soll implementiert werden
- **GIVEN** ein neues oder geändertes Produktverhalten
- **WHEN** die Umsetzung freigegeben wird
- **THEN** existiert ein bestätigter OpenSpec-Change mit nachvollziehbaren Anforderungen und Prüfkriterien

### Requirement: Changes bleiben klein und unabhängig prüfbar
Änderungen SHALL auf einen klaren Umfang begrenzt und mit konkreten Abschlusskriterien testbar sein; unabhängige Features SHALL nicht in einem großen Implementierungsschritt gebündelt werden.

#### Scenario: Change enthält mehrere unabhängige Features
- **GIVEN** ein Vorschlag umfasst voneinander unabhängig abnehmbare Funktionen
- **WHEN** die Tasks geplant werden
- **THEN** werden sie in getrennte Changes aufgeteilt oder die notwendige Abhängigkeit begründet

### Requirement: Bibliotheken und externe Dienste werden vorab geprüft
Vor Einführung einer Bibliothek oder eines externen Dienstes SHALL dessen Nutzen, kostenlose Alternativen, Lizenz, Wartung, Sicherheitslage und Datenflüsse dokumentiert werden; Haushaltsdaten dürfen ohne Datenschutzprüfung und Freigabe nicht extern verarbeitet werden.

#### Scenario: Externer Sync-Dienst wird erwogen
- **GIVEN** eine kostenlose oder kostenpflichtige externe Synchronisationsoption
- **WHEN** sie gegenüber einer selbst betriebenen REST-Lösung bewertet wird
- **THEN** werden Kosten, Lizenz, Datenfluss, Betriebsaufwand und Freigabebedarf transparent verglichen

### Requirement: Agentenregeln bleiben kurz und projektbezogen
Die Projekt-`AGENTS.md` SHALL nur stabile, nicht anderweitig leicht auffindbare Leitplanken enthalten; `openspec/config.yaml` SHALL OpenSpec-spezifische Regeln knapp und ohne redundante Kopie des Produktkonzepts definieren.

#### Scenario: Prozessregel wird ergänzt
- **GIVEN** eine neue Agenten- oder OpenSpec-Regel
- **WHEN** sie dokumentiert wird
- **THEN** ist sie dem passenden Dokument zugeordnet und dupliziert keine bestehende Produkt- oder OpenSpec-Dokumentation

### Requirement: Tests und Lieferungen schützen Produktionssysteme
Automatisierte Tests SHALL ausschließlich isolierte Testdatenbanken und Testidentitäten verwenden; ein erfolgreicher Merge SHALL kein automatisches Produktivdeployment auslösen.

#### Scenario: CI läuft
- **GIVEN** ein automatisierter Test- oder CI-Lauf
- **WHEN** er Datenbank- und Authentifizierungszugriffe ausführt
- **THEN** verwendet er keine Produktionsdatenbank und keine Produktionskonten
