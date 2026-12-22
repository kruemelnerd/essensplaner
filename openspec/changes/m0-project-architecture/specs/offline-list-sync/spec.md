# Spec Delta

## Purpose

Definiert den späteren Offlinevertrag für Listeneinträge, ohne Offlinebetrieb oder Synchronisation in M0/M1 vorauszusetzen.

## ADDED Requirements

### Requirement: OS-01 Offlineänderungen sind auf Listeneinträge beschränkt
Bei fehlender Verbindung SHALL die spätere Offlinefunktion synchronisierte Listen anzeigen sowie Listeneinträge hinzufügen, bearbeiten, abhaken und löschen können. Listenmetadaten, Rezepte und Wochenplan bleiben offline schreibgeschützt.

#### Scenario: Listeneintrag wird offline bearbeitet
- **GIVEN** ein synchronisierter Listenbestand und keine Verbindung
- **WHEN** ein Benutzer einen Listeneintrag ändert und die App neu lädt
- **THEN** bleibt die Änderung lokal verfügbar und als ausstehend erkennbar

### Requirement: OS-02 Offlineoperationen bleiben kontogebunden und idempotent
Die spätere Offlinefunktion SHALL Mutation und Outbox-Auftrag gemeinsam dauerhaft speichern. Operationen SHALL explizite Zielwerte und eindeutige IDs verwenden; identische Wiederholungen wirken nur einmal und abweichender Inhalt mit gleicher ID wird abgelehnt.

#### Scenario: Gespeicherte Operation wird erneut gesendet
- **GIVEN** eine Operation wurde serverseitig verarbeitet, aber ihre Antwort ging verloren
- **WHEN** derselbe Auftrag mit identischem Inhalt erneut eintrifft
- **THEN** liefert der Server dasselbe Ergebnis ohne doppelte Wirkung

### Requirement: OS-03 Konflikte verhindern Datenverlust und Wiederbelebung
Normale Feldänderungen SHALL in serverseitiger Schreibreihenfolge gelten und unabhängige Feldänderungen erhalten. Eine gelöschte Entität SHALL nicht durch eine alte Offlineänderung wiederhergestellt werden.

#### Scenario: Offlineänderung trifft auf gelöschten Eintrag
- **GIVEN** ein Eintrag wurde serverseitig gelöscht und ein Gerät hält eine ältere Änderung
- **WHEN** das Gerät die Änderung synchronisiert
- **THEN** wird der Eintrag nicht wiederangelegt und der Konflikt verständlich gemeldet

### Requirement: OS-04 Authentifizierte Daten werden nicht unkontrolliert gecacht
Die spätere PWA SHALL App-Shell und versionierte Assets offline bereitstellen, aber authentifizierte API-Antworten und Sitzungsdaten nicht unkontrolliert im Service-Worker-Cache speichern.

#### Scenario: App-Shell wird offline geöffnet
- **GIVEN** die App-Shell wurde zuvor geladen
- **WHEN** das Gerät offline ist
- **THEN** bleibt die Shell verfügbar, ohne geschützte API- oder Sitzungsdaten aus einem unkontrollierten Cache auszuliefern
