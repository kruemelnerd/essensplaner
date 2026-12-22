# Essensplaner – Anforderungs- und Architekturkonzept

**Version:** 0.2 · Abgestimmtes Fachkonzept / technische Grundlage für M0  
**Stand:** 6. Dezember 2026  
**Zielgruppe:** Zwei Personen eines gemeinsamen Haushalts; spätere Erweiterbarkeit  
**Status:** Fachliche Entscheidungen übernommen. Verbindliche Architekturstrategie in M0; konkrete stabile Versionsnummern spätestens vor M1 festschreiben. Keine Implementierung oder Infrastrukturprüfung erfolgt.

## 1. Produktvision und Geltungsbereich

Der Essensplaner ersetzt die bisherige Nutzung von Microsoft To Do durch eine gemeinsame Haushaltsanwendung. Er verbindet beliebig anlegbare Einkaufs- und Aufgabenlisten, eine manuell gepflegte Rezeptsammlung und eine Wochenplanung mit höchstens einer Mahlzeit je Kalendertag. Beide Personen arbeiten auf demselben Datenbestand. Die App ist auf Smartphones besonders einfach zu bedienen und zunächst im LAN oder über das bestehende VPN nutzbar. Zugriff ohne VPN ist ein späteres Ziel.

### 1.1 Verbindliche Vorgaben aus der Anforderung

- Zwei Personen nutzen dieselben Inhalte; Änderungen werden zunächst beim erneuten Öffnen abgeglichen; nahezu sofortige Synchronisation bei geöffneter App ist das spätere Ziel.
- Beliebig viele selbst benannte Einkaufs- und allgemeine Aufgabenlisten; keine fest auf eine Einkaufsliste begrenzte Datenstruktur.
- Eine geplante Mahlzeit pro Tag; Tage dürfen leer bleiben.
- Rezepte zunächst manuell erstellen und bearbeiten; spätere Erweiterungen ermöglichen.
- Zutaten einzeln, als gesamtes Rezept und für eine komplette Woche in eine Einkaufsliste übernehmen.
- Zunächst LAN/VPN; später optional Cloudflare Tunnel für Zugriff ohne VPN. Keine Migration aus Microsoft To Do.

### 1.2 Verbindliche Produkt- und Architekturleitplanken

- Zwei gleichberechtigte normale Benutzerkonten für einen gemeinsamen Haushalt; separates Administratorkonto ohne fachliche Zugriffsrechte. Google als OIDC-Provider, keine eigene Passwortverwaltung.
- PWA, Proxmox mit Docker Compose, eigene PostgreSQL-Instanz; Deutsch, Montag–Sonntag, Zeitzone Europe/Berlin als technischer Default.
- Standardportionenzahl für neue Rezepte und geplante Mahlzeiten: 1. Standard-Einkaufsliste gemeinsam wählbar.
- Offline insbesondere Listen ansehen und abhaken; einzelne Listeneinträge auch hinzufügen, bearbeiten, löschen. Listenmetadaten, Rezepte und Wochenplan nur online bearbeiten.
- Library First, Configuration before Code, KISS und YAGNI. Kostenlose geeignete Lösungen zuerst prüfen; kostenlose externe Dienste zulässig. Kostenpflichtige Optionen mit erheblichem Einsparpotenzial dürfen vorgeschlagen, aber nicht ohne Freigabe eingebunden werden.
- Öffentliches Repository; minimale CI in M1, Build-Pipeline-Ausbau in M3. Produktivdeployment zunächst manuell.
- OpenSpec mit OpenCode, Ponytail und Context7. Google Stitch nach M1 und vor breiter UI-Implementierung.
- Keine künstliche Produktgrenze für die Zahl der Listen; angemessene technische Schutzgrenzen sind zulässig.

### 1.3 Nicht im Umfang der Version 1.0

Webseiten-, KI- und Datei-Rezeptimport, automatische Menüvorschläge, Nährwerte, Vorratsverwaltung, wiederkehrende Aufgaben, Erinnerungen, Fälligkeiten, Unteraufgaben, private Listen, externe Freigaben, Push-Benachrichtigungen, native Apps, Microsoft-To-Do-Import, eigenständiger wiederverwendbarer Lebensmittelkatalog und automatische Produktivdeployments. Diese Funktionen dürfen ohne eigene Spezifikation nicht umgesetzt werden. Sie sind nicht grundsätzlich ausgeschlossen.

## 2. Fachliche Anforderungen

Prioritäten: MUST = für Version 1.0 erforderlich; SHOULD = erwünscht, separat priorisierbar; LATER = nicht Teil von 1.0. Alle MUST-Anforderungen sind mit einem Test oder einer überprüfbaren Abnahme zu verbinden.

### 2.1 Benutzer, Haushalt und Administration

| ID | Prio | Anforderung / Abnahmekriterium |
|---|---|---|
| HH-01 | MUST | Anmeldung über Google OpenID Connect (Authorization Code Flow, Spring Security OAuth2 Client); keine lokalen Passwörter und keine öffentliche Selbstregistrierung. Nur administrativ freigegebene Google-Identitäten erhalten Zugriff. |
| HH-02 | MUST | Zwei normale Konten gehören demselben Haushalt an und dürfen sämtliche fachlichen Inhalte lesen und bearbeiten. Kein fachlicher Unterschied zwischen beiden. |
| HH-03 | MUST | Jeder Zugriff auf Objekte, Bilder und Synchronisation prüft Rolle und Mitgliedschaft serverseitig. Fremde, gesperrte oder nicht authentifizierte Zugriffe liefern keine Inhalte. |
| HH-04 | MUST | Ein Konto kann auf mehreren Geräten angemeldet sein; Geräte arbeiten auf demselben Datenbestand. |
| HH-05 | MUST | Separates Google-Konto für die Rolle ADMIN; keine fachlichen Rechte. Kleine Administrationsoberfläche für Benutzerfreigabe, Sperren/Entsperren, Haushaltszuordnung, Widerruf von App-Sitzungen und Systemstatus. Normale Nutzer können keine Rollen oder Konten verwalten. |
| HH-06 | MUST | Initialer Administrator wird über dokumentierten sicheren Bootstrap eingerichtet; keine öffentliche Admin-Registrierung. Anmeldung unbekannter Konten führt ohne Freigabe nicht zur Anlage eines aktiven Haushaltsmitglieds. Passwort-/MFA-Verwaltung bleibt bei Google. |

Technischer Vorschlag: Einladung anhand verifizierter Google-E-Mail-Adresse, bei erster erfolgreicher Anmeldung an `issuer` + `subject` binden; E-Mail danach nicht als dauerhafte Identität verwenden. Rollen ausschließlich lokal zuweisen. Kein automatischer Rollenwechsel aufgrund von Claims oder E-Mail-Änderungen. Sicheren Admin-Bootstrap im späteren Auth-Change festlegen.

### 2.2 Listen

Ein gemeinsames Listenmodul unterstützt den Typ `SHOPPING` (Einkauf) und `TASK` (Aufgaben). Beispiele: Supermarkt, Drogerie, Baumarkt, Urlaub, Haushalt. Es gibt keine technisch separate Einkaufsliste. Alle Listen sind im Haushalt gemeinsam sichtbar.

