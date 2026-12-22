# Spec Delta

## Purpose

Bewahrt die Sicherheitsgrenze zwischen den zwei gleichberechtigten Haushaltsbenutzern und einem separaten Administrator, ohne Authentifizierung vor dem dafür vorgesehenen Meilenstein umzusetzen.

## ADDED Requirements

### Requirement: IS-01 Produktive Nutzung erfordert Authentifizierung
Produktiv bereitgestellte Anwendung SHALL Google OIDC und lokale Freigabe erfordern; keine produktive fachliche Nutzung darf ohne Authentifizierung möglich sein. Die Anforderung SHALL nicht als M0- oder M1-Implementierungsumfang verstanden werden.

#### Scenario: Nicht authentifizierter Zugriff auf Produktivsystem
- **GIVEN** ein nicht authentifizierter Client greift auf ein produktives Fachobjekt zu
- **WHEN** die Anfrage verarbeitet wird
- **THEN** erhält der Client keinen fachlichen Inhalt

### Requirement: IS-02 Haushaltsbenutzer und Administration bleiben getrennt
Die zwei gleichberechtigten USER-Konten SHALL gemeinsame Haushaltsinhalte verwalten können. ADMIN SHALL keinen Zugriff auf Haushaltsinhalte erhalten; alle Objektzugriffe SHALL serverseitig autorisiert werden.

#### Scenario: Rolle fordert nicht erlaubte Inhalte an
- **GIVEN** ein angemeldetes USER- oder ADMIN-Konto
- **WHEN** es einen Objektzugriff außerhalb seiner Berechtigung ausführt
- **THEN** wird der Zugriff serverseitig abgelehnt und kein Inhalt offengelegt

### Requirement: IS-03 Google-Identität wird lokal freigegeben
Die produktive Anmeldung SHALL Google OIDC verwenden, keine lokalen Passwörter oder öffentliche Selbstregistrierung anbieten und unbekannte oder gesperrte Identitäten von Fachinhalten fernhalten.

#### Scenario: Unbekanntes Konto meldet sich an
- **GIVEN** eine gültige, lokal nicht freigegebene Google-Identität
- **WHEN** sie den Anmeldevorgang abschließt
- **THEN** erhält sie keinen Zugriff und wird nicht automatisch als aktives Haushaltsmitglied angelegt

### Requirement: IS-04 Objekt-, Bild- und Synchronisationszugriffe werden autorisiert
Jeder Objekt-, Bild- und Synchronisationszugriff SHALL serverseitig aktive Rolle und Haushaltsmitgliedschaft prüfen.

#### Scenario: Geschützter Zugriff ohne passende Rolle oder Mitgliedschaft
- **GIVEN** ein Konto ohne aktive Rolle oder Haushaltsmitgliedschaft fordert ein Objekt, Bild oder Sync-Datum an
- **WHEN** der Server die Anfrage verarbeitet
- **THEN** lehnt er den Zugriff ohne Offenlegung geschützter Inhalte ab

### Requirement: IS-05 Öffentliche Artefakte enthalten keine privaten Daten
Secrets, persönliche Haushaltsdaten und private Infrastrukturdetails SHALL nicht in öffentliche Repositorydateien oder technische Logs gelangen.

#### Scenario: Änderung wird veröffentlicht
- **GIVEN** ein Repository-Artefakt oder technischer Logeintrag wird erstellt
- **WHEN** es veröffentlicht oder gespeichert wird
- **THEN** enthält es weder Zugangsdaten noch Session-Tokens oder Haushaltsinhalte

### Requirement: IS-06 Anwendungssitzungen sind sicher und widerrufbar
Die produktive Anwendung SHALL serverseitige Sitzungen mit Secure-, HttpOnly- und geeignetem SameSite-Cookie sowie CSRF-Schutz für schreibende Requests verwenden. Sperre oder Abmeldung SHALL geschützte Zugriffe beenden; Authentisierungstoken SHALL nicht in LocalStorage liegen.

#### Scenario: Gesperrte Sitzung wird erneut verwendet
- **GIVEN** eine aktive Anwendungssitzung eines gesperrten Kontos
- **WHEN** sie eine geschützte Anfrage sendet
- **THEN** wird der Zugriff abgelehnt und kein Inhalt zurückgegeben
