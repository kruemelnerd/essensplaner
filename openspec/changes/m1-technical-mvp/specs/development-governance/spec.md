## ADDED Requirements

### Requirement: DG-04 M1-Akzeptanztest deckt UI bis PostgreSQL ab
M1 SHALL kurze Gherkin-Szenarien als ausführbare Cucumber-Akzeptanztests bereitstellen. Mindestens ein Szenario SHALL über die UI einen Listeneintrag anlegen und das Ergebnis sowohl über den Vertrag in `openapi.yaml` als auch in PostgreSQL prüfen. Tests SHALL synthetische Daten und isolierte Testressourcen verwenden. Weitere Szenarien SHALL UI-Statuswechsel (abhaken/wieder öffnen) und Lade-, Leer- sowie Fehlerzustände überprüfbar abdecken.

#### Scenario: Vertikaler Listenslice wird geprüft
- **GIVEN** der M1-Listenslice läuft gegen eine isolierte Testdatenbank
- **WHEN** der Cucumber-Test über die UI einen Eintrag anlegt
- **THEN** bestätigt die REST-API den Eintrag und PostgreSQL enthält Text und Status mit stabiler ID

#### Scenario: UI setzt Status explizit und zeigt Fehlerzustände
- **GIVEN** ein Eintrag wird in der UI angezeigt und die API kann zusätzlich leer oder fehlerhaft antworten
- **WHEN** der Test den Eintrag abhakt/wieder öffnet sowie Lade-, Leer- und Fehlerantworten herstellt
- **THEN** setzt die UI `DONE`/`OPEN` explizit, zeigt unterscheidbare Zustände und stellt beim Fehler eine erneute Ladeaktion bereit

### Requirement: DG-05 Dev-Daten und automatisierte Testdaten sind getrennt
Die persistente PostgreSQL-Dev-Datenbank SHALL von Testcontainers-Datenbanken getrennt sein. Integrationstests SHALL eine echte isolierte PostgreSQL mit synthetischen, verwerfbaren Daten verwenden und SHALL weder Produktionsressourcen noch den persistenten Dev-Datenbestand verwenden. Tests SHALL nicht von dauerhaftem Daten- oder Image-Cache abhängen.

#### Scenario: Integrationstest wird wiederholt ausgeführt
- **GIVEN** ein Backend-Integrationstest benötigt PostgreSQL
- **WHEN** er ausgeführt und beendet wird
- **THEN** verwendet er eine eigene verwerfbare Datenbank und ändert weder Dev- noch Produktionsdaten

### Requirement: DG-06 M1-Prüfungen sind nachvollziehbar und CI bleibt begrenzt
M1 SHALL Backend-/Frontend-Basistests, PostgreSQL-Integrationstests und Cucumber-Akzeptanztests umfassen. CI führt nur Backend-Build ohne Backendtests, Frontend-Build und Frontend-Tests aus. Backendtests laufen lokal. Tatsächliche Prüfergebnisse sind getrennt zu berichten; nicht ausführbare externe Prüfungen bleiben offen und gelten nicht als Security-Abnahme.

#### Scenario: Lokale und CI-Prüfungen werden berichtet
- **GIVEN** M1-Abnahme wird vorbereitet
- **WHEN** Prüfungen und Sicherheitsnachweise berichtet werden
- **THEN** sind tatsächliche CI- und lokale Ergebnisse getrennt ausgewiesen, CI enthält exakt die drei erlaubten Prüfungen, und fehlende externe Netzprüfungen bleiben offen

### Requirement: DG-07 Security-Findings #16 und #17 werden unabhängig abgenommen
M1 SHALL die Security-Findings #16 und #17 vor der jeweils betroffenen Nutzungs- beziehungsweise CI-Freigabe durch eine vom Implementierenden unabhängige Prüfung abnehmen. Die Abnahme SHALL konkrete Konfigurations-/Testergebnisse referenzieren und in den jeweiligen Security-Tickets dokumentiert werden. Nicht ausgeführte Nachweise SHALL offen bleiben; bloße Spezifikation oder Ersatznachweis gilt nicht als technische Abnahme.

#### Scenario: Finding #16 besteht lokale und externe Prüfung
- **GIVEN** die Anwendung ist implementiert und läuft mit synthetischen Daten
- **WHEN** ein unabhängiger Prüfer Portbindungen, Docker-Engine/Netzwerkmodus, lokale Erreichbarkeit, IPv4/IPv6, fremde Origin/DNS-Rebinding und Zugriff von einem getrennten Client prüft
- **THEN** funktioniert nur der erlaubte lokale Zugriff, externe Zugriffe scheitern, PostgreSQL ist nicht am Host veröffentlicht und der Nachweis wird im Ticket #16 verlinkt

#### Scenario: Externer Nachweis kann nicht durchgeführt werden
- **GIVEN** kein getrennter LAN-/VPN-Prüfclient ist verfügbar
- **WHEN** die Security-Abnahme berichtet wird
- **THEN** werden bestandene lokale Prüfungen getrennt dokumentiert und externe Prüfung plus Abnahme bleiben ausdrücklich offen

#### Scenario: Finding #17 wird unabhängig vor CI-Aktivierung geprüft
- **GIVEN** der Workflow ist implementiert und ein nicht vertrauenswürdiger PR kann ihn auslösen
- **WHEN** ein unabhängiger Prüfer Rechte, Trigger, PR-Eingaben, Secrets, persistierte Checkout-Credentials, vollständige verifizierte SHA-Pins und den CI-Lauf prüft
- **THEN** sind nur die drei erlaubten Prüfungen erfolgreich, keine Shell-Injection-/Trust-Boundary-Lücke ist vorhanden und der Nachweis ist im Ticket #17 dokumentiert
