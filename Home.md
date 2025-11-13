# Confeed – Projektdokumentation (EAH Jena)

**Projektziel:** Entwicklung eines webbasierten, anonymen Feedback-Tools für wissenschaftliche Konferenzen (I4CS 2026, Kopenhagen).  

**Technologie-Stack:** React · NestJS · PostgreSQL · Docker · REST-API  

**Team:** Projektgruppe *Confeed*, Ernst-Abbe-Hochschule Jena (Studiengang Wirtschaftsingenieurwesen Digitale Wirtschaft)


---

## Inhaltsverzeichnis

### 1. Projektübersicht
- [**1.1 Projektbeschreibung**](01_Projektbeschreibung.md)  
  _Ziele, Anwendungsfall, Hauptfunktionen_
- [1.2 Projektorganisation](02_Projektorganisation.md)  
_Teamstruktur, Rollen, Kommunikationswege, Aufgabenverteilung_  
- [1.3 Projektplan & Meilensteine](03_Projektplan.md)  
  _Acht-Wochen-Plan, Aufgabenpakete, Statusübersicht_  
- [1.4 Anforderungen](04_Anforderungen.md)  
  _Funktionale & nicht-funktionale Anforderungen, Systemziele_

---

### 2. Architektur & Systemdesign
- [2.1 Systemarchitektur](10_Systemarchitektur.md)  
  _Gesamtübersicht (Frontend, Backend, Datenbank, API-Kommunikation, Docker)_  
- [2.2 Datenmodell](11_Datenmodell.md)  
  _ER-Diagramm, Tabellen, Relationen, Feldbeschreibungen_  
- [2.3 API-Design](12_API-Design.md)  
  _REST-Endpunkte, Request-/Response-Schemas, Statuscodes_  
- [2.4 Schnittstellen](13_Schnittstellen.md)  
  _Interne und externe Schnittstellen, Authentifizierung, Datenflüsse_

---

## 3. Architekturentscheidungen (ADRs = Architecture Decision Record)

Dokumentation der zentralen Technologieentscheidungen mit Begründung und aktuellem Status.

| Nr. | Thema | Status | Kurzbeschreibung |
|-----|--------|---------|------------------|
| **ADR-001** | **Datenbanktechnologie** | beschlossen | Auswahl **PostgreSQL** als relationale Open-Source-Datenbank für Stabilität, Skalierbarkeit und Kompatibilität mit Prisma ORM |
| **ADR-002** | **Backend-Framework** | beschlossen | Entscheidung für **NestJS** (Node.js + TypeScript) wegen modularer Architektur, Dependency Injection und einfacher REST-API-Implementierung |
| **ADR-003** | **Frontend-Technologie** | beschlossen | Verwendung von **React** mit TypeScript für eine performante, komponentenbasierte und wartbare Benutzeroberfläche |
| **ADR-004** | **Hosting & Deployment** | geplant | Einsatz von **Docker** zur Containerisierung; lokale bzw. hochschulinterne Bereitstellung (On-Prem); optionaler Reverse-Proxy |
| ADR-005 | Authentifizierung & Anonymität | abgeschlossen | Implementierung eines internen Admin-Login-Systems mit Passwort-Hashing (bcrypt) und JWT-basierten Session-Cookies. Endpunkte für Login, Logout und Benutzer-Validierung. Teilnehmerfeedback bleibt vollständig anonym; keine personenbezogenen Daten werden gespeichert. Keine Integration externer Authentifizierungssysteme. |
| **ADR-006** | **Datenexport & Auswertung** | geplant | Exportfunktionen in **CSV/PDF**, grafische Darstellung der Ergebnisse mit **Chart.js** |
| **ADR-007** | **Datenschutz & Sicherheit** | geplant | Umsetzung gemäß **DSGVO**; HTTPS-Verschlüsselung, Zugriffsbeschränkungen, Log-Handling und sichere Datenhaltung |


---

### 4. Implementierung

- [**4.1 Frontend (React)**](20_Frontend.md)  
  _Komponentenstruktur, State-Management, Routing, UI/UX-Design, Formularvalidierung_

