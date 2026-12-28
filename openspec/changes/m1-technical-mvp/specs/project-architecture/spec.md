## ADDED Requirements

### Requirement: PA-09 M1-Listenslice hat einen minimalen, stabilen Vertrag
M1 SHALL einen festen synthetischen Testhaushalt, eine Beispielliste und wenige Einträge mit stabilen UUIDs bereitstellen. Einträge SHALL Text und `OPEN`/`DONE`-Status besitzen. Die Same-Origin-REST-API SHALL dem minimalen Vertrag `openapi.yaml` entsprechen und keine Toggle- oder Sync-Funktion vorziehen. `operationId`s sind Vertragskennungen, keine Idempotenzanforderung.

#### Scenario: Beispielliste und Einträge werden gelesen
- **GIVEN** der synthetische M1-Testdatensatz ist initialisiert
- **WHEN** die UI Haushalt, Liste und Einträge über die REST-API abruft
- **THEN** zeigt sie die festgelegte Beispielliste und deren Einträge mit stabilen IDs und Status an

#### Scenario: Eintrag wird angelegt und Status explizit gesetzt
- **GIVEN** ein gültiger Listeneintragstext
- **WHEN** der Client einen Eintrag anlegt und anschließend `DONE` beziehungsweise `OPEN` setzt
- **THEN** speichert PostgreSQL den Text und den jeweils angeforderten Status

#### Scenario: Eintrag wird über die UI abgehakt und wieder geöffnet
- **GIVEN** ein Eintrag mit Status `OPEN` ist in der UI sichtbar
- **WHEN** der Nutzer ihn abhakt und anschließend wieder öffnet
- **THEN** sendet die UI jeweils den expliziten Status `DONE` beziehungsweise `OPEN` und zeigt den gespeicherten Zustand an

#### Scenario: Ungültiger Text oder unbekannte ID
- **GIVEN** eine Anfrage enthält leeren/Whitespace-Text, Text über 200 Zeichen oder eine unbekannte Ressourcen-ID
- **WHEN** der Server sie verarbeitet
- **THEN** weist er ungültigen Text mit 400 und unbekannte IDs mit 404 in einem stabilen Fehlerformat ohne Stacktrace zurück

#### Scenario: Fehlerantwort entspricht dem API-Vertrag
- **GIVEN** der Client sendet ungültigen Text oder eine unbekannte ID
- **WHEN** der Server den Request ablehnt
- **THEN** entsprechen HTTP-Status und JSON-Fehlerobjekt dem OpenAPI-Vertrag und enthalten keinen Stacktrace

### Requirement: PA-10 M1-Laufzeit und Daten bleiben lokal und zurücksetzbar
M1 SHALL vollständig über Docker Compose startbar sein und ausschließlich synthetische Daten verwenden. Die Laufzeit SHALL intern bleiben, mit Datenpersistenz über normale Neustarts. Der gezielte Dev-Reset SHALL ausschließlich als dokumentierter einmaliger lokaler Verwaltungsbefehl (kein HTTP-Endpunkt) implementiert sein; er SHALL bei Prod- oder nicht eindeutig erkannter Umgebung fehlschlagen und den definierten synthetischen Seed mit denselben stabilen IDs herstellen.

#### Scenario: Lokaler Start und Neustart
- **GIVEN** eine Entwicklungsmaschine mit Docker und Compose, aber ohne lokale Maven-, Node- oder PostgreSQL-Installation
- **WHEN** sie den dokumentierten Compose-Start ausführt und die Anwendung neu startet
- **THEN** ist die Anwendung lokal erreichbar und zuvor gespeicherte IDs, Einträge und Status bleiben erhalten

#### Scenario: Lokaler Dev-Reset stellt den Seed wieder her
- **GIVEN** die explizit als Dev konfigurierte Datenbank enthält veränderte oder hinzugefügte synthetische M1-Einträge
- **WHEN** der dokumentierte Verwaltungsbefehl ausgeführt wird
- **THEN** enthält sie wieder genau den definierten M1-Seed mit denselben UUIDs und es wurde kein HTTP-Reset-Endpunkt verwendet

#### Scenario: Reset verweigert nicht eindeutig lokale Umgebung
- **GIVEN** die Umgebung ist als Prod konfiguriert oder nicht eindeutig als Dev erkennbar
- **WHEN** der Reset-Verwaltungsbefehl gestartet wird
- **THEN** bricht er vor jeder Datenänderung mit Fehler ab

### Requirement: PA-11 Nicht authentifizierter M1-Dienst ist nachweislich Loopback-isoliert
Die nicht authentifizierte M1-Anwendung SHALL auf Loopback begrenzt und gegen fremde Browserzugriffe einschließlich DNS-Rebinding serverseitig geschützt sein. Isolation und Schutz SHALL technisch geprüft werden; nicht ausführbare externe Prüfungen SHALL offen bleiben.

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

