# Spec Delta

## Purpose

Beschreibt die Identitäts- und Sicherheitsgrenzen des Essensplaners, insbesondere die Google-Anmeldung, die Gleichstellung der Haushaltsbenutzer und die fachlich getrennte Administration.

## ADDED Requirements

### Requirement: Anmeldung erfolgt ausschließlich über freigegebenes Google OIDC
Die Anwendung SHALL Google OpenID Connect für die Anmeldung verwenden, SHALL keine lokalen Passwörter oder öffentliche Selbstregistrierung anbieten und SHALL unbekannte oder gesperrte Identitäten von Fachinhalten fernhalten.

#### Scenario: Nicht freigegebene Identität meldet sich an
- **GIVEN** ein gültiges Google-Konto ohne lokale Freigabe
- **WHEN** dieses Konto den Login abschließt
- **THEN** erhält es keinen Zugriff auf Haushaltsinhalte und wird nicht automatisch als aktives Mitglied angelegt

### Requirement: USER- und ADMIN-Berechtigungen sind getrennt
Die zwei gleichberechtigten USER-Konten SHALL gemeinsame Haushaltsinhalte verwalten können; ADMIN SHALL ausschließlich Administrationsfunktionen und keinen fachlichen Zugriff besitzen.

#### Scenario: Rolle greift auf fremden Bereich zu
- **GIVEN** ein angemeldetes ADMIN- oder USER-Konto
- **WHEN** es einen Endpunkt der jeweils nicht erlaubten Berechtigungsgrenze aufruft
- **THEN** wird der Zugriff serverseitig abgelehnt und kein geschützter Inhalt offengelegt

### Requirement: Autorisierung gilt für jedes Objekt
Jeder Lese- und Schreibzugriff auf Haushaltsdaten, Bilder und Synchronisationsvorgänge SHALL serverseitig aktive Rolle und Haushaltsmitgliedschaft prüfen.

#### Scenario: Objekt-ID eines anderen Haushalts wird verwendet
- **GIVEN** ein authentifizierter Benutzer ohne Mitgliedschaft im referenzierten Haushalt
- **WHEN** er dessen Objekt oder Bild anfordert
- **THEN** erhält er keine fachlichen Inhalte

### Requirement: Anwendungssitzungen sind sicher und widerrufbar
Die Anwendung SHALL serverseitige Sitzungen mit Secure-, HttpOnly- und geeignetem SameSite-Cookie, CSRF-Schutz für schreibende Requests sowie Widerruf bei Sperre oder Abmeldung verwenden; Authentisierungstoken SHALL nicht in LocalStorage abgelegt werden.

#### Scenario: Sitzung wird widerrufen
- **GIVEN** eine aktive Anwendungssitzung eines gesperrten Kontos
- **WHEN** die Sperre wirksam wird
- **THEN** kann die Sitzung keine weiteren geschützten Anfragen ausführen

### Requirement: Zugangsdaten und private Inhalte bleiben aus öffentlichen Artefakten fern
Secrets, persönliche Haushaltsdaten und private Infrastrukturdetails SHALL nicht in öffentliche Repositorydateien oder technische Logs gelangen.

#### Scenario: Änderung enthält vertrauliche Werte
- **GIVEN** ein öffentlicher Commit oder Logeintrag wird erstellt
- **WHEN** er geprüft wird
- **THEN** enthält er weder Zugangsdaten noch Session-Tokens oder Haushaltsinhalte
