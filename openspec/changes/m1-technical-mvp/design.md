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
- Der verbindliche Vertrag liegt in `openapi.yaml` (OpenAPI 3.1.0): Haushalt, feste Liste und Einträge lesen, Eintrag anlegen und Status explizit setzen. Die benannten `operationId`s sind Vertragskennungen, keine Idempotenzanforderung. Schreibrequests sind JSON; kein Toggle, keine Outbox und keine zusätzliche Idempotenzplattform.
- Die UI ist deutschsprachig und einfach mobil bedienbar; sie zeigt Lade-, Leer- und Fehlerzustände. Eine UI-Bibliothek und finales Design werden nicht vorgezogen.
- Flyway verwaltet das Schema. Ein gezielter Reset setzt ausschließlich den synthetischen M1-Dev-Datensatz zurück; der normale Anwendungsneustart erhält Daten. Testcontainers verwenden einen getrennten, verwerfbaren PostgreSQL-Lebenszyklus.

### Laufzeit und lokale Sicherheitsgrenze

- Compose startet UI, Backend und PostgreSQL; Entwicklungswerkzeuge und Laufzeitabhängigkeiten sind nicht lokal vorausgesetzt. REST bleibt Same-Origin; backendseitige Kommunikation und PostgreSQL bleiben im internen Compose-Netz.
- Nur der benötigte App-Einstiegsport wird explizit an IPv4-Loopback gebunden; IPv6 wird nur bei Bedarf explizit an `::1` gebunden. PostgreSQL erhält keinen Host-Port. Host-Netzwerk, Direct Routing und andere Umgehungen der Isolation sind ausgeschlossen.
- Zusätzlich prüft das Backend bei jeder Anfrage `Host` gegen eine exakte, konfigurierte lokale Allowlist (kein Wildcard/Suffix-Match, keine ungeprüften `Forwarded`-/`X-Forwarded-Host`-Werte) und akzeptiert bei Schreibrequests nur eine exakt erlaubte lokale `Origin` sowie JSON. Nicht erlaubte oder fehlende Werte werden vor dem fachlichen Handler abgewiesen. Damit kann eine fremde Domain, die per DNS-Rebinding auf Loopback zeigt, weder den lokalen Hostnamen durchreichen noch eine Browsermutation auslösen. Keine Authentifizierung oder CORS-Freigabe wird dadurch vorgezogen.
- Der Dev-Reset ist kein HTTP-Endpunkt. Ein dokumentierter einmaliger Verwaltungsbefehl wird im Backend-Container gegen die explizite Dev-Konfiguration ausgeführt, bricht bei Prod-/unbekannter Umgebung ab und setzt nur den synthetischen M1-Datensatz auf die definierten Seed-IDs zurück.
- Unterstützte Docker Engine mit korrigiertem Loopback-Portverhalten (mindestens 28.0.0) ist Voraussetzung. Bei abweichendem Netzwerkmodus muss die tatsächliche Isolation belegt werden. Keine großzügige CORS-Freigabe.
- Keine Anmeldung bedeutet ausschließlich lokale Entwicklungsnutzung mit synthetischen Daten. Nicht-Loopback- und externe Zugriffe müssen negativ geprüft werden; fehlende reale externe Prüfmöglichkeit bleibt ein offener Abnahmenachweis.

### Tests und CI

- Backend-Integrationstests prüfen PostgreSQL mit Testcontainers und synthetischen, isolierten Daten. Cucumber führt mindestens einen UI→REST→PostgreSQL-Akzeptanzfall aus. Frontend-Basistests decken die wesentlichen Komponenten ab.
- GitHub Actions führt ausschließlich Backend-Build (Maven Wrapper, ohne Backend-Testausführung), Frontend-Build und Frontend-Tests aus. Backend-Basis-, Integrationstests und Cucumber werden lokal ausgeführt und getrennt nachgewiesen.
- Workflow-Rechte sind explizit minimal (`contents: read`, soweit ausreichend). Externe Actions werden auf vollständige verifizierte Commit-SHAs gepinnt und mit Release-Version kommentiert. Unprivilegierte `pull_request`- und gegebenenfalls `push`-Trigger; kein `pull_request_target`, keine Secrets für PR-Code, Checkout-Credentials nicht persistieren, sofern unnötig. GitHub-hosted Runner, keine selbst gehosteten Runner für nicht vertrauenswürdigen Code.
- Eine vom Implementierenden unabhängige Sicherheitsprüfung der Workflow-Datei und erfolgreiche Ausführung der drei erlaubten Prüfungen sind Voraussetzungen für CI-Aktivierung. Repository-Einstellungen werden nicht durch diesen Change geändert.