| ID | Prio | Anforderung / Abnahmekriterium |
|---|---|---|
| LIST-01 | MUST | Liste mit Namen und Typ erstellen, umbenennen und löschen; mehrere Listen desselben Typs sind möglich. Typ bei Erstellung festlegen; Typwechsel in V1 nicht erforderlich. |
| LIST-02 | MUST | Jede Liste besitzt eigene Einträge. Eine Änderung in Liste A verändert Liste B nicht. |
| LIST-03 | MUST | Einträge per Schnellfeld und Enter/Schaltfläche hinzufügen, bearbeiten, löschen und als erledigt markieren; erledigte Einträge können wieder geöffnet werden. |
| LIST-04 | MUST | Offene und erledigte Einträge werden getrennt dargestellt; erledigte sind durchgestrichen und einklappbar. Neue Einträge stehen am Ende des offenen Bereichs. |
| LIST-05 | MUST | Einkaufslisteneinträge unterstützen optional Menge und Einheit; Aufgaben benötigen nur Titel. Freitext ist möglich (z. B. „1 Packung Hafermilch“); keine automatische Freitextanalyse in V1. |
| LIST-06 | MUST | Löschung einer ganzen Liste sowie „Erledigte entfernen“ erfordern Bestätigung. Einzelnes Löschen erfordert keine zusätzliche Bestätigung; die UI bietet eine kurze Rückgängig-Möglichkeit. |
| LIST-07 | MUST | Eine Einkaufsliste kann als gemeinsame Standardliste gewählt werden. Ohne Standard wird beim Rezepttransfer eine Auswahl angeboten; bei fehlender Einkaufsliste kann eine erstellt werden. |
| LIST-08 | MUST | Liste und Eintragsstatus werden nach Neustart und zwischen Geräten beibehalten. Leere Namen sind unzulässig. |
| LIST-09 | MUST | Listen und Einträge manuell sortieren; Listenfarbe aus einer zugänglichen Palette wählen, speichern und zwischen Geräten synchronisieren. Keine Drag-and-drop-Pflicht. |
| LIST-11 | MUST | Autovervollständigung beim Hinzufügen von Einkaufspositionen; Vorschläge aus bereits verwendeten Namen des eigenen Haushalts. Freitext bleibt jederzeit möglich, Auswahl erzeugt keinen Eintrag ohne Bestätigung. Offline Vorschläge aus lokal verfügbarem Bestand, soweit vorhanden. |
| LIST-12 | MUST | Erledigte Einträge bleiben bis zur manuellen Löschung erhalten; kein automatisches Wiederöffnen beim erneuten Einkauf. |
| LIST-13 | LATER | Einträge zwischen Listen verschieben, Listen duplizieren, Notizen und ein wiederverwendbarer Lebensmittelkatalog mit getrennten Kaufvorgängen. |
| LIST-10 | LATER | Fälligkeit, Erinnerung, Wiederholung, Priorität, Unteraufgaben, Zuweisungen und private Listen. |

### 2.3 Rezeptverwaltung

Rezepte sind vom Wochenplan unabhängig. Ein Rezept kann beliebig oft eingeplant werden. Das Datenmodell unterscheidet Rezept, geordnete Zutaten und geordnete Zubereitungsschritte; kein einzelner undurchsichtiger Rezepttext als alleinige Speicherung.

| ID | Prio | Anforderung / Abnahmekriterium |
|---|---|---|
| REC-01 | MUST | Rezeptübersicht mit Suche nach Titel; Rezept erstellen, bearbeiten, ansehen und löschen (mit Bestätigung und Referenzschutz). |
| REC-02 | MUST | Rezept enthält Titel, Basis-Portionenzahl (>0, Standard 1), geordnete Zutaten und Zubereitungsschritte. Beschreibung, Gesamtzeit und Quellenlink optional. Zutatenname verpflichtend, Menge/Einheit optional. |
| REC-03 | MUST | Ein optionales Rezeptbild kann hochgeladen, ersetzt und entfernt werden. Rezept bleibt ohne Bild voll nutzbar. |
| REC-04 | MUST | In der Rezeptansicht Portionszahl verändern und Mengen proportional anzeigen. Basisrezept ändert sich dadurch nicht. Mengenlose Zutaten bleiben mengenlos. |
| REC-05 | MUST | Einzelne Zutaten direkt und mehrere/alle Zutaten gesammelt in eine ausgewählte Einkaufsliste übertragen. |
| REC-06 | MUST | Rezeptlöschung mit bestehenden Planverweisen wird abgelehnt und verständlich erklärt; zuerst betroffene Mahlzeiten ändern oder entfernen. Keine stillen Löschkaskaden über den Wochenplan. |
| REC-07 | SHOULD | Tags, Kategorien, Favoriten, zusätzliche Suchfilter und Rezeptduplikation; erst nach V1 priorisieren. |
| REC-08 | LATER | Import aus URL/JSON, KI-Import, Nährwerte, automatisierte externe Quellen, mehrere Bilder, erweiterte Rezeptversionierung. |

Mengenberechnung: Dezimalzahlen statt binärer Gleitkommazahlen; intern keine vorzeitige Rundung, definierte Dezimalpräzision (z. B. sechs Nachkommastellen) beim Speichern/Transfer; Anzeige in deutscher Schreibweise mit sinnvoller Rundung. Keine erzwungene Ganzzahl-Rundung von Eiern oder anderen Stückangaben. Zutaten ohne Menge oder freie Einheit (z. B. Prise, nach Geschmack) bleiben als eigene Einträge verwendbar.

### 2.4 Mahlzeitenplanung

| ID | Prio | Anforderung / Abnahmekriterium |
|---|---|---|
| PLAN-01 | MUST | Wochenansicht Montag–Sonntag; heutiger Tag hervorgehoben. Vorherige/nächste Woche und Rückkehr zur aktuellen Woche. |
| PLAN-02 | MUST | Maximal ein Eintrag pro Haushalt und Kalendertag. Ein Tag kann unbelegt sein. Datenbank erzwingt Eindeutigkeit auch bei paralleler Erstellung. |
| PLAN-03 | MUST | Mahlzeit aus einem Rezept oder als Freitext anlegen (z. B. Reste, Restaurant). Freitext benötigt kein Rezept. |
| PLAN-04 | MUST | Mahlzeit bearbeiten, löschen oder auf einen anderen Tag verschieben; belegter Zieltag erfordert Bestätigung für Ersetzen oder Abbruch. Verschieben und Ersetzen sind atomar; ein belegter Zieltag darf nicht ohne bewusste Bestätigung überschrieben werden. |
| PLAN-05 | MUST | Rezeptgebundene Mahlzeit hat eigene Portionszahl (Standard 1); Klick öffnet das Rezept mit diesen Portionen. Freitext öffnet keinen Rezeptdetailbildschirm. |
| PLAN-06 | MUST | Vergangene und zukünftige Wochen bleiben abrufbar; Rezeptänderungen gelten für verknüpfte Mahlzeiten. Kein historischer Rezept-Snapshot in V1. Bereits übertragene Einkaufsdaten ändern sich nicht nachträglich. |
| PLAN-07 | MUST | Komplette ausgewählte Woche in eine Einkaufsliste übertragen. Freitexttage liefern keine Zutaten und werden in der Vorschau ausdrücklich angezeigt. |
| PLAN-08 | SHOULD | Mahlzeit oder Woche kopieren; später optional Rezeptvorschläge. |

Kalendertage werden als `LocalDate` gespeichert, nicht als UTC-Zeitstempel. Woche und „heute“ beziehen sich auf die Haushaltszeitzone. Technische Zeitstempel bleiben UTC.

### 2.5 Zutatenübernahme und Einkaufsmengen

