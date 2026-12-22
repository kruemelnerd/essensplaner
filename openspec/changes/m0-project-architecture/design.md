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
- M0 legt fest, dass ausschließlich kompatible stabile Releases verwendet, Build- und Laufzeitversionen festgeschrieben und Patchupdates einfach aktualisierbar gemacht werden. Konkrete Versionsnummern samt offizieller Quelle und Prüfdatum müssen spätestens vor M1 feststehen; niemals `latest`, Snapshot oder unfixierte Abhängigkeiten.
- Die abgerufene Spring-Dokumentation bestätigt Java-25-Kompatibilität, aber keine aktuelle stabile Release-Auswahl. Eine konkrete Boot-Version wird deshalb erst nach Prüfung der offiziellen stabilen Release-Dokumentation festgehalten.
- Bibliotheken nur bei nachgewiesenem Nutzen; keine UI-Bibliothek vor Stitch.

### Compose und Portierbarkeit
- Compose startet lokal Frontend/Backend und PostgreSQL ohne lokal installiertes Maven, Node.js oder PostgreSQL. Build-Tools dürfen als Build-Container verwendet werden.
- Container bleiben stateless soweit möglich; Daten liegen in PostgreSQL/benannten Volumes, Konfiguration kommt von außen. Keine Kubernetes-spezifischen Ressourcen, Sidecars oder Betriebsabhängigkeiten in M0/M1.
- Docker- und Compose-Dokumentation bestätigt den gemeinsamen Start über eine Compose-Datei. Portierbarkeit wird durch standardisierte Container und externe Konfiguration erreicht, nicht durch vorgezogene Clusterabstraktionen.

### M1, Tests und CI
- M1 ist ein lokaler technischer MVP mit festem Testhaushalt und einer Liste; kein produktiver Betrieb ohne Authentifizierung.
- Backend-Integrationstests nutzen disposable Testcontainers-PostgreSQL mit synthetischen Daten und ohne dauerhafte Cache-Abhängigkeit. Context7 weist darauf hin, dass statische Testcontainer geteilt werden; für stärkere Isolation sind Container-/Datenbanklebensdauer und Datenbereinigung explizit zu wählen.
- Akzeptanzkriterien bleiben knappes Gherkin; Cucumber wird ausführbar ergänzt, wenn die betreffende Funktion implementiert wird.
- M1-GitHub-Actions führt nur Backend-Build, Frontend-Build und Frontend-Tests aus. Weitere Testarten laufen zunächst lokal.

### Zeitliche Abfolge
- M0 Architekturentscheidungen und Spezifikationen.
- M1 technischer MVP samt minimaler CI.
- M2 Google-Stitch-Design.
- M3 Build-Pipeline-Ausbau.
- Danach schrittweise Features. UI-Bibliothek erst nach Stitch wählen.
- OIDC, Rollen, Offline und Synchronisation bleiben verbindliche Produktanforderungen, aber außerhalb von M0/M1-Implementierung.

## Risks / Trade-offs

- [Stabile Versionen können sich bis M1 ändern] → Versionen samt Quelle/Datum kurz vor M1 prüfen, vollständig festschreiben und Patchpflege dokumentieren.
- [Compose erleichtert lokalen Start, ist aber keine Kubernetes-Abstraktion] → portable Container und externe Konfiguration genügen; konkrete Kubernetes-Übersetzung bleibt einem späteren Bedarf vorbehalten.
- [Wegwerf-PostgreSQL kostet Laufzeit] → zuverlässige Datenbanktests behalten; keine Abhängigkeit von wiederverwendeten Testdaten oder Cache.
- [Der lokale Testhaushalt ist nicht für Produktivbetrieb geschützt] → Produktivnutzung bis zur Authentifizierung ausschließen.

## Migration Plan

Keine Migration in M0. Vor M1 Versionsmatrix und offizielle Releasequellen dokumentieren; danach MVP in kleinen, separat freigegebenen Changes umsetzen. Vor produktiver Nutzung Authentifizierung und Sicherheitsgrenzen implementieren.

## Open Questions

- Konkrete stabile, kompatible Versionsnummern werden anhand aktueller offizieller Release-Dokumentation spätestens vor M1 festgeschrieben.
- UI-Bibliothek wird nach dem M2-Stitch-Design ausgewählt.
- Details zu produktivem OIDC/HTTPS und Infrastruktur bleiben späteren Implementierungsentscheidungen vorbehalten.
