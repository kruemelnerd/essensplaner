# Tasks

## 1. M0-Entscheidungen

- [ ] 1.1 Stack- und Versionsstrategie mit offiziellen Kompatibilitäts-/Releasequellen dokumentieren; stabile konkrete Versionen vor M1 festschreiben.
- [ ] 1.2 Compose-Start, externe Konfiguration, Datenpersistenz und spätere Portierbarkeit ohne Kubernetes-Vorgriff dokumentieren.
- [ ] 1.3 Testcontainers/PostgreSQL, synthetische Wegwerfdaten, Cucumber-Zeitpunkt und M1-CI-Grenze in Specs und Design abgleichen.
- [ ] 1.4 Roadmap und widersprüchliche Stack-/Testangaben in Produktkonzept, AGENTS.md und openspec/config.yaml korrigieren.
- [ ] 1.5 Alle vier Specs auf eindeutige Zuständigkeit und kurze Gherkin-Szenarien prüfen; `openspec validate m0-project-architecture --strict` erfolgreich ausführen.

## Workflow follow-up

- Nach M0 M1 als eigenen bestätigten Implementierungsumfang starten.
- Google Stitch erst nach Abschluss von M1 durchführen.
- Diesen Change nach Umsetzung und Review synchronisieren und archivieren.
