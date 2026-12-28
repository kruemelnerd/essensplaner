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
- REST unter `/api/v1`: Die Haushaltsantwort enthält die stabile `listId` der festen Liste; darüber liest die UI Liste und Einträge, legt Einträge an und setzt Status explizit. Keine Toggle-Operation, Idempotenzplattform oder fachliche operationId-Pflicht.
- Anlegen lehnt U+0000 an jeder Stelle des Eingabetextes ab, entfernt Unicode-Zeichen der Eigenschaft `White_Space` an beiden Textenden und speichert das Ergebnis. Danach sind 1 bis 200 Unicode-Codepunkte zulässig; ungültige UUIDs, JSON und Eingaben liefern 400, unbekannte IDs 404. Fehler nutzen `application/problem+json` gemäß Vertrag, mit stabilem Code und ohne Stacktrace.
- Der verbindliche Vertrag liegt dauerhaft in `openspec/contracts/openapi.yaml` (OpenAPI 3.1.0), außerhalb des Change-Archivs; Hauptspec und spätere Änderungen referenzieren und pflegen ihn dort. Die OpenAPI-`operationId`s sind Vertragskennungen, keine Idempotenzanforderung. Schreibrequests sind JSON; kein Toggle, keine Outbox und keine zusätzliche Idempotenzplattform.
- Die UI ist deutschsprachig und einfach mobil bedienbar; sie zeigt Lade-, Leer- und Fehlerzustände. Eine UI-Bibliothek und finales Design werden nicht vorgezogen.
- Flyway verwaltet das Schema. Ein gezielter Reset setzt ausschließlich den synthetischen M1-Dev-Datensatz zurück; der normale Anwendungsneustart erhält Daten. Testcontainers verwenden einen getrennten, verwerfbaren PostgreSQL-Lebenszyklus.

### Laufzeit und lokale Sicherheitsgrenze

- Compose startet UI, Backend und PostgreSQL; Entwicklungswerkzeuge und Laufzeitabhängigkeiten sind nicht lokal vorausgesetzt. REST bleibt Same-Origin; backendseitige Kommunikation und PostgreSQL bleiben im internen Compose-Netz.
- Nur der benötigte App-Einstiegsport wird explizit an IPv4-Loopback gebunden; IPv6 wird nur bei Bedarf explizit an `::1` gebunden. PostgreSQL erhält keinen Host-Port. Host-Netzwerk, Direct Routing und andere Umgehungen der Isolation sind ausgeschlossen.
- Der tatsächliche HTTP-Einstieg prüft den vom Browser empfangenen `Host` bei **allen** Anfragen, auch GET, gegen eine exakte lokale Allowlist einschließlich Port; fehlende oder fremde Hosts werden vor Weiterleitung abgewiesen. Ein Proxy darf den ursprünglichen Host nicht vor dieser Prüfung umschreiben; ungeprüfte `Forwarded`-/`X-Forwarded-Host`-Werte gelten nicht als Host. Zusätzlich werden Schreibrequests nur mit exakt erlaubter lokaler `Origin` und JSON vor dem Fachhandler angenommen. Keine Authentifizierung oder CORS-Freigabe wird vorgezogen.
- Der Dev-Reset ist kein HTTP-Endpunkt. Der dokumentierte einmalige Befehl nutzt ausschließlich den lokalen Docker-Kontext und den von diesem Compose-Projekt gestarteten isolierten Dev-PostgreSQL-Container mit dediziertem Dev-Volume; er verbindet sich darin über den lokalen PostgreSQL-Socket. Eine konfigurierte abweichende Datenbank-URL führt zum Abbruch, nicht zu einer alternativen Verbindung. Vor Schreibzugriff prüft er explizites Dev-Profil, Compose-Projekt/Dienst/Volume, die tatsächliche Socket-Verbindung, eine bei Dev-Initialisierung angelegte M1-Dev-Datenbankmarkierung und Haushalt-/Listen-Seed-IDs; bei Abweichung oder Unklarheit bricht er ab. Prüfungen der Datenbankmarkierung und Seed-IDs sowie die Änderung erfolgen in einer Transaktion. Reset verändert ausschließlich Einträge der markierten synthetischen M1-Liste und stellt deren Seed mit denselben IDs wieder her.
- Unterstützte Docker Engine mit korrigiertem Loopback-Portverhalten (mindestens 28.0.0) ist Voraussetzung. Bei abweichendem Netzwerkmodus muss die tatsächliche Isolation belegt werden. Keine großzügige CORS-Freigabe.
- Keine Anmeldung bedeutet ausschließlich lokale Entwicklungsnutzung mit synthetischen Daten. Nicht-Loopback- und externe Zugriffe müssen negativ geprüft werden; fehlende reale externe Prüfmöglichkeit bleibt ein offener Abnahmenachweis.

### Tests und CI