- [**4.2 Backend (NestJS / TypeScript)**](21_Backend.md)  
  _API-Endpunkte, Controller-Logik, Prisma ORM, Datenvalidierung, Fehlerbehandlung_

- [**4.3 Datenbank (PostgreSQL)**](22_Datenbank.md)  
  _Tabellenstruktur, Migrationsskripte, Indizes, Relationen, Backups_

- [**4.4 Containerisierung (Docker)**](23_Docker.md)  
  _Dockerfile-Setup, Compose-Konfiguration, Umgebungsvariablen, Ports, Volumes, Netzwerk_

- [**4.5 Konfiguration & Umgebung**](24_Konfiguration.md)  
  _.env-Setup, lokale Entwicklungsumgebung, Testkonfiguration, Shibboleth-SSO-Integration_

---

### 5. Qualitätssicherung
- [5.1 Teststrategie](30_Teststrategie.md)  
  _Unit-, Integration- und Systemtests, Testumgebung_  
- [5.2 Sicherheitsprüfung](31_Sicherheit.md)  
  _Zugriffsrechte, Injection-Prävention, Input-Validation_  
- [5.3 Code-Richtlinien](32_Coding-Standards.md)  
  _Namenskonventionen, Branching, Commit-Standards_  
- [5.4 Review-Prozess](33_Reviewprozess.md)  
  _Pull-Requests, Code-Reviews, Definition of Done_

---

### 6. Betrieb & Deployment
- [6.1 Deployment (Docker)](40_Deployment.md)  
  _Build-/Run-Prozess, lokale vs. produktive Umgebung_  
- [6.2 Monitoring & Logging](41_Monitoring.md)  
  _Healthchecks, Logfiles, Metriken_  
- [6.3 Backup & Recovery](42_Backup.md)  
  _Dump-Erstellung, Wiederherstellung, Cronjobs_  
- [6.4 Wartung & Updates](43_Wartung.md)  
  _Versionierung, Abhängigkeiten, regelmäßige Tests_

---

### 7. Datenschutz & Sicherheit
- [7.1 Datenschutzkonzept](50_Datenschutz.md)  
  _Verarbeitung, Anonymisierung, Aufbewahrung, DSGVO-Checkliste_  
- [7.2 Zugriffskontrolle](51_Zugriffskontrolle.md)  
  _Admin-Bereich, Rollen, API-Schlüssel_  
- [7.3 Sicherheitsmaßnahmen](52_Sicherheitsmaßnahmen.md)  
  _Transportverschlüsselung, Passwort-Handling, Rate Limiting_

---

### 8. Dokumentation & Wissenstransfer
- [8.1 Benutzerhandbuch (Admin)](60_Benutzerhandbuch_Admin.md)  
  _Anlegen von Vorträgen, QR-Codes, Export_  
- [8.2 Benutzerhandbuch (Teilnehmende)](61_Benutzerhandbuch_User.md)  
  _Feedback-Abgabe, Bewertungskriterien_  
- [8.3 Entwicklerdokumentation](62_Entwicklerdokumentation.md)  
  _Setup, Projektstruktur, Architekturdiagramme_  
- [8.4 Lessons Learned](63_Lessons_Learned.md)  
  _Reflexion, Verbesserungspotenziale, Projekterkenntnisse_

---

### 9. Anhang
- [9.1 Glossar](70_Glossar.md)  
  _Begriffserklärungen und technische Abkürzungen_  
- [9.2 Quellenverzeichnis](71_Quellen.md)  
  _Fachliteratur, Framework-Dokumentationen, Benchmarks_  
- [9.3 Kontakt / Mitwirkende](72_Team.md)

---

## Hinweise

- Alle Architekturentscheidungen (ADRs) folgen dem Standardformat nach **Michael Nygard (2011)**.  
- Das Wiki ist so aufgebaut, dass es **von neuen Projektteams fortgeführt** werden kann.  
- Jede Seite enthält am Ende eine Rubrik **„Stand / Zuletzt aktualisiert“**, um Änderungen nachvollziehbar zu halten.

---

###  Stand
Letzte Aktualisierung: **30. Oktober 2025**  
Verantwortlich für Dokumentation: **Marlon Joerns**, **Aya Lkhalidi**