| ID | Prio | Anforderung / Abnahmekriterium |
|---|---|---|
| BUY-01 | MUST | Einzelklick auf eine Zutat übernimmt sie in die Standardliste bzw. nach Auswahl einer Zielliste. Erfolg und Ziel werden angezeigt; Undo ist möglich, sofern seitdem keine kollidierende Änderung stattfand. |
| BUY-02 | MUST | Gesamtrezept und Wocheneinkauf besitzen eine Vorschau mit Zielliste, Mengen, ausgewählten Zutaten und ausgeschlossenen Freitexttagen. Einzelne Zutaten lassen sich abwählen. |
| BUY-03 | MUST | Mengen werden anhand der je Mahlzeit festgelegten Portionen berechnet. Dasselbe Rezept an zwei Tagen zählt zweimal. |
| BUY-04 | MUST | Gleich benannte, kompatible, offene Einkaufspositionen werden addiert. Keine Zusammenfassung mit erledigten Einträgen, allgemeinen Aufgaben oder nicht kompatiblen Einheiten. |
| BUY-05 | MUST | Einheiten g/kg und ml/l werden eindeutig umgerechnet; Stück nur mit Stück. Freie Einheiten, fehlende Mengen oder unterschiedliche Namen werden in V1 nicht automatisch zusammengeführt. Kein semantisches Matching. |
| BUY-06 | MUST | Wiederholung desselben technischen Requests erzeugt keine doppelten Einträge oder Mengen. Bewusst ausgelöster neuer Transfer bleibt möglich. Bei bereits übertragenen identifizierbaren Quellen erscheint eine Warnung; erneutes Hinzufügen muss bewusst bestätigt werden. |
| BUY-07 | MUST | Transfer wird serverseitig in einer Transaktion ausgeführt. Vorschau ist unverbindlich; relevante Quellen- und Zielversionen werden vor Bestätigung geprüft. Bei veralteter Vorschau neue Vorschau anbieten. |
| BUY-08 | MUST | Änderungen an Einkaufslistenpositionen bleiben unabhängig von Rezepten und Mahlzeiten. Änderungen oder Löschungen des Plans entfernen keine bereits übertragenen Lebensmittel. |

**Beispiele:** 500 g Kartoffeln + 1 kg Kartoffeln = 1.500 g. 500 ml Milch + 1 l Milch = 1.500 ml. 2 Stück Zwiebel + 300 g Zwiebel bleiben getrennt. „Kartoffel“ und „Kartoffeln“ bleiben zunächst getrennt. Normalisierung umfasst Unicode-Normalisierung, Trimmen, vereinheitlichte Leerzeichen und Groß-/Kleinschreibung. Keine Umrechnung über Dichte oder Packungsgrößen. In V1 bleiben Einkaufspositionen selbstständige Datensätze mit optionaler Menge und Status. Später soll ein wiederverwendbares Lebensmittelobjekt mit optionaler Mengenangabe bzw. Kaufpositionen die Liste übersichtlicher machen. Die genaue Trennung von Lebensmittelstamm und Kaufvorgang wird separat spezifiziert; kein Katalog in V1. Autovervollständigung nutzt zunächst vorhandene Namen, nicht einen neuen Produktstamm.

Transferquelle: bei Planbezug `mealPlanEntryId + ingredientId`, sonst `recipeId + ingredientId`. Transferhistorie je Zielliste dient der Warnung, nicht einer dauerhaften Sperre. Bei geänderten Mengen oder entfernten Einkaufspositionen wird nichts automatisch nachberechnet; der Benutzer entscheidet über erneute Übernahme. Bei einem direkten Transfer aus Rezeptansicht ohne Planbezug muss ein solcher Warnhinweis ggf. zusätzlich bestätigt werden. Transferdetail und Ergebnis werden revisionsbezogen protokolliert; Undo wird als eigene, atomare, versionsgeprüfte Gegenoperation umgesetzt, nicht als unbedingtes Löschen eines zusammengeführten Eintrags.

## 3. Benutzeroberfläche und Navigation

Mobile First; ein dauerhaft erreichbarer Navigationsbereich mit Start, Mahlzeiten, Rezepte und Listen. Einkaufsliste als Schnellzugriff auf Start. Desktop nutzt dieselben Funktionen mit angepasstem Layout.

| Ansicht | Inhalt und wichtigste Interaktion |
|---|---|
| Start | Heutige Mahlzeit, Standard-Einkaufsliste mit offenen Einträgen, Schnellzugriffe, Synchronisationsstatus |
| Listenübersicht | Alle Listen mit Typ und Anzahl offener Einträge, neue Liste |
| Listendetail | Offene/erledigte Einträge; Schnellfeld am unteren Rand; Bearbeiten, Abhaken, Wiederherstellen |
| Wochenplan | Sieben Tage, Woche wechseln, Mahlzeit zuordnen, Wocheneinkauf |
| Rezeptübersicht | Suche, Rezeptkarten oder kompakte Liste, neues Rezept |
| Rezeptdetail | Bild, Portionen, Zutaten mit Übernahmeindikator, Schritte |
| Rezepteditor | Strukturierte Zutaten und Schritte; Eingabevalidierung; Speichern/Abbrechen |
| Transfervorschau | Ziel, Mengen, Konflikte/Duplikatwarnungen, Auswahl und Bestätigung |
| Einstellungen | Konto, Standard-Einkaufsliste, Installationshilfe, Synchronisationsstatus |
| Administration | Separater, rollenbeschränkter Bereich: Zugang verwalten, Sessions widerrufen, Systemstatus; keine Haushaltsinhalte |

Bedienbarkeit: große Touch-Ziele (Zielgröße 44 CSS-Pixel), verständliche deutsche Labels, Tastaturbedienbarkeit, sichtbarer Fokus, Screenreader-Labels und ausreichende Kontraste. Status nicht nur durch Farbe signalisieren. Vorgeschlagener Designstandard: Hell-/Dunkelmodus ab V1, standardmäßig Systemeinstellung; Designsystem, geeignete UI-Komponentenbibliothek und visuelle Playwright-Prüfungen. Nach M1 werden mit Google Stitch Start, Listen, Wochenplan, Rezeptansichten und relevante Zustände gestaltet. Die Ergebnisse dienen als verbindliche Designreferenz für die Implementierung; keine ungeprüfte Übernahme generierten Codes. Die UI-Bibliothek wird erst danach ausgewählt. Kein unnötiger Bestätigungsdialog beim Abhaken. Offline- oder Fehlermeldungen dürfen die Liste nicht verdecken.

## 4. Architektur

### 4.1 Architekturentscheidung

Modularer Monolith, eine Backend-Instanz, eine zentrale PostgreSQL-Datenbank und eine Vue-PWA. Verbindlicher Stack: Java 25 LTS, Spring Boot, Maven Wrapper, Vue 3, TypeScript, Vite, PostgreSQL, Flyway und REST. Keine Microservices, Redis, Kafka oder Kubernetes ohne zwingenden Bedarf. Neueste kompatible stabile GA-Versionen verwenden; ältere Versionen benötigen eine dokumentierte Begründung. Versionen und Lockfiles festschreiben, Patchupdates einfach halten. M0 legt diese Strategie fest; konkrete Versionen samt offizieller Quelle und Prüfdatum werden spätestens vor M1 geprüft. Die Architektur kann weitere Mitglieder aufnehmen, ohne eine Multi-Tenant-SaaS zu implementieren.

| Ebene | Vorschlag |
|---|---|
| Frontend | Vue 3, TypeScript, Vite; weitere Bibliotheken nur bei Bedarf |
| Backend | Java 25 LTS, kompatible stabile Spring-Boot-Version, Maven Wrapper |
| Datenbank | PostgreSQL, Flyway für versionierte Migrationen |
| API | Same-Origin REST, JSON, OpenAPI 3.x; später SSE oder geeignete fertige Alternative für Live-Sync |
| Tests | Testcontainers mit PostgreSQL, Frontend-Tests; knappe Gherkin-Kriterien später ausführbar mit Cucumber |
| Betrieb | Vollständiger lokaler Anwendungsstart über Docker Compose; keine lokal installierten Maven-, Node- oder PostgreSQL-Werkzeuge nötig |
| CI (M1) | GitHub Actions: Backend-Build, Frontend-Build und Frontend-Tests |

### 4.2 Systemkontext und Bibliotheksstrategie

