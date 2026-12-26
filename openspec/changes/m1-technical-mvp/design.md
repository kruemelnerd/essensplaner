# Design

## Context

M0 hat Stack und Containerstrategie festgelegt. Das Trello-Ticket „Technischen MVP erstellen“ konkretisiert den Umfang und bindet die Security-Findings [#16](https://trello.com/c/zYA3rBrT) und [#17](https://trello.com/c/7SMFpSXN) als blockierende Abnahmekriterien ein.

## Goals / Non-Goals

**Goals**
- Einen einzigen vertikalen Slice Haushalt → Liste → Listeneinträge durch UI, REST und PostgreSQL spezifizieren.
- Anonyme lokale Entwicklung durch eine überprüfbare Netzgrenze absichern.
- Die kleine CI mit minimalen Berechtigungen und sicherer PR-Vertrauensgrenze definieren.

**Non-Goals**
- Google OIDC, Benutzerverwaltung, Rollen, Autorisierungslogik oder produktive Bereitstellung.
- Beliebige Listen, Löschen/Bearbeiten von Einträgen, Sync, Offlinebetrieb, Rezepte oder finales Design.
- Zusätzliche CI-Stufen, Scans, SBOM, Publishing oder Deployment.

## Decisions

### Minimaler Slice und API

- Fester synthetischer Testhaushalt, eine Beispielliste und wenige Beispiel-Einträge; IDs sind stabile UUIDs. Eintragstatus ist explizit `OPEN` oder `DONE`.
- REST unter `/api/v1`: Haushalt/Liste/Einträge lesen, Eintrag anlegen und Status explizit setzen. Keine Toggle-Operation, Idempotenzplattform oder operationId-Pflicht für diesen lokalen Slice.
- Anlegen weist leeren oder nur aus Whitespace bestehenden Text serverseitig zurück und begrenzt die Länge auf 200 Zeichen. Unbekannte IDs liefern 404; ungültige Eingaben 400. Fehlerantworten sind stabil strukturiert, enthalten keinen Stacktrace und lassen sich in der UI verständlich darstellen.
- Die UI ist deutschsprachig und einfach mobil bedienbar; sie zeigt Lade-, Leer- und Fehlerzustände. Eine UI-Bibliothek und finales Design werden nicht vorgezogen.
- Flyway verwaltet das Schema. Ein gezielter Reset setzt ausschließlich den synthetischen M1-Dev-Datensatz zurück; der normale Anwendungsneustart erhält Daten. Testcontainers verwenden einen getrennten, verwerfbaren PostgreSQL-Lebenszyklus.

### Laufzeit und lokale Sicherheitsgrenze

- Compose startet UI, Backend und PostgreSQL; Entwicklungswerkzeuge und Laufzeitabhängigkeiten sind nicht lokal vorausgesetzt. REST bleibt Same-Origin; backendseitige Kommunikation und PostgreSQL bleiben im internen Compose-Netz.
- Nur der benötigte App-Einstiegsport wird explizit an IPv4-Loopback gebunden; IPv6 wird nur bei Bedarf explizit an `::1` gebunden. PostgreSQL erhält keinen Host-Port. Host-Netzwerk, Direct Routing und andere Umgehungen der Isolation sind ausgeschlossen.
- Unterstützte Docker Engine mit korrigiertem Loopback-Portverhalten (mindestens 28.0.0) ist Voraussetzung. Bei abweichendem Netzwerkmodus muss die tatsächliche Isolation belegt werden. Keine großzügige CORS-Freigabe.
- Keine Anmeldung bedeutet ausschließlich lokale Entwicklungsnutzung mit synthetischen Daten. Nicht-Loopback- und externe Zugriffe müssen negativ geprüft werden; fehlende reale externe Prüfmöglichkeit bleibt ein offener Abnahmenachweis.

### Tests und CI

- Backend-Integrationstests prüfen PostgreSQL mit Testcontainers und synthetischen, isolierten Daten. Cucumber führt mindestens einen UI→REST→PostgreSQL-Akzeptanzfall aus. Frontend-Basistests decken die wesentlichen Komponenten ab.
- GitHub Actions führt ausschließlich Backend-Build (Maven Wrapper), Frontend-Build und Frontend-Tests aus. Backend-Integrationstests und Cucumber werden lokal ausgeführt und nachgewiesen.
- Workflow-Rechte sind explizit minimal (`contents: read`, soweit ausreichend). Externe Actions werden auf vollständige verifizierte Commit-SHAs gepinnt und mit Release-Version kommentiert. Unprivilegierte `pull_request`- und gegebenenfalls `push`-Trigger; kein `pull_request_target`, keine Secrets für PR-Code, Checkout-Credentials nicht persistieren, sofern unnötig. GitHub-hosted Runner, keine selbst gehosteten Runner für nicht vertrauenswürdigen Code.
- Sicherheitsprüfung der Workflow-Datei und erfolgreiche Ausführung der drei erlaubten Prüfungen sind Voraussetzungen für CI-Aktivierung. Repository-Einstellungen werden nicht durch diesen Change geändert.

### Versionsfestlegung

Vor der Implementierung sind konkrete stabile kompatible Versionen anhand offizieller Dokumentation mit Quelle und Prüfdatum festzuhalten; Versionen und Lockfiles werden fixiert. Abweichungen von der M0-Strategie benötigen eine Begründung.

## Risks / Trade-offs

- Loopback-Bindung allein genügt bei älteren Docker-Engines oder alternativen Netzwerkkonfigurationen nicht als Nachweis. → Engine-Version, Bindings und negative Netzwerkzugriffe prüfen; unbelegte Isolation blockiert Abnahme.
- Commit-SHA-Pins erhöhen die Pflegearbeit. → Version in Kommentaren sichtbar halten und Pins nur bei kontrollierten Updates ändern.
- Die M1-Testdaten sind nicht authentifiziert. → Ausschließlich synthetische Daten und lokale Nutzung; keine öffentliche Freigabe oder Produktivdaten.

## Open Questions

- Kein Produktentscheid offen. Verfügbarkeit eines externen LAN/VPN-Prüfclients kann die tatsächliche negative Netzwerkprüfung beeinflussen; falls nicht verfügbar, muss der Ersatznachweis und die ausstehende manuelle Prüfung dokumentiert werden.
