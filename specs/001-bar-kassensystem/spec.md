**FR-026**: Das System MUSS einen Trainings-/Testmodus bieten, in dem Transaktionen nicht in echte Tagessummen einfließen, aber auf dem Z-Bon separat ausgewiesen werden. Jeder Bediener kann beim Login explizit zwischen „Produktivmodus“ und „Trainingsmodus“ wählen. Die gewählte Betriebsart MUSS während der gesamten Session klar und unübersehbar angezeigt werden. Ein Wechsel ist erst nach erneutem Login möglich.
# Feature Specification: Bar-Kassensystem (Web-App)

**Feature Branch**: `001-bar-kassensystem`  
**Created**: 2026-02-25  
**Status**: Draft  
**Input**: Modernes Kassensystem für eine Bar als Web-App, tablet-bedienbar, konform mit deutschem Fiskalrecht (KassenSichV, TSE, DSFinV-K, GoBD, Einzelaufzeichnungspflicht, Belegausgabepflicht)


## Clarifications

### Session 2026-02-25

- Q: Wie soll die Bediener-Authentifizierung funktionieren? → A: Anmeldung per Benutzername und Passwort — jeder Bediener erhält individuelle Zugangsdaten, Anmeldung erfolgt zu Beginn der Schicht.

- Q: Wie erfolgt die Kartenzahlungs-Bestätigung? → A: Manuelle Bestätigung — Barkeeper tippt Betrag am Terminal ein und bestätigt im System nur die Zahlungsart „Karte“.

- Q: Kann der Betreiber zwischen Cloud-TSE und Hardware-TSE wechseln? → A: Feste Auswahl — TSE-Typ wird bei Inbetriebnahme festgelegt und kann später nicht mehr geändert werden.

---

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Bestellung aufnehmen & abschließen (Priority: P1)

Ein Barkeeper öffnet die Kassensession auf einem Tablet, wählt Getränke und Speisen per Touch aus einer übersichtlichen Produktliste aus, bildet einen Bon, nimmt die Zahlung (Bar oder Karte) entgegen und schließt den Vorgang fiskalkonform ab. Der Bon wird sofort (Papier oder digital) ausgegeben.

**Why this priority**: Das ist der Kern-Workflow des gesamten Systems. Ohne funktionierende Bestellerfassung und Bezahlung ist keine Bar-Operation möglich. Alle anderen Features bauen auf diesem Grundfluss auf.

**Independent Test**: Ein Barkeeper kann das System starten, drei verschiedene Getränke auswählen, die Gesamtsumme sehen, eine Barzahlung abwickeln und einen gedruckten Bon erhalten – ohne weitere Konfiguration.

**Acceptance Scenarios**:

1. **Given** der Barkeeper ist angemeldet und eine TSE-Verbindung besteht, **When** er Artikel in den Warenkorb legt und „Zahlen" drückt, **Then** wird ein TSE-signierter Bon mit korrekten Pflichtangaben (Name, Datum/Uhrzeit, Artikelbezeichnung, Einzelpreise, Gesamtbetrag, USt-Satz + -betrag, Transaktionsnummer, TSE-Seriennummer) ausgegeben.
2. **Given** der Bezahlvorgang ist abgeschlossen, **When** das System die Transaktion speichert, **Then** enthält der Datensatz Zeitstempel, Bediener-ID, Transaktionsnummer, Artikelliste, Zahlungsart und TSE-Prüfwert und ist unveränderbar gespeichert.
3. **Given** ein Artikel wurde irrtümlich hinzugefügt, **When** der Barkeeper den Artikel storniert (vor Bondruck), **Then** wird der Storno im System protokolliert und auf dem Z-Bon ausgewiesen.

---

### User Story 2 - Tisch-Tab-Management (Priority: P2)

Der Barkeeper kann einen offenen Tisch-Bon verwalten: Artikel hinzufügen, Runden bestellen, den Bon splitten oder zusammenführen und schließlich den Gesamtbetrag kassieren.

