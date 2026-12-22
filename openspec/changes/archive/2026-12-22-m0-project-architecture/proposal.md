# Proposal

## Why

Vor der Implementierung braucht das Projekt eine verbindliche, kleine Architektur und eine klare Reihenfolge für MVP, Design und Ausbau. Der bisherige Entwurf vermischt M0-Planung mit späterer Authentifizierung, Offline-Funktionen und CI/CD.

## What Changes

- Legt Stack, reproduzierbare GA-Versionsstrategie, Compose-Betrieb und minimale M1-CI fest.
- Trennt Architektur-, Test-/Entwicklungs-, Identitäts- und Offline-Verträge ohne doppelte Anforderungen.
- Sieht genau zwei kompakte ADRs für Architektur und Container/Teststrategie vor; M0 bleibt ohne Anwendungscode.
- Korrigiert Roadmap und technische Widersprüche im Produktkonzept.
- Hält Google OIDC, Rollen, Offline und Sync als Produktanforderungen fest, verschiebt deren Implementierung aber aus M0/M1.

## Capabilities

### New Capabilities

- `project-architecture`: Laufzeit, Stack, reproduzierbare Versionierung und lokale Bereitstellung.
- `development-governance`: Teststrategie und Grenzen für CI und Testdaten.
- `identity-security`: Verbindliche Identitäts- und Berechtigungsgrenzen.
- `offline-list-sync`: Verbindlicher späterer Offline- und Synchronisationsvertrag.

### Modified Capabilities

Keine.

## Impact

Änderungen an den OpenSpec-Artefakten dieses Changes sowie an `docs/product-concept.md`, `AGENTS.md` und `openspec/config.yaml`. Keine Anwendung, Infrastruktur, Abhängigkeiten oder CI werden angelegt. M0 entscheidet die Versionsstrategie; konkrete stabile Versionsnummern werden anhand offizieller Dokumentation spätestens vor M1 festgeschrieben.
