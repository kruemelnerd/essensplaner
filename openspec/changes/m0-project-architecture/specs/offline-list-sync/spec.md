# Spec Delta

## Purpose

Definiert den Offline-Vertrag für Listeneinträge und den späteren Abgleich, damit lokale Änderungen Reloads und Sitzungsabläufe überstehen und serverseitig weder Duplikate noch wiederbelebte Daten erzeugen.

## ADDED Requirements

### Requirement: Offline-Änderungen sind auf Listeneinträge begrenzt
Bei fehlender Verbindung SHALL die App vorhandene synchronisierte Listen anzeigen und Listeneinträge lokal hinzufügen, bearbeiten, abhaken und löschen können; Listenmetadaten, Rezepte und Wochenplan bleiben schreibgeschützt.

#### Scenario: Eintrag offline bearbeiten
- **GIVEN** ein zuvor synchronisierter Listenbestand und eine nicht verfügbare Verbindung
- **WHEN** ein Benutzer einen Listeneintrag ändert
- **THEN** bleibt die Änderung nach App-Neustart lokal verfügbar und wird als ausstehend angezeigt

### Requirement: Lokale Mutation und Outbox bleiben gemeinsam erhalten
Die lokale fachliche Änderung und ihr dauerhaft gespeicherter Synchronisationsauftrag SHALL atomar gespeichert werden; ausstehende Aufträge SHALL Reload und abgelaufene Sitzung überstehen.

#### Scenario: Offline-Eintrag nach Reload übertragen
- **GIVEN** eine lokal gespeicherte Mutation in der Outbox
- **WHEN** die App neu geladen wird oder die Sitzung abläuft
- **THEN** bleibt die Mutation kontogebunden erhalten und wird erst nach erneuter Anmeldung desselben Kontos übertragen

### Requirement: Synchronisation verarbeitet Operationen idempotent
Jede Änderung SHALL eine eindeutige Operations-ID und explizite gewünschte Feldwerte verwenden; identische Wiederholungen SHALL dasselbe Ergebnis liefern und abweichender Inhalt mit derselben ID SHALL abgelehnt werden.

#### Scenario: Antwort nach Speicherung geht verloren
- **GIVEN** eine serverseitig gespeicherte Operation mit Operations-ID
- **WHEN** der Client dieselbe Operation mit identischem Inhalt erneut sendet
- **THEN** liefert der Server das gespeicherte Ergebnis ohne doppelte fachliche Wirkung

### Requirement: Konflikte folgen serverseitiger Schreibreihenfolge
Normale Feldänderungen SHALL nach serverseitiger Annahmereihenfolge Last-write-wins behandeln; unabhängige Feldänderungen SHALL erhalten bleiben, und gelöschte Einträge SHALL durch alte Updates nicht wiederhergestellt werden.

#### Scenario: Unterschiedliche Felder werden offline und online geändert
- **GIVEN** zwei Änderungen an verschiedenen Feldern desselben Eintrags
- **WHEN** beide Änderungen serverseitig angenommen werden
- **THEN** bleiben beide Feldänderungen bestehen

#### Scenario: Gelöschter Eintrag wird offline bearbeitet
- **GIVEN** ein Eintrag wurde serverseitig gelöscht und ein Gerät hält noch eine ältere Änderung
- **WHEN** das Gerät diese Änderung synchronisiert
- **THEN** wird der gelöschte Eintrag nicht wieder angelegt und der Konflikt verständlich gemeldet

### Requirement: Service-Worker-Caches schützen authentifizierte Daten
Die PWA SHALL App-Shell und versionierte Assets offline verfügbar machen, aber authentifizierte API-Antworten oder Sitzungsdaten nicht unkontrolliert im Service-Worker-Cache speichern.

#### Scenario: App wird offline geöffnet
- **GIVEN** die App-Shell wurde zuvor geladen
- **WHEN** das Gerät keine Netzwerkverbindung hat
- **THEN** bleibt die Anwendungsshell verfügbar, ohne geheime Sitzungsdaten aus einem unkontrollierten Cache auszuliefern