**Why this priority**: Bars arbeiten typisch mit offenen Tisch-Tabs. Dieses Feature macht das System in der Praxis nutzbar und unterscheidet es von einer einfachen Einzelpositions-Kasse.

**Independent Test**: Zwei Barkeeper bedienen gleichzeitig je einen Tisch. Einer fügt Getränke hinzu, der andere kassiert seinen Tisch ab – beide Vorgänge laufen korrekt und unabhängig durch.

**Acceptance Scenarios**:

1. **Given** Tisch 3 hat einen offenen Bon, **When** der Barkeeper eine weitere Runde hinzufügt, **Then** erscheinen alle Positionen kumuliert auf dem Bon mit korrekten Summen.
2. **Given** eine Gruppe möchte getrennt zahlen, **When** der Barkeeper „Split" wählt und Positionen zuordnet, **Then** entstehen zwei separate, fiskalkonforme Bons mit je eigenem Transaktionsdatensatz.
3. **Given** ein Tisch-Bon ist länger als 24 h offen, **When** der Tagesabschluss (Z-Bon) gemacht wird, **Then** warnt das System und verlangt explizite Bestätigung oder Abschluss.

---

### User Story 3 - Tagesabschluss & Z-Bon (Priority: P3)

Am Ende des Betriebs oder einer Schicht führt der Kassenverantwortliche einen Tagesabschluss durch. Das System erstellt automatisch einen gesetzeskonformen Z-Bon (Tagesendsummen-Bon) und nullt die Tagessummen.

**Why this priority**: Gesetzlich verpflichtend (§ 146 AO, GoBD). Ohne Z-Bon ist keine ordnungsgemäße Kassenführung möglich. Voraussetzung für die Buchführung und Steuerprüfungen.

**Independent Test**: Nach einem Betriebstag mit 10 Transaktionen erzeugt der Abschluss einen Z-Bon mit allen Pflichtangaben, der gespeichert und ausgedruckt werden kann.

**Acceptance Scenarios**:

1. **Given** es gibt Tagesumsätze, **When** der Kassenverantwortliche den Tagesabschluss auslöst, **Then** erstellt das System einen Z-Bon mit: fortlaufender Nummer, Unternehmensname, Datum/Uhrzeit, Bruttoeinnahmen je USt-Satz (7 % und 19 %), Storno-/Retourbuchungen, Entnahmen, Zahlungsarten und Nullstellungszähler.
2. **Given** der Z-Bon wurde erstellt, **When** der Abschluss bestätigt wird, **Then** werden die Tagessummen genullt und der Z-Bon unveränderbar archiviert.
3. **Given** noch offene Tisch-Bons existieren, **When** der Tagesabschluss gestartet wird, **Then** verweigert das System den Abschluss und zeigt die offenen Tische an.

---

### User Story 4 - Produktverwaltung & Preisänderungen (Priority: P4)

Betreiber können Artikel (Getränke, Snacks) anlegen, Preise ändern, Kategorien verwalten und USt-Sätze zuordnen. Alle Änderungen werden protokolliert.

**Why this priority**: Notwendig für die initiale Einrichtung und laufende Anpassung. Preisänderungen müssen gemäß GoBD nachvollziehbar bleiben.

**Independent Test**: Ein Admin ändert den Preis eines Bieres um 0,50 EUR. Das Protokoll zeigt Zeitpunkt, Bediener, Altpreis und Neupreis. Neue Bons verwenden den neuen Preis, historische bleiben unverändert.

**Acceptance Scenarios**:

1. **Given** ein Administrator ist angemeldet, **When** er einen neuen Artikel mit Name, Preis, USt-Satz und Kategorie anlegt, **Then** erscheint der Artikel sofort in der Verkaufsansicht auf allen verbundenen Tablets.
2. **Given** ein Artikelpreis wird geändert, **When** die Änderung gespeichert wird, **Then** speichert das System einen Änderungsprotokoll-Datensatz (Zeitstempel, Benutzer, Altpreis, Neupreis) gemäß GoBD.
3. **Given** ein Artikel wird deaktiviert (nicht gelöscht), **When** historische Berichte abgefragt werden, **Then** erscheint der Artikel in alten Transaktionen korrekt mit seinem damaligen Preis.

