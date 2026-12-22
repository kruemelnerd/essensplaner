# Design

## Context

Siehe `proposal.md`; verbindliche Produktverträge stehen in den vier Spec-Deltas. Der Workspace ist Greenfield: kein Quellcode, Build, CI oder verifizierter Infrastrukturzugang. `openspec/config.yaml` verwendet `spec-driven` ohne projektspezifische Regeln. Offizielle, zum 7. Dezember 2026 abgefragte Dokumentation weist Spring Boot 4.2.0 mit Java 25 als kompatibel aus; Vue 3 bleibt Leitlinie. Exakte Patchstände und Paketmetadaten sind vor M1 erneut zu prüfen.

## Goals / Non-Goals

**Goals:**
- Kleine, kompatible und manuell betreibbare Architektur für zwei gleichberechtigte Haushaltsbenutzer plus getrennten Admin.
- Entscheidungen mit Quellen, Kriterien, Alternativen und konkreten offenen Infrastrukturprüfungen hinterlegen.
- Sync zuerst ohne zusätzlichen Replikationsdienst; Design nach M0 in Google Stitch.

**Non-Goals:**
- Anwendung, UI, PoC, Dependency-Installation, CI oder Compose-Deployment erstellen.
- Live-Sync, Cloudflare Tunnel oder Änderungen an Proxmox umsetzen.
- Framework-Patchstände für den späteren Implementierungszeitpunkt unveränderlich festschreiben.

## Decisions

### Architektur und Laufzeit
- Modularer Monolith: Vue 3 + TypeScript + Vite als statische same-origin PWA, Spring MVC/Security als Backend, PostgreSQL. Keine Microservices, Redis, Kafka oder Kubernetes.
- Java 25 LTS und stabile Spring-Boot-4.x-Linie als Kandidaten; Context7/Hersteller-Matrix bestätigt Boot 4.2.0-Dokumentation unterstützt Java 25. Vor M1 den dann verfügbaren GA-Patchstand, Gradle-Wrapper-Kompatibilität und Drittbibliotheken prüfen; nie Snapshot/`latest`.
- PostgreSQL bleibt einzige fachliche Quelle. Flyway statt eigener Migrationstechnik. REST/JSON und serverseitige Validierung/Autorisierung; OpenAPI-Vertrag erst für den konkreten M1/M2-Slice festlegen.
- Vue Router ist für Navigation passend. Pinia nur für benötigten UI-Zustand, nicht zusätzlich als zweite Serverzustandsquelle. TanStack Query erst aufnehmen, falls dessen Cache/Invalidierung im konkreten Slice echten Nutzen gegenüber kleinem lokalem Zustand belegt.

### Sync-Evaluation und Auswahl
- **Auswahl:** Same-origin REST plus IndexedDB-Cache und dauerhafte Outbox nur für Listeneinträge. Kleine Clientmutation wird atomar mit Outbox gespeichert; serverseitiger Fachservice verarbeitet explizite Feldoperationen idempotent. Bestätigtes Ergebnis entfernt Outbox-Eintrag. Reload/Vordergrund/Netzrückkehr lösen Abgleich aus; keine sofortige Gerätebenachrichtigung.
- Dexie ist bevorzugter IndexedDB-Kandidat, weil es Transaktionen für lokale Mutation/Outbox ermöglicht; native IndexedDB bleibt kostenfreie Alternative, falls der kleine benötigte Zugriffsumfang keinen Wrapper rechtfertigt. Dexie-Lizenz-/Release-/Advisory-Status und Browserunterstützung in M1 verifizieren.
- Service Worker nur für App-Shell und versionierte Assets. Vite-PWA/Workbox ist Kandidat, kein Zwang; kein Cache authentifizierter API-Antworten. Browser-Speicher ist nicht garantiert persistent.
- LWW bedeutet Reihenfolge serverseitig angenommener Feldmutationen, nicht Gerätezeit. Verschiedene Felder bleiben erhalten; Löschen erzeugt keinen Upsert; gleiche Operations-ID/Inhalt ist idempotent, gleicher Schlüssel mit anderem Inhalt wird abgewiesen. Basisversionen nur bei fachlich geschützten Transfers/Undo. Diese Regeln verhindern, dass eine alte Gesamtsnapshot-Synchronisation neuere Serverdaten überschreibt.
- **RxDB:** leistungsfähiges Offline-/Replikationsmodell, aber zusätzliche Datenmodell-, Adapter- und Replikationskonfiguration; eigene Spring-Fachlogik/Transaktionen und bestehende genaue Semantik erfordern einen maßgeschneiderten Sync-Vertrag. Nicht gewählt, solange REST-Outbox den Umfang deckt.
- **PowerSync:** lokaler SQLite-/Postgres-Sync-Service kann viel Replikationsarbeit sparen, führt aber zusätzliche Komponente, Betrieb und Daten-/Autorisierungsmodell ein und ersetzt nicht ohne Weiteres Spring-Fachtransaktionen (insbesondere Transfer/Undo). Free-/Self-hosted-Bedingungen, Lizenz und aktuelle Spring-Kompatibilität sind nicht ausreichend belegt; kein Einsatz ohne getrennte Prüfung und Freigabe.
- **Dexie Cloud:** kann Synchronisation vereinfachen, bindet Haushaltsdaten an einen externen Dienst und seine Tarif-/Datenschutzbedingungen; nicht ausgewählt. Keine externen Haushaltsdaten ohne dokumentierte Datenschutzprüfung und Freigabe.
- Damit ist REST die einfachste kostenlose, kontrollierbare Baseline. Live-Sync später separat evaluieren; SSE nur als leichte Benachrichtigung, falls Bedarf besteht, keine CRDTs oder Event-Sourcing-Infrastruktur.

