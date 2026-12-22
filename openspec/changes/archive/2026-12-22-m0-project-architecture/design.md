# Design

## Context

Greenfield-Repository ohne Anwendung oder CI. Siehe `proposal.md`; fachliche Verträge stehen in den Spec-Deltas. Die aktuelle Context7-Abfrage bestätigte Java 25-Kompatibilität für die abgerufene Spring-Boot-4.x-Dokumentation, lieferte dabei aber Snapshot-Dokumentation und keinen belastbaren Nachweis der neuesten stabilen Version.

## Goals / Non-Goals

**Goals:**
- Stack und Versionsstrategie vor M1 reproduzierbar festlegen.
- MVP vollständig in Containern starten und spätere Portierung ohne Kubernetes-Vorgriff ermöglichen.
- M0 auf Planung begrenzen; Google Stitch folgt erst nach M1.

**Non-Goals:**
- Anwendung, CI, Compose-Dateien, Kubernetes-Manifeste oder Infrastruktur in diesem Change implementieren.
- OIDC, Rollen, Offlinebetrieb oder Synchronisation in M0/M1 implementieren.
- Die spätere UI-Bibliothek vor Google Stitch auswählen.

## Decisions

### Stack und Versionen
- Java 25 LTS, Spring Boot, Maven Wrapper, Vue 3, TypeScript, Vite, PostgreSQL, Flyway und REST sind verbindlich.
- Neueste kompatible stabile GA-Releases verwenden; ältere Versionen benötigen eine dokumentierte Begründung. Versionen und Lockfiles festschreiben, Patchupdates einfach aktualisierbar halten. Der Maven Wrapper pinnt eine exakte Maven-Distribution; Lockfiles werden eingecheckt. Konkrete Versionen mit offizieller Quelle und Prüfdatum vor M1 prüfen; niemals `latest`, Snapshot oder unfixierte Abhängigkeiten. Java 25 LTS bleibt verbindlich.
- Die abgerufene Spring-Dokumentation bestätigt Java-25-Kompatibilität, aber keine aktuelle stabile Release-Auswahl. Eine konkrete Boot-Version wird deshalb erst nach Prüfung der offiziellen stabilen Release-Dokumentation festgehalten.
- Bibliotheken nur bei nachgewiesenem Nutzen; keine UI-Bibliothek vor Stitch.
- Zwei ADRs in M0: ADR-001 Stack, Modulgrenzen und Architektur; ADR-002 Containerstrategie und Tests. Weitere ADRs nur bei konkretem Entscheidungsbedarf.

### Compose und Portierbarkeit
- Compose startet lokal Frontend/Backend und PostgreSQL ohne lokal installiertes Maven, Node.js oder PostgreSQL. Build-Tools dürfen als Build-Container verwendet werden.
- Container bleiben stateless soweit möglich; Daten liegen in PostgreSQL/benannten Volumes, Konfiguration kommt von außen. Keine Kubernetes-spezifischen Ressourcen, Sidecars oder Betriebsabhängigkeiten in M0/M1.
- Docker- und Compose-Dokumentation bestätigt den gemeinsamen Start über eine Compose-Datei. Portierbarkeit wird durch standardisierte Container und externe Konfiguration erreicht, nicht durch vorgezogene Clusterabstraktionen.

### M1, Tests und CI
- M1 ist ein lokaler technischer MVP mit festem synthetischem Testhaushalt und einer Liste. Haushalt, Liste und Einträge haben stabile IDs; minimales Modell umfasst Haushalt, Liste und Eintrag (Text/Status), mit enger REST-Grenze dafür.
- Testdaten lassen sich gezielt zurücksetzen; normale Neustarts erhalten sie. Ohne Authentifizierung ist der Zugriff technisch auf die lokale Entwicklungsmaschine begrenzt; keine Produktionsdaten oder Produktivbereitstellung.
- Backend-Integrationstests nutzen disposable Testcontainers-PostgreSQL mit synthetischen Daten und ohne dauerhafte Cache-Abhängigkeit. Context7 weist darauf hin, dass statische Testcontainer geteilt werden; für stärkere Isolation sind Container-/Datenbanklebensdauer und Datenbereinigung explizit zu wählen.
- Akzeptanzkriterien bleiben knappes Gherkin. M1 enthält mindestens einen ausführbaren Cucumber-Test, der einen Eintrag über UI anlegt und das Ergebnis über REST-API und PostgreSQL prüft.
- M1-GitHub-Actions führt nur Backend-Build, Frontend-Build und Frontend-Tests aus. Weitere Testarten laufen zunächst lokal.

### Zeitliche Abfolge
- M0 Architekturentscheidungen und Spezifikationen.
- M1 technischer MVP samt minimaler CI.
- M2 Google-Stitch-Design.
- M3 Build-Pipeline-Ausbau.
- Danach Authentifizierung/Multi-User, Proxmox-Betrieb und schrittweise Features; konkrete Folge-Changes entscheiden Admin-Bootstrap, Session-Details und Sync-Evaluation.
- Cloudflare bleibt niedrig priorisiert. UI-Bibliothek erst nach Stitch wählen.
- OIDC, Rollen, Offline und Synchronisation bleiben verbindliche Produktanforderungen, aber außerhalb von M0/M1-Implementierung.

## Risks / Trade-offs

- [Stabile Versionen können sich bis M1 ändern] → Versionen samt Quelle/Datum kurz vor M1 prüfen, vollständig festschreiben und Patchpflege dokumentieren.
- [Compose erleichtert lokalen Start, ist aber keine Kubernetes-Abstraktion] → portable Container und externe Konfiguration genügen; konkrete Kubernetes-Übersetzung bleibt einem späteren Bedarf vorbehalten.
- [Wegwerf-PostgreSQL kostet Laufzeit] → zuverlässige Datenbanktests behalten; keine Abhängigkeit von wiederverwendeten Testdaten oder Cache.
- [Der lokale Testhaushalt ist nicht für Produktivbetrieb geschützt] → Zugriff technisch lokal isolieren und Produktivnutzung bis zur Authentifizierung ausschließen.

## Migration Plan

Keine Migration in M0. Vor M1 Versionsmatrix und offizielle Releasequellen dokumentieren; danach MVP in kleinen, separat freigegebenen Changes umsetzen. Vor produktiver Nutzung Authentifizierung und Sicherheitsgrenzen implementieren.

## Open Questions

- Konkrete neueste kompatible stabile GA-Versionen und Lockfiles werden anhand aktueller offizieller Release-Dokumentation spätestens vor M1 festgeschrieben.
- UI-Bibliothek wird nach dem M2-Stitch-Design ausgewählt.
- Admin-Bootstrap und Session-Details gehören in den Auth-Change; Sync-Evaluation in das Folge-Ticket vor Offline-Implementierung; Proxmox-/HTTPS-Prüfungen in den Deployment-Change.
