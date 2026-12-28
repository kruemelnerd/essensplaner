# Tasks

## 1. Versionen und Projektgrundlage

- [ ] 1.1 Vor dem ersten Implementierungscommit die in `design.md` genannten offiziellen Quellen, GA-Stände und Java-25-Kompatibilität erneut prüfen; Abweichung oder nicht mehr aktuelle Version begründet aktualisieren.
- [ ] 1.2 Maven Wrapper, Maven-Abhängigkeiten/BOM, `package-lock.json` und verwendete Container-Images auf exakte Versionen/Digests fixieren und verifizierte SHA-256-Werte dokumentieren.
- [ ] 1.3 Backend und Frontend als modularen Monolith gemäß ADR-001 anlegen; Compose startet UI/API/PostgreSQL auf frischer Maschine ohne lokal installiertes Maven, Node oder PostgreSQL.
- [ ] 1.4 Externe Konfiguration, persistentes Dev-Volume, Flyway und README mit Start-, Stop-, Test- und Reset-Befehlen implementieren; keine Kubernetes-Ressourcen hinzufügen.

## 2. M1-Slice und API

- [ ] 2.1 Feste synthetische Haushalts-, Listen- und Seed-Einträge mit stabilen UUIDs sowie Flyway-Schema für Text und `OPEN`/`DONE` implementieren.
- [ ] 2.2 `openapi.yaml` als verbindlichen Vertrag implementieren: Haushalt/Liste/Einträge lesen, Eintrag anlegen, Status explizit setzen; Request-/Responseformen, Statuscodes und Fehlerobjekt müssen übereinstimmen.
- [ ] 2.3 Servervalidierung für getrimmten Nichtleertext bis 200 Unicode-Zeichen sowie 400-/404-Antworten ohne Stacktrace implementieren; Vertragsfälle als Backendtests prüfen.
- [ ] 2.4 Deutsche mobile UI für Lesen, Hinzufügen, Abhaken und Wiederöffnen einschließlich Lade-, Leer- und Fehlerzuständen implementieren; keine UI-Bibliothek oder spätere Listenfunktion hinzufügen.
- [ ] 2.5 Einen dokumentierten einmaligen Dev-Reset-Befehl implementieren, der nur bei eindeutigem Dev-Profil läuft, bei Prod/unklarer Umgebung vor Schreibzugriff abbricht und den Seed mit denselben IDs wiederherstellt; keinen HTTP-Reset-Endpunkt anlegen.
- [ ] 2.6 Compose- und Anwendungstests prüfen, dass normale Neustarts Daten erhalten und Reset nur den definierten synthetischen M1-Datensatz verändert.

## 3. Sicherheit #16 und lokale Isolation

- [ ] 3.1 App-Port ausschließlich an Loopback veröffentlichen, PostgreSQL ohne Host-Port betreiben und Host-Netzwerk/Direct Routing ausschließen.
- [ ] 3.2 Backend-Host-Allowlist ohne Wildcards/Suffix-Matches und ohne Vertrauen in Forwarded-Host-Header implementieren; Schreibrequests nur mit exakt erlaubter lokaler Origin und JSON vor dem Handler annehmen.
- [ ] 3.3 Lokale Positivtests und negative Nicht-Loopback-IPv4/IPv6-, fremde-Origin-, DNS-Rebinding- und gefälschte-Forwarded-Host-Tests ausführen; Datenbankzustand vor/nach abgewiesenen Schreibrequests vergleichen.
- [ ] 3.4 Docker-Engine-Version/Netzwerkmodus und Portbindungen erfassen; unabhängige Prüfung gegen #16 durchführen. Wenn kein separater LAN-/VPN-Client verfügbar ist, nur bestandene lokale Prüfungen melden und externen Nachweis offen lassen.

## 4. Tests und begrenzte CI

- [ ] 4.1 Backend-Basistests und Testcontainers-Integrationstests mit echter isolierter PostgreSQL und synthetischen Wegwerfdaten implementieren und lokal ausführen.
- [ ] 4.2 Frontend-Basistests implementieren und lokal sowie in CI ausführen.
- [ ] 4.3 Ausführbare kurze Cucumber-Szenarien implementieren und lokal ausführen: UI→REST→PostgreSQL, Status abhaken/wieder öffnen sowie Lade-, Leer- und Fehlerzustand.
- [ ] 4.4 GitHub Actions auf Backend-Build ohne Backend-Testausführung, Frontend-Build und Frontend-Tests beschränken; keine zusätzlichen Checks, Scans, Veröffentlichung oder Deployment ergänzen.
- [ ] 4.5 Workflow mit expliziten Minimalrechten, unprivilegiertem `pull_request`, vollständigen verifizierten SHA-Pins samt Release-Kommentaren, ohne PR-Secrets und ohne unnötig persistierte Checkout-Credentials implementieren; keine ungequotete PR-Eingabe in Shell-Code übernehmen.
- [ ] 4.6 Erfolgreichen Lauf der exakt drei CI-Prüfungen belegen und Backend-Basis-/Integrations-/Cucumber-Ergebnisse getrennt lokal dokumentieren.
- [ ] 4.7 Workflow durch eine vom Implementierenden unabhängige Person gegen #17 prüfen lassen; Ergebnisse und PR-/Laufnachweis im Ticket #17 dokumentieren. CI erst danach aktivieren.

## 5. Spezifikations- und Abnahmeabschluss

- [ ] 5.1 Gherkin-Akzeptanzfälle aus `specs/project-architecture/spec.md` und `specs/development-governance/spec.md` implementieren und auf tatsächliche Daten-/UI-Ergebnisse prüfen.
- [ ] 5.2 Eine unabhängige Abnahme für #16 mit lokalem Zugriff, IPv4/IPv6, Host-/Origin-/DNS-Rebinding-Schutz und externem Client-Nachweis durchführen; offene Prüfungen nicht als bestanden markieren und Nachweis im Ticket #16 dokumentieren.
- [ ] 5.3 Sicherstellen, dass `openapi.yaml`, Laufzeitverhalten, Gherkin und Specs übereinstimmen; OpenSpec strict validieren und `git diff --check` ausführen.
- [ ] 5.4 Tatsächliche lokale und CI-Ergebnisse getrennt berichten; OpenSpec-Hauptspecs erst nach Freigabe synchronisieren und Change nicht ohne Freigabe archivieren.
