# Tasks

## 1. M1-Anwendungsumfang

- [ ] 1.1 Stabilen synthetischen Haushalt, Beispielliste und minimales Eintragsmodell samt Status und UUIDs spezifizieren.
- [ ] 1.2 Minimalen `/api/v1`-Vertrag einschließlich Validierung, Fehlercodes und unbekannter IDs festlegen.
- [ ] 1.3 Compose-Start, persistente Dev-Daten, Flyway und gezielten synthetischen Reset dokumentieren.
- [ ] 1.4 Deutsche UI mit Lade-, Leer- und Fehlerzuständen sowie Lesen, Hinzufügen, Abhaken und Wiederöffnen abdecken.

## 2. Tests und sichere lokale Isolation

- [ ] 2.1 Backend- und Frontend-Basistests sowie isolierte PostgreSQL-Integrationstests mit Testcontainers spezifizieren.
- [ ] 2.2 Ausführbaren Cucumber-Gherkin-Akzeptanztest UI→REST→PostgreSQL festlegen.
- [ ] 2.3 App-Port ausschließlich an Loopback binden; interne Dienste und PostgreSQL ohne Host-Port spezifizieren.
- [ ] 2.4 Docker-Engine-/Netzwerkvoraussetzungen sowie positive lokale und negative Nicht-Loopback-/externe Zugriffsnachweise als Abnahmekriterien aufnehmen.

## 3. Minimale CI und Abnahme

- [ ] 3.1 CI auf Backend-Build, Frontend-Build und Frontend-Tests begrenzen; übrige Tests lokal nachweisen.
- [ ] 3.2 Minimale Token-Rechte, SHA-gepinnte Actions, sichere Trigger und Ausschluss von Secrets für nicht vertrauenswürdigen PR-Code spezifizieren.
- [ ] 3.3 Versionen und Lockfiles anhand offizieller Quellen festlegen; Änderungen an den OpenSpec-Hauptspecs gegen Ticket und ADRs prüfen.
- [ ] 3.4 Strikte OpenSpec-Validierung und `git diff --check` erfolgreich ausführen.
- [ ] 3.5 Security-Findings #16 und #17 als bis zu tatsächlicher technischer Abnahme offen kennzeichnen; keine Implementierung in diesem Change.