```mermaid
flowchart TD
    A[Smartphone A: PWA] -->|HTTPS via LAN/VPN| R[Reverse Proxy]
    B[Smartphone B: PWA] -->|HTTPS via LAN/VPN| R
    C[Admin: Browser] -->|HTTPS via LAN/VPN| R
    A & B & C <-->|OIDC Login| G[Google Identity Provider]
    subgraph Proxmox
      R --> APP[Spring Boot: Vue Assets und REST]
      APP -->|OIDC Token-Austausch| G
      APP --> DB[(PostgreSQL)]
      APP --> IMG[(Privater Bildspeicher)]
      DB --> BK[Backup]
      IMG --> BK
    end
    A --- IA[(IndexedDB A)]
    B --- IB[(IndexedDB B)]
```

Frontend als statischer Build auf derselben Origin wie die API. Datenbank und Bilder sind nicht direkt öffentlich erreichbar. Server bleibt maßgebliche Datenquelle. Cloudflare Tunnel kann später denselben HTTPS-Endpunkt ergänzen.

**Library First:** Vor Eigenentwicklung vorhandene Standardfunktionen und etablierte Bibliotheken prüfen. Kandidaten (keine Pflicht zur Installation): PrimeVue oder Vuetify für UI, Lucide für Icons, TanStack Query für Serverzustand, Dexie für IndexedDB, Vite PWA/Workbox für Service Worker, date-fns für Kalender, Jakarta Bean Validation, springdoc-openapi, Spring Session bei Bedarf, Flyway, JUnit/Testcontainers/Vitest/Playwright. Autovervollständigung über vorhandene UI-Komponente und einfache Namensabfrage, keine eigene Suchplattform. Nur nötige Abhängigkeiten installieren.

Die Sync-Evaluation erfolgt als eigenes Folge-Ticket vor Implementierung von Offline-Synchronisation. Sie vergleicht einfache REST-Aktualisierung plus lokale Persistenz mit nötigen Alternativen anhand Lizenz/Kosten, Self-hosting, Spring/PostgreSQL-Kompatibilität, Datenflüssen, Konfliktregeln und Betriebsaufwand. Kostenpflichtige Dienste nur mit Kosten/Nutzen und kostenloser Alternative vorschlagen; keine Buchung oder externe Verarbeitung von Haushaltsdaten ohne Freigabe. Kein umfangreicher PoC ohne konkreten Entscheidungsbedarf.

### 4.3 Modulstruktur

- `identity`: OIDC-Anbindung, lokale Rollen, Sitzungen, Haushalt/Mitgliedschaft und kleiner Admin-Bereich.
- `lists`: Listen, Positionen und Status.
- `recipes`: Rezepte, Zutaten, Schritte, Bilder.
- `mealplan`: Tages-/Wochenplanung und Portionen.
- `shopping`: Mengenberechnung, Vorschau, Transfer, Duplikatwarnung und Undo; orchestriert die Fachmodule.
- `sync`: Abgleich, Idempotenz, Offline-Operationen; Live-Benachrichtigung später.
- `platform`: technische Querschnittsfunktionen, Konfiguration, Fehler, Betrieb.

Package-by-feature statt eines globalen Controller-/Service-Sammelpakets. Fachregeln liegen im Backend; UI darf Vorschauen darstellen, aber nicht eigenmächtig Datenbankentscheidungen treffen. Keine zyklischen Modulabhängigkeiten; Shopping orchestriert über definierte Schnittstellen. Repository-Zugriffe bleiben modulbezogen.

## 5. Logisches Datenmodell

| Entität | Wesentliche Attribute / Beziehungen |
|---|---|
| User | id UUID, issuer, subject (gemeinsam eindeutig nach Bindung), verifiedEmail, role USER/ADMIN, enabled, timestamps; kein passwordHash |
| Household | id UUID, name, timezone, defaultShoppingListId nullable, revision bigint (optional für Live-Sync) |
| HouseholdMember | householdId, userId, eindeutige Mitgliedschaft |
| SharedList | id, householdId, name, type SHOPPING/TASK, color, position, version, createdAt, updatedAt |
| ListItem | id, listId, title, quantity nullable, unit nullable, status OPEN/DONE, position, version, createdBy, updatedBy, completedAt nullable |
| Recipe | id, householdId, title, description nullable, baseServings, totalMinutes nullable, sourceUrl nullable, imageId nullable, version |
| RecipeIngredient | id, recipeId, position, name, quantity nullable, unit nullable |
| RecipeStep | id, recipeId, position, instruction |
| RecipeImage | id, householdId, storageKey, mimeType, size, checksum |
| MealPlanEntry | id, householdId, date, recipeId nullable, freeText nullable, servings nullable, version |
| Transfer / TransferLine | id, householdId, targetListId, source reference(s), appliedQuantity, affectedItemId/reference, versions, actor, timestamp |
| ProcessedOperation | householdId, userId, operationId, requestHash, result, createdAt; uniqueness by household/user/operation |

Veränderliche Aggregate besitzen Änderungszeit und bei Bedarf eine Version (insbesondere Transfer/Undo); Änderungen an Zutaten/Schritten erhöhen die Rezeptversion. IDs sind UUIDs, offline neu erstellte Listeneinträge erhalten sie clientseitig. Zeitstempel sind serverseitig. Haushaltsgrenzen werden über Fremdschlüssel/Constraints soweit sinnvoll und immer über Autorisierung gesichert. Eindeutigkeit `household_id, date` im Wochenplan; CHECK für entweder Rezept oder Freitext, und gültige Portionen bei Rezept. Positive Mengen, erlaubte Typen/Status, Längenlimits und Fremdschlüssel. Standardliste muss zum Haushalt gehören und Typ SHOPPING haben; Löschung entfernt auch ihre Standardreferenz. Kein allgemeiner Soft-Delete-Zwang: physische Löschung mit eindeutigem Not-found bei alten Offline-Operationen, keine Wiederbelebung durch Upsert. Undo nur über definierte Operation mit notwendigen Daten. Transferhistorie behält Referenz-IDs als Audit-/Warninformationen auch nach Löschung der Quelle; keine restriktive FK auf gelöschte Quelle.

```mermaid
erDiagram
    USER ||--o{ HOUSEHOLD_MEMBER : belongs
    HOUSEHOLD ||--o{ HOUSEHOLD_MEMBER : has
    HOUSEHOLD ||--o{ SHARED_LIST : owns
    SHARED_LIST ||--o{ LIST_ITEM : contains
    HOUSEHOLD ||--o{ RECIPE : owns
    RECIPE ||--o{ RECIPE_INGREDIENT : contains
    RECIPE ||--o{ RECIPE_STEP : contains
    HOUSEHOLD ||--o{ MEAL_PLAN_ENTRY : plans
    RECIPE o|--o{ MEAL_PLAN_ENTRY : references
    SHARED_LIST ||--o{ TRANSFER : receives
    TRANSFER ||--o{ TRANSFER_LINE : contains
    HOUSEHOLD ||--o{ PROCESSED_OPERATION : records
```

## 6. Synchronisation und Offline-Betrieb

### 6.1 Online-Synchronisation – stufenweise

**SYN-01 (MUST ab M4):** Server ist führend; Änderungen werden einzeln gespeichert. Beim erneuten Öffnen bzw. Vordergrundwechsel wird der aktuelle Serverstand geladen. Kein Upload eines kompletten alten Clientsnapshots. Manuelles Aktualisieren ist möglich.
**SYN-02 (MUST ab M7):** Nach erneuter Verbindung werden ausstehende Offline-Änderungen übertragen und danach aktuelle Daten geladen. Fehler und ausstehende Änderungen werden angezeigt.
**SYN-03 (Zielausbau):** Automatischer Änderungsabgleich bei zwei gleichzeitig geöffneten Apps, bevorzugt mit vorhandener Bibliothek bzw. SSE als schlanker Benachrichtigung. Bei Unterbrechung wird der Serverstand erneut geladen; keine Zustellungsgarantie bei geschlossener App.
**SYN-04 (Zielausbau):** Falls Revisionen eingesetzt werden, müssen sie transaktional zum Datenstand passen; ältere Antworten dürfen neuere Daten nicht überschreiben. Keine aufwendige Änderungslog-Infrastruktur ohne Bedarf.
**SYN-05 (Zielausbau):** 95 % bestätigter Online-Änderungen bei stabiler Verbindung innerhalb von zwei Sekunden auf dem zweiten geöffneten Gerät sichtbar. Kein Release-Blocker für das anfängliche MVP; eigener Ausbau nach V1 bzw. früher bei geringem Aufwand und separater Freigabe.

