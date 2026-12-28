## ADDED Requirements

### Requirement: DG-04 M1-Akzeptanztest deckt UI bis PostgreSQL ab
M1 SHALL kurze fachliche Gherkin-Szenarien als ausführbare Cucumber-Akzeptanztests bereitstellen. Mindestens ein Szenario SHALL über die UI einen Listeneintrag anlegen und das Ergebnis sowohl über den Vertrag in `openspec/contracts/openapi.yaml` als auch in PostgreSQL prüfen. Tests SHALL synthetische Daten und isolierte Testressourcen verwenden. Weitere Szenarien SHALL UI-Statuswechsel (abhaken/wieder öffnen) und Lade-, Leer- sowie Fehlerzustände überprüfbar abdecken.

#### Scenario: Vertikaler Listenslice wird geprüft
- **GIVEN** der M1-Listenslice läuft gegen eine isolierte Testdatenbank
- **WHEN** der Cucumber-Test über die UI einen Eintrag anlegt
- **THEN** bestätigt die REST-API den Eintrag und PostgreSQL enthält Text und Status mit stabiler ID

#### Scenario: UI setzt Status explizit
- **GIVEN** ein offener Eintrag wird in der UI angezeigt
- **WHEN** der Test ihn abhakt und wieder öffnet
- **THEN** setzt die UI `DONE` und anschließend `OPEN` und zeigt den gespeicherten Zustand

#### Scenario: UI zeigt den Ladezustand
- **GIVEN** eine API-Antwort steht noch aus
- **WHEN** die UI die Liste lädt
- **THEN** zeigt sie den Ladezustand

#### Scenario: UI zeigt den Leerzustand
- **GIVEN** die API liefert eine leere Eintragsliste
- **WHEN** die UI die Antwort anzeigt
- **THEN** zeigt sie den Leerzustand

#### Scenario: UI zeigt einen Fehler und erlaubt erneutes Laden
- **GIVEN** der Listenabruf schlägt fehl
- **WHEN** die UI den Fehler anzeigt
- **THEN** zeigt sie eine verständliche Meldung und eine erneute Ladeaktion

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
M1 SHALL #16 und #17 unabhängig abnehmen und die konkreten Nachweise im jeweiligen Security-Ticket dokumentieren. #16 blockiert die reguläre Nutzung, nicht den isolierten Teststart. #17 SHALL vor Aktivierung des regulären PR-Triggers gemäß gestuftem Szenario geprüft werden. Nicht ausgeführte Nachweise SHALL offen bleiben; Ersatznachweise gelten nicht als technische Abnahme.

#### Scenario: Finding #16 besteht lokale und externe Prüfung
- **GIVEN** die Anwendung ist implementiert und läuft mit synthetischen Daten
- **WHEN** ein unabhängiger Prüfer Portbindungen, Docker-Engine/Netzwerkmodus, lokale Erreichbarkeit, IPv4/IPv6, fremde Origin/DNS-Rebinding und Zugriff von einem getrennten Client prüft
- **THEN** funktioniert nur der erlaubte lokale Zugriff, externe Zugriffe scheitern, PostgreSQL ist nicht am Host veröffentlicht und der Nachweis wird im Ticket #16 verlinkt

#### Scenario: Externer Nachweis kann nicht durchgeführt werden
- **GIVEN** kein getrennter LAN-/VPN-Prüfclient ist verfügbar
- **WHEN** die Security-Abnahme berichtet wird
- **THEN** werden bestandene lokale Prüfungen getrennt dokumentiert und externe Prüfung plus Abnahme bleiben ausdrücklich offen

#### Scenario: Finding #17 wird gestuft unabhängig geprüft
- **GIVEN** der Workflow ist implementiert und der reguläre PR-Trigger noch nicht aktiviert
- **WHEN** ein unabhängiger Prüfer Rechte, Trigger, PR-Eingaben, Secrets, Checkout-Credentials und verifizierte SHA-Pins prüft und ein Probelauf nur mit vertrauenswürdigem Code ohne Secrets erfolgt
- **THEN** werden erst nach erfolgreichem Review, Lauf der drei erlaubten Prüfungen und unabhängiger Prüfung des finalen Trigger-Diffs reguläre PR-Trigger aktiviert und die Nachweise in Ticket #17 dokumentiert

### Requirement: DG-08 Implementierung wird unabhängig geprüft
Vor M1-Abnahme SHALL eine vom Implementierenden unabhängige Person die Umsetzung gegen freigegebene Spezifikation, Vertrag, Tests und Sicherheitsgrenzen prüfen. Findings und tatsächliche Prüfergebnisse SHALL dokumentiert werden.

#### Scenario: Unabhängiger Implementierungsreview
- **GIVEN** die Implementierung und ihre lokalen Prüfungen liegen vor
- **WHEN** eine unabhängige Person Code, Vertrag, Testergebnisse und Sicherheitsgrenzen prüft
- **THEN** sind Ergebnis und offene Findings im Implementierungs-PR dokumentiert und offene blockierende Findings verhindern die Abnahme
