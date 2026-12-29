# Proposal

## Why

M1 benötigt einen kleinen, reproduzierbaren vertikalen Anwendungsslice als Grundlage für das spätere Stitch-Design. Da der Slice ohne Anmeldung läuft, müssen lokale Isolation und minimale CI-Rechte vor Nutzung beziehungsweise CI-Aktivierung verbindlich abgesichert werden.

## What Changes

- Konkretisiert den M1-Listenslice, seinen minimalen REST-Vertrag, Persistenz und gezielten Testdaten-Reset.
- Legt Compose-Start, Testtrennung und die drei zulässigen CI-Prüfungen fest.
- Ergänzt überprüfbare Sicherheitsanforderungen für Loopback-Isolation und GitHub-Actions-Vertrauensgrenzen.
- Ergänzt den dauerhaft abgelegten OpenAPI-Vertrag, Host-/Origin-Schutz gegen DNS-Rebinding und ein anhand offizieller Quellen festgelegtes Versionsset mit späteren praktischen Implementierungsnachweisen.

## Capabilities

### Modified Capabilities

- `project-architecture`: M1-Datensatz, API, Laufzeitisolation und minimale CI konkretisieren.
- `development-governance`: Testcontainers- und Cucumber-Abnahme für den M1-Slice konkretisieren.

## Impact

OpenSpec-Anforderungen zu Architektur und Entwicklungsgovernance sowie `openspec/contracts/openapi.yaml` als dauerhafter Implementierungsvertrag, auch nach Archivierung. Keine Anwendungsimplementierung, CI-Konfiguration oder Infrastruktur in diesem Spezifikations-Change.
