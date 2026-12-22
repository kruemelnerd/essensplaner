# ADR-001: Stack, Modulgrenzen und Architektur

- Status: Accepted
- Geltungsbereich: M0/M1-Planung

## Kontext

Der MVP braucht einen kleinen, reproduzierbaren Stack. Er soll spätere Features aufnehmen, ohne verteilte Dienste oder Kubernetes vorauszusetzen.

## Entscheidung

- Modularer Monolith, Backend nach Fachmodulen geschnitten; PostgreSQL ist die persistente Datenquelle.
- Java 25 LTS, Spring Boot und Maven Wrapper; Vue 3, TypeScript und Vite; PostgreSQL mit Flyway und Same-Origin REST.
- Neueste kompatible stabile GA-Versionen verwenden. Ältere Versionen brauchen eine dokumentierte Kompatibilitäts- oder Betriebsbegründung. Versionen und Lockfiles werden festgeschrieben; Patchupdates bleiben einfach. Konkrete Versionen samt offizieller Quelle und Prüfdatum werden vor M1 festgelegt.
- UI-Bibliothek erst nach dem Google-Stitch-Design wählen. OIDC, Rollen und Offline-Sync sind Produktanforderungen, aber kein M0/M1-Implementierungsumfang.

## Folgen und Alternativen

Maven Wrapper und festgeschriebene Versionen machen Builds reproduzierbar. Gradle, Microservices und vorgezogene Kubernetes-Abstraktionen werden nicht verwendet; weitere Bibliotheken benötigen einen konkreten Nutzen.

## Referenzen

- [Spring Boot System Requirements](https://docs.spring.io/spring-boot/system-requirements.html)
- [Apache Maven Wrapper](https://maven.apache.org/tools/wrapper/)