### UI-Bibliothek
- PrimeVue 4 ist der erste Kandidat: Vue-4-Linie, theming/styled oder unstyled und dokumentierte komponentenbezogene Accessibility-Hinweise. Vuetify 4 ist Alternative, derzeit aktiv und kompatibel mit aktuellem Vue 3; Material-Design-Konvention und größere visuelle Vorgabe können mit Stitch weniger gut harmonieren.
- Vor Aufnahme Lizenz (inkl. Theme-/Icon-/Zusatzpaketen), Releaseaktivität, Security Advisories, Bundleumfang und Tastatur-/Screenreader-Verhalten der tatsächlich genutzten Komponenten prüfen. Keine Accessibility-Konformität allein aus Herstellerangaben ableiten. Keine Premium-/Cloud-Designer-Features voraussetzen. Entscheidung anhand Stitch-Referenzen nach M0 abschließen; falls keine Bibliothek klar gewinnt, native HTML-Elemente statt zusätzlicher Abhängigkeit.

### Sicherheit und Betrieb
- Spring Security OAuth2 Client/OIDC Authorization Code Flow; keine Passwortverwaltung, keine Google-API-Scopes oder Refresh-Tokens ohne Bedarf. Lokale Allowlist bindet nach initialer Freigabe an Issuer+Subject; E-Mail ist Einladungshinweis, nicht dauerhafte Identität. Rollen lokal und nie aus E-Mail/Claims abgeleitet.
- Serverseitige Spring-Session-Cookies: Secure, HttpOnly, SameSite passend zum OIDC-Callback, CSRF für alle Schreiboperationen; standardmäßige Frameworkvalidierung. Sitzungslaufzeit/Rotation und Widerruf müssen vor M1 präzisiert und getestet werden. Spring Session JDBC nur, wenn Neustartpersistenz oder zentrale Widerrufbarkeit es erfordert; andernfalls Frameworksession zunächst ausreichend, aber Sperre muss wirksam sein.
- Trennung USER/ADMIN wird serverseitig für jeden fachlichen Endpunkt und jedes Objekt geprüft. Admin sieht weder Listen noch Rezepte/Bilder. Bootstrap erfolgt kontrolliert, nicht über offene Registrierung.
- Docker Compose auf Proxmox/LXC, dedizierte PostgreSQL, private Bildablage, persistente Volumes. Secrets außerhalb Git; nicht-root Container, minimal nötige Rechte und Images. LAN/VPN-Zugriff setzt dennoch einen Google-konformen HTTPS-Hostnamen und registrierte Redirect-URI voraus; interner DNS sowie vertrauenswürdiges TLS/Reverse-Proxy-Verhalten auf echten Mobilgeräten verifizieren. Kein deaktiviertes Zertifikatschecking. Cloudflare Tunnel bleibt späterer eigener Change.
- Kein automatisches Produktivdeployment. Backup muss DB und Bilder konsistent einschließen; RPO/RTO gelten erst nach Restore-Test als erreicht.

### ADR-Plan
In `docs/adr/` nach kompaktem MADR-Format nur entscheidungsrelevante Beschlüsse ablegen:
1. **ADR-001 Stack und Modulgrenzen:** Java/Spring-Version, Gradle, same-origin Vue, PostgreSQL, Package-by-feature; GA-/Kompatibilitätsnachweise.
2. **ADR-002 Offline-Sync:** REST-Outbox vs. RxDB/PowerSync/Dexie Cloud, Datenfluss, Kosten/Lizenzen, LWW/Idempotenz und Gründe gegen Live-Sync.
3. **ADR-003 Authentisierung und Sessions:** OIDC-Allowlist/Bootstrap, Rollen-/Admin-Grenze, Cookie/CSRF, Laufzeiten/Widerruf.
4. **ADR-004 UI-Komponenten:** PrimeVue/Vuetify/nativ nach Stitch-Fit, Lizenz, Accessibility- und Wartungsprüfung.
5. **ADR-005 Deployment und HTTPS/Backup:** nur soweit Proxy, DNS/TLS, VPN, Host, Storage und Restore praktisch verifiziert sind; Unbekanntes als Risiko statt Annahme kennzeichnen.