---

### User Story 5 - TSE-Integration & Offline-Betrieb (Priority: P5)

Das System ist mit einer zertifizierten TSE verbunden (Cloud-TSE oder Hardware-TSE via API). Bei Verbindungsproblemen arbeitet es im Notbetrieb weiter, queued Signaturdaten und synchronisiert, sobald die Verbindung wieder besteht.

**Why this priority**: Gesetzliche Pflicht ab 1.1.2020 (§ 146a AO, KassenSichV). Ohne TSE-Integration ist der Betrieb ordnungswidrig (bis 25.000 EUR Bußgeld). Offline-Fähigkeit sichert Betriebskontinuität.

**Independent Test**: Während einer simulierten TSE-Unterbrechung können 5 Transaktionen abgewickelt werden. Nach Wiederherstellung der Verbindung werden alle 5 Transaktionen nachsigniert und korrekt im Audit-Log erfasst.

**Acceptance Scenarios**:

1. **Given** die TSE ist verbunden, **When** eine Transaktion abgeschlossen wird, **Then** enthält der Datensatz den TSE-Prüfwert, die Seriennummer der TSE, Transaktionsnummer und Zeitstempel von Vorgangsbeginn und -ende.
2. **Given** die TSE-Verbindung unterbrochen ist, **When** eine Transaktion stattfindet, **Then** wird sie lokal mit Fehler-Flag gespeichert, der Barkeeper erhält einen Hinweis und die Signierung wird nach Wiederverbindung nachgeholt.
3. **Given** ein Stromausfall tritt auf, **When** das System neu startet, **Then** sind alle vor dem Ausfall abgeschlossenen Transaktionen vollständig und korrekt erhalten.

---

### User Story 6 - DSFinV-K-Export & Kassenmeldung (Priority: P6)

Berechtigte Nutzer können alle steuerrelevanten Daten im DSFinV-K-Format exportieren und das Kassensystem über ELSTER anmelden/abmelden.

**Why this priority**: Pflicht für Betriebsprüfungen und die im Jahr 2025 eingeführte Kassenmeldepflicht. Ermöglicht der Finanzverwaltung den maschinellen Datenzugriff gemäß § 146b AO.

**Independent Test**: Der Export eines vollständigen Monats ergibt eine valide DSFinV-K-Datei, die mit dem offiziellen Schema-Validator keine Fehler produziert.

**Acceptance Scenarios**:

1. **Given** ein Betriebsprüfungszeitraum ist bekannt, **When** der Steuerberater den Export anfordert, **Then** liefert das System eine vollständige, valide DSFinV-K-konforme Exportdatei für den Zeitraum.
2. **Given** ein neues Kassensystem wird in Betrieb genommen, **When** der Betreiber die Kassenmeldung initiiert, **Then** erstellt das System alle erforderlichen Meldedaten (Seriennummer, TSE-Art, Anschaffungsdatum, Betriebsstätte) für die ELSTER-Übermittlung.
3. **Given** das Kassensystem wird außer Betrieb genommen, **When** der Betreiber dies im System erfasst, **Then** generiert das System die Abmeldemeldung für die Finanzverwaltung.

---

### Edge Cases

- **Systemausfall während einer Transaktion**: Transaktion gilt als abgebrochen; Papier-Notaufzeichnung dokumentieren; Ausfallzeit im System erfassen.
- **TSE-Speicher voll**: System warnt bei >= 80 % Auslastung; blockiert keine Transaktionen; aktiviert Notfall-Protokoll.
- **Zeitliche Abweichung TSE vs. Systemuhr**: Abweichungen > 1 Minute werden protokolliert und dem Betreiber gemeldet.
- **Barzahlung über 10.000 EUR**: System verlangt Pflichterfassung der Kundenidentität (§ 10 Geldwäschegesetz).
- **Trainings-/Testmodus**: Alle Trainingstransaktionen werden auf dem Z-Bon separat ausgewiesen; sind nicht reversibel löschbar.
- **Mehrere Bediener gleichzeitig auf einem Bon**: Locking-Mechanismus verhindert simultane Schreibkonflikte; alle Bedienerzugriffe werden protokolliert.
- **Stornierung nach Bondruck**: Nur als explizite Retour-Buchung möglich — eigene Transaktion mit Referenz auf den Originalvorgang.
- **Netzwerkausfall**: Alle Kernfunktionen (Verkauf, Bon, Z-Bon) laufen ohne Netzwerk; Synchronisation nach Wiederherstellung.

