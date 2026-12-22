# Essensplaner

- `docs/product-concept.md` beschreibt verbindliche Produktanforderungen und Roadmap; OpenSpec-Changes konkretisieren sie. Bei Widersprüchen dokumentiere die Entscheidung statt Anforderungen doppelt zu pflegen.
- M0 ist Architekturplanung ohne Anwendungscode. Reihenfolge: M0 Architektur, M1 technischer MVP samt minimaler CI, M2 Google Stitch, M3 Build-Pipeline-Ausbau, danach Features. Kein Kubernetes-Deployment.
- Verbindlicher Stack: modularer Monolith, Java 25 LTS/Spring Boot/Maven Wrapper, Vue 3/TypeScript/Vite, PostgreSQL/Flyway und REST. Versionierungsstrategie in M0 festlegen; stabile, kompatible konkrete Versionen spätestens vor M1 anhand offizieller Dokumentation fixieren.
- Lokaler Anwendungsstart erfolgt vollständig über Docker Compose, ohne lokal installierte Maven-, Node- oder PostgreSQL-Umgebung. Container und Konfiguration portierbar halten, ohne Kubernetes-Komplexität vorzuziehen.
- Testcontainers mit echter, isolierter PostgreSQL und synthetischen Wegwerfdaten; keine Produktionsressourcen und keine Abhängigkeit von dauerhaftem Testdaten-Cache. Akzeptanzkriterien knapp in Gherkin; mit Cucumber ausführbar umsetzen, sobald die Funktion entwickelt wird.
- M1-CI ist auf Backend-Build, Frontend-Build und Frontend-Tests beschränkt. Weitere Backend-, Integrations- und Akzeptanztests laufen zunächst lokal.
- Google OIDC, Rollen, Offline-Funktionalität und Synchronisation bleiben Produktanforderungen, werden aber nicht in M0/M1 implementiert. Keine produktive Nutzung ohne Authentifizierung.
- Library First, kostenlose Optionen zuerst, KISS/YAGNI; keine unnötigen Eigenimplementierungen oder Abhängigkeiten. Context7 für aktuelle Bibliotheksdokumentation. UI-Bibliothek erst nach Google Stitch auswählen.
- Zwei gleichberechtigte Haushaltsbenutzer und ein separater Admin ohne Zugriff auf Haushaltsinhalte; jeden Objekt- und Bildzugriff serverseitig autorisieren. Keine Haushaltsdaten extern ohne dokumentierte Datenschutzprüfung und Freigabe.
- Öffentliches Repository: keine Credentials, persönlichen Haushaltsdaten oder privaten Infrastrukturdetails. Produktivdeployment manuell; Tests niemals gegen Produktionsdatenbanken oder Produktionskonten.