Keine ADR für triviale Einzelbibliotheken; deren Prüfung kommt in eine knappe Abhängigkeits-/Quellenliste beim jeweiligen ADR oder in den Implementierungs-PR.

### AGENTS.md und OpenSpec-Konfiguration
- Kompakte `AGENTS.md` auf stabile, projektweite Regeln begrenzen: Produktkonzept/Specs als Quelle, kleine Changes, Tests/DoD, Security/Privacy/Secrets, Library First, Ponytail und Context7. Keine Architekturdetails oder doppelten Requirements dort spiegeln.
- `openspec/config.yaml`: `schema: spec-driven` beibehalten; knappen `context` für Deutsch, Produktkonzept als Leitplanke, Greenfield/M0-Grenze und Sicherheits-/Datenschutzgrenze. Regeln nur für prüfbare Pflichtpunkte (Proposal Scope/Out-of-scope, Spec IDs plus GIVEN/WHEN/THEN, Design Alternativen/Risiken, Tasks mit Abnahmekriterien). Keine Kopie des Produktkonzepts, keine Prozessregeln zu Superpowers/GSD. Ponytail/Context7-Nutzung in AGENTS, nicht doppelt in jeder Artifact-Regel.
- Vor M1 tatsächliche OpenSpec-CLI-Version und generierte Befehle verifizieren; Projektkonfiguration nicht mit versionsspezifischer CLI-Syntax überladen.

## Risks / Trade-offs

- [Boot 4-/Bibliotheksökosystem kann zwischen Planung und M1 Änderungen zeigen] → GA- und Kompatibilitätsmatrix samt Gradle-Wrapper und Testwerkzeugen unmittelbar vor M1 erneut prüfen.
- [Offline-Queue/Idempotenz hat mehr Randfälle als Online-REST] → nur Listeneinträge offline; Verträge SYN-06–10 und AC-03–05/12/17/21 als verpflichtende Tests verwenden.
- [Dexie/Service-Worker können lokal sensible Inhalte halten] → kontogebundener Speicher, gezieltes Löschen nach Logout, keine API-Response-Caches; Geräteverlust bleibt Restrisiko.
- [Admin ohne Fachzugriff ist leicht versehentlich falsch zu konfigurieren] → deny-by-default und positive/negative Integrationstests für jede Rolle/Objektgrenze.
- [HTTPS/OIDC im LAN/VPN hängt von ungeprüftem DNS, Zertifikat und Proxy ab] → vor M1 auf Smartphone testen; ohne gültige Origin keine produktive Anmeldung/PWA-Abnahme.
- [Drittbibliothekslizenzen, Wartung und Advisories ändern sich] → vor Dependency-Aufnahme konkrete Version/Transitive Dependencies prüfen und später automatisierte Updates/Scans in geplantem CI-Meilenstein einführen.
- [Backupziel, Kapazität und Wiederherstellung sind unbekannt] → keine RPO/RTO-Zusage vor tatsächlichem Restore von DB und Bildspeicher.

## Migration Plan

Keine Datenmigration oder Bereitstellung in M0. Reihenfolge danach: Infrastruktur-/OIDC-Voraussetzungen verifizieren, M1-Minimalslice mit Testidentitäten und isolierter DB, anschließend kleine OpenSpec-Changes. Bei späteren DB-Änderungen gilt: vorher konsistentes Backup, Migration auf Testinstanz, Readiness prüfen und dokumentierter Restore; Image-Rollback allein genügt bei inkompatiblen Migrationen nicht.

## Open Questions

- Welcher Reverse Proxy terminiert TLS, welches interne DNS und welche Domain-/Zertifikatsmethode stehen zur Verfügung?
- Ist der VPN-Zugriff von Android und iOS mit derselben vertrauenswürdigen HTTPS-Origin erreichbar und kann der OIDC-Callback diese Origin erreichen?
- Existiert ein Google OAuth-Projekt mit festlegbarer Test-/Produktions-Redirect-URI und getrenntem Admin-Konto?
- Welche Proxmox/LXC-Ressourcen, Docker-Unterstützung, persistenten Storagepfade und externen Backupziele sind tatsächlich verfügbar?
- Können DB und Bildspeicher konsistent gesichert und auf einer isolierten Testinstanz wiederhergestellt werden?
- Welche Sitzungs-Inaktivitäts-/Maximaldauer und welcher sichere Admin-Bootstrap sind für den konkreten Betrieb angemessen?
- Welche UI-Komponenten passen zu den nach M0 in Stitch erstellten Screens und geprüften Accessibility-Tests?