Anfangs reicht ein normaler autorisierter REST-Abruf. Keine Pflicht für SSE, Revisionsendpunkte oder eine eigene Replikationsplattform in M1–M3.

### 6.2 Offline-Funktionsumfang

| Aktion | Online | Offline nach vorherigem Login und Synchronisation |
|---|---|---|
| Vorhandene Listen ansehen | Ja | Ja |
| Listeneintrag hinzufügen/bearbeiten/abhaken/löschen | Ja | Ja, mit Warteschlange |
| Neue Liste anlegen, Liste umbenennen/löschen | Ja | Nein in V1 |
| Rezept/Wochenplan ansehen | Ja | Letzter synchronisierter Datenstand (Bild ggf. nicht verfügbar) |
| Rezept/Wochenplan ändern | Ja | Nein in V1 |
| Zutatenübernahme | Ja | Nein in V1; verständliche Meldung |
| Erstanmeldung | Ja | Nein |

**SYN-06:** Service Worker hält App-Shell und versionierte Assets verfügbar; IndexedDB bzw. eine evaluierte Bibliothek speichert fachlichen Cache und dauerhafte ausstehende Änderungen je Konto/Haushalt. Lokale Mutation und Outbox-Eintrag werden atomar gespeichert, bevor UI sie als lokal gespeichert darstellt. Kein unkontrollierter Service-Worker-Cache für authentifizierte API-Responses oder Sessions.  
**SYN-07:** Jede Operation trägt `operationId`, Entität, explizite gewünschte Änderung (kein Toggle), Payload und nur dort eine Basisversion, wo fachlich notwendig (z. B. Transfer/Undo). Offline-Operationen werden in Reihenfolge übertragen; letzte serverseitig akzeptierte Feldänderung gewinnt. Ausstehende lokale Änderungen bleiben bis zur Bestätigung sichtbar; andere Felder werden nicht aus einem alten Snapshot überschrieben.  
**SYN-08:** Server verarbeitet idempotent: gleiche Operation-ID plus gleicher Inhalt liefert ursprüngliches Ergebnis; gleiche ID mit anderem Inhalt wird abgelehnt. Operation und Ergebnis werden atomar gespeichert. Aufbewahrung in V1 dauerhaft (geringes Volumen); spätere Begrenzung nur mit expliziter Offline-Frist/Sicherheitskonzept. Client entfernt Outbox-Eintrag erst nach bestätigtem ACK, auch bei verlorenem HTTP-Response kein doppeltes Hinzufügen.  
**SYN-09:** Automatischer Retry mit exponentiellem Backoff bei Netzwerk-/temporären Serverfehlern. Dauerhafte Fehler sind sichtbar, nicht still verworfen. Bei 401 oder abgelaufener Sitzung bleiben ausstehende Operationen im kontogebundenen Speicher und werden erst nach erneuter Anmeldung desselben Kontos übertragen. Bei explizitem Logout mit Pending-Operationen Auswahl: online synchronisieren, Abmeldung abbrechen oder lokal verwerfen (mit Warnung). Bei erfolgreichem Logout werden fachlicher Cache und Outbox dieses Kontos entfernt.  
**SYN-10:** Status: aktuell / synchronisiert gerade / offline mit Anzahl ausstehender Änderungen / Konflikt oder Fehler. Synchronisation beim Öffnen, Vordergrundwechsel und bei Netzrückkehr ist Pflicht, Background Sync nur progressive Erweiterung. Browser-Speicher kann gelöscht werden; persistente Speicherung anfragen, nicht als Garantie versprechen. Offline kann eine serverseitige Kontosperre erst bei erneuter Verbindung erkannt werden; lokale Daten sind dem Geräteschutz anvertraut.

### 6.3 Konfliktregeln

Grundsatz: **Last-write-wins (LWW)** nach serverseitiger Speicherreihenfolge, nicht nach Geräteuhr. Bei widersprüchlichen Änderungen desselben Feldes gewinnt die zuletzt akzeptierte Mutation; keine Konfliktdialoge für normale Bearbeitungen. Einfache feldbezogene Updates bevorzugen, unabhängige Änderungen erhalten. Bewusst akzeptiert: Eine später synchronisierte Offline-Änderung kann eine neuere Online-Änderung desselben Feldes überschreiben.

| Parallelaktion | Regel |
|---|---|
| Beide fügen unterschiedliche Lebensmittel hinzu | Beide bleiben erhalten. |
| Beide haken denselben Eintrag ab | Ergebnis DONE; explizite Statuswerte, kein Toggle. |
| Eine Person hakt ab, andere bearbeitet Titel | Beide Feldänderungen bleiben erhalten. Bei demselben Feld gewinnt der letzte serverseitige Schreibvorgang. |
| A löscht, B bearbeitet offline | Kein Wiederanlegen durch Update; verständlicher Fehler, optional bewusst neu anlegen. |
| Beide ändern dasselbe Rezept oder denselben Tag | Letzte akzeptierte Änderung gewinnt; maximal ein Tageseintrag; explizite Bestätigung beim Verschieben auf belegten Tag bleibt erforderlich. |
| Beide übertragen Zutaten in dieselbe Liste | Atomarer Transfer, keine verlorene Mengenaddition; veraltete Vorschau erneut anzeigen. |
| Antwort geht nach Speichern verloren | Dieselbe Operation-ID bestätigt dasselbe Ergebnis, keine Duplikate. |

Keine CRDTs, keine Drei-Wege-Zusammenführung, kein Event Sourcing. Versionsprüfungen nur für fachliche Schutzregeln (z. B. veraltete Transfervorschau, Undo), nicht als allgemeines Konfliktmodell.

## 7. API-Konzept

Routen unter `/api/v1`. Beispielhafte Verträge vor Implementierung des jeweiligen Features mit OpenAPI verbindlich definieren. Autorisierung und CSRF für sämtliche schreibenden Requests, auch Sync. IDs aus URL sind keine Autorisierungsnachweise.

| Methode / Pfad | Zweck |
|---|---|
| Spring Security OIDC-Login/Callback; POST /auth/logout, GET /auth/me | Google-Anmeldung, lokale Abmeldung, aktueller Benutzer; Standard-Framework-Routen nutzen |
| GET/POST/PATCH /admin/users … | Nur ADMIN: Freigabe, Sperren, Haushaltszuordnung, Session-Widerruf (konkrete Routen im Auth-Change) |
| GET /admin/status | Nur ADMIN: minimaler Systemstatus ohne Fachinhalte |
| GET /household | Haushalt, Einstellungen und Standardliste |
| PATCH /household | Haushaltspräferenzen |
| GET/POST /lists | Listen abrufen/anlegen |
| PATCH/DELETE /lists/{id} | Liste bearbeiten/löschen |
| GET/POST /lists/{id}/items | Einträge abrufen/anlegen |
| PATCH/DELETE /lists/{id}/items/{itemId} | Eintrag bearbeiten/löschen; Status als expliziter Wert |
| POST /lists/{id}/clear-completed | Erledigte entfernen (nur bestätigte Menge/Version) |
| GET/POST /recipes | Rezepte abrufen/anlegen |
| GET/PATCH/DELETE /recipes/{id} | Rezept lesen/bearbeiten/löschen |
| PUT/DELETE /recipes/{id}/image | Bild verwalten; authentifizierter Bildabruf |
| GET /meal-plan?weekStart=2026-11-23 | Woche lesen |
| PUT/DELETE /meal-plan/{date} | Mahlzeit anlegen/ersetzen/löschen |
| POST /meal-plan/move | Atomar verschieben, beide Tageszustände prüfen |
| POST /shopping-transfers/preview | Vorschau mit Quellen-, Ziel- und Versionsbezug |
| POST /shopping-transfers | Transfer ausführen; operationId, Vorschau und Bestätigung |
| POST /shopping-transfers/{id}/undo | Versionsgeprüfte Gegenoperation |
| GET /sync/snapshot | Optionaler autorisierter Sammelabruf; normale REST-Abrufe reichen zunächst |
| GET /sync/revision | Optional für späteren Live-Abgleich |
| GET /sync/events | Optional für späteren Live-Abgleich |
| POST /sync/operations | Einzelne Outbox-Operation anwenden (gleiche Fachlogik wie REST) |

