# Tasks

## 1. Versionen und Projektgrundlage

- [ ] 1.1 Bei Projektinitialisierung die gewählten tatsächlichen Versionen anhand offizieller Release- und Kompatibilitätsquellen prüfen; praktische Kompatibilitätsprüfungen im Zuge der Implementierung ausführen, Ergebnisse und begründete Abweichungen dokumentieren.
- [ ] 1.2 Maven Wrapper, Maven-Abhängigkeiten/BOM, `package-lock.json` und verwendete Container-Images bei ihrer Einführung konkret fixieren; Wrapper-Prüfsummen und Image-Digests vor dem jeweiligen Implementierungscommit verifizieren und dokumentieren.
- [ ] 1.3 Backend und Frontend als modularen Monolith gemäß ADR-001 anlegen; Compose startet UI/API/PostgreSQL auf frischer Maschine ohne lokal installiertes Maven, Node oder PostgreSQL.
- [ ] 1.4 Externe Konfiguration, persistentes Dev-Volume, Flyway und README mit Start-, Stop-, Test- und Reset-Befehlen implementieren; keine Kubernetes-Ressourcen hinzufügen.

## 2. M1-Slice und API

- [ ] 2.1 Feste synthetische Haushalts-, Listen- und Seed-Einträge mit stabilen UUIDs sowie Flyway-Schema für Text und `OPEN`/`DONE` implementieren.
- [ ] 2.2 `openspec/contracts/openapi.yaml` implementieren: Haushaltsantwort mit Listen-ID, Liste/Einträge lesen, Eintrag anlegen und Status explizit setzen; Formen, Statuscodes und Problem Details müssen übereinstimmen.
- [ ] 2.3 U+0000 an jeder Stelle des Eingabetextes abweisen, Unicode-White_Space an Textenden entfernen und Ergebnis mit 1–200 Unicode-Codepunkten speichern; U+0000 allein und innerhalb ansonsten gültigen Textes mit 400/Problem Details ohne Speicherung sowie leere Texte, 200 plus Rand-Whitespace, 201 Codepunkte, ungültige UUID/JSON und unbekannte IDs sowie Problem Details ohne Stacktrace durch Backendtests prüfen.
- [ ] 2.4 Deutsche mobile UI für Lesen, Hinzufügen, Abhaken und Wiederöffnen einschließlich Lade-, Leer- und Fehlerzuständen implementieren; keine UI-Bibliothek oder spätere Listenfunktion hinzufügen.
- [ ] 2.5 Einmaligen Dev-Reset ohne HTTP-Endpunkt implementieren: lokaler Docker-Kontext, Compose-Dev-PostgreSQL-Container und dediziertes Dev-Volume, lokale Socket-Verbindung statt Datenbank-URL; vor Schreibzugriff Profil, Projekt/Dienst/Volume, tatsächliche Verbindung, Dev-Markierung und Haushalt-/Listen-Seed-IDs prüfen; bei Abweichung abbrechen, sonst M1-Listeneinträge transaktional zurücksetzen.
- [ ] 2.6 Neustartpersistenz und Reset mit stabilen IDs prüfen; Prod/unklares Profil, fremdes isoliertes Datenbankziel trotz Dev-Profil, fehlende/falsche Dev-Markierung und Seed-IDs negativ testen und unveränderte Datenbestände nachweisen.

## 3. Sicherheit #16 und lokale Isolation

- [ ] 3.1 App-Port ausschließlich an Loopback veröffentlichen, PostgreSQL ohne Host-Port betreiben und Host-Netzwerk/Direct Routing ausschließen.
- [ ] 3.2 Am tatsächlichen HTTP-Einstieg den ursprünglich empfangenen Host einschließlich Port für alle Methoden vor Proxy-Umschreibung exakt prüfen; keine Wildcards/Suffix-Matches oder ungeprüften Forwarded-Header. Schreibrequests nur mit erlaubter Origin und JSON vor dem Handler annehmen.
- [ ] 3.3 Über den realen Compose-Einstieg lokale Positivtests und negative Nicht-Loopback-IPv4/IPv6-, fremde/fehlende Host-, DNS-Rebinding- und gefälschte-Forwarded-Host-Tests für GET und Schreiben sowie fremde/fehlende Origin bei Schreibrequests ausführen; keine Fachdaten bei abgewiesenen GETs, unveränderter Datenbankzustand bei abgewiesenen Schreibrequests.
- [ ] 3.4 Docker-Engine-Version/Netzwerkmodus und Portbindungen erfassen; unabhängige Prüfung gegen #16 durchführen. Wenn kein separater LAN-/VPN-Client verfügbar ist, nur bestandene lokale Prüfungen melden und externen Nachweis offen lassen.

