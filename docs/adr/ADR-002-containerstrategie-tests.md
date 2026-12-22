# ADR-002: Containerstrategie und Tests

- Status: Accepted
- Geltungsbereich: M0/M1-Planung

## Kontext

M1 soll auf einer frischen Entwicklungsmaschine ohne lokal installiertes Maven, Node.js oder PostgreSQL startbar und sicher testbar sein.

## Entscheidung

- Docker Compose startet den vollständigen lokalen MVP. Build-Tools laufen bei Bedarf im Container; Konfiguration bleibt extern, Daten liegen persistent in PostgreSQL. Keine Kubernetes-Ressourcen oder -Abhängigkeiten.
- Der unauthentifizierte M1-Zugriff ist auf die lokale Entwicklungsmaschine begrenzt. Es gibt keine Produktionsdaten oder Produktivbereitstellung.
- Backend-Integrationstests nutzen Testcontainers mit echter, verwerfbarer PostgreSQL und synthetischen Daten. Testdaten lassen sich gezielt zurücksetzen; normale Anwendungsneustarts erhalten sie.
- Mindestens ein lokaler Cucumber-Akzeptanztest deckt den M1-Listenslice über UI, REST-API und Datenbank ab. M1-GitHub-Actions bleibt auf Backend-Build, Frontend-Build und Frontend-Tests beschränkt.
- Container und Konfiguration bleiben portierbar; ein späterer Plattformwechsel wird erst bei Bedarf geplant.

## Folgen und Alternativen

Wegwerfbare Datenbanktests sind langsamer als Mocks, prüfen aber PostgreSQL-Verhalten realistisch. Nur lokale Isolation statt Authentifizierung ist ausschließlich für den synthetischen M1-MVP zulässig. Keine dauerhafte Testdaten-Cache-Abhängigkeit.

## Referenzen

- [Docker Compose](https://docs.docker.com/compose/)
- [Testcontainers for Java](https://java.testcontainers.org/)
- [Cucumber JVM](https://github.com/cucumber/cucumber-jvm)