Schreiboperationen tragen operationId und nur für fachlich versionsgeschützte Vorgänge eine Basisversion. REST und Outbox teilen sich die Fachservices und Idempotenzlogik. Fehler im Problem-Details-Format mit stabilem Fehlercode und verständlicher UI-Übersetzung; HTTP-Status für 400/401/403/404/409/422/429 konsistent festlegen. Keine internen Stacktraces. Beispiel:

```json
{
  "operationId": "0de77d8b-83e4-4c80-86c0-fd3a0e6ef730",
  "type": "SET_ITEM_STATUS",
  "entityId": "934d3f5b-2054-4341-9008-bcfbe2c1b7a0",
  "baseVersion": 3,
  "payload": { "status": "DONE" }
}
```

## 8. Sicherheit, externer Zugriff und Datenschutz

### 8.1 Zugang von unterwegs

Zunächst LAN und bestehendes VPN; kein öffentlicher App-Zugriff erforderlich. Vor produktiver Authentifizierung einen Google-konformen HTTPS-Hostnamen und exakt registrierte OIDC-Redirect-URI einrichten. Für den produktiven Login sind gewöhnliche private IP-Adressen bzw. unverschlüsseltes LAN-HTTP keine geeignete Lösung. Eigene autorisierte Domain, interne DNS-Auflösung und vertrauenswürdiges TLS-Zertifikat prüfen (z. B. DNS-basierte Zertifikatsvalidierung); Erreichbarkeit vom Smartphone per VPN testen. Google benötigt Internet für den Online-Login, der Browser muss den Callback erreichen; ein öffentlich erreichbares App-Backend ist dafür nicht grundsätzlich erforderlich. Lokale Entwicklungsumgebung darf Googles dokumentierte localhost-Ausnahme nutzen. HTTPS ist auch Voraussetzung für PWA-Service-Worker auf Endgeräten.

Später (M9, niedrige Priorität): Cloudflare Tunnel über eigene Domain, ausgehender Connector ohne eingehende Router-Portfreigabe. Google-Login bleibt zwingend. Cloudflare kann bei üblicher TLS-Terminierung HTTP-Inhalte verarbeiten; keine öffentlichen Caches für private Daten. Proxmox-Management, Datenbank und interne Endpunkte nicht exponieren. Separaten Sicherheits- und PWA-Test vor Freigabe durchführen. Domain, DNS, Zertifikate und tatsächliche VPN-/Tunnelkonfiguration sind noch nicht verifiziert.

### 8.2 Sicherheitsanforderungen

- SEC-01: HTTPS durchgängig bis zum vertrauenswürdigen Endpunkt, sichere Origin-Verbindung (lokaler isolierter Transport oder validiertes TLS), HSTS nach Domainprüfung, sichere Header/CSP; keine deaktivierte Zertifikatsprüfung als Standard.
- SEC-02: Google OIDC über Spring Security OAuth2 Client, serverseitiger Authorization Code Flow mit Framework-Validierung von State, Nonce, Token-Signatur, Issuer und Audience; PKCE soweit vom gewählten Framework/Flow unterstützt. Nur notwendige Login-Scopes (`openid`, `email`, optional `profile`); keine Google-API-Berechtigungen oder Refresh-Tokens ohne Bedarf. Lokale Zulassung und Rolle separat prüfen; keine Passwörter oder öffentliche Registrierung. Login-Rate-Limit und generische Fehlerantworten.
- SEC-03: Spring Security mit serverseitiger Session und Secure/HttpOnly/SameSite-Cookie; CSRF-Schutz auch für SPA, Session-ID-Rotation, dokumentierte Ablaufzeiten; keine Auth-Tokens im LocalStorage. Laufzeiten, Widerruf und nötige Persistenz werden im Auth-/Session-Folge-Ticket festgelegt und getestet.
- SEC-04: Alle Fach- und gegebenenfalls SSE-Endpunkte prüfen aktive USER-Rolle und Haushaltsmitgliedschaft; Admin-Endpunkte ausschließlich ADMIN. Sperre und Rollenänderung widerrufen App-Sitzungen. Lang laufende SSE-Verbindungen bei Logout/Sperre/Ablauf schließen oder regelmäßig revalidieren. Rate-/Größenlimits auch für Uploads und Streams.
- SEC-05: Bilder nur authentifiziert; Dateigröße vorgeschlagen max. 5 MB, tatsächliches Bildformat JPEG/PNG/WebP und Dekodierbarkeit prüfen, Pixelgrenze, Metadaten entfernen, zufällige Dateinamen, kein SVG/HTML. Temporäre und verwaiste Dateien kontrolliert bereinigen.
- SEC-06: Kein Telemetrie-/Analytics-Dienst in V1; keine Passwörter, Session-Tokens oder Rezept-/Listeninhalte in technischen Logs. Keine API-Inhalte im öffentlichen CDN-Cache; Cache-Control passend konfigurieren. Bei späterem SSE-Einsatz nicht puffern, Keepalive/Timeouts am Proxy prüfen.
- SEC-07: Secrets außerhalb des Git-Repositories, least privilege für DB/Container/CI, nicht-root Container, Dependency- und Image-Scans, dokumentierte Aktualisierung. Keine unnötige Internetexposition der Infrastruktur.

## 9. Betrieb und nichtfunktionale Anforderungen

| ID | Ziel / Überprüfung |
|---|---|
| NFR-01 | Mobile Bedienbarkeit ab 360 CSS-Pixel Breite, keine horizontale Scrollpflicht; Android/Chrome und iOS/Safari sowie Desktop testen. |
| NFR-02 | Listeninteraktion lokal unmittelbar; Ziel <200 ms sichtbare Rückmeldung, Serverbestätigung gesondert. Online-Sync-Ziel aus SYN-05 gilt für den späteren Live-Ausbau. |
| NFR-03 | Repräsentativer Testbestand: 50 Listen, 2.000 Listeneinträge, 500 Rezepte; initiale Snapshot-Größe und Startzeit messen, Bilder separat laden. Keine harte Produktobergrenze aus Testwerten ableiten. |
| NFR-04 | Neustart oder Deployment erhält Daten; Flyway-Migrationen getestet, kein automatisches Löschen oder Neuerzeugen der Prod-DB. |
| NFR-05 | Tägliches Backup von DB und privatem Bildspeicher; gemeinsame konsistente Sicherung (kurzes Schreibfenster sperren oder konsistentes Verfahren), verschlüsselte Kopie außerhalb des Proxmox-Hosts. Vorschlag: 14 tägliche und 4 wöchentliche Sicherungen. |
| NFR-06 | Ziel RPO <=24 h und RTO <=2 h, erst nach realem Restore-Test als erreicht markieren. Wiederherstellung inkl. Bildern, Listen und Login auf Testinstanz prüfen. |
| NFR-07 | Health/Readiness intern, strukturierte Fehlerlogs, Backup-Erfolg und Speicherplatz überwachen; keine Management-Endpunkte öffentlich. |
| NFR-08 | Bei Serverausfall lokal gespeicherte Listen nutzbar; neue Geräte ohne vorherigen Sync benötigen Server. Kein Hochverfügbarkeitsversprechen. |
| NFR-09 | Installierbare PWA mit Manifest, Icons und Service Worker; Updates ohne Verlust ausstehender Operationen; IndexedDB-Migrationen getestet. |

