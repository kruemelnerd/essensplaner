## ADDED Requirements

### Requirement: DG-04 M1-Akzeptanztest deckt UI bis PostgreSQL ab
M1 SHALL kurze Gherkin-Szenarien als ausführbare Cucumber-Akzeptanztests bereitstellen. Mindestens ein Szenario SHALL über die UI einen Listeneintrag anlegen und das Ergebnis sowohl über die REST-API als auch in PostgreSQL prüfen. Der Test SHALL synthetische Daten und isolierte Testressourcen verwenden.

#### Scenario: Vertikaler Listenslice wird geprüft
- **GIVEN** der M1-Listenslice läuft gegen eine isolierte Testdatenbank
- **WHEN** der Cucumber-Test über die UI einen Eintrag anlegt
- **THEN** bestätigt die REST-API den Eintrag und PostgreSQL enthält Text und Status mit stabiler ID

### Requirement: DG-05 Dev-Daten und automatisierte Testdaten sind getrennt
Die persistente PostgreSQL-Dev-Datenbank SHALL von Testcontainers-Datenbanken getrennt sein. Integrationstests SHALL eine echte isolierte PostgreSQL mit synthetischen, verwerfbaren Daten verwenden und SHALL weder Produktionsressourcen noch den persistenten Dev-Datenbestand verwenden. Tests SHALL nicht von dauerhaftem Daten- oder Image-Cache abhängen.

#### Scenario: Integrationstest wird wiederholt ausgeführt
- **GIVEN** ein Backend-Integrationstest benötigt PostgreSQL
- **WHEN** er ausgeführt und beendet wird
- **THEN** verwendet er eine eigene verwerfbare Datenbank und ändert weder Dev- noch Produktionsdaten

### Requirement: DG-06 M1-Prüfungen sind nachvollziehbar und CI bleibt begrenzt
M1 SHALL Backend-/Frontend-Basistests, PostgreSQL-Integrationstests mit Testcontainers und ausführbare Cucumber-Akzeptanztests umfassen. GitHub Actions SHALL nur Backend-Build, Frontend-Build und Frontend-Tests ausführen; Backend-Integrationstests und Cucumber SHALL lokal nachgewiesen werden. Eine fehlende externe Netzwerkprüfmöglichkeit SHALL mit Ersatznachweis und noch offener manueller Prüfung dokumentiert werden und darf nicht als vollständige Security-Abnahme gelten.

#### Scenario: Lokale und CI-Prüfungen werden berichtet
- **GIVEN** M1-Abnahme wird vorbereitet
- **WHEN** Prüfungen und Sicherheitsnachweise berichtet werden
- **THEN** sind tatsächliche CI- und lokale Ergebnisse getrennt ausgewiesen, und fehlende externe Netzprüfungen bleiben offen