---

## Requirements *(mandatory)*

### Functional Requirements

#### Kassenbetrieb & Verkauf

- **FR-001**: Das System MUSS als Web-App betrieben werden, die auf handelsüblichen Tablets (>= 10 Zoll, Touch-Bedienung) vollständig nutzbar ist.
- **FR-002**: Die Benutzeroberfläche MUSS primär für Touch-Bedienung optimiert sein (Schaltflächen >= 48 x 48 px, keine Hover-Pflicht).
- **FR-003**: Das System MUSS Artikel in Kategorien (z. B. Bier, Wein, Spirituosen, Softdrinks, Snacks) gruppiert anzeigen.
- **FR-004**: Das System MUSS mindestens 20 parallele offene Tisch-Tabs verwalten können.
- **FR-005**: Das System MUSS Mengenänderungen, Hinzufügen und Entfernen von Artikeln aus einem offenen Tab ermöglichen.
- **FR-006**: Das System MUSS die Zahlungsarten Bargeld und Kartenzahlung (EC/Kreditkarte) unterstützen; gemischte Zahlungen MÜSSEN möglich sein.
	Die Kartenzahlung erfolgt per **manueller Bestätigung**: Der Barkeeper tippt den Zahlbetrag am EC-Terminal ein und bestätigt im Kassensystem die Zahlungsart „Karte“. Es findet keine direkte Integration mit dem Terminal statt; der Abgleich erfolgt durch den Bediener. Das System MUSS den Zahlbetrag und die Zahlungsart im Transaktionsdatensatz speichern und auf dem Bon ausweisen.
- **FR-007**: Bei Barzahlung MUSS das System das Wechselgeld automatisch berechnen und anzeigen.
- **FR-008**: Das System MUSS offene Tabs tischweise kennzeichnen und übersichtlich auf dem Hauptbildschirm darstellen.

#### Einzelaufzeichnungspflicht & Unveränderbarkeit (§ 146 AO, GoBD)

- **FR-009**: Jede Transaktion MUSS folgende Mindestdaten enthalten: Datum und Uhrzeit, Bediener-ID, Artikelbezeichnung, Einzelverkaufspreis, Menge, Gesamtpreis, USt-Satz (7 % oder 19 %), USt-Betrag, Zahlungsart, lückenlose fortlaufende Transaktionsnummer.
- **FR-010**: Einmal abgeschlossene Transaktionsdatensätze DÜRFEN NICHT geändert oder gelöscht werden; Korrekturen erfolgen ausschließlich als neue Retour- oder Storno-Transaktion mit Referenz auf den Originalvorgang.
- **FR-011**: Alle Stammdatenänderungen (Preise, Artikel) MÜSSEN mit Zeitstempel, Bediener-ID und Vorher-/Nachher-Wert protokolliert werden.
- **FR-012**: Buchungsabbrüche DÜRFEN NICHT stillschweigend verworfen werden; jeder Abbruch MUSS mit Zeitstempel und Grund protokolliert werden.

#### TSE-Integration (§ 146a AO, KassenSichV)

- **FR-013**: Das System MUSS mit einer BSI-zertifizierten technischen Sicherheitseinrichtung (TSE) integriert werden, die über eine standardisierte Schnittstelle (z. B. Cloud-TSE-API) angebunden ist.
- **FR-014**: Jede abgeschlossene Transaktion MUSS folgende TSE-Pflichtfelder enthalten: Zeitpunkt Vorgangsbeginn, Zeitpunkt Vorgangsende bzw. -abbruch, laufende Transaktionsnummer, Art des Vorgangs, Vorgangsdaten, Zahlungsart, Prüfwert, Seriennummer des Kassensystems oder der TSE.
- **FR-015**: Das System MUSS im TSE-Ausfall-Modus laufen können: Transaktionen werden lokal gespeichert und automatisch nachsigniert, sobald die TSE wieder erreichbar ist.
- **FR-016**: Das System MUSS rechtzeitig warnen (>= 30 Tage) vor Ablauf des TSE-Speichermediums und vor Ablauf der TSE-Zertifizierung.