CI/CD: öffentliches GitHub-Repository. M1-CI ist auf Backend-Build, Frontend-Build und Frontend-Tests begrenzt; weitere Backend-, Integrations- und Akzeptanztests laufen zunächst lokal. M3 baut die Pipeline aus. Kein automatisches Produktivdeployment nach Merge; Produktivdeployment bleibt manuell.

Deployment: separate Compose-Profile/Umgebungen für Dev und Prod; separate DB und Secrets. Build einmal in CI, Image mit Commit/Release-Tag und nach Möglichkeit Digest referenzieren. Geprüfte Migrationen vor Freigabe; Update zunächst manuell, mit Backup, Readiness und dokumentiertem Rollback. Bei inkompatibler DB-Migration ist Image-Rollback allein nicht ausreichend; Restore-Plan erforderlich. Hardwarebedarf erst nach Messung auf dem vorhandenen Host verbindlich festlegen; keine Inventarprüfung durchgeführt.

## 10. Tests und Abnahmekriterien

| ID | Szenario / erwartetes Ergebnis |
|---|---|
| AC-01 | Zwei isolierte Browser-Kontexte A/B, getrennte Konten. A erstellt Liste, B sieht sie nach erneutem Öffnen. B ergänzt Eintrag, A sieht ihn nach erneutem Öffnen und hakt ihn ab; B sieht DONE nach Abgleich. Später zusätzlich ohne Reload. |
| AC-02 | A und B bearbeiten verschiedene Einträge gleichzeitig. Beide Änderungen bleiben erhalten. |
| AC-03 | A offline, erstellt und hakt Einträge ab, lädt App offline neu. B fügt online weitere Einträge hinzu. A verbindet sich; beide sehen die Vereinigung ohne Verlust/Duplikat. |
| AC-04 | Server speichert, Antwort geht verloren, Client sendet Operation erneut. Genau ein Eintrag und genau eine Mengenänderung. |
| AC-05 | A löscht online, B bearbeitet denselben Eintrag offline. B erhält verständlichen Fehler, keine Wiederbelebung. |
| AC-06 | A/B bearbeiten dasselbe Rezeptfeld oder denselben Kalendertag. Letzte serverseitig akzeptierte Änderung gewinnt; höchstens ein Tageseintrag. |
| AC-07 | Ein Rezept für 4 Portionen mit 400 g Kartoffeln wird für 2 und 6 Portionen geplant. Vorschau ergibt 800 g plus ggf. vorhandene offene Menge; erledigte Einträge bleiben unberührt. |
| AC-08 | Eine Woche enthält Rezept- und Freitexttage; nur Rezepte liefern Zutaten. Kompatible Einheiten addieren, inkompatible getrennt. |
| AC-09 | Vorschau bei Quellenänderung ungültig; erneute Bestätigung erforderlich. Wiederholter Request idempotent; bewusster erneuter Transfer möglich. |
| AC-10 | Einzelzutat direkt übertragen und Undo; zwischenzeitlich geänderte Zielposition verhindert unbedingtes Undo. |
| AC-11 | Nicht authentifizierter/fremder Zugriff auf Liste, Rezept, Bild, Haushaltsdaten und gegebenenfalls SSE scheitert; CSRF und falsche Objekt-ID werden abgewiesen. |
| AC-12 | Session läuft bei Offline-Outbox ab; keine Daten werden anderen Konten angezeigt; erneute Anmeldung desselben Kontos ermöglicht Retry. |
| AC-13 | Server neu gestartet; erneutes Öffnen stellt aktuellen Stand wieder her. Im Live-Ausbau auch SSE-Unterbrechung testen. |
| AC-14 | Wochenwechsel an Sonntag/Montag und Sommerzeit; LocalDate bleibt korrekt. |
| AC-15 | PWA auf zwei echten Smartphones installieren; über LAN/VPN öffnen und synchronisieren; ohne VPN erst in M9 prüfen; Funkloch simulieren, App wieder öffnen. |
| AC-16 | Backup auf frischer Testinstanz wiederherstellen: Konten, Listen, Rezepte, Bilder, Wochenplan vollständig; dokumentierte Dauer. |
| AC-17 | App-Update bei ausstehenden Offline-Änderungen: Outbox bleibt erhalten und wird korrekt verarbeitet. |
| AC-18 | Freigegebene Google-Identitäten können sich anmelden; fremdes Google-Konto erhält keine fachlichen Daten. USER erreicht keine Admin-API; ADMIN keine fachlichen Daten. Sperre beendet App-Zugriff. |
| AC-19 | Listenfarbe und Reihenfolge sind nach Abgleich auf beiden Geräten gleich; Namensvorschläge beschränken sich auf den eigenen Haushalt; Freitext bleibt möglich. |
| AC-20 | Neues Rezept und geplante Mahlzeit haben 1 Portion als Standard; andere Portionen sind möglich. |
| AC-21 | Offline zuerst Liste öffnen und abhaken; Status bleibt nach Reload erhalten und wird bei Verbindung synchronisiert. |
| AC-22 | M1-CI führt Backend-Build, Frontend-Build und Frontend-Tests aus; sie löst kein Produktivdeployment aus. |

Backend-Integrationstests verwenden Testcontainers mit echter, isolierter und verwerfbarer PostgreSQL-Datenbank sowie synthetischen Testdaten; kein Test hängt von einem dauerhaften Daten-Cache ab. Fachliche Akzeptanzkriterien sind knapp in Gherkin zu formulieren und mit Cucumber ausführbar umzusetzen, sobald die jeweilige Funktion entwickelt wird. Alle automatisierten Tests verwenden ausschließlich isolierte Testdaten und Testidentitäten, niemals Produktionsressourcen.

## 11. Roadmap – vertikale, prüfbare Meilensteine

| M | Ergebnis | Abnahme / Exit-Kriterium |
|---|---|---|
| M0 Architektur | ADR-001 Stack/Modulgrenzen, ADR-002 Containerstrategie/Tests, Versionsstrategie und M1-Scope | Architektur dokumentiert; keine Anwendung oder Infrastruktur implementiert |
| M1 Technischer MVP | Synthetischer Testhaushalt, eine Liste, PostgreSQL, REST, Compose, ein Cucumber-Slice UI→API→DB und minimale CI | Daten-IDs stabil; gezielter Testdaten-Reset; normale Neustarts erhalten Daten; nur lokaler Zugriff ohne Authentifizierung; CI bleibt drei Prüfungen |
| M2 Google Stitch | Zentrale mobile Ansichten und relevante Zustände als Designreferenz | Design vor breiter UI-Implementierung; UI-Bibliothek erst danach wählen |
| M3 Build-Pipeline-Ausbau | Weitere CI-Prüfungen und Lieferprozess separat planen | Eigener Change; kein automatisches Produktivdeployment |
| M4 Authentifizierung und Haushalt | Google OIDC, zwei gleichberechtigte Nutzer, ADMIN-Grenze, Bootstrap und Session-Details | Zugriff serverseitig autorisiert; kein produktiver Betrieb ohne Authentifizierung |
| M5 Proxmox-Betrieb | Manuelles Deployment mit Docker Compose, HTTPS, Backup/Restore | Nur nach Authentifizierungs- und Sicherheitsabnahme |
| M6 Listen und Online-Sync | Erweiterte Listen und gemeinsamer Online-Datenbestand | Eigene Changes; Sync-Vertrag prüfen |
| M7 Offline-PWA und Sync | Sync-Evaluation, offline Listeneinträge und sichere Outbox | Idempotenz, Sitzungsablauf, Datenverlust- und Isolationstests |
| M8+ Rezepte, Wochenplan und Einkauf | Schrittweise Entwicklung gemäß den Fachanforderungen | Eigene Changes und Abnahmekriterien |
| M9 Cloudflare-Tunnel (niedrige Priorität) | Optionaler Zugriff ohne VPN | Eigener Sicherheits- und Mobilgerätetest |