### Verbindliches Versionsset (geprüft 2026-12-28)

| Komponente | Festgelegte Version | Offizielle Quelle / Kompatibilität |
|---|---:|---|
| Java LTS | 25.0.5.1 | [Oracle JDK 25 Release Notes](https://www.oracle.com/java/technologies/javase/25all-relnotes.html); GA-Patchstand, Java 25 gemäß ADR-001 |
| Spring Boot | 4.2.1 | [Spring Boot Releases](https://github.com/spring-projects/spring-boot/releases); stabile GA, offizielle Systemanforderungen unterstützen Java 25 |
| Maven Wrapper Distribution | 3.10.3 | [Apache Maven Download](https://maven.apache.org/download.cgi); aktuelle stabile Version, Maven-Wrapper auf exakte Distribution fixieren |
| Node.js (Frontend-Container/CI) | 26.15.1 LTS | [Node.js Releases](https://nodejs.org/en/about/previous-releases); LTS, erfüllt Vites Node-Untergrenze |
| Vue | 3.5.48 | [Vue Releases](https://vuejs.org/about/releases.html); aktuelle stabile Vue-3-Version |
| TypeScript | 7.1.2 | [TypeScript Releases](https://github.com/microsoft/TypeScript/releases); aktuelle stabile Version, kein RC/Beta |
| Vite | 8.4.6 | [Vite Releases](https://github.com/vitejs/vite/releases); aktuelle stabile Version; Node.js ≥20.19 oder ≥22.12, damit Node 26 kompatibel |
| `@vitejs/plugin-vue` | 6.1.2 | [Plugin Releases](https://github.com/vitejs/vite-plugin-vue/releases); aktuelle stabile Vue-SFC-Integration für Vite 8 |
| PostgreSQL | 19.0 | [PostgreSQL Versioning Policy](https://www.postgresql.org/support/versioning/); neue unterstützte Major-Version, stabile GA |

Vor dem ersten Implementierungscommit werden die genannten Quellen und Kompatibilitätsangaben nochmals gegen die tatsächlich verwendeten offiziellen Artefakte geprüft; verifizierte SHA-256-Werte von Wrapper- und Container-Artefakten werden bei deren Festlegung erfasst. Maven Wrapper, Maven-Abhängigkeiten, `package-lock.json` und Container-Image-Referenzen werden auf konkrete Versionen/Digests fixiert; keine `latest`, Snapshots oder ungesperrten Ranges. npm wird über den fixierten Node-Container bereitgestellt, kein zusätzliches Toolchain-Framework. Abweichungen erfordern eine dokumentierte Kompatibilitäts- oder Betriebsbegründung und dürfen Java 25 nicht ersetzen.

## Risks / Trade-offs

- Loopback-Bindung allein genügt bei älteren Docker-Engines oder alternativen Netzwerkkonfigurationen nicht als Nachweis. → Engine-Version, Bindings und negative Netzwerkzugriffe prüfen; unbelegte Isolation blockiert Abnahme.
- Loopback schützt nicht vor Browserzugriffen via DNS-Rebinding. → Exakte Host-/Origin-Allowlist serverseitig erzwingen und Angriffsfall testen.
- Commit-SHA-Pins erhöhen die Pflegearbeit. → Version in Kommentaren sichtbar halten und Pins nur bei kontrollierten Updates ändern.
- Die M1-Testdaten sind nicht authentifiziert. → Ausschließlich synthetische Daten und lokale Nutzung; keine öffentliche Freigabe oder Produktivdaten.

## Open Questions

- Kein Produktentscheid offen. Verfügbarkeit eines externen LAN/VPN-Prüfclients kann die tatsächliche negative Netzwerkprüfung beeinflussen; falls nicht verfügbar, muss der Ersatznachweis und die ausstehende manuelle Prüfung dokumentiert werden.