#### Scenario: Fremde Origin und DNS-Rebinding werden serverseitig abgewiesen
- **GIVEN** die App ist lokal erreichbar und ein Angreifer kontrolliert eine fremde Origin, die per DNS auf `127.0.0.1` oder `::1` zeigt
- **WHEN** der Browser eine schreibende Anfrage mit fremdem oder fehlendem `Origin`, fremdem `Host` oder gefälschtem Forwarded-Host sendet
- **THEN** weist das Backend die Anfrage vor jeder fachlichen Änderung ab und der Datenbankzustand bleibt unverändert

#### Scenario: Nur erlaubte lokale Browserrequests erreichen Fachhandler
- **GIVEN** ein Browserrequest verwendet die exakt konfigurierte lokale Origin und einen erlaubten lokalen Host
- **WHEN** ein valider JSON-Request die API erreicht
- **THEN** kann er fachlich verarbeitet werden; nicht konfigurierte Hosts oder Origins werden auch dann abgewiesen, wenn sie auf Loopback auflösen

### Requirement: PA-12 M1-CI bleibt minimal und least-privilege
Die M1-GitHub-Actions-CI SHALL nur Backend-Build (ohne Backend-Testausführung), Frontend-Build und Frontend-Tests ausführen. Backend-Basis-, Integrations- und Cucumber-Tests SHALL lokal laufen und getrennt nachgewiesen werden. Workflow-Rechte, Trigger und Action-Pins SHALL nicht vertrauenswürdige PRs least-privilege behandeln.

#### Scenario: Nicht vertrauenswürdiger Pull Request wird geprüft
- **GIVEN** ein externer Pull Request löst M1-CI aus
- **WHEN** der Workflow Backend-Build, Frontend-Build und Frontend-Tests ausführt
- **THEN** hat er keine unnötigen Schreibrechte, keine Secrets, keine beweglichen Action-Tags und führt keinen privilegierten Workflow mit PR-Code aus

#### Scenario: Workflow verwendet nur erlaubte Trigger und Ausführungsmittel
- **GIVEN** Workflow-Dateien für M1-CI werden geprüft
- **WHEN** Trigger, Actions und Runner betrachtet werden
- **THEN** fehlen `pull_request_target`, unnötig persistierte Checkout-Credentials und selbst gehostete Runner für nicht vertrauenswürdigen PR-Code; Versionskommentare ordnen gepinnte SHAs den Releases zu

#### Scenario: PR-Eingaben werden nicht als Shell-Code ausgewertet
- **GIVEN** ein nicht vertrauenswürdiger PR enthält manipulierte Branch-, Titel- oder Dateiinhalte
- **WHEN** CI diese Inhalte verarbeitet
- **THEN** werden sie nicht ungequotet in Shell-Skripte interpoliert und der Job bleibt ohne unnötige Berechtigungen

#### Scenario: CI-Prüfungen bleiben auf den vereinbarten Umfang begrenzt
- **GIVEN** M1-CI wird auf einem zulässigen Trigger ausgeführt
- **WHEN** der Workflow abgeschlossen ist
- **THEN** wurden genau Backend-Build ohne Backend-Tests, Frontend-Build und Frontend-Tests ausgeführt und kein Deployment ausgelöst

### Requirement: PA-13 M1-Versionen sind belegt und fixiert
Das Versionsset aus `design.md` SHALL vor Implementierungsbeginn anhand offizieller Quellen und Kompatibilität verifiziert werden. Wrapper, Abhängigkeiten, Lockfile und Container-Images SHALL konkret fixiert und ihre Artefaktprüfsummen dokumentiert sein. `latest`, Snapshots und unfixierte Ranges sind unzulässig; Abweichungen SHALL begründet werden.

#### Scenario: M1-Versionen werden reproduzierbar gebaut
- **GIVEN** die M1-Abhängigkeiten sind festgelegt
- **WHEN** ein frischer Build ausgeführt wird
- **THEN** verwendet er belegte, festgeschriebene Versionen, die mit Java 25 LTS und dem festgelegten Stack kompatibel sind

#### Scenario: Versionsartefakte sind vor Implementierung verifiziert
- **GIVEN** M1-Implementierung soll beginnen
- **WHEN** der Versionsnachweis geprüft wird
- **THEN** sind offizielle Quellen, Prüfdatum, Kompatibilität, Wrapper-/Image-Prüfsummen und konkrete Lock-/Digest-Referenzen dokumentiert; fehlende Werte blockieren den Implementierungsstart

### Requirement: PA-14 M1-Akzeptanzzustände sind beobachtbar
Die Oberfläche SHALL Lade-, Leer- und Fehlerzustände erkennbar darstellen. Akzeptanztests SHALL die Zustände und den Kernablauf auslesen, hinzufügen, abhaken und wieder öffnen prüfen, ohne spätere Listenfunktionen zu spezifizieren.

#### Scenario: Lade-, Leer- und Fehlerzustand sind sichtbar
- **GIVEN** die UI lädt Daten, erhält eine leere Eintragsliste oder die API schlägt fehl
- **WHEN** der jeweilige Zustand angezeigt wird
- **THEN** sieht der Nutzer einen unterscheidbaren Lade-, Leer- beziehungsweise verständlichen Fehlerzustand und kann nach einem Fehler erneut laden
