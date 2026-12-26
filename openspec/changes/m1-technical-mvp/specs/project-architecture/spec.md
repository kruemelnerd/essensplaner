## ADDED Requirements

### Requirement: PA-09 M1-Listenslice hat einen minimalen, stabilen Vertrag
M1 SHALL einen festen synthetischen Testhaushalt, eine Beispielliste und wenige Beispiel-Einträge mit stabilen UUIDs bereitstellen. Einträge SHALL Text und den expliziten Status `OPEN` oder `DONE` besitzen. Die Same-Origin-REST-API unter `/api/v1` SHALL Haushalt, Liste und Einträge lesen, Einträge anlegen und deren Status explizit setzen. Sie SHALL keine Toggle-Operation oder nicht beauftragte Listen-/Synchronisationsfunktion vorziehen.

#### Scenario: Beispielliste und Einträge werden gelesen
- **GIVEN** der synthetische M1-Testdatensatz ist initialisiert
- **WHEN** die UI Haushalt, Liste und Einträge über die REST-API abruft
- **THEN** zeigt sie die festgelegte Beispielliste und deren Einträge mit stabilen IDs und Status an

#### Scenario: Eintrag wird angelegt und Status explizit gesetzt
- **GIVEN** ein gültiger Listeneintragstext
- **WHEN** der Client einen Eintrag anlegt und anschließend `DONE` beziehungsweise `OPEN` setzt
- **THEN** speichert PostgreSQL den Text und den jeweils angeforderten Status

#### Scenario: Ungültiger Text oder unbekannte ID
- **GIVEN** eine Anfrage enthält leeren/Whitespace-Text, Text über 200 Zeichen oder eine unbekannte Ressourcen-ID
- **WHEN** der Server sie verarbeitet
- **THEN** weist er ungültigen Text mit 400 und unbekannte IDs mit 404 in einem stabilen Fehlerformat ohne Stacktrace zurück

### Requirement: PA-10 M1-Laufzeit und Daten bleiben lokal und zurücksetzbar
M1 SHALL vollständig über Docker Compose startbar sein und ausschließlich synthetische Daten verwenden. Die Laufzeit SHALL intern bleiben, mit gezieltem Dev-Reset und Datenpersistenz über normale Neustarts.

#### Scenario: Lokaler Start und Neustart
- **GIVEN** eine Entwicklungsmaschine mit Docker und Compose, aber ohne lokale Maven-, Node- oder PostgreSQL-Installation
- **WHEN** sie den dokumentierten Compose-Start ausführt und die Anwendung neu startet
- **THEN** ist die Anwendung lokal erreichbar und zuvor gespeicherte IDs, Einträge und Status bleiben erhalten

#### Scenario: Reset betrifft nur den synthetischen M1-Datensatz
- **GIVEN** der Dev-Datensatz enthält vom Benutzer hinzugefügte Testeinträge
- **WHEN** der dokumentierte gezielte Reset ausgeführt wird
- **THEN** wird nur der synthetische M1-Datensatz zurückgesetzt und es existiert kein Zugriff auf produktive Daten

### Requirement: PA-11 Nicht authentifizierter M1-Dienst ist nachweislich Loopback-isoliert
Die nicht authentifizierte M1-Anwendung SHALL ausschließlich an Loopback erreichbar sein. Die Isolation SHALL technisch nachgewiesen werden; offene externe Prüfungen SHALL als nicht abgenommen dokumentiert bleiben.

#### Scenario: Lokaler Zugriff funktioniert, externe Schnittstellen bleiben gesperrt
- **GIVEN** M1 läuft ohne Authentifizierung mit synthetischen Daten
- **WHEN** lokale und negative Netzwerkprüfungen für Loopback, Nicht-Loopback-IPv4/IPv6 und einen getrennten Client durchgeführt werden
- **THEN** ist der App-Einstieg nur lokal erreichbar, PostgreSQL nicht über Host-Ports erreichbar und keine nicht ausgeführte Prüfung als bestanden ausgewiesen

#### Scenario: Compose-Netzwerk kann die Isolation nicht umgehen
- **GIVEN** die Compose-Konfiguration wird geprüft
- **WHEN** Ports und Netzwerkrouting betrachtet werden
- **THEN** ist nur der benötigte App-Port explizit an `127.0.0.1` gebunden (IPv6 optional explizit an `::1`), PostgreSQL bleibt intern und Host-Netzwerk, Direct Routing sowie großzügiges CORS fehlen

#### Scenario: Docker-Engine erfüllt die Loopback-Voraussetzung
- **GIVEN** M1 wird gestartet
- **WHEN** Docker Engine und Netzwerkmodus geprüft werden
- **THEN** wird eine unterstützte Engine ab Version 28.0.0 mit isolierender Konfiguration verwendet oder die tatsächliche Isolation der abweichenden Plattform nachgewiesen

### Requirement: PA-12 M1-CI bleibt minimal und least-privilege
Die M1-GitHub-Actions-CI SHALL auf Backend-Build, Frontend-Build und Frontend-Tests beschränkt sein. Workflow-Rechte und Trigger SHALL nicht vertrauenswürdigen PR-Code least-privilege ausführen; Actions SHALL auf verifizierte vollständige Commit-SHAs gepinnt sein.

#### Scenario: Nicht vertrauenswürdiger Pull Request wird geprüft
- **GIVEN** ein externer Pull Request löst M1-CI aus
- **WHEN** der Workflow Backend-Build, Frontend-Build und Frontend-Tests ausführt
- **THEN** hat er keine unnötigen Schreibrechte, keine Secrets, keine beweglichen Action-Tags und führt keinen privilegierten Workflow mit PR-Code aus

#### Scenario: Workflow verwendet nur erlaubte Trigger und Ausführungsmittel
- **GIVEN** Workflow-Dateien für M1-CI werden geprüft
- **WHEN** Trigger, Actions und Runner betrachtet werden
- **THEN** fehlen `pull_request_target`, unnötig persistierte Checkout-Credentials und selbst gehostete Runner für nicht vertrauenswürdigen PR-Code; Versionskommentare ordnen gepinnte SHAs den Releases zu

#### Scenario: CI-Prüfungen bleiben auf den vereinbarten Umfang begrenzt
- **GIVEN** M1-CI wird auf einem zulässigen Trigger ausgeführt
- **WHEN** der Workflow abgeschlossen ist
- **THEN** wurden genau Backend-Build, Frontend-Build und Frontend-Tests ausgeführt und kein Deployment ausgelöst

### Requirement: PA-13 M1-Versionen sind belegt und fixiert
Vor der M1-Implementierung SHALL konkrete stabile kompatible Versionen mit offizieller Quelle und Prüfdatum dokumentiert werden. Versionen und Lockfiles SHALL festgeschrieben sein; `latest`, Snapshots und unfixierte Abhängigkeiten SHALL nicht verwendet werden. Abweichungen von der M0-Architektur SHALL begründet sein.

#### Scenario: M1-Versionen werden reproduzierbar gebaut
- **GIVEN** die M1-Abhängigkeiten sind festgelegt
- **WHEN** ein frischer Build ausgeführt wird
- **THEN** verwendet er belegte, festgeschriebene Versionen, die mit Java 25 LTS und dem festgelegten Stack kompatibel sind