#### Belegausgabepflicht (§ 146a Abs. 2 AO)

- **FR-017**: Nach jeder abgeschlossenen Transaktion MUSS automatisch ein Bon (Papier-Druckauftrag oder digitaler Beleg per QR-Code/E-Mail) ausgegeben werden.
- **FR-018**: Der Bon MUSS folgende Pflichtangaben enthalten: Name und Anschrift des Unternehmers, Belegdatum und Vorgangsbeginn/-ende, Menge und Art der gelieferten Waren/Dienstleistung, Transaktionsnummer, Bruttoentgelt sowie USt-Satz, Seriennummer des Kassensystems oder der TSE.
- **FR-019**: Der Bon MUSS als formatierter Druckauftrag an einen Standard-Bondrucker (ESC/POS-Protokoll) sowie als PDF-Vorschau ausgegeben werden können.

#### Z-Bon & Tagesabschluss

- **FR-020**: Das System MUSS einen Tagesabschluss-Vorgang implementieren, der einen gesetzeskonformen Z-Bon erzeugt.
- **FR-021**: Der Z-Bon MUSS enthalten: fortlaufende automatisch generierte Nummer, Unternehmensname, Datum/Uhrzeit des Ausdrucks, Bruttoeinnahmen je USt-Satz, Storno-/Retourzählungen und -beträge, alle Eingriffsvorgänge (Entnahmen etc.), Zahlungsarten aufgeschlüsselt, Nullstellungszähler.
- **FR-022**: Das System MUSS den Tagesabschluss verweigern, solange offene Tisch-Tabs existieren (mit Ausnahme expliziter Überbrückungsbestätigung durch den Kassenverantwortlichen).
- **FR-023**: Z-Bons MÜSSEN unveränderbar gespeichert und jederzeit abrufbar sein.

#### Benutzer- & Rollenverwaltung

- **FR-024**: Das System MUSS mindestens drei Rollen unterstützen: Barkeeper (Verkauf, eigene Bons), Kassenverantwortlicher (Abschluss, Storno, Berichte), Administrator (Produkte, Benutzer, Systemkonfiguration).
**FR-025**: Jede Aktion MUSS einer Bediener-ID zugeordnet sein; eine anonyme Bedienung DARF NICHT möglich sein. Die Authentifizierung erfolgt ausschließlich per Benutzername und Passwort. Jeder Bediener meldet sich zu Beginn der Schicht mit seinen persönlichen Zugangsdaten an. Passwörter MÜSSEN als sichere Hashes gespeichert werden (kein Klartext). Ein Administrator MUSS Passwörter zurücksetzen können.
- **FR-026**: Das System MUSS einen Trainings-/Testmodus bieten, in dem Transaktionen nicht in echte Tagessummen einfließen, aber auf dem Z-Bon separat ausgewiesen werden.

#### Datenhaltung & Aufbewahrung (GoBD, § 147 AO)

- **FR-027**: Alle steuerrelevanten Daten MÜSSEN mindestens 10 Jahre unveränderbar gespeichert und maschinell auswertbar bleiben.
- **FR-028**: Das System MUSS alle Transaktions- und Protokolldaten so speichern, dass ein maschinenlesbarer Export für Betriebsprüfungen jederzeit möglich ist.
- **FR-029**: Das System MUSS eine vollständige, nach Perioden filterbare Exportfunktion im DSFinV-K-Format anbieten.
- **FR-030**: Das System MUSS Kassensystemdaten (Seriennummer, TSE-Art, Inbetriebnahmezeitpunkt, Betriebsstätte) für die ELSTER-Kassenmeldung (§ 146a Abs. 4 AO) bereitstellen.