## 4. Tests und begrenzte CI

- [ ] 4.1 Backend-Basistests für Textvalidierung, Statussetzung und Fehlerzuordnung sowie Testcontainers-Integrationstests für Persistenz und Vertrag mit echter isolierter PostgreSQL und synthetischen Wegwerfdaten implementieren und lokal ausführen.
- [ ] 4.2 Frontend-Komponententests für Anzeigen, Hinzufügen, Statuswechsel sowie Lade-, Leer- und Fehlerzustände implementieren und lokal sowie in CI ausführen.
- [ ] 4.3 Ausführbare kurze Cucumber-Szenarien implementieren und lokal ausführen: UI→REST→PostgreSQL, Status abhaken/wieder öffnen sowie Lade-, Leer- und Fehlerzustand.
- [ ] 4.4 GitHub Actions auf Backend-Build ohne Backend-Testausführung, Frontend-Build und Frontend-Tests beschränken; keine zusätzlichen Checks, Scans, Veröffentlichung oder Deployment ergänzen.
- [ ] 4.5 Workflow mit expliziten Minimalrechten, unprivilegiertem `pull_request`, vollständigen verifizierten SHA-Pins samt Release-Kommentaren, ohne PR-Secrets und ohne unnötig persistierte Checkout-Credentials implementieren; keine ungequotete PR-Eingabe in Shell-Code übernehmen.
- [ ] 4.6 Ohne aktivierten regulären PR-Trigger den Workflow einschließlich vorgesehenem Trigger unabhängig gegen #17 prüfen lassen; danach mit vertrauenswürdigem Branch ohne fremden PR-Code oder Secrets einen Probelauf der exakt drei CI-Prüfungen ausführen und belegen.
- [ ] 4.7 Nach erfolgreichem Review und Probelauf das finale Trigger-Diff unabhängig prüfen lassen und erst dann den regulären PR-Trigger aktivieren; Review-/Laufnachweise im Ticket #17 dokumentieren und Backend-Basis-/Integrations-/Cucumber-Ergebnisse getrennt lokal berichten.

## 5. Spezifikations- und Abnahmeabschluss

- [ ] 5.1 Fachliche Gherkin-Akzeptanzfälle aus den Spec-Deltas als Cucumber-Tests implementieren und tatsächliche Daten-/UI-Ergebnisse prüfen; technische Sicherheits- und Governance-Szenarien mit geeigneten Tests oder dokumentierten Prüfungen nachweisen.
- [ ] 5.2 Eine unabhängige Abnahme für #16 mit lokalem Zugriff, IPv4/IPv6, Host-/Origin-/DNS-Rebinding-Schutz und externem Client-Nachweis durchführen; offene Prüfungen nicht als bestanden markieren und Nachweis im Ticket #16 dokumentieren.
- [ ] 5.3 Sicherstellen, dass der dauerhafte Vertrag `openspec/contracts/openapi.yaml`, Laufzeitverhalten, Gherkin und Specs übereinstimmen; Hauptspec auf diesen nach Archivierung weiterhin gültigen Pfad verweisen lassen, OpenSpec strict validieren und `git diff --check` ausführen.
- [ ] 5.4 Tatsächliche lokale und CI-Ergebnisse getrennt berichten; OpenSpec-Hauptspecs erst nach Freigabe synchronisieren und Change nicht ohne Freigabe archivieren.
- [ ] 5.5 Umsetzung unabhängig von der implementierenden Person gegen freigegebene Spezifikation, Vertrag, Tests und Sicherheitsgrenzen reviewen lassen; Ergebnis und offene Findings im Implementierungs-PR dokumentieren, blockierende Findings vor Abnahme beheben.