M1 ist ein lokaler technischer MVP, keine produktive Freigabe. OIDC, Multi-User-Rollen, Offline-Funktionalität und Synchronisation bleiben verbindliche Produktanforderungen, werden aber nicht in M0/M1 implementiert. Proxmox-Deployment folgt nach Authentifizierung; Container und Konfiguration bleiben portierbar, Kubernetes wird nicht eingerichtet. Live-Sync und niedrig priorisierter Cloudflare-Zugriff sind keine MVP-Blocker.

## 12. Specification-Driven Development und Repository

OpenSpec ist verbindlich, OpenCode der Coding-Agent. Vor M1 vorhandene Installation/Integration prüfen; keine parallele Spec-Kit-Struktur. Produktkonzept bleibt Überblick und Leitplanken; OpenSpec-Spezifikationen sind die verbindliche Detailquelle für Features, Abweichungen werden bewusst entschieden.

```text
essensplaner/
  AGENTS.md
  README.md
  docs/
    product-concept.md
    adr/
    design/
    operations/
  openspec/
    specs/
    changes/
  backend/
  frontend/
  deploy/
  scripts/
  .github/workflows/
```

Pro Change: Vorschlag, fachliche Spec mit Anforderungs-IDs/Given-When-Then, kurze technische Planung und Tasks; vor Implementierung Scope bestätigen, gezielt umsetzen und testen, Review, PR/CI, anschließend OpenSpec-Specs synchronisieren und Change archivieren. Befehle entsprechend installierter OpenCode-Integration verwenden. Keine doppelte Dokumentation, keine übergroßen Changes, kein unnötiges Refactoring.

**AGENTS.md-Leitplanken:** Library First und kostenlose Lösungen zuerst; Standardframework-Funktionen statt Eigenbau; zusätzliche Dependencies/Dienste nur bei belegtem Nutzen, Lizenz und Sicherheitsprüfung. Context7 für aktuelle Bibliotheksdokumentation; Ponytail für möglichst kleine Umsetzung. Keine Features außerhalb der Spec, keine Architektur auf Vorrat; keine Superpowers- oder GSD-Abhängigkeit. Keine echten Zugangsdaten, personenbezogenen Haushaltsdaten oder privaten Infrastrukturdetails im öffentlichen Repository.

Aktuelles OpenCode-Setup: `@dietrichgebert/ponytail@5.3.2`; Context7 remote aktiviert (`https://mcp.context7.com/mcp`), Authorization-Secret ausschließlich außerhalb des öffentlichen Repositorys. Superpowers deinstalliert. OpenSpec installiert; Versionsnummer und konkrete generierte Befehle in M0 prüfen.

Definition of Done: Anforderungs-IDs mit Tests nachvollziehbar, passende Backend-/Frontend-/E2E-Tests grün, relevante Sicherheits- und Migrationsrisiken dokumentiert, CI grün, keine Secrets, knapper PR-Report. Bibliotheken und technische Details innerhalb der Leitplanken selbst wählen; Rückfragen nur bei echten Produkt-, Kosten-, Datenschutz- oder Sicherheitsentscheidungen. Ungetestete Anforderungen nicht als erfüllt markieren.

## 13. Entscheidungsstand und verbleibende technische Prüfungen

| Thema | Entscheidung |
|---|---|
| Identität | Google OIDC; zwei USER und separates ADMIN-Konto, keine eigenen Passwörter; Umsetzung und Bootstrap im Auth-Change |
| Administration | Kleine UI, nur technische Rechte, kein Zugriff auf Haushaltsinhalte |
| Dienste | Kostenlose externe Dienste möglich; kostenlose Alternativen zuerst; kostenpflichtige Einsparoptionen nur vorschlagen |
| Offline | Listeneinträge vollständig bearbeitbar; ansehen/abhaken höchste Priorität; Rezepte/Plan lesend |
| Sync | Anfangs erneutes Öffnen, später nahezu sofort; Last-write-wins bei normalen Änderungen |
| Listen | Einfach, Farben, Sortierung und Autovervollständigung in V1; erledigte manuell löschen |
| Mengen | Bestehende Merge-Regeln; Lebensmittelobjekte/Katalog später separat spezifizieren |
| Rezepte | Manuell, optionales Bild und Quellenlink, Standard 1 Portion |
| Wochenplan | Eine Mahlzeit pro Tag, einfache Historie, Vorschau für Wocheneinkauf |
| Navigation/Design | Kleine Startseite, vier Bereiche, Deutsch, Montag–Sonntag; Google Stitch nach M1 |
| CI/CD | In M1 nur Backend-Build, Frontend-Build und Frontend-Tests; Ausbau ab M3; kein automatisches Produktivdeployment |
| Betrieb | M1 lokal über Compose; Proxmox-Deployment nach Authentifizierung, manuell; VPN zuerst, Cloudflare niedrig priorisiert |
| Entwicklung | Öffentliches GitHub-Repo, OpenSpec, OpenCode, Ponytail, Context7; Library First |

**Folgetickets statt M0:** Auth-Change entscheidet Admin-Bootstrap und Session-Details; Sync-Change führt die Sync-Evaluation vor Offline-Implementierung durch; Proxmox-Change prüft DNS/TLS, VPN, Proxy, Backupziel und Host-Ressourcen. Konkrete stabile Versionen samt offizieller Quelle spätestens vor M1 prüfen. UI-Bibliothek nach M2-Stitch auswählen. Backup-/Performance-Zielwerte sind Entwurfswerte und müssen gemessen werden.

## 14. Technische Referenzen

Offizielle Dokumentation, konsultiert für die Architektur; konkrete Frameworkversionen, Tarife und Infrastruktur sind noch nicht festgelegt bzw. praktisch verifiziert.

- Google OpenID Connect: https://developers.google.com/identity/openid-connect/openid-connect
- Google OAuth Web Server / Redirect-Regeln: https://developers.google.com/identity/protocols/oauth2/web-server
- Spring Security OAuth2 Login: https://docs.spring.io/spring-security/reference/servlet/oauth2/login/core.html
- OpenSpec Workflow: https://github.com/Fission-AI/OpenSpec/blob/main/docs/workflows.md
- MDN Service Worker API: https://developer.mozilla.org/en-US/docs/Web/API/Service_Worker_API
- MDN IndexedDB: https://developer.mozilla.org/en-US/docs/Web/API/IndexedDB_API/Basic_Terminology
- MDN Background Sync (eingeschränkte Browserverfügbarkeit): https://developer.mozilla.org/en-US/docs/Web/API/Background_Synchronization_API
- MDN Browser-Speicher und Verdrängung: https://developer.mozilla.org/en-US/docs/Web/API/Storage_API/Storage_quotas_and_eviction_criteria
- WHATWG Server-Sent Events: https://html.spec.whatwg.org/multipage/server-sent-events.html
- Spring Security CSRF: https://docs.spring.io/spring-security/reference/servlet/exploits/csrf.html
- OWASP Session Management: https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html
- OWASP Authentication: https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html
- Cloudflare Tunnel: https://developers.cloudflare.com/tunnel/
- Cloudflare Routing: https://developers.cloudflare.com/tunnel/concepts/routing/

**Nächster Schritt:** M0-Architekturentscheidungen abschließen, danach M1 als eigenen Change implementieren. Nach M1 Google Stitch durchführen und anschließend die UI-Bibliothek wählen. Noch keine Infrastruktur ändern oder Produktionsdaten anlegen.
