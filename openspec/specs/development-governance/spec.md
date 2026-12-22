# Development Governance

## Purpose

Sichert verlässliche, knappe Tests mit wegwerfbaren Daten und macht fachliche Akzeptanzkriterien später ausführbar.

## Requirements

### Requirement: DG-01 Backend-Integrationstests verwenden echtes PostgreSQL
Backend-Integrationstests, die Datenbankverhalten prüfen, SHALL Testcontainers mit einer echten PostgreSQL-Datenbank verwenden. Testdaten SHALL synthetisch, isoliert und verwerfbar sein; Tests SHALL nicht von dauerhaftem Daten- oder Image-Cache abhängen.

#### Scenario: Datenbanktest wird ausgeführt
- **GIVEN** ein Integrationstest benötigt PostgreSQL
- **WHEN** der Test startet und endet
- **THEN** verwendet er eine isolierte Testdatenbank mit synthetischen Daten und hinterlässt keine dauerhafte Testdatenabhängigkeit

### Requirement: DG-02 Fachliche Akzeptanzkriterien sind knapp und ausführbar
Fachliche Akzeptanzkriterien SHALL knapp in Gherkin formuliert und mit Cucumber ausführbar implementiert werden, sobald die zugehörigen Funktionen entwickelt werden. M1 SHALL mindestens einen Cucumber-Akzeptanztest über UI, REST-API und PostgreSQL enthalten.

#### Scenario: Funktion wird implementiert
- **GIVEN** für die Funktion liegt ein Gherkin-Akzeptanzkriterium vor
- **WHEN** die Funktion entwickelt wird
- **THEN** wird das Kriterium als Cucumber-Akzeptanztest ausführbar gemacht

#### Scenario: M1-Listenslice wird durchgängig getestet
- **GIVEN** der M1-Listenslice ist implementiert
- **WHEN** der Cucumber-Akzeptanztest ausgeführt wird
- **THEN** fügt er über die UI einen Eintrag hinzu und prüft das Ergebnis über API und PostgreSQL

### Requirement: DG-03 Tests verwenden keine Produktionsressourcen
Automatisierte Tests SHALL ausschließlich eigens isolierte Testdaten und Testidentitäten verwenden und SHALL niemals Produktionsdatenbanken oder Produktionskonten verwenden.

#### Scenario: Automatisierter Test läuft
- **GIVEN** ein Test benötigt Datenbank- oder Identitätszugriff
- **WHEN** der Test ausgeführt wird
- **THEN** greift er nur auf isolierte Testressourcen mit synthetischen Daten zu