- Backend-Integrationstests prüfen PostgreSQL mit Testcontainers und synthetischen, isolierten Daten. Cucumber führt mindestens einen UI→REST→PostgreSQL-Akzeptanzfall aus. Frontend-Basistests decken die wesentlichen Komponenten ab.
- GitHub Actions führt ausschließlich Backend-Build (Maven Wrapper, ohne Backend-Testausführung), Frontend-Build und Frontend-Tests aus. Backend-Basis-, Integrationstests und Cucumber werden lokal ausgeführt und getrennt nachgewiesen.
- Workflow-Rechte sind explizit minimal (`contents: read`, soweit ausreichend). Externe Actions werden auf vollständige verifizierte Commit-SHAs gepinnt und mit Release-Version kommentiert. Unprivilegierte `pull_request`- und gegebenenfalls `push`-Trigger; kein `pull_request_target`, keine Secrets für PR-Code, Checkout-Credentials nicht persistieren, sofern unnötig. GitHub-hosted Runner, keine selbst gehosteten Runner für nicht vertrauenswürdigen Code.
- Zuerst wird der Workflow einschließlich des vorgesehenen regulären PR-Triggers von einer unabhängigen Person geprüft, ohne diesen Trigger bereits zu aktivieren. Danach erfolgt ein begrenzter Probelauf aus einem vertrauenswürdigen Branch ohne fremden PR-Code oder Secrets; erst nach erfolgreichem Lauf der drei erlaubten Prüfungen darf der bereits unabhängig geprüfte reguläre PR-Trigger aktiviert werden. Das finale Workflow-Diff wird vor Aktivierung unabhängig geprüft; Ergebnisse und Lauf werden in #17 dokumentiert. Repository-Einstellungen werden nicht durch diesen Change geändert.

### Verbindliches Versionsset (geprüft 2026-12-28)

| Komponente | Festgelegte Version | Offizielle Quelle / Kompatibilität |
|---|---:|---|
| Java LTS | 25.0.5.1 | [Oracle JDK 25.0.5.1 Release Notes](https://www.oracle.com/java/technologies/javase/25-0-5-1-relnotes.html); GA-Patchstand, Java 25 gemäß ADR-001 |
| Spring Boot | 4.2.1 | [Spring Boot Releases](https://github.com/spring-projects/spring-boot/releases); stabile GA, offizielle Systemanforderungen unterstützen Java 25 |
| Maven Wrapper Distribution | 3.10.3 | [Apache Maven Download](https://maven.apache.org/download.cgi); aktuelle stabile Version, Maven-Wrapper auf exakte Distribution fixieren |
| Node.js (Frontend-Container/CI) | 26.15.1 LTS | [Node.js Releases](https://nodejs.org/en/about/previous-releases); LTS, erfüllt Vites Node-Untergrenze |
| Vue | 3.5.48 | [Vue Releases](https://vuejs.org/about/releases.html); aktuelle stabile Vue-3-Version |
| TypeScript | 7.1.2 | [TypeScript Releases](https://github.com/microsoft/TypeScript/releases); aktuelle stabile Version, kein RC/Beta |
| Vite | 8.4.6 | [Vite Releases](https://github.com/vitejs/vite/releases); aktuelle stabile Version; Node.js ≥20.19 oder ≥22.12, damit Node 26 kompatibel |
| `@vitejs/plugin-vue` | 6.1.2 | [Plugin Releases](https://github.com/vitejs/vite-plugin-vue/releases); aktuelle stabile Vue-SFC-Integration für Vite 8 |
| PostgreSQL | 19.0 | [PostgreSQL Versioning Policy](https://www.postgresql.org/support/versioning/); neue unterstützte Major-Version, stabile GA |

Zur Spezifikationsfreigabe dienen offizielle Release- und Kompatibilitätsquellen als Planungsgrundlage; die praktische Kompatibilität der gesamten Toolchain wird nicht vor Implementierungsbeginn verlangt. Bei Projektinitialisierung beziehungsweise Implementierung werden tatsächliche Artefakte, unterstützte Kombinationen und verfügbare Images geprüft; Ergebnisse, Prüfdatum und begründete Abweichungen werden dokumentiert. Maven Wrapper, Maven-Abhängigkeiten, `package-lock.json` und Container-Images werden bei ihrer Einführung auf konkrete Versionen/Digests fixiert; Wrapper-Prüfsummen und Image-Digests werden vor dem jeweiligen Implementierungscommit verifiziert und dokumentiert. Keine `latest`, Snapshots oder ungesperrten Ranges. npm wird über den fixierten Node-Container bereitgestellt. Java 25 bleibt verbindlich.

## Risks / Trade-offs

- Loopback-Bindung allein genügt bei älteren Docker-Engines oder alternativen Netzwerkkonfigurationen nicht als Nachweis. → Engine-Version, Bindings und negative Netzwerkzugriffe prüfen; unbelegte Isolation blockiert Abnahme.
- Loopback schützt nicht vor Browserzugriffen via DNS-Rebinding. → Exakte Host-/Origin-Allowlist serverseitig erzwingen und Angriffsfall testen.
- Commit-SHA-Pins erhöhen die Pflegearbeit. → Version in Kommentaren sichtbar halten und Pins nur bei kontrollierten Updates ändern.
- Die M1-Testdaten sind nicht authentifiziert. → Ausschließlich synthetische Daten und lokale Nutzung; keine öffentliche Freigabe oder Produktivdaten.

## Open Questions

- Kein Produktentscheid offen. Ein fehlender externer LAN/VPN-Prüfclient lässt den externen Nachweis und die Abnahme #16 offen; lokale Ergebnisse werden getrennt dokumentiert.
