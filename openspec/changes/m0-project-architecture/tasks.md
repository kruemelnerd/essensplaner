# Tasks

## 1. Stack- und Bibliotheksentscheidung

- [ ] 1.1 Prüfe für M1 aktuelle GA-/Supportstände und Kompatibilität von Java, Spring Boot/Security/Data, Gradle-Wrapper, PostgreSQL, Vue/TypeScript/Vite und Browserzielen; halte offizielle Quellen, konkrete gewählte Versionen und Prüfdatum in ADR-001 fest.
- [ ] 1.2 Vergleiche PrimeVue, Vuetify und native HTML anhand Stitch-Anforderungen, Lizenz der tatsächlich benötigten Pakete, Releaseaktivität, Advisories, Bundlekosten und Tastatur-/Screenreader-Tests; dokumentiere begründete Auswahl oder bewusste Vertagung in ADR-004.
- [ ] 1.3 Prüfe Lizenz, Wartungsstatus, Advisories und Daten-/Cache-Verhalten nur für tatsächlich gewählte zusätzliche Bibliotheken (insbesondere IndexedDB/PWA); dokumentiere Ablehnungen/Alternativen und prüfe, dass keine unnötigen Dependencies eingeführt werden.

## 2. Synchronisationsentscheidung

- [ ] 2.1 Vergleiche REST plus lokale IndexedDB-Outbox, RxDB, PowerSync und Dexie Cloud nach Offline-Abdeckung, serverseitigem LWW/Idempotenzvertrag, Spring/PostgreSQL-Integration, Lizenz/Kosten, Self-hosting, Datenfluss und Betriebsaufwand; belege aktuelle Herstellerinformationen und entscheide ADR-002 ohne umfangreichen PoC.
- [ ] 2.2 Dokumentiere REST-Outbox-Vertrag einschließlich Reload, Sessionablauf, ACK/Retry, Löschung ohne Wiederbelebung und Feld-LWW; prüfe die Abdeckung gegen SYN-06–10 und AC-03/04/05/12/17/21 aus dem Produktkonzept.

## 3. Sicherheit und Infrastruktur

- [ ] 3.1 Lege ADR-003 mit OIDC-Allowlist-Bindung an Issuer+Subject, sicherem Admin-Bootstrap, USER/ADMIN-Trennung, Cookie-/CSRF-/Session-Widerruf und automatisierten Negativtests fest; prüfe die Anforderungen gegen HH-01–06 und SEC-01–07.
- [ ] 3.2 Erstelle eine Infrastruktur-Prüfliste für OAuth-Projekt/Redirect-URI, internen DNS/Domain/TLS, Reverse Proxy, VPN-Zugriff echter Mobilgeräte, Proxmox/LXC/Docker-Ressourcen, Bild-/DB-Volumes und externes Backupziel; kennzeichne jeden Punkt als verifiziert oder offen, ohne Infrastruktur zu ändern.
- [ ] 3.3 Dokumentiere in ADR-005 HTTPS-/Compose-/Secret-/Backup-Grundsätze und einen Restore-/Rollback-Prüfplan; markiere RPO/RTO erst nach erfolgreichem Restore-Test als erreicht und bestätige manuelles statt automatischem Produktivdeployment.

## 4. Entwicklungsprozess und M0-Abnahme

- [ ] 4.1 Prüfe die installierte OpenSpec-Version, verfügbare Schemas und generierte CLI-Befehle; passe `openspec/config.yaml` knapp an (`spec-driven`, projektspezifischer Kontext und artifactbezogene Prüfkriterien), ohne Produktkonzept oder Anforderungen zu duplizieren.
- [ ] 4.2 Erstelle eine kompakte `AGENTS.md` mit stabilen Regeln für OpenSpec, Library First, KISS/YAGNI, Ponytail, Context7, Datenschutz, Tests und Definition of Done; verifiziere, dass keine doppelten Architekturdetails oder nicht vorhandenen Superpowers-/GSD-Abhängigkeiten behauptet werden.
- [ ] 4.3 Lege nur die erforderlichen ADRs in `docs/adr/` mit Status, Kontext, Entscheidung, Alternativen, Folgen und Quellen an; verifiziere, dass offene Infrastrukturfragen als Risiken und keine unbelegten Annahmen erscheinen.
- [ ] 4.4 Prüfe alle M0-Spezifikationen gegen Produktkonzept und DoD: Requirement-IDs, GIVEN/WHEN/THEN, technische Risiken, Tests und Nicht-Ziele; validiere den Change mit `openspec validate m0-project-architecture --strict` und behebe alle Fehler/Warnungen.
- [ ] 4.5 Erstelle eine kurze Stitch-Übergabe-Checkliste für Start, Listen, Wochenplan, Rezeptansichten, Admin sowie Offline-/Fehler-/Leerzustände und responsive/mobile Regeln; verifiziere, dass keine UI oder Designentwicklung in M0 enthalten ist.

## Workflow follow-up

- Nach Review M0-Spezifikationen in `openspec/specs/` synchronisieren und den Change archivieren.
- Erst nach abgeschlossenem M0 die Google-Stitch-Designphase starten; erst anschließend breite UI-Implementierung planen.
