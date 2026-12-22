# Offline List Sync

## Purpose

Definiert den späteren Offlinevertrag für Listeneinträge, ohne Offlinebetrieb oder Synchronisation in M0/M1 vorauszusetzen.

## Requirements

### Requirement: OS-01 Offlineänderungen sind auf Listeneinträge beschränkt
Bei fehlender Verbindung SHALL die spätere Offlinefunktion synchronisierte Listen anzeigen sowie Listeneinträge hinzufügen, bearbeiten, abhaken und löschen können. Listenmetadaten, Rezepte und Wochenplan bleiben offline schreibgeschützt.

#### Scenario: Listeneintrag wird offline bearbeitet
- **GIVEN** ein synchronisierter Listenbestand und keine Verbindung
- **WHEN** ein Benutzer einen Listeneintrag ändert und die App neu lädt
- **THEN** bleibt die Änderung lokal verfügbar und als ausstehend erkennbar

### Requirement: OS-02 Offlineoperationen bleiben kontogebunden und idempotent
Die spätere Offlinefunktion SHALL Mutation und Outbox-Auftrag atomar und kontogebunden speichern. Ausstehende Änderungen SHALL Sitzungsablauf überstehen und ausschließlich nach erneuter Anmeldung desselben Kontos übertragen werden. Operationen SHALL explizite Zielwerte und eindeutige IDs verwenden; identische Wiederholungen wirken nur einmal und dieselbe ID mit abweichendem Inhalt wird abgelehnt.

#### Scenario: Offlineänderung bleibt nach Sitzungsablauf sicher
- **GIVEN** Konto A hat eine ausstehende Offlineänderung
- **WHEN** A's Sitzung abläuft und später Konto B oder A erneut angemeldet ist
- **THEN** bleibt die Änderung erhalten und wird nur nach erneuter Anmeldung von A übertragen

#### Scenario: Mutation und Auftrag bleiben gemeinsam erhalten
- **GIVEN** ein Listeneintrag wird offline geändert
- **WHEN** die lokale Speicherung abgeschlossen ist
- **THEN** sind Mutation und zugehöriger Outbox-Auftrag gemeinsam dauerhaft gespeichert

#### Scenario: Wiederholte Operation wirkt nur einmal
- **GIVEN** eine Operation wurde serverseitig verarbeitet, aber ihre Antwort ging verloren
- **WHEN** derselbe Auftrag mit identischer ID erneut eintrifft
- **THEN** liefert der Server dasselbe Ergebnis ohne doppelte Wirkung

#### Scenario: Operations-ID wird mit anderem Inhalt wiederverwendet
- **GIVEN** eine Operations-ID wurde bereits mit einem Payload verarbeitet
- **WHEN** derselbe Schlüssel mit verändertem Payload eintrifft
- **THEN** lehnt der Server die Operation ab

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
