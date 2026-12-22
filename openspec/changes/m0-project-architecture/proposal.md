# Proposal

## Why

Vor der ersten Implementierung müssen die bereits abgestimmten Produktregeln in prüfbare Spezifikationen und wenige belastbare technische Entscheidungen überführt werden. M0 verhindert insbesondere unnötige Sync-Infrastruktur und ungeprüfte OIDC-, HTTPS- und Betriebsannahmen, ohne die Anwendung vorwegzunehmen.

## What Changes

- Dokumentiert Architektur, kompatible unterstützte Frameworklinien, Bibliotheksauswahl und Lizenz-/Wartungs-/Sicherheitsprüfung als kurze, nachvollziehbare Entscheidungen.
- Vergleicht Offline-Synchronisationsoptionen mit REST plus lokaler Outbox; hält zunächst REST, serverseitige Reihenfolge/LWW und die festgelegten Offline-Verträge zugrunde.
- Präzisiert Identitäts-/Admin-Grenze, serverseitige Sessions, Google OIDC, LAN/VPN-HTTPS-Voraussetzungen, Proxmox/Compose-Betrieb sowie noch offene Infrastrukturprüfungen.
- Legt OpenSpec-/Repository-Arbeitsregeln und kleine, unabhängig abnehmbare Folge-Changes fest; bereitet den Übergang zur Google-Stitch-Designphase nach M0 vor.
- Erstellt keine Anwendung, kein UI und keine Infrastruktur und startet keinen Apply.

## Capabilities

### New Capabilities

- `project-architecture`: Verbindliche Architektur- und Bibliotheksleitplanken für den modularen Monolithen.
- `offline-list-sync`: Offline-Listenvertrag, Wiederholung, Idempotenz und Konfliktregeln.
- `identity-security`: OIDC-, Rollen-, Session- und Zugriffsschutzanforderungen.
- `development-governance`: OpenSpec-Workflow, Sicherheits-/Qualitätsprüfungen und Change-Grenzen.

### Modified Capabilities

Keine. Bestehende Specs gibt es noch nicht; die vereinbarten Produktanforderungen werden in den M0-Spezifikationen konkretisiert, nicht umdefiniert.

## Impact

Nur OpenSpec-Planungsartefakte in diesem Change. Keine Code-, Dependency-, Deployment- oder Infrastrukturänderungen. Als Eingabe dient `docs/product-concept.md`; fehlende Angaben zu Reverse Proxy, DNS/TLS, VPN, OAuth-Projekt, Backupziel und Host-Ressourcen bleiben explizite Prüf-/Risikoitems.