#### Kassen-Nachschau-Fähigkeit (§ 146b AO)

- **FR-031**: Das System MUSS einen geschützten Prüferzugang bereitstellen, über den ein Betriebsprüfer lesend auf alle steuerrelevanten Daten zugreifen kann (kein Schreibzugriff).
- **FR-032**: Das System MUSS auf Anfrage alle Daten in maschinenlesbarer Form (JSON oder CSV, DSFinV-K-konform) exportieren und auf einem Datenträger bereitstellen können.

#### Produktverwaltung

- **FR-033**: Administratoren MÜSSEN Artikel mit folgenden Attributen anlegen und bearbeiten können: Name, Beschreibung, Preis, USt-Satz (7 % oder 19 %), Kategorie, Verfügbarkeitsstatus (aktiv/inaktiv).
- **FR-034**: Das System MUSS sicherstellen, dass Artikel niemals gelöscht werden (nur deaktiviert), um die Nachvollziehbarkeit historischer Transaktionen zu gewährleisten.
- **FR-035**: Das System MUSS Warengruppen mit gleichem Preis und gleicher Art (§ 146 Abs. 1 S. 2 AO) für schnelle Buchung unterstützen.

#### Offline-First & Betriebssicherheit

- **FR-036**: Das System MUSS alle Kernfunktionen (Verkauf, Bon, Z-Bon, Produktliste) ohne Netzwerkverbindung vollständig nutzen können.
- **FR-037**: Das System MUSS Ausfallzeiten des Kassensystems mit Zeitstempel, Ursache und Wiederanlaufzeitpunkt protokollieren.
- **FR-038**: Bei Systemausfall MUSS das System beim Neustart alle begonnenen, aber nicht abgeschlossenen Transaktionen als Abbruch protokollieren.

---

### Key Entities

- **Transaktion**: Abgeschlossener Verkaufsvorgang. ID (lückenlose Sequenz), Zeitstempel Beginn/Ende, Bediener-ID, Positionsliste, Zahlungsart, Gesamtbetrag, USt-Aufschlüsselung, TSE-Signaturdaten, Storno-Kennzeichen.
- **TransaktionsPosition**: Einzelner Artikel innerhalb einer Transaktion. Artikel-ID, Name (Snapshot), Preis (Snapshot), Menge, USt-Satz, Zeilensumme.
- **Artikel (Produkt)**: Stammdatum. ID, Name, Preis, USt-Satz, Kategorie, Status (aktiv/inaktiv), Preishistorie (versioniert).
- **TischTab (offener Bon)**: Laufende, noch nicht abgeschlossene Bestellung. Tischnummer/-bezeichnung, Positionsliste, Bediener, Eröffnungszeitpunkt, letzter Änderungszeitpunkt.
- **Z-Bon**: Tagesendsummen-Datensatz. Fortlaufende Nummer, Erstellungszeitpunkt, Nullstellungszähler, Summenfelder je USt-Satz, Storno-/Retour-Summen, Zahlartensummation.
- **Bediener (Benutzer)**: ID, Name, Rolle, Status, Passwort-Hash, An-/Abmelde-Protokoll. Authentifizierung erfolgt per Benutzername und Passwort.
- **TSE-Protokolleintrag**: Unveränderlicher Datensatz je TSE-signierter Transaktion. Transaktionsnummer, TSE-Seriennummer, Prüfwert, Zeitstempel, Vorgangstyp.
- **AuditLog**: Append-only-Log. Zeitstempel, Bediener-ID, Entitätstyp, Entitäts-ID, Aktion (CREATE/UPDATE/CANCEL/CLOSE), Vorher-/Nachher-Werte.
- **Kassenmeldung**: Kassensystem-Seriennummer, TSE-Art, Zertifizierungsnummer, Inbetriebnahmezeitpunkt, Betriebsstätten-Adresse.

---

## Assumptions & Constraints

### Klarstellung: Trainings-/Testmodus

Der Trainings-/Testmodus kann von jedem Bediener beim Login explizit gewählt werden. Die Betriebsart ist für die gesamte Session festgelegt und wird im UI klar angezeigt. Ein Wechsel ist nur durch erneutes Ausloggen und Login möglich.

- **Plattform**: Progressive Web App (PWA), betrieben im Browser auf Tablets >= 10 Zoll. Keine native iOS- oder Android-App.
- **Betrieb**: Eine Bar, ein Betriebsstandort, bis zu 5 gleichzeitige Bediener-Tablets.
- **TSE**: Cloud-TSE-Lösung (API-basiert, z. B. fiskaly) oder lokal per Hardware-TSE. Das System stellt eine Abstraktionsschicht bereit; die konkrete TSE-Wahl obliegt dem Betreiber.
	Die Auswahl des TSE-Typs (Cloud oder Hardware) erfolgt einmalig bei Inbetriebnahme und ist nachträglich NICHT mehr änderbar. Ein Wechsel der TSE-Konfiguration ist nur durch Neuinstallation und vollständigen Abschluss aller offenen Bons/Tagesabschlüsse möglich.
- **Drucker**: ESC/POS-Bondrucker mit WebUSB- oder Netzwerk-Anbindung.
- **USt-Sätze**: Gastronomie-Getraenke i. d. R. 19 % (Alkohol und Softdrinks Vor-Ort-Verzehr); bestimmte Speisen 7 % — pro Artikel konfigurierbar.
- **Währung**: Euro, kein Fremdwährungs-Support in V1.
- **Kassenmeldung**: Meldedaten werden aufbereitet; ELSTER-Übermittlung erfolgt manuell oder durch den Steuerberater (kein automatisierter ERiC-Upload in V1).
- **Datenspeicherung**: Primär lokal mit serverseitiger Synchronisation für Backup und Mehrtablet-Betrieb.

### Klarstellung: Benutzer-Authentifizierung

Die Anmeldung am System erfolgt ausschließlich per Benutzername und Passwort. Jeder Bediener erhält individuelle Zugangsdaten. Alternative Verfahren wie PIN, Token oder NFC sind in V1 nicht vorgesehen.

---

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: Ein Barkeeper kann einen kompletten Verkaufsvorgang (Artikel auswählen -> Zahlen -> Bon) in unter 45 Sekunden abschließen.
- **SC-002**: Das System erfüllt bei einem unangekündigten Steuerprüfer-Besuch (Kassen-Nachschau § 146b AO) alle Zugriffs- und Auskunftspflichten: vollständige Datensätze seit Inbetriebnahme abrufbar, DSFinV-K-Export in < 5 Minuten verfügbar.
- **SC-003**: Die Web-App ist auf einem Standard-Tablet (10 Zoll, aktueller Browser) mit < 200 ms Reaktionszeit auf Touch-Eingaben bedienbar.
- **SC-004**: Im Offline-Betrieb können mindestens 200 Transaktionen lokal gespeichert, TSE-Signaturen nachgeholt und nach Wiederverbindung lückenlos synchronisiert werden.
- **SC-005**: Alle erzeugten DSFinV-K-Exportdateien validieren ohne Fehler gegen das offizielle DSFinV-K-Schema (Version 2.x).
- **SC-006**: Mindestens 95 % der abgeschlossenen Transaktionen enthalten vollständige TSE-Signaturdaten (Zielwert: 100 %; Ausnahmen nur dokumentierte TSE-Ausfallperioden).
- **SC-007**: Z-Bons werden von 100 % der abgeschlossenen Betriebstage archiviert und sind jederzeit abrufbar.
- **SC-008**: Das System protokolliert alle sicherheitsrelevanten Ereignisse (Anmeldung, Preisänderung, Storno, Z-Bon) revisionssicher und vollständig — 0 unprotokollierte Eingriffe.
- **SC-009**: Ein neuer Barkeeper kann das System nach einer 30-minütigen Schulung selbstständig für den Standardverkaufsfluss bedienen.
- **SC-010**: Die Datenbankintegrität ist nach einem Neustart nach Stromausfall vollständig erhalten — keine Datenverluste bei bereits abgeschlossenen Transaktionen.
