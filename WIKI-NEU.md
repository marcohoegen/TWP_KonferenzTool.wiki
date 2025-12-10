# Confeed - Quellcode-Dokumentation

**Projekt:** Selbst-gehostete Konferenz-Feedback-Plattform  
**Stack:** React (Vite) + NestJS + PostgreSQL + Prisma ORM  
**Team:** 8 Studenten der Ernst-Abbe-Hochschule Jena  
**Deployment:** Docker Compose  

---

## Inhaltsverzeichnis

1. [Projektüberblick](#1-projektuberblick)
2. [Technische Entscheidung](#2-technische--entscheidung)
3. [Architektur & Systemdesign](#3-architektur--systemdesign)
4. [Backend-Architektur](#4-backend-architektur)
5. [Frontend-Architektur](#5-frontend-architektur)
6. [Datenbank-Schema](#6-datenbank-schema)
7. [API-Dokumentation](#7-api-dokumentation)
8. [Authentifizierung](#8-authentifizierung)
9. [Setup & Entwicklung](#9-setup--entwicklung)
10. [Lessonslearned](#10-lessons--learned)



---

# 1. Projektüberblick

##  Projektziele:
Entwicklung eines webbasierten, anonymen Feedback-Tool für wissenschaftliche Konferenzen (I4CS 2026, Kopenhagen).

##  Use-case:
Die Anwendung wird im Rahmen einer Hochschulkonferenz eingesetzt.
Nach einem Vortrag scannen die Teilnehmenden einen QR-Code und erhalten Zugriff auf ein kurzes Bewertungsformular.
Sie bewerten den Vortrag in drei Kategorien (Design, Inhalt, Vortrag) und können optional Kommentare hinterlassen.
Die Veranstaltungsleitung oder der Professor loggt sich über den Account ein und sieht aggregierte Auswertungen, z. B. Durchschnittswerte, Anzahl der Rückmeldungen und Kommentare.

##  Hauptfunktionen:

| Funktion                    | Beschreibung                                                                 |
|-----------------------------|------------------------------------------------------------------------------|
| Nutzeranmeldung             | Teilnehmende melden sich an, bevor sie Feedback abgeben können               |
| QR-Code-Zugang              | Schneller Zugang zum Formular durch Scannen eines QR-Codes                   |
| Bewertungsformular          | Bereiche: Design, Inhalt, Präsentation                                       |
| Bewertungsskalen            | Skala von 1 - 5 + optionales Kommentarfeld                                   |
| Datenschutz                 | Speicherung persönlicher Daten nur für Login, Feedback selbst ohne Klarnamen |
| Admin-Login                 | Admin meldet sich über ein eigenes Konto im System an                        |
| Dashboard                   | Ergebnisse werden übersichtlich in Diagrammen dargestellt                    |
| Export (CSV)                | Feedback kann als CSV-Datei exportiert werden                                |

##  Teamstruktur

Das Projektteam besteht aus Studierenden des Studiengangs *Wirtschaftsingenieurwesen – Digitale Wirtschaft* der EAH Jena.  
Ziel ist die gemeinschaftliche Entwicklung eines webbasierten Feedbacksystems für Konferenzen.  
Die Teammitglieder übernehmen klar abgegrenzte Rollen, um Entwicklung, Dokumentation und Design effizient zu koordinieren.

| **Name** | **Rolle / Verantwortungsbereich** | **Kernaufgaben** |
|:--|:--|:--|
| **Marco Högen** | Backend-Entwicklung | API-Implementierung, Datenbankanbindung, Serverlogik |
| **Simon Dittmar** | Backend-Entwicklung | Schnittstellen, Authentifizierung, Testumgebung |
| **Paul Plonka** | Frontend-Entwicklung | UI-Implementierung, Komponentenlogik, Kommunikation mit API |
| **Daniel Wakker** | Frontend-Entwicklung | Layout, Responsivität, Performance optimierung |
| **Erik Hinsche** | UI/UX-Design | Benutzerführung, Gestaltungskonzept, Mockups |
| **Aya Lkhalidi** | Recherche & Evaluation | Marktanalyse, Dokumentation, Testplanung, Feedbacksammlung |
| **Marlon Joerns** | Dokumentations- und Projektkoordination | Dokumentation, Tool-Vergleiche, Präsentaionen|
| **Maximilian Reichel** | Organisation & Qualitätssicherung | Review-Prozesse |
 
## Kommunikationsstruktur

| Kommunikationsmittel | Zweck | Häufigkeit |
|:--|:--|:--|
| **GitHub Issues & Wiki** | Aufgabenverwaltung, Versionsdokumentation | laufend |
| **Discord** | Teamkommunikation, Abstimmung im Alltag | täglich |
| **wöchentliche Team-Meetings** | Fortschrittskontrolle, Aufgabenverteilung | 2× pro Woche |
| **Meetings mit Betreuer:innen (EAH)** | Statusbericht, technische Entscheidungen | nach Bedarf |

# 2. Technische Entscheidung

## 1. Architektur: 3-Tier-Architektur

### Entscheidung
Implementierung einer klassischen **3-Tier-Architektur** mit separierten Schichten:
- **Frontend-Tier** (React + Vite)
- **Backend-Tier** (NestJS REST API)
- **Database-Tier** (PostgreSQL)

### Gründe
- **Separation of Concerns**: Klare Trennung von Darstellung, Geschäftslogik und Datenverwaltung
- **Skalierbarkeit**: Jede Schicht kann unabhängig skaliert werden
- **Wartbarkeit**: Änderungen in einer Schicht beeinflussen andere nicht direkt
- **Team-Produktivität**: 8 Studierende können parallel an verschiedenen Schichten arbeiten
- **Deployment-Flexibilität**: Containerisierung ermöglicht unabhängiges Deployment

---

## 2. Frontend: React + Vite + TypeScript

### Entscheidung
**React** mit **Vite** als Build-Tool und **TypeScript** für Typsicherheit

### Gründe

#### React
- **Komponentenbasiertes Design**: Wiederverwendbare UI-Komponenten (z.B. `ButtonStandard`)
- **Reaktive Bindung**: Automatische UI-Updates bei Datenwechsel
- **Großes Ökosystem**: Viele Bibliotheken verfügbar (React Query, React Router)
- **Team-Vertrautheit**: Universell erlernte Technologie für Web-Entwicklung

#### Vite statt Webpack
- **Schnellere Entwicklung**: Instant Hot Module Replacement (HMR) durch ES-Module
- **Kleinere Bundle-Größe**: Bessere Optimierung für Produktion
- **Moderne Tooling**: Bessere DX (Developer Experience) durch einfache Konfiguration
- **TypeScript-Support out-of-the-box**: Keine zusätzliche Konfiguration nötig

#### TypeScript
- **Typsicherheit**: Fehler werden zur Compile-Zeit erkannt, nicht zur Laufzeit
- **Besseres IDE-Support**: Autocompletion und Refactoring
- **Dokumentation im Code**: Types dienen als Dokumentation
- **Wartbarkeit**: Weniger Bugs in größeren Teams

---

## 3. Backend: NestJS statt Express/Fastify

### Entscheidung
**NestJS** als Backend-Framework mit vorgegebener Architektur

### Gründe
- **Strukturierte Architektur**: Erzwingt Modular-/Service-/Controller-Pattern
  - *Controllers* handhaben HTTP-Requests
  - *Services* beinhalten Geschäftslogik
  - *Modules* organisieren Abhängigkeiten
- **Dependency Injection**: Eingebautes DI-System reduziert Boilerplate
- **TypeScript-First**: Vollständig in TypeScript geschrieben
- **Dekoratoren**: Sprechende Syntax für Route-Definition und Validierung
- **Skalierbarkeit**: Geeignet für größere, komplexere Anwendungen
- **Swagger-Integration**: Automatische API-Dokumentation mit `@nestjs/swagger`

### Alternativen überwunden
| Framework | Nachteil |
|-----------|----------|
| **Express** | Wenig Struktur → schnell chaotisch bei größerem Team |
| **Fastify** | Performant, aber weniger Struktur als NestJS |

---

## 4. ORM: Prisma statt TypeORM/Sequelize

### Entscheidung
**Prisma** als Object-Relational Mapping (ORM)

### Gründe
- **Intuitive Schema-Definition**: `schema.prisma` ist deklarativ und lesbar
- **Automatische Migrations**: `prisma migrate` generiert saubere SQL-Migrations
- **Type-Safety**: Generiert TypeScript-Types automatisch aus Schema
- **Developer Experience**: Studio-Tools und IntelliSense-Support
- **Prisma Client**: Typsicherer Query-Builder (keine String-Queries wie in SQL)
- **Seed-Support**: Eingebaute Funktionalität für Test-Daten (`seed.ts`)

### Beispiel-Vorteil
```typescript
// Mit Prisma: Typsicher, Autocompletion funktioniert
const admin = await this.prisma.admin.findMany({
  select: { id: true, name: true, email: true }, // Types sind bekannt
});

// Ohne Prisma würde man SQL-Strings schreiben
```

---

## 5. Datenbank: PostgreSQL

### Entscheidung
**PostgreSQL** statt SQLite, MySQL oder anderen Datenbanken

### Gründe
- **Robustheit**: Enterprise-Grade Datenbank mit ACID-Garantien
- **Skalierung**: Kann große Datenmengen handhaben
- **Compliance**: Datenschutz-konform (DSGVO), Self-Hosted möglich
- **Advanced Features**: JSON, Arrays, Full-Text-Search (für Zukunft wichtig)
- **Docker-Support**: Einfach containerisierbar mit `postgres:16` Image
- **Open Source**: Keine Lizenzkosten, volle Kontrolle
- **Team-Standard**: PostgreSQL ist in der Industrie weit verbreitet
- **Expertise**: Bereits Erfahrung mit PostgreSQL als Datenbank. Einfache Einarbeitung.

---

## 6. API-Integration: Auto-generierte React Query Hooks

### Entscheidung
Anstatt manueller Axios-Calls: **OpenAPI-Codegen** + **React Query** + Custom Hook-Generator

### Gründe und Ablauf

#### 1. Backend generiert OpenAPI-Spec
```
NestJS + @nestjs/swagger → http://localhost:3000/api-json
```
- Automatisch aus Decoratoren generiert
- Immer synchron mit tatsächlicher API

#### 2. Frontend generiert Services + Hooks
```bash
npm run openapi:gen
# ↓
# openapi-typescript-codegen → src/api/generate/services/
# Custom hook-generator → src/api/generate/hooks/
```

#### 3. Hooks werden in Komponenten verwendet
```typescript
const { data: admins } = useAdminAdminControllerFindAll(undefined, undefined);
```

### Gründe für diesen Ansatz
- **Single Source of Truth**: API-Spec ist die Quelle, nicht mehrere Dateien
- **Keine manuellen Fehler**: Typos in API-Pfaden sind unmöglich
- **Automatische Validierung**: TypeScript prüft Anfrage-/Antwort-Typen
- **Auto-Invalidation**: Mutations invalidieren automatisch Related Queries
- **Reduzierter Code**: Keine manuellen HTTP-Calls nötig
- **Wartbarkeit**: Backend-Änderungen → 1× `npm run openapi:gen` → Frontend aktualisiert

---

## 7. Containerisierung: Docker + Docker Compose

### Entscheidung
**Docker** für lokale Entwicklung und Deployment

### Gründe
- **Umgebungs-Konsistenz**: "Works on my machine" Problem gelöst
  - Alle Entwickler verwenden exakt gleiche Umgebung
  - Abhängigkeiten sind in Images definiert
- **Service-Verwaltung**: Docker Compose orchestriert 3 Services:
  ```
  backend (NestJS)
  ↓ REST API
  frontend (React)
  ↓ PostgreSQL
  database (PostgreSQL)
  ```
- **Port-Management**: Automatische Port-Binding (3000, 5173, 5432)
- **Volume-Mounts**: Hot-Reload in Entwicklung (`./backend:/app`)
- **Production-Ready**: Gleiche Images lokal wie in Produktion

### docker-compose.yml Struktur
```yaml
services:
  backend:
    build: ./backend        # Builds Dockerfile
    ports: ["3000:3000"]
    volumes: ["./backend:/app", "/app/node_modules"]  # Hot-reload

  frontend:
    build: ./frontend       # Builds Dockerfile
    ports: ["5173:5173"]
    environment:
      VITE_BACKEND_URL: "http://localhost:3000"

  db:
    image: postgres:16      # Vorgefertigtes Image
    ports: ["5432:5432"]
    volumes: ["pgdata:/var/lib/postgresql/data"]  # Persistente Daten
```

---

## 8. Datenverwaltung: Prisma Migrations + Seed

### Entscheidung
**Versionskontrollierte Database-Migrations** anstatt Manual SQL

### Gründe
- **Reproduzierbarkeit**: Jede Migration ist dokumentiert und in Git
- **Team-Synchronisation**: Alle Entwickler haben gleiches Schema
- **Rollback möglich**: Alte Migrations können reversed werden
- **Audit-Trail**: Geschichte aller Schema-Änderungen
- **Test-Daten**: `seed.ts` erstellt konsistente Test-Daten

### Workflow
```bash
# Schema-Änderung
1. Editiere backend/prisma/schema.prisma
2. Starte Migration: docker exec -it nest-backend npx prisma migrate dev
3. Commit schema.prisma + neuer migrations/ Ordner
4. Kollegen pullen → Migrations werden automatisch deployed
```

---

## 9. Authentifizierung: Cookie-basierte JWT

### Entscheidung
**JWT in HttpOnly Cookies** statt Authorization Header

### Gründe
- **CSRF-Schutz**: HttpOnly Cookies sind vor JavaScript-Zugriff geschützt
  - Verhindert XSS-Angriffe, die Token stehlen könnten
- **Automatisches Senden**: Browser sendet Cookie automatisch mit jeder Request
- **Einfacheres Frontend**: Kein manuelles Header-Setzen nötig
- **Session-ähnlich**: Benutzer bleibt eingeloggt zwischen Seiten-Reloads

### Implementierung
```typescript
// Backend: Login setzt Cookie
res.cookie('jwt', token, {
  httpOnly: true,              // JS kann nicht zugreifen
  secure: process.env.NODE_ENV === 'production',  // HTTPS nur in Prod
  sameSite: 'lax',            // CSRF-Schutz
  maxAge: 1000 * 60 * 60 * 24 // 1 Tag Gültigkeitsdauer
});

// Frontend: Kein Code nötig - Axios sendet automatisch
```

---

## 10. Validierung: class-validator + class-transformer

### Entscheidung
**Dekorator-basierte Validierung** in DTOs

### Gründe
- **Sprechende Syntax**: 
  ```typescript
  @IsEmail()
  @IsString()
  @MinLength(6)
  email: string;
  ```
- **Zentrale Validierung**: Ein Ort für alle Input-Validierung
- **Globales Validation Pipe**: Alle Requests werden automatisch validiert
- **Aussagekräftige Fehler**: Validierungsfehler werden sauber formatiert
- **Type-Konvertierung**: `class-transformer` konvertiert Input-Typen automatisch

### Beispiel
```typescript
// DTO mit Validierung
export class CreateAdminDto {
  @IsString()
  @MinLength(3)
  name: string;

  @IsEmail()
  email: string;

  @IsString()
  @MinLength(6)
  password: string;
}

// In Controller
@Post()
async create(@Body() createAdminDto: CreateAdminDto) {
  // Validierung ist AUTOMATISCH erfolgt
  // Ungültige Requests werden rejiziert bevor Service aufgerufen wird
}
```

---

## 11. Datenbank-Passwörter: bcrypt Hashing

### Entscheidung
**bcrypt** für Passwort-Hashing statt Plaintext oder einfaches SHA256

### Gründe
- **Sichere Hashing**: Passwörter können nicht einfach reversed werden
- **Salt + Rounds**: Jedes Passwort hat zufälligen Salt, multiple Rounds
- **Langsam absichtlich**: Verhindert Brute-Force-Angriffe (1 Passwort = 1+ Sekunde)
- **Standard-Bibliothek**: `bcrypt` Package ist weit verbreitet und getestet

### Implementierung
```typescript
const hashedPassword = await bcrypt.hash(plainPassword, 10);
// 10 = number of rounds (höher = langsamer aber sicherer)

// Beim Login: Vergleich ohne Plaintext zu speichern
const isValid = await bcrypt.compare(inputPassword, hashedPassword);
```

---

## 12. Code-Formatting: Prettier + ESLint

### Entscheidung
**ESLint** für Linting, **Prettier** für Auto-Formatting

### Gründe
- **Konsistenter Code-Style**: Ganzes Team folgt gleichen Regeln
- **Automatisch**: `npm run lint` behebt viele Fehler automatisch
- **Pre-commit**: Verhindert unformattierten Code in Git
- **TypeScript-Aware**: ESLint kennt TS-spezifische Fehler

---

## 13. Frontend Styling: Tailwind CSS

### Entscheidung
**Tailwind CSS** statt CSS-in-JS oder SCSS

### Gründe
- **Utility-First**: Schnelle Styling ohne CSS-Dateien zu schreiben
- **Bundle-Size**: Nur genutzete Klassen werden eingebunden (Tree-Shaking)
- **Konsistenz**: Vordefiniertes Design-System (Farben, Spacing, etc.)
- **Team-Produktivität**: Weniger Time-to-Value für Styling
- **Responsive Design**: Einfache `md:` / `lg:` Präfixe für Breakpoints

### Beispiel
```tsx
<button className="px-4 py-2 bg-blue-500 hover:bg-blue-600 rounded">
  Click me
</button>
```

---

## 14. Routing: React Router v7

### Entscheidung
**React Router** für Client-Side Routing

### Gründe
- **SPA-Standard**: Ermöglicht Single-Page-Application ohne Seiten-Reloads
- **Lazy Loading**: Komponenten können lazy loaded werden
- **Nested Routes**: Komplexe Routing-Strukturen möglich
- **Browser-Integration**: History API für Back-Button Support
- **Query-Parameter**: URL-State ist shareable und bookmarkable

### Routes
```
/                → HomePage (Landing)
/adminseite     → Admin Login/Dashboard
/customerseite  → User Voting Interface
```

---

## 15. HTTP-Client: Axios

### Entscheidung
**Axios** (über auto-generierte Services) statt Fetch API oder andere

### Gründe
- **Request-Interceptors**: Automatische JWT-Cookie-Handling
- **Retry-Logic**: Eingebaute Wiederholung bei Fehlern
- **Timeout-Support**: Konfigurierbare Request-Timeouts
- **Request Cancellation**: Laufende Requests können abgebrochen werden
- **Bessere Error-Handling**: Konsistente Error-Struktur

---

## 16. State-Management: React Query (TanStack Query)

### Entscheidung
**React Query** statt Redux/Zustand/Context

### Gründe
- **Server-State Management**: Optimiert für API-Daten, nicht globaler State
- **Automatisches Caching**: Verhindert redundante API-Calls
- **Background Sync**: Daten im Hintergrund aktualisieren
- **Offline-Support**: Requests queuen, wenn keine Verbindung
- **Developer Tools**: Browser-Extension für Debugging
- **Weniger Boilerplate**: Viel weniger Code als Redux

### Beispiel
```typescript
// Automatisches Caching + Re-fetching
const { data: admins, isLoading } = useAdminAdminControllerFindAll(undefined, undefined);

// Mutations mit Auto-Invalidation
const createAdmin = useAdminAdminControllerCreate();
createAdmin.mutate({ name: "Test", email: "test@test.com", password: "pwd" });
// → Danach wird useAdminAdminControllerFindAll() automatisch neu gefetcht
```

---

## 17. Packagemanagement: npm (keine yarn/pnpm)

### Entscheidung
**npm** als Package Manager (aktuell standard in Node-Ecosystem)

### Gründe
- **Default**: In jedem Node.js-Installation enthalten
- **Einfachheit**: Keine zusätzliche Installation für neue Entwickler
- **Team-Kompatibilität**: Alle können mit npm arbeiten
- **Lock-File**: `package-lock.json` sichert Versions-Konsistenz

---

## Zusammenfassung: Entscheidungs-Matrix

| Bereich | Tool | Alternative | Grund für Wahl |
|---------|------|-------------|-----------------|
| **Frontend-Framework** | React | Vue, Svelte | Skalierbarkeit, Ökosystem |
| **Build-Tool** | Vite | Webpack | HMR Performance, einfache Config |
| **Typsicherheit** | TypeScript | JavaScript | Fehler-Prävention, IDE-Support |
| **Backend-Framework** | NestJS | Express, Fastify | Struktur, DI, Skalierbarkeit |
| **ORM** | Prisma | TypeORM, Sequelize | DX, Type-Safety, Migrations |
| **Datenbank** | PostgreSQL | MySQL, SQLite | Robustheit, DSGVO-konform |
| **API-Integration** | OpenAPI-Codegen + React Query | Manuelle Axios | Single Source of Truth, Type-Safety |
| **Container** | Docker Compose | Kubernetes | Einfachheit, Entwicklung, Self-Hosted |
| **Authentifizierung** | JWT Cookies | Session-Cookies, OAuth | CSRF-Schutz, Einfachheit |
| **Validierung** | class-validator | Joi, Zod | NestJS-Integration, Dekoratoren |
| **Passwörter** | bcrypt | SHA256, Plaintext | Sicherheit, Brute-Force-Resistance |
| **Styling** | Tailwind CSS | CSS Modules, Styled-Components | Utility-First, Bundle-Size |
| **Routing** | React Router | TanStack Router, Remix | SPA-Standard, Stabilität |
| **HTTP-Client** | Axios | Fetch, Got | Interceptors, Error-Handling |
| **State-Mgmt** | React Query | Redux, Zustand, Context | Server-State Optimierung |
| **Linting** | ESLint | TSLint | TS-Support, Ekosystem |
| **Formatting** | Prettier | ESLint --fix | Deterministische Formatierung |

---

## Fazit

Die technischen Entscheidungen in Confeed sind **begründet durch**:

1. **Team-Produktivität**: Moderne, gut dokumentierte Tools reduzieren Lernkurve
2. **Wartbarkeit**: Klare Struktur (NestJS-Module, 3-Tier) hilft 8 Studierenden
3. **Sicherheit**: bcrypt, HttpOnly Cookies, TypeScript-Validierung
4. **Skalierbarkeit**: Containerisierung, ORM-Abstraktionen, Auto-generierte APIs
5. **Developer Experience**: Hot-Reload, Type-Safety, Automatische Dokumentation (Swagger)
6. **Self-Hosted**: PostgreSQL, Docker, keine Cloud-Lock-ins

Keine dieser Entscheidungen ist "universell richtig" — aber alle sind gut begründet für die spezifischen Anforderungen dieses Projekts.


# 3. Architektur & Systemdesign

##  Schichten Architektur
Unser System läuft vollständig in Docker und besteht aus drei Containern: einem PostgreSQL-Container für die Datenbank, einem Backend-Container mit NestJS und Prisma für API-Logik und Datenzugriff sowie einem Frontend-Container mit React/Vite und Tailwind, der über die REST-API des Backends kommuniziert; zusätzlich wird OpenAPI/Swagger genutzt, um die API zu dokumentieren und automatisch Frontend-Clients zu generieren.

```text
╔════════════════════════════════════════════════════════════════════════════╗
║                     DOCKER-COMPOSE-UMGEBUNG                                ║
║      (Services: frontend-service · backend-service · postgres-service)     ║
╚════════════════════════════════════════════════════════════════════════════╝
║                              ▲                                             ║
║                              │                                             ║
║                              ▼                                             ║
╔════════════════════════════════════════════════════════════════════════════╗
║                          PRESENTATION LAYER                                ║
║                          (Frontend – React)                                ║
║                                                                            ║
║  ┌──────────────────────────────────────────────────────────────────┐      ║
║  │  React Application (Vite + TypeScript + Tailwind)                │      ║
║  │  ✓ Admin Login Page      ✓ CRUD Management Interfaces            │      ║
║  │  ✓ User Rating Panel     ✓ Conference Management                 │      ║
║  │  ✓ Responsive UI         ✓ Client State (React Query)            │      ║
║  │                                                                  │      ║
║  │  Port: 5173              OpenAPI-Client / generierte Hooks       │      ║
║  └──────────────────────────────────────────────────────────────────┘      ║
║                              ▲                                             ║
║                              │ HTTP / JSON (mit JWT-Cookie)                ║
║                              ▼                                             ║
╠════════════════════════════════════════════════════════════════════════════╣
║                       APPLICATION LAYER                                    ║
║                     (Backend – NestJS REST API)                            ║
║                                                                            ║
║  ┌──────────────────────────────────────────────────────────────────┐      ║
║  │  NestJS Framework (TypeScript + Express)                         │      ║
║  │                                                                  │      ║
║  │  Controllers               Services            Modules           │      ║
║  │                                                                  │      ║
║  │  ✓ Request Validation (class-validator)                          │      ║
║  │  ✓ JWT Authentication (Guards)                                   │      ║
║  │  ✓ Error Handling                                                │      ║
║  │  ✓ Swagger / OpenAPI-Doku (/api)                                 │      ║
║  │                                                                  │      ║
║  │  Port: 3000                                                      │      ║
║  └──────────────────────────────────────────────────────────────────┘      ║
║                              ▲                                             ║
║                              │ Prisma ORM Queries                          ║
║                              ▼                                             ║
╠════════════════════════════════════════════════════════════════════════════╣
║                        DATA ACCESS LAYER                                   ║
║                        (Database – PostgreSQL)                             ║
║                                                                            ║
║  ┌──────────────────────────────────────────────────────────────────┐      ║
║  │  PostgreSQL Relational Database                                  │      ║
║  │                                                                  │      ║
║  │  Entities              Relationships           Migrations        │      ║
║  │  ├─ Admin             ├─ Conference → Users    ├─ /migrations/   │      ║
║  │  ├─ User              ├─ User → Presentations  ├─ schema.prisma  │      ║
║  │  ├─ Conference        ├─ Presentation → Rating └─ seed.ts        │      ║
║  │  ├─ Presentation      ├─ User ↔ Presentation (n:m)               │      ║
║  │  ├─ Rating            └─ Cascade Delete Rules                    │      ║
║  │                                                                  │      ║
║  │  Port: 5432           Volume: Database Persistence               │      ║
║  └──────────────────────────────────────────────────────────────────┘      ║
╚════════════════════════════════════════════════════════════════════════════╝
```


## Kommunikationsfluss:

```
User Action (Browser)
     │
     ▼
React Component (PageWithMenu, AdminCRUD, etc.)
     │
     ▼
Auto-generated React Query Hook
     │ useAdminAdminControllerCreate(), etc.
     ▼
HTTP Request + JWT Cookie
     │
     ├─► CORS Check (Frontend: 5173 → Backend: 3000)
     │
     ▼
NestJS Controller (Receives Request)
     │
     ├─► JWT Authentication Guard (Validates Cookie)
     ├─► Request Validation Pipe (class-validator)
     │
     ▼
NestJS Service (Business Logic)
     │
     ├─► Input Validation
     ├─► Data Processing
     ├─► Authorization Checks
     │
     ▼
Prisma ORM
     │
     ├─► Type-safe Query Building
     ├─► SQL Generation
     │
     ▼
PostgreSQL Database
     │
     ├─► Query Execution
     ├─► Transaction Management
     ├─► Data Retrieval/Persistence
     │ 
     ▼
Response (JSON)
     │
     ├─► HTTP Response
     ├─► Set-Cookie (if login)
     │
     ▼
React Component (Updates State)
     │
     ├─► React Query Cache Update
     ├─► UI Re-render
     │
     ▼
User Sees Updated Content
```

## Hauptfunktionen
- Admin-Verwaltung (Authentifizierung, CRUD-Operationen)
- Konferenz-Verwaltung (Erstellen, Bearbeiten, Löschen)
- Präsentationen mit mehreren Sprechern (n:m-Beziehung)
- Feedback geben, Benutzer-Bewertungen (Inhalt, Stil, Folien)
- Cookie-basierte JWT-Authentifizierung

---

# 4. Backend-Architektur

## Technologie-Stack
- **Framework:** NestJS
- **ORM:** Prisma
- **Datenbank:** PostgreSQL
- **Authentifizierung:** JWT + Cookie
- **Passwort-Hashing:** bcrypt
- **Validierung:** class-validator
- **API-Dokumentation:** Swagger/OpenAPI

## Modulstruktur

Das Backend folgt der NestJS-Konvention und ist in folgende Module unterteilt:

#### 1. **Admin-Modul** (`backend/src/admin/`)

Verwaltung von Admin-Benutzern mit Authentifizierung.

**Dateien:**
- `admin.service.ts` - Business-Logik
- `admin.controller.ts` - HTTP-Endpoints
- `admin.module.ts` - Modul-Definition
- `dto/` - Data Transfer Objects (create-admin.dto, update-admin.dto, login-admin.dto)
- `entities/` - Type-safe Klassen

**Hauptfunktionen:**
```typescript
// Admin erstellen (registrieren)
POST /admin
Body: { name, email, password }

// Admin-Login
POST /admin/login
Body: { email, password }
Response: Sets JWT Cookie

// Aktuellen Admin abrufen
GET /admin/me
Headers: JWT Cookie

// Alle Admins auflisten
GET /admin

// Admin abrufen
GET /admin/:id

// Admin aktualisieren
PATCH /admin/:id
Body: { name, email, password }

// Admin löschen
DELETE /admin/:id

// Logout
POST /admin/logout
Response: Clears JWT Cookie
```

**Service-Methoden:**
```typescript
create(createAdminDto)          // Erstellt Admin (Passwort gehashed)
findAll()                       // Alle Admins (password nicht included)
findOne(id)                     // Einzelner Admin
update(id, updateAdminDto)      // Admin aktualisieren
remove(id)                      // Admin löschen
findByEmail(email)              // Admin nach E-Mail suchen
```

#### 2. **Auth-Modul** (`backend/src/auth/`)

Authentifizierungs-Logik für Admins und Benutzer.

**Dateien:**
- `auth.service.ts` - Authentifizierungs-Logik
- `jwt.strategy.ts` - JWT-Strategie für Admins
- `jwt-user.strategy.ts` - JWT-Strategie für Benutzer
- `jwt-auth.guard.ts` - Schutz für geschützte Routen

**Key Features:**
- Admin-Registrierung mit E-Mail-Validierung
- Passwort-Verifizierung mit bcrypt
- JWT-Token-Generierung
- Cookie-basiertes Token-Management
- Benutzer-Authentifizierung mit Code

**Auth-Flow:**
```
1. Admin/Benutzer sendet Anmeldedaten
2. Service validiert Daten gegen Datenbank
3. Passwort wird mit bcrypt verglichen
4. JWT-Token wird generiert
5. Token wird in httpOnly Cookie gespeichert
6. Cookie wird bei Logout gelöscht
```

#### 3. **Conference-Modul** (`backend/src/conference/`)

Management von Konferenzen.

**Endpoints:**
```typescript
POST /conference              // Konferenz erstellen
GET /conference               // Alle Konferenzen
GET /conference/:id           // Einzelne Konferenz
PATCH /conference/:id         // Konferenz aktualisieren
DELETE /conference/:id        // Konferenz löschen
```

**Service-Methoden:**
```typescript
create(createConferenceDto)          // Neue Konferenz
findAll()                            // Alle Konferenzen
findOne(id)                          // Einzelne Konferenz
update(id, updateConferenceDto)      // Aktualisieren
remove(id)                           // Löschen
```

**Eigenschaften:**
- `id` (Integer, Primary Key)
- `name` (String)
- `location` (String)
- `startDate` (DateTime)
- `endDate` (DateTime)
- `createdAt` (DateTime)
- Beziehungen: Users, Presentations

#### 4. **User-Modul** (`backend/src/user/`)

Verwaltung von Konferenzbesuchern/Benutzer.

**Endpoints:**
```typescript
POST /user                    // Benutzer erstellen
GET /user                     // Alle Benutzer
GET /user/:id                 // Einzelner Benutzer
PATCH /user/:id               // Benutzer aktualisieren
DELETE /user/:id              // Benutzer löschen
POST /user/login              // Benutzer-Login mit Code
```

**Service-Methoden:**
```typescript
create(createUserDto)                    // Neuer Benutzer (generiert eindeutigen Code)
findAll()                                // Alle Benutzer
findOne(id)                              // Einzelner Benutzer
findOneByCode(code)                      // Benutzer nach Code suchen
update(id, updateUserDto)                // Aktualisieren
remove(id)                               // Löschen
addPresentation(userId, presentationId)  // Benutzer zu Präsentation hinzufügen
removePresentation(userId, presentationId) // Benutzer von Präsentation entfernen
```

**Besonderheiten:**
- Automatische Generierung eines eindeutigen 5-stelligen alphanumerischen Codes
- Code ist die Authentifizierungs-Methode für Benutzer (nicht E-Mail)
- Beziehung zu Präsentationen (n:m - Benutzer können mehrere Präsentationen halten)
- Beziehung zu Bewertungen (1:n - Benutzer kann mehrere bewerten)

#### 5. **Presentation-Modul** (`backend/src/presentation/`)

Verwaltung von Präsentationen mit Sprecher-Unterstützung.

**Endpoints:**
```typescript
POST /presentation                    // Präsentation erstellen
GET /presentation                     // Alle Präsentationen
GET /presentation/:id                 // Einzelne Präsentation
PATCH /presentation/:id               // Präsentation aktualisieren
DELETE /presentation/:id              // Präsentation löschen
POST /presentation/:id/presenter/:uid  // Sprecher hinzufügen
DELETE /presentation/:id/presenter/:uid // Sprecher entfernen
```

**Service-Methoden:**
```typescript
create(createPresentationDto)          // Neue Präsentation
findAll()                              // Alle Präsentationen
findOne(id)                            // Einzelne Präsentation
update(id, updatePresentationDto)      // Aktualisieren
remove(id)                             // Löschen
addPresenter(presentationId, userId)   // Sprecher hinzufügen (n:m)
removePresenter(presentationId, userId) // Sprecher entfernen
```

**Eigenschaften:**
- `id` (Integer, Primary Key)
- `title` (String)
- `agendaPosition` (Integer)
- `status` (Enum: ACTIVE, INACTIVE)
- `conferenceId` (Foreign Key zu Conference)
- `presenters` (n:m-Beziehung zu User)
- `ratings` (1:n-Beziehung zu Rating)

**Besonderheiten:**
- Multiple Sprecher pro Präsentation (n:m-Beziehung)
- Status-Verwaltung (ACTIVE/INACTIVE)
- Automatische Ordnung nach Agenda-Position

#### 6. **Rating-Modul** (`backend/src/rating/`)

Verwaltung von Präsentations-Bewertungen.

**Endpoints:**
```typescript
POST /rating                  // Bewertung erstellen
GET /rating                   // Alle Bewertungen
GET /rating/:id               // Einzelne Bewertung
PATCH /rating/:id             // Bewertung aktualisieren
DELETE /rating/:id            // Bewertung löschen
```

**Service-Methoden:**
```typescript
create(createRatingDto)       // Neue Bewertung
findAll()                     // Alle Bewertungen
findOne(id)                   // Einzelne Bewertung
update(id, updateRatingDto)   // Aktualisieren
remove(id)                    // Löschen
```

**Eigenschaften:**
- `id` (Integer, Primary Key)
- `contentsRating` (Integer) - Bewertung des Inhalts
- `styleRating` (Integer) - Bewertung des Präsentationsstils
- `slidesRating` (Integer) - Bewertung der Folien
- `userId` (Foreign Key zu User)
- `presentationId` (Foreign Key zu Presentation)
- `createdAt` (DateTime)

**Besonderheiten:**
- 3-dimensionale Bewertung (Inhalt, Stil, Folien)
- Verknüpfung von Benutzer und Präsentation
- Zeitstempel bei Erstellung

#### 7. **Prisma-Modul** (`backend/src/prisma/`)

Datenbank-Abstraktionsschicht.

**PrismaService:**
- Erweitert den PrismaClient
- Wird in alle Services injiziert
- Verwaltet die Datenbank-Verbindung
- Best Practice: Verwende `select` zum Ausschluss sensibler Daten (z.B. Passwörter)

### NestJS-Patterns

#### Dependency Injection
```typescript
constructor(private readonly prisma: PrismaService) {}
```

#### Validierung & DTOs
- Alle DTOs verwenden `class-validator` Decorators
- Global Validation Pipe in `main.ts` mit `transform: true`
- Automatische Konvertierung von ISO 8601 Datums-Strings zu Date-Objekten

#### Error Handling
```typescript
if (!resource) {
  throw new NotFoundException(`Resource with ID ${id} not found`);
}
```

#### Password Hashing
```typescript
import * as bcrypt from 'bcrypt';
const hashed = await bcrypt.hash(password, 10);
```

---

## 4. Frontend-Architektur

### Technologie-Stack
- **Framework:** React 18
- **Build-Tool:** Vite
- **Styling:** Tailwind CSS
- **Routing:** React Router
- **State Management:** React Query (Auto-generiert aus OpenAPI)
- **Sprache:** TypeScript

### Projektstruktur

```
frontend/
├── src/
│   ├── App.tsx                      # Main Router & Layout
│   ├── main.tsx                     # Entry Point
│   ├── index.css                    # Global Styles
│   ├── App.css                      # App-spezifische Styles
│   │
│   ├── api/                         # Auto-generierte API-Hooks & Services
│   │   ├── generate/
│   │   │   ├── services/           # Axios-basierte Services (generiert)
│   │   │   ├── hooks/              # React Query Hooks (generiert)
│   │   │   └── core/OpenAPI.ts     # API-Konfiguration
│   │   └── generate-hooks.js       # Hook-Generierungs-Skript
│   │
│   ├── common/                      # Wiederverwendbare Komponenten
│   │   ├── ButtonRoundedLgPrimaryBasic.tsx
│   │   └── ... (weitere UI-Komponenten)
│   │
│   ├── components/                  # Projekt-spezifische Komponenten
│   │   ├── TopMenuBar.tsx           # Mobile Menu
│   │   ├── Sidebar.tsx              # Desktop Navigation
│   │   └── ... (weitere Komponenten)
│   │
│   ├── pages/                       # Seiten-Komponenten
│   │   ├── AdminLogin.tsx
│   │   ├── UserPanel.tsx
│   │   ├── NewConference.tsx
│   │   ├── AdminCRUD.tsx
│   │   ├── ConferenceCRUD.tsx
│   │   ├── PresentationCRUD.tsx
│   │   ├── RatingCRUD.tsx
│   │   ├── UserCRUD.tsx
│   │   └── ComponentShowcase.tsx
│   │
│   ├── config/                      # Konfigurationsdateien
│   ├── entities/                    # Type-Definitionen
│   ├── helper/                      # Hilfsfunktionen
│   ├── assets/                      # Bilder & Medien
│   └── App.tsx
│
├── vite.config.ts                  # Vite-Konfiguration
├── tsconfig.json                   # TypeScript-Konfiguration
├── package.json                    # Dependencies
└── index.html                      # HTML-Einstiegspunkt
```

### Routing

Die Routing-Struktur ist in `App.tsx` definiert:

```typescript
// Öffentliche Routes
GET  /                           → HomePage
GET  /adminseite                 → AdminSeite (Admin Login)
GET  /userpanel                  → UserPanel (Benutzerverwaltung)
GET  /newconference              → NewConference (Konferenz erstellen)

// CRUD Routes (mit Menü)
GET  /crud/admins                → AdminCRUD
GET  /crud/conferences           → ConferenceCRUD
GET  /crud/presentations         → PresentationCRUD
GET  /crud/ratings               → RatingCRUD
GET  /crud/users                 → UserCRUD

// Component Testing
GET  /componentshowcase          → ComponentShowcase
```

### API-Integration (Auto-generierte Hooks)

**Wichtig:** Das Frontend verwendet ausschließlich auto-generierte React Query Hooks, NICHT manuelle axios Aufrufe!

#### Hook-Generierungs-Workflow

1. **Backend** exposiert OpenAPI-Spec unter `http://localhost:3000/api-json`
2. **Generator** (`npm run openapi:gen`) erstellt:
   - Axios-basierte Services in `src/api/generate/services/`
   - React Query Hooks in `src/api/generate/hooks/`
   - OpenAPI-Konfiguration in `src/api/generate/core/OpenAPI.ts`
3. **Komponenten** verwenden die generierten Hooks

#### Hook-Naming-Konvention

- **Queries (GET):** `use<Service><Method>(args?, options?)`
  ```typescript
  const { data: admins, isLoading, error } = useAdminAdminControllerFindAll(undefined, undefined);
  ```

- **Mutations (POST/PUT/PATCH/DELETE):** `use<Service><Method>(options?)`
  ```typescript
  const createAdmin = useAdminAdminControllerCreate();
  createAdmin.mutate({
    name: "Test",
    email: "test@test.com",
    password: "password"
  });
  ```

#### Wichtige Hook-Details

- Beide `args` und `options` sind optional in Query-Hooks
- TypeScript erfordert `undefined` zu übergeben, wenn nicht verwendet
- Mutations invalidieren automatisch `<Service>.findAll` Queries nach erfolgreichem Abschluss
- OpenAPI-Konfiguration MUSS `BASE: 'http://localhost:3000'` und `WITH_CREDENTIALS: true` haben

#### Hooks nach Backend-API-Änderungen regenerieren

```bash
cd frontend
npm run openapi:gen
```

### Responsive Design

Das Frontend implementiert ein responsive Design mit Tailwind CSS:

- **Mobile-First:** Standardstyling für mobile Geräte
- **Desktop-Menü:** Sidebar wird ab `md` Breakpoint (1120px) angezeigt
- **Mobile-Menü:** TopMenuBar bei kleineren Bildschirmen
- **Dynamische Padding:** Content-Padding passt sich an Sidebar-Breite an

```typescript
<div style={{ 
  paddingLeft: isDesktop ? `${sidebarWidth}px` : 0,
  transition: isDesktop ? 'padding-left 75ms' : 'none'
}}>
```

### Komponenten-Struktur

#### Common Components (Wiederverwendbar)
- `ButtonRoundedLgPrimaryBasic.tsx` - Standard Button
- Wind UI Components (angepasst für Props)

**Pattern:** Komponenten nehmen Props an statt hardcodeter Werte:
```typescript
export function ButtonStandard({ children, onClick }: { 
  children: ReactNode; 
  onClick: () => void; 
}) {
  return (
    <button onClick={onClick} className="...">
      {children}
    </button>
  );
}
```

#### Custom Components
- `TopMenuBar.tsx` - Mobile Navigation
- `Sidebar.tsx` - Desktop Navigation mit Collapse-Funktion

#### Page Components
- Einzelne Pages unter `src/pages/`
- Verwenden `PageWithMenu` Wrapper für konsistentes Layout
- Nutzen auto-generierte API-Hooks für Daten-Fetching

# Swagger / OpenAPI:

##  Swagger & Typensicherung - Kompakt

## 1. Swagger & Backend-Typisierung

### DTO mit Validierung
`backend/src/admin/dto/create-admin.dto.ts`

```typescript
import { IsEmail, IsNotEmpty, IsString, MinLength } from 'class-validator';

export class CreateAdminDto {
  @IsString() @IsNotEmpty()
  name: string;
  
  @IsEmail()
  email: string;
  
  @IsString() @MinLength(6)
  password: string;
}
```

**Effekt:** TypeScript erzwingt korrekte Felder. Backend validiert automatisch.

### Controller generiert Swagger automatisch
`backend/src/admin/admin.controller.ts`

```typescript
@Controller('admin')
export class AdminController {
  @Post()
  async create(@Body() createAdminDto: CreateAdminDto): Promise<Admin> {
    return await this.authService.register(createAdminDto);
  }

  @Get()
  async findAll(): Promise<Admin[]> {
    // Passwort wird ausgeschlossen (nur id, name, email)
    return await this.adminService.findAll();
  }
}
```

**Swagger dokumentiert automatisch:**
- HTTP-Verben (POST, GET)
- Erforderliche Felder aus DTO
- Response-Typen (Admin, Admin[])

**Zugriff:**
- Swagger UI: `http://localhost:3000/api`
- OpenAPI JSON: `http://localhost:3000/api-json`

---

## 2. Typensichere Hook-Generierung (FE ↔ BE)

### Warum Hooks?
Backend → **OpenAPI JSON** → Frontend Hooks (automatisch typsicher)

### Generator-Script
`frontend/src/api/generate-hooks.js` - Auszug

```javascript
function detectHttpMethod(methodBody) {
  if (methodBody.includes("method: 'POST'")) return "POST";
  if (methodBody.includes("method: 'GET'")) return "GET";
}

// GET → Query Hook | POST/PUT/PATCH/DELETE → Mutation Hook
if (isMutation) {
  hookExports.push(`
export function ${hookName}(options?: any) {
  return createMutationHook(
    '${serviceName}.${methodName}',
    ${serviceName}.${methodName},
    ['${invalidateKey}'] // Auto-invalidate: findAll() neu laden
  )(options);
}`);
}
```

**Generiert automatisch:** `useAdminCreate()`, `useAdminFindAll()`, etc.

### Hook Factory
`frontend/src/api/hooksFactory.ts` - Auszug

```typescript
// Query Hook (GET)
export function createQueryHook<TData, TArgs>(
  key: string, 
  fetcher: (...args: TArgs) => Promise<TData>
) {
  return function useGeneratedQuery(args?: TArgs, options?: UseQueryOptions<TData>) {
    return useQuery({
      queryKey: args ? [key, ...args] : [key],
      queryFn: () => fetcher(...(args as TArgs)),
      ...options,
    });
  };
}

// Mutation Hook (POST/PUT/PATCH/DELETE) mit Auto-Invalidation
export function createMutationHook<TData, TArgs>(
  key: string,
  fetcher: (...args: TArgs) => Promise<TData>,
  invalidateKeys: string[] = []
) {
  return function useGeneratedMutation(options?: UseMutationOptions<TData>) {
    return useMutation({
      mutationFn: (args) => fetcher(...(Array.isArray(args) ? args : [args])),
      onSuccess: (...params) => {
        // 🔄 Auto-Invalidation: Nach POST/PATCH/DELETE wird findAll() neu geladen
        invalidateKeys.forEach(k => queryClient.invalidateQueries({ queryKey: [k] }));
        if (options?.onSuccess) options.onSuccess(...params);
      },
      ...options,
    });
  };
}
```

**Typensicherheit:**
- `<TData>` = Response-Typ (z.B. `Admin[]`)
- `<TArgs>` = Argument-Typen (z.B. `[CreateAdminDto]`)

---

## 3. React Hooks - Praktische Nutzung

### Resource Config
`frontend/src/config/resourceConfigs.tsx`

```typescript
import {
  useAdminAdminControllerFindAll,
  useAdminAdminControllerCreate,
  useAdminAdminControllerUpdate,
  useAdminAdminControllerRemove,
} from "../api/generate/hooks/AdminService.hooks";

export const adminConfig = {
  title: "Admin-Verwaltung",
  useFindAll: useAdminAdminControllerFindAll,  // GET Hook
  useCreate: useAdminAdminControllerCreate,    // POST Hook
  useUpdate: useAdminAdminControllerUpdate,    // PATCH Hook
  useRemove: useAdminAdminControllerRemove,    // DELETE Hook
};
```

### CRUD Component
`frontend/src/components/CRUDPanel.tsx` - Auszug

```tsx
export default function CRUDPanel({ config }: CRUDPanelProps) {
  // Query Hook: Typsichere Daten mit isLoading, error
  const { data: items, isLoading } = config.useFindAll();

  // Mutation Hooks
  const createMutation = config.useCreate();
  const updateMutation = config.useUpdate();
  const removeMutation = config.useRemove();

  function handleCreate(formData: any) {
    // Mutation wird aufgerufen (typsicher!)
    createMutation.mutate(formData, {
      onSuccess: () => {
        // 🔄 Auto-Invalidation: findAll() wird automatisch neu geladen!
        console.log("Item erstellt & Liste aktualisiert");
      },
      onError: (err) => console.error(err),
    });
  }

  function handleDelete(id: number) {
    removeMutation.mutate(id, {
      // Auto-Invalidation: findAll() wird neugeladen
    });
  }

  return (
    <>
      {isLoading && <p>Lädt...</p>}
      {items?.map(item => (
        <Card key={item.id}>
          <p>{item.name}</p>
          <button onClick={() => handleDelete(item.id)}>Löschen</button>
        </Card>
      ))}
    </>
  );
}
```

**Typensicherheit:** IDE-Autocompletion, compile-time Fehler statt runtime.

---

## 4. Optimierte API-Abfragen (Query Caching & Invalidation)

### Auto-Invalidation nach Mutations

```typescript
// **Ohne** Invalidation: UI zeigt alte Daten
createMutation.mutate(newAdmin);
// Nutzer sieht Item nicht sofort in der Liste!

// **Mit** Auto-Invalidation: UI aktualisiert sich sofort
// Hooks generieren automatisch:
createMutationHook(key, fetcher, ['AdminService.findAll'])
// → Nach erfolgreichem POST wird findAll() neu geladen
```

### Query Caching (React Query)

```typescript
// Erste Abfrage: Fetched von Backend
const { data: admins } = useAdminFindAll();  // HTTP Request

// Zweite Abfrage (innerhalb von staleTime): Cache wird genutzt
const { data: admins2 } = useAdminFindAll(); // ← Kein HTTP Request!

// Nach staleTime: Hintergrund-Refresh (stale-while-revalidate)
// Nach Mutation: Invalidation → sofort neu laden
```

### Praktische Optimierung

```typescript
// Pagination mit typsicheren Hooks
const { data: pageData } = useAdminFindAll(
  { page: 1, limit: 10 },  // Args typsicher!
  { staleTime: 5 * 60 * 1000 } // 5 Min cachen
);

// Abhängige Queries
const { data: admin } = useAdminFindOne(
  { id: selectedAdminId },
  { enabled: !!selectedAdminId } // Nur laden wenn nötig
);

// Parallele Queries (alle gleichzeitig laden)
const { data: admins } = useAdminFindAll();
const { data: conferences } = useConferenceFindAll();
const { data: presentations } = usePresentationFindAll();
// → Alle 3 Requests parallel, nicht sequenziell!
```

---

## 5. Kompletter Fluss

```
┌────────────────────────────────────────────────┐
│ 1. BACKEND: DTO Definieren                     │
│    @IsEmail() @MinLength(6) → Validierung      │
└────────────────────────────────────────────────┘
                      ↓
┌────────────────────────────────────────────────┐
│ 2. SWAGGER: Automatisch generiert              │
│    http://localhost:3000/api-json              │
└────────────────────────────────────────────────┘
                      ↓
┌────────────────────────────────────────────────┐
│ 3. FRONTEND: Hooks generieren                  │
│    npm run openapi:gen                         │
│    → useAdminCreate(), useAdminFindAll()       │
└────────────────────────────────────────────────┘
                      ↓
┌────────────────────────────────────────────────┐
│ 4. REACT: Hooks in Komponenten nutzen          │
│    const { data } = useFindAll()               │
│    createMutation.mutate(formData)             │
│    → Auto-Invalidation & Caching               │
└────────────────────────────────────────────────┘

ERGEBNIS: ✅ End-to-End typsicher + optimiert!
```

---

## 6. Beispiel: Admin erstellen

**Frontend:**
```typescript
const createAdmin = useAdminCreate();
createAdmin.mutate({
  name: "Jane",
  email: "jane@example.com",
  password: "secure123"
}); // ← Typsicher!
```

**Backend:**
1. `ValidationPipe` prüft: @IsEmail(), @MinLength(6) ✅
2. `bcrypt.hash()` hasht Passwort (irreversibel)
3. `adminService.findAll()` excludiert Passwort
4. Response: `{ id: 1, name: "Jane", email: "jane@example.com" }`

**Frontend erhält:**
- Typsichere Daten (`.id`, `.name`, `.email`)
- Auto-Invalidation: `findAll()` wird neugeladen
- UI aktualisiert sich automatisch

---

## 7. Backend-Änderung → Frontend automatisch aktualisiert

**Backend ändert DTO:**
```typescript
export class CreateAdminDto {
  // ... alte Felder ...
  @IsString() @IsOptional()
  department?: string; // ✨ NEU
}
```

**Workflow:**
```bash
# 1. Backend neu starten → Swagger aktualisiert
# 2. Frontend regenerieren
npm run openapi:gen

# 3. Hook kennt jetzt `department`
const createAdmin = useAdminCreate();
createAdmin.mutate({
  name: "Jane",
  email: "jane@example.com",
  password: "secure123",
  department: "Engineering" // ← IDE kennt dieses Feld!
});
```

** **Ohne** Hook-Generierung:**
- Manueller Axios Code
- Keine Typensicherheit
- Frontend-Änderungen nach Backend-Update vergessen

---

## 8. Sicherheit

| Feature | Implementierung |
|---------|-----------------|
| **Password Hashing** | bcrypt (10 Rounds) |
| **Passwort ausgeschlossen** | Prisma `select` in `findAll()` |
| **Input Validation** | DTOs mit `@IsEmail()`, `@MinLength()` |
| **JWT-Cookie (HttpOnly)** | Nicht via JavaScript zugänglich |
| **CORS mit Credentials** | `credentials: true` + `withCredentials: true` |
| **Route Protection** | `@UseGuards(JwtAuthGuard)` |

---

## 9. Befehle

```bash
# Backend + Swagger UI starten
docker-compose up --build

# Swagger öffnen
open http://localhost:3000/api

# Hooks regenerieren (nach Backend-Änderungen!)
cd frontend && npm run openapi:gen

# Test: Admin erstellen
curl -X POST http://localhost:3000/admin \
  -H "Content-Type: application/json" \
  -d '{"name":"Test","email":"test@example.com","password":"securePass123"}'
```

---

## 📌 Zusammenfassung

| Aspekt | Wie |
|--------|-----|
| **Typensicherheit** | Backend DTOs → Swagger → Frontend Hooks |
| **Validierung** | `@IsEmail()`, `@MinLength()` auf Server |
| **Abfrage-Optimierung** | React Query Caching + Auto-Invalidation |
| **Auto-Update** | Nach Mutation wird `findAll()` neugeladen |
| **Developer Experience** | IDE-Autocompletion überall |
| **Sicherheit** | Password Hashing, Field Exclusion, JWT |

---

## 5. End-to-End Typensicherungsfluss

```
┌─────────────────────────────────────────────────────────────────┐
│                    TYPENSICHERUNGS-FLUSS                         │
└─────────────────────────────────────────────────────────────────┘

1. BACKEND DEFINITION
   ├─ Prisma Schema (Datenbank-Struktur)
   │  └─ Generiert PrismaClient mit TypeScript Types
   │
   ├─ DTOs mit Decorators (create-admin.dto.ts)
   │  └─ @IsEmail(), @IsString(), @MinLength(6)
   │  └─ Validierung + TypeScript Types
   │
   ├─ Entity (admin.entity.ts)
   │  └─ TypeScript Interface/Klasse
   │
   ├─ Service (admin.service.ts)
   │  └─ async create(createAdminDto: CreateAdminDto): Promise<Admin>
   │  └─ Volle Typensicherung
   │
   └─ Controller (admin.controller.ts)
      └─ @Post() create(@Body() createAdminDto: CreateAdminDto)
      └─ Validierung + Swagger-Dokumentation

         ↓ Backend läuft & dokumentiert sich selbst

2. SWAGGER/OPENAPI GENERIERUNG
   └─ http://localhost:3000/api-json
      └─ JSON mit allen Routes, DTOs, Response-Types
      └─ Menschenlesbar in http://localhost:3000/api (Swagger UI)

         ↓ Frontend liest diese Spec

3. FRONTEND HOOK-GENERIERUNG
   └─ npm run openapi:gen
      ├─ Liest /api-json vom Backend
      ├─ Generiert Services (raw axios calls)
      └─ Generiert Hooks (React Query wrapper)
         └─ createQueryHook(key, fetcher)
         └─ createMutationHook(key, fetcher)

         ↓ Generierte Hooks sind 100% typsicher

4. FRONTEND VERWENDUNG
   ├─ resourceConfigs.tsx
   │  └─ Imports: useAdminAdminControllerCreate, etc.
   │  └─ definiert Fields & Hook-Mappings
   │
   ├─ CRUDPanel.tsx
   │  ├─ const createMutation = useCreate()
   │  └─ createMutation.mutate(formData, { onSuccess, onError })
   │
   └─ Typensicherheit in React
      ├─ Form-Data hat korrekte Typen
      ├─ Responses sind typsicher
      └─ Fehlerbehandlung mit korrekten Types

ERGEBNIS: Backend-Änderungen → Hook-Regenerierung → Frontend automatisch typsicher aktualisiert!


5. Datenbank-Schema

Prisma-Modelle

Admin
```prisma
model Admin {
  id    Int     @id @default(autoincrement())
  name  String
  email String  @unique
  password String
  
  adminPasswordTests AdminPasswordTest[]
}
```

**Beziehungen:** 1:n zu AdminPasswordTest (für Tests)

#### AdminPasswordTest
```prisma
model AdminPasswordTest {
  id        Int     @id @default(autoincrement())
  adminId   Int     @unique
  password  String
  createdAt DateTime @default(now())
  admin     Admin   @relation(fields: [adminId], references: [id], onDelete: Cascade)
}
```

**Beziehungen:** n:1 zu Admin (Cascade-Delete)

#### Conference
```prisma
model Conference {
  id        Int     @id @default(autoincrement())
  name      String
  location  String
  startDate DateTime
  endDate   DateTime
  createdAt DateTime @default(now())
  
  users         User[]
  presentations Presentation[]
}
```

**Beziehungen:** 1:n zu Users und Presentations

#### User
```prisma
model User {
  id           Int     @id @default(autoincrement())
  email        String
  code         String  @unique              # Authentifizierungs-Code
  createdAt    DateTime @default(now())
  conferenceId Int
  conference   Conference @relation(...)
  
  presentations Presentation[]             # n:m
  ratings      Rating[]
}
```

**Beziehungen:**
- n:1 zu Conference
- n:m zu Presentation (via implizite Junction-Tabelle)
- 1:n zu Rating

#### Presentation
```prisma
model Presentation {
  id              Int     @id @default(autoincrement())
  title           String
  agendaPosition  Int
  createdAt       DateTime @default(now())
  status          PresentationStatus @default(INACTIVE)
  conferenceId    Int
  conference      Conference @relation(...)
  
  presenters User[]                        # n:m
  ratings    Rating[]
}

enum PresentationStatus {
  ACTIVE
  INACTIVE
}
```

**Beziehungen:**
- n:1 zu Conference
- n:m zu User (Sprecher)
- 1:n zu Rating

#### Rating
```prisma
model Rating {
  id              Int     @id @default(autoincrement())
  contentsRating  Int
  styleRating     Int
  slidesRating    Int
  createdAt       DateTime @default(now())
  userId          Int
  user            User @relation(...)
  presentationId  Int
  presentation    Presentation @relation(...)
}
```

**Beziehungen:**
- n:1 zu User
- n:1 zu Presentation

### Entity Relationship Diagram (ERD)

```
┌─────────────────┐
│     Admin       │
├─────────────────┤
│ id (PK)         │
│ name            │
│ email (UNIQUE)  │
│ password        │
└────────┬────────┘
         │
         │ 1:n
         ▼
┌──────────────────────────┐
│  AdminPasswordTest       │
├──────────────────────────┤
│ id (PK)                  │
│ adminId (FK, UNIQUE)     │
│ password                 │
│ createdAt                │
└──────────────────────────┘


┌────────────────────┐
│  Conference        │
├────────────────────┤
│ id (PK)            │
│ name               │
│ location           │
│ startDate          │
│ endDate            │
│ createdAt          │
└────┬───────────────┘
     │
     │ 1:n              ┌──────────────┐
     ├─────────────────▶│    User      │
     │                  ├──────────────┤
     │ 1:n              │ id (PK)      │
     └─────────────────▶│ email        │
                        │ code (UNIQUE)│ ◀─────┐
                        │ conferenceId │       │
                        │ createdAt    │       │
                        └──────┬───────┘       │
                               │ n:m (Junction)
                               │ (via implicit
                               │  junction table)
                               │               │
                        ┌──────▼──────┐        │
                        │ Presentation│        │
                        ├─────────────┤        │
                        │ id (PK)     │        │
                        │ title       │        │
                        │ agendaPos   │        │
                        │ status      │        │
                        │ confId (FK) │        │
                        │ presenters[]│◀───────┘
                        │ ratings[]   │
                        └──────┬──────┘
                               │ 1:n
                               ▼
                        ┌──────────────┐
                        │   Rating     │
                        ├──────────────┤
                        │ id (PK)      │
                        │ contentsRat  │
                        │ styleRat     │
                        │ slidesRat    │
                        │ userId (FK)  │
                        │ presentId(FK)│
                        │ createdAt    │
                        └──────────────┘
```

### Datenbankbeziehungen

| Beziehung | Typ | Beschreibung |
|-----------|-----|-------------|
| Admin → AdminPasswordTest | 1:n | Ein Admin kann mehrere Tests haben |
| Conference → User | 1:n | Eine Konferenz hat mehrere Benutzer |
| Conference → Presentation | 1:n | Eine Konferenz hat mehrere Präsentationen |
| User → Presentation | n:m | Benutzer können mehrere Präsentationen halten; Präsentationen können mehrere Sprecher haben |
| User → Rating | 1:n | Ein Benutzer kann mehrere Bewertungen abgeben |
| Presentation → Rating | 1:n | Eine Präsentation kann mehrere Bewertungen erhalten |

---

## 6. API-Dokumentation

### Basis-URL
- **Lokal:** `http://localhost:3000`
- **Swagger UI:** `http://localhost:3000/api`

### Admin-Endpoints

#### Admin registrieren
```http
POST /admin
Content-Type: application/json

{
  "name": "Max Mustermann",
  "email": "max@example.com",
  "password": "securePassword123"
}

Response 201:
{
  "id": 1,
  "name": "Max Mustermann",
  "email": "max@example.com"
}
```

#### Admin anmelden
```http
POST /admin/login
Content-Type: application/json

{
  "email": "max@example.com",
  "password": "securePassword123"
}

Response 200:
{
  "success": true
}
# Cookie: jwt=<token> (httpOnly, 1 Tag Gültigkeit)
```

#### Aktuellen Admin abrufen
```http
GET /admin/me
Cookie: jwt=<token>

Response 200:
{
  "id": 1,
  "email": "max@example.com",
  "name": "Max Mustermann"
}
```

#### Alle Admins auflisten
```http
GET /admin

Response 200:
[
  {
    "id": 1,
    "name": "Max Mustermann",
    "email": "max@example.com"
  }
]
```

#### Admin abrufen
```http
GET /admin/:id

Response 200:
{
  "id": 1,
  "name": "Max Mustermann",
  "email": "max@example.com"
}
```

#### Admin aktualisieren
```http
PATCH /admin/:id
Content-Type: application/json

{
  "name": "Max Neue Name",
  "email": "neuemail@example.com",
  "password": "newPassword123"
}

Response 200:
{
  "id": 1,
  "name": "Max Neue Name",
  "email": "neuemail@example.com"
}
```

#### Admin löschen
```http
DELETE /admin/:id

Response 200:
{
  "message": "Admin with ID 1 deleted"
}
```

#### Admin abmelden
```http
POST /admin/logout

Response 200:
{
  "success": true
}
# Cookie: jwt wird gelöscht
```

### Conference-Endpoints

#### Konferenz erstellen
```http
POST /conference
Content-Type: application/json

{
  "name": "TechConf 2025",
  "location": "Berlin",
  "startDate": "2025-06-01T09:00:00.000Z",
  "endDate": "2025-06-02T17:00:00.000Z"
}

Response 201:
{
  "id": 1,
  "name": "TechConf 2025",
  "location": "Berlin",
  "startDate": "2025-06-01T09:00:00.000Z",
  "endDate": "2025-06-02T17:00:00.000Z",
  "createdAt": "2025-01-20T10:00:00.000Z"
}
```

#### Alle Konferenzen
```http
GET /conference

Response 200:
[
  {
    "id": 1,
    "name": "TechConf 2025",
    "location": "Berlin",
    "startDate": "2025-06-01T09:00:00.000Z",
    "endDate": "2025-06-02T17:00:00.000Z"
  }
]
```

#### Konferenz abrufen
```http
GET /conference/:id

Response 200:
{
  "id": 1,
  "name": "TechConf 2025",
  "location": "Berlin",
  "startDate": "2025-06-01T09:00:00.000Z",
  "endDate": "2025-06-02T17:00:00.000Z"
}
```

#### Konferenz aktualisieren
```http
PATCH /conference/:id
Content-Type: application/json

{
  "name": "TechConf 2025 - Updated",
  "location": "Munich"
}

Response 200:
{
  "id": 1,
  "name": "TechConf 2025 - Updated",
  "location": "Munich",
  "startDate": "2025-06-01T09:00:00.000Z",
  "endDate": "2025-06-02T17:00:00.000Z"
}
```

#### Konferenz löschen
```http
DELETE /conference/:id

Response 200:
{
  "message": "Conference with ID 1 deleted"
}
```

### User-Endpoints

#### Benutzer erstellen
```http
POST /user
Content-Type: application/json

{
  "email": "attendee@example.com",
  "conferenceId": 1
}

Response 201:
{
  "id": 1,
  "email": "attendee@example.com",
  "code": "ABC123",  # Auto-generiert
  "conferenceId": 1,
  "createdAt": "2025-01-20T10:00:00.000Z",
  "presentations": []
}
```

#### Benutzer anmelden (mit Code)
```http
POST /user/login
Content-Type: application/json

{
  "code": "ABC123"
}

Response 200:
{
  "success": true
}
# Cookie: jwt=<token> (httpOnly)
```

#### Alle Benutzer
```http
GET /user

Response 200:
[
  {
    "id": 1,
    "email": "attendee@example.com",
    "conferenceId": 1,
    "createdAt": "2025-01-20T10:00:00.000Z",
    "presentations": [
      {
        "id": 1,
        "title": "React Best Practices",
        "agendaPosition": 1,
        "conferenceId": 1
      }
    ]
  }
]
```

#### Benutzer abrufen
```http
GET /user/:id

Response 200:
{
  "id": 1,
  "email": "attendee@example.com",
  "conferenceId": 1,
  "createdAt": "2025-01-20T10:00:00.000Z",
  "presentations": []
}
```

#### Benutzer aktualisieren
```http
PATCH /user/:id
Content-Type: application/json

{
  "email": "newemail@example.com"
}

Response 200:
{
  "id": 1,
  "email": "newemail@example.com",
  "conferenceId": 1,
  "presentations": []
}
```

#### Benutzer löschen
```http
DELETE /user/:id

Response 200:
{
  "message": "User with ID 1 deleted"
}
```

### Presentation-Endpoints

#### Präsentation erstellen
```http
POST /presentation
Content-Type: application/json

{
  "title": "React Best Practices",
  "agendaPosition": 1,
  "conferenceId": 1,
  "presenterIds": [1, 2]  # Optional, n:m
}

Response 201:
{
  "id": 1,
  "title": "React Best Practices",
  "agendaPosition": 1,
  "conferenceId": 1,
  "status": "INACTIVE",
  "presenters": [
    { "id": 1, "email": "user1@example.com", "conferenceId": 1 },
    { "id": 2, "email": "user2@example.com", "conferenceId": 1 }
  ],
  "ratings": []
}
```

#### Alle Präsentationen
```http
GET /presentation

Response 200:
[
  {
    "id": 1,
    "title": "React Best Practices",
    "agendaPosition": 1,
    "conferenceId": 1,
    "status": "INACTIVE",
    "presenters": [
      { "id": 1, "email": "user1@example.com", "conferenceId": 1 }
    ],
    "ratings": []
  }
]
```

#### Präsentation abrufen
```http
GET /presentation/:id

Response 200:
{
  "id": 1,
  "title": "React Best Practices",
  "agendaPosition": 1,
  "conferenceId": 1,
  "status": "INACTIVE",
  "presenters": [
    { "id": 1, "email": "user1@example.com", "conferenceId": 1 }
  ],
  "ratings": [
    {
      "id": 1,
      "contentsRating": 8,
      "styleRating": 9,
      "slidesRating": 8,
      "userId": 2,
      "presentationId": 1
    }
  ]
}
```

#### Präsentation aktualisieren
```http
PATCH /presentation/:id
Content-Type: application/json

{
  "title": "Advanced React Patterns",
  "status": "ACTIVE",
  "presenterIds": [1, 3]  # Updated speakers
}

Response 200:
{
  "id": 1,
  "title": "Advanced React Patterns",
  "agendaPosition": 1,
  "conferenceId": 1,
  "status": "ACTIVE",
  "presenters": [
    { "id": 1, "email": "user1@example.com", "conferenceId": 1 },
    { "id": 3, "email": "user3@example.com", "conferenceId": 1 }
  ],
  "ratings": []
}
```

#### Präsentation löschen
```http
DELETE /presentation/:id

Response 200:
{
  "message": "Presentation with ID 1 deleted"
}
```

### Rating-Endpoints

#### Bewertung erstellen
```http
POST /rating
Content-Type: application/json

{
  "contentsRating": 8,
  "styleRating": 9,
  "slidesRating": 8,
  "userId": 2,
  "presentationId": 1
}

Response 201:
{
  "id": 1,
  "contentsRating": 8,
  "styleRating": 9,
  "slidesRating": 8,
  "userId": 2,
  "presentationId": 1,
  "createdAt": "2025-01-20T10:15:00.000Z"
}
```

#### Alle Bewertungen
```http
GET /rating

Response 200:
[
  {
    "id": 1,
    "contentsRating": 8,
    "styleRating": 9,
    "slidesRating": 8,
    "userId": 2,
    "presentationId": 1
  }
]
```

#### Bewertung abrufen
```http
GET /rating/:id

Response 200:
{
  "id": 1,
  "contentsRating": 8,
  "styleRating": 9,
  "slidesRating": 8,
  "userId": 2,
  "presentationId": 1
}
```

#### Bewertung aktualisieren
```http
PATCH /rating/:id
Content-Type: application/json

{
  "contentsRating": 9,
  "styleRating": 9,
  "slidesRating": 7
}

Response 200:
{
  "id": 1,
  "contentsRating": 9,
  "styleRating": 9,
  "slidesRating": 7,
  "userId": 2,
  "presentationId": 1
}
```

#### Bewertung löschen
```http
DELETE /rating/:id

Response 200:
{
  "message": "Rating with ID 1 deleted"
}
```

---

## 7. Authentifizierung

### JWT & Cookie-basierter Flow

```
┌─────────────────────────────────────────────────────┐
│            Authentifizierungs-Ablauf                 │
└─────────────────────────────────────────────────────┘

Admin-Flow:
1. POST /admin/login
   ├─ Email & Passwort validieren
   ├─ bcrypt Vergleich
   ├─ JWT generieren
   └─ In httpOnly Cookie speichern

2. Browser speichert Cookie automatisch

3. Nachfolgende Requests
   ├─ Cookie wird automatisch mitgesendet
   ├─ JwtStrategy extrahiert Token
   ├─ Token wird validiert
   └─ Request wird verarbeitet

4. POST /admin/logout
   └─ Cookie wird gelöscht

User-Flow:
1. POST /user (Benutzer erstellen)
   └─ Eindeutiger Code generiert (z.B. "ABC123")

2. POST /user/login
   ├─ Code validieren
   ├─ JWT generieren
   └─ In httpOnly Cookie speichern

3. Benutzer kann jetzt Bewertungen abgeben
```

### Sicherheits-Features

- **httpOnly Cookies:** Token kann nicht via JavaScript zugegriffen werden
- **Secure Flag:** Cookie wird nur über HTTPS übertragen (Production)
- **SameSite:** Lax-Einstellung verhindert CSRF-Angriffe
- **Passwort-Hashing:** bcrypt mit Salting (Cost Factor: 10)
- **Token-Expiry:** 1 Tag Gültigkeit
- **Validierung:** class-validator für alle DTOs
- **Fehlerbehandlung:** Generische Fehlermeldungen (keine Daten-Leaks)

### JWT-Payload

**Admin JWT:**
```json
{
  "sub": 1,
  "email": "admin@example.com",
  "name": "Max Mustermann",
  "iat": 1234567890,
  "exp": 1234654290
}
```

**User JWT:**
```json
{
  "sub": 1,
  "code": "ABC123",
  "iat": 1234567890,
  "exp": 1234654290
}
```

---

## 8. Setup & Entwicklung

### Systemanforderungen
- Docker & Docker Compose
- Node.js 18+ (lokal, optional für IDE-Support)
- npm/yarn
- PostgreSQL 15+ (läuft in Container)

### Entwicklungs-Setup

#### 1. Repository klonen
```bash
git clone https://github.com/your-repo/confeed.git
cd confeed
```

#### 2. Umgebungsvariablen konfigurieren
```bash
cp .env.example .env
# .env anpassen mit lokalen Werten
```

#### 3. Docker-Container starten
```bash
docker-compose up --build
```

Das startet:
- Frontend auf `http://localhost:5173`
- Backend auf `http://localhost:3000` (Swagger UI: `/api`)
- PostgreSQL auf `localhost:5432`

#### 4. Datenbank initialisieren
```bash
docker exec -it nest-backend npx prisma migrate deploy
```

#### 5. Optional: Datenbank mit Test-Daten seeden
```bash
docker exec -it nest-backend npx prisma db seed
```

### Hot-Reload

- **Frontend:** Auto-Reload bei Änderungen (Vite)
- **Backend:** Auto-Reload bei Änderungen (NestJS mit `npm run start:dev`)

**Wenn Änderungen nicht angezeigt werden:**
```bash
docker-compose down
docker-compose up --build
```

### Prisma-Befehle

#### Neue Migration erstellen
```bash
docker exec -it nest-backend npx prisma migrate dev --name <name>
```

#### Migrations-Status prüfen
```bash
docker exec -it nest-backend npx prisma migrate status
```

#### Prisma Studio öffnen (UI für Datenbankbrowser)
```bash
docker exec -it nest-backend npx prisma studio
```

### Frontend Hook-Regenerierung

Nach Backend-API-Änderungen (neue Endpoints, DTOs):

```bash
cd frontend
npm run openapi:gen
```

### Testing

#### Backend-Unit-Tests
```bash
docker exec -it nest-backend npm test
```

#### Backend-E2E-Tests
```bash
docker exec -it nest-backend npm run test:e2e
```

#### Frontend-Tests
```bash
# Tests noch nicht implementiert
cd frontend
npm test
```

### Build für Production

#### Frontend
```bash
cd frontend
npm run build
# Ausgabe: dist/
```

#### Backend
```bash
cd backend
npm run build
# Ausgabe: dist/
```

#### Docker-Compose für Production
```bash
docker-compose -f docker-compose.prod.yml up --build
```

### Debugging

#### Backend-Logs
```bash
docker logs -f nest-backend
```

#### Frontend-Logs
```bash
docker logs -f react-frontend
```

#### Datenbank-Verbindung prüfen
```bash
docker exec -it postgres-db psql -U postgres -d confeed
# Danach können SQL-Queries ausgeführt werden
```

#### JWT-Token dekodieren
Verwende https://jwt.io online oder:
```bash
# Token aus Cookie kopieren und analysieren
```

### Häufige Probleme

| Problem | Lösung |
|---------|--------|
| Port 3000 bereits in Verwendung | `lsof -i :3000` und Prozess beenden |
| Port 5173 bereits in Verwendung | `lsof -i :5173` und Prozess beenden |
| Port 5432 bereits in Verwendung | `lsof -i :5432` und Prozess beenden |
| API-Hooks nicht aktuell | `npm run openapi:gen` im Frontend-Verzeichnis |
| Datenbankverbindung fehlgeschlagen | `docker-compose logs postgres-db` prüfen |
| Migrations fehlgeschlagen | `docker exec -it nest-backend npx prisma migrate reset` |
| Hot-Reload funktioniert nicht | Docker neu starten: `docker-compose down && docker-compose up --build` |

### Windows-Spezifische Befehle (PowerShell)

```powershell
# Navigieren und Befehl ausführen
cd frontend ; npm run openapi:gen

# Container neu bauen
docker-compose down ; docker-compose up --build
```

# Deployment Checklist - Confeed

## Vor dem Deployment

### 1. AdminPasswortTest-Tabelle entfernen

Die `AdminPasswordTest`-Tabelle wird nur während der Entwicklung benötigt und muss vor dem Production-Deployment entfernt werden.

**Schritte:**

1. Erstelle eine neue Prisma-Migration:
   ```bash
   docker exec -it nest-backend npx prisma migrate dev --name remove_admin_password_test
   ```

2. Die Migration muss die Tabelle `AdminPasswordTest` vollständig entfernen.

3. Die Migrationen werden später während des Deployments auf der Production-Datenbank ausgeführt.

Hinweis: Dieser Schritt ist irreversibel in Production und sollte gründlich getestet werden.

---

## Production Docker Compose Setup

### 2. docker-compose.prod.yml erstellen

Erstelle eine dedizierte Konfigurationsdatei für Production mit folgenden Unterschieden zur Entwicklungsversion:

- Keine Development-Volumes (kein Hot-Reload)
- Keine PostgreSQL-Port-Freigabe (nur interne Kommunikation)
- Pre-built Docker Images statt lokale Builds
- Secrets-Management für sensitive Daten

```yaml
version: '3.8'

services:
  # Backend Service
  nest-backend:
    image: <registry>/<project>/app-backend:latest
    container_name: nest-backend
    environment:
      DATABASE_URL: ${DATABASE_URL}
      JWT_SECRET_KEY: ${JWT_SECRET_KEY}
      NODE_ENV: production
      BACKEND_URL: ${BACKEND_URL}
    ports:
      - "3000:3000"
    depends_on:
      - postgres
    restart: unless-stopped
    networks:
      - confeed-network

  # Frontend Service
  react-frontend:
    image: <registry>/<project>/app-frontend:latest
    container_name: react-frontend
    environment:
      VITE_BACKEND_URL: ${BACKEND_URL}
    ports:
      - "5173:5173"
    restart: unless-stopped
    networks:
      - confeed-network

  # PostgreSQL Database
  postgres:
    image: postgres:15
    container_name: postgres-db
    environment:
      POSTGRES_USER: ${DB_USER}
      POSTGRES_PASSWORD: ${DB_PASSWORD}
      POSTGRES_DB: ${DB_NAME}
    volumes:
      - postgres-data:/var/lib/postgresql/data
    restart: unless-stopped
    networks:
      - confeed-network

volumes:
  postgres-data:
    driver: local

networks:
  confeed-network:
    driver: bridge
```

**Wichtige Unterschiede zu Development:**

- Keine `./backend:/app` und `./frontend:/app` Volumes
- PostgreSQL-Port ist nicht exponiert (nur intern über Docker-Netzwerk erreichbar)
- Images werden von der Registry gezogen, nicht lokal gebaut
- Services sind im gleichen Docker-Netzwerk verbunden

---

## Docker Images bauen und bereitstellen

### 3. Docker Images lokal bauen

Die Docker Images müssen vor dem Deployment gebaut und in eine Registry (Docker Hub, Private Registry, etc.) hochgeladen werden.

```bash
# Backend-Image bauen
docker build -t <registry>/<project>/app-backend:latest ./backend

# Frontend-Image bauen
docker build -t <registry>/<project>/app-frontend:latest ./frontend

# Images in Registry pushen
docker push <registry>/<project>/app-backend:latest
docker push <registry>/<project>/app-frontend:latest
```

**Placeholder ersetzen:**
- `<registry>`: Docker Registry URL (z.B. docker.io, privateregistry.com)
- `<project>`: Projekt-Name (z.B. confeed)

Die Images können dann auf dem Production-Server von der Registry heruntergeladen werden.

---

## Reverse Proxy Konfiguration

### 4. Reverse Proxy einrichten

Ein Reverse Proxy ist erforderlich um Frontend und Backend hinter einer einzigen Domain bereitzustellen. Das folgende Beispiel zeigt eine Nginx-Konfiguration.

**Nginx-Konfiguration:**

```nginx
upstream backend {
    server nest-backend:3000;
}

upstream frontend {
    server react-frontend:5173;
}

server {
    listen 80;
    server_name eah.confeed.de;
    return 301 https://$server_name$request_uri;
}

server {
    listen 443 ssl http2;
    server_name eah.confeed.de;

    ssl_certificate /etc/ssl/certs/your-cert.crt;
    ssl_certificate_key /etc/ssl/private/your-key.key;

    # Frontend - Root Path
    location / {
        proxy_pass http://frontend;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    # Backend API - /api Path
    location /api/ {
        proxy_pass http://backend/;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

**Routing-Übersicht:**
- `eah.confeed.de` -> Frontend (React)
- `eah.confeed.de/api` -> Backend (NestJS API)

Hinweis: Die SSL-Zertifikate müssen entsprechend konfiguriert werden. Für Production wird ein gültiges Zertifikat (z.B. von Let's Encrypt) benötigt.

---

## Umgebungsvariablen (.env) konfigurieren

### 5. Routing und URLs in .env speichern

Die Umgebungsvariablen müssen auf dem Production-Server in einer `.env`-Datei gespeichert werden.

```bash
# Frontend
VITE_BACKEND_URL=https://eah.confeed.de/api

# Backend
DATABASE_URL=postgresql://<user>:<password>@postgres:5432/<dbname>
JWT_SECRET_KEY=<strong-random-secret>
NODE_ENV=production
BACKEND_URL=https://eah.confeed.de/api

# Datenbank
DB_USER=confeed_user
DB_PASSWORD=<secure-password>
DB_NAME=confeed_db
```

Diese Variablen werden automatisch in die Docker-Container injiziert wenn `docker-compose.prod.yml` mit `--env-file` oder über `.env`-Datei ausgeführt wird.

---

## Secrets Management

### 6. Sensitive Daten in Secrets Vault überführen

Sensitive Daten sollten nicht in plain-text in `.env` oder `docker-compose.yml` Dateien gespeichert werden. Es werden folgende Daten als sensitive eingestuft:

- `DB_PASSWORD` (Datenbankpasswort)
- `JWT_SECRET_KEY` (JWT Secret für Token-Signierung)
- Weitere API-Keys oder Credentials

**Optionen für Secrets Management:**

1. **Docker Secrets** (für Docker Swarm):
   ```bash
   echo "your-secure-password" | docker secret create db_password -
   ```

2. **Environment Variables** (für Kubernetes oder andere Orchestration-Systeme)

3. **External Secrets Manager**:
   - HashiCorp Vault
   - AWS Secrets Manager
   - Azure Key Vault

4. **CI/CD Secrets** (GitHub Actions, GitLab CI):
   - Secrets in GitHub/GitLab speichern und bei Deployment injizieren

**Referenzierung in docker-compose.prod.yml:**

```yaml
services:
  postgres:
    environment:
      POSTGRES_PASSWORD_FILE: /run/secrets/db_password
    secrets:
      - db_password

secrets:
  db_password:
    external: true
```

Für Development können Passwörter in `.env` gespeichert werden. Für Production ist ein Secrets-Management-System erforderlich.

---

## Deployment durchführen

### 7. Docker Images deployen

Nach dem Bauen und Hochladen der Images können diese auf dem Production-Server heruntergeladen und gestartet werden.

```bash
# Auf dem Production-Server
cd /path/to/confeed

# Images von Registry herunterladen
docker-compose -f docker-compose.prod.yml pull

# Services starten
docker-compose -f docker-compose.prod.yml up -d
```

Die `up -d` Flag startet die Services im Hintergrund (detached mode).

**Statusabfrage:**

```bash
docker-compose -f docker-compose.prod.yml ps
```

Dies zeigt den Status aller laufenden Services.

---

## Datenbankmigrationen

### 8. Prisma-Migrationen ausführen

Nach dem Starten der Services müssen die Datenbankmigrations auf der Production-Datenbank ausgeführt werden.

```bash
# Auf dem Production-Server
docker-compose -f docker-compose.prod.yml exec nest-backend npx prisma migrate deploy
```

**Wichtige Hinweise:**

- `migrate deploy` wendet nur bereits generierten Migrationen an (keine neuen erstellen)
- Vor Migrationen sollten Datenbank-Backups erstellt werden
- Der Befehl wartet bis alle Migrationen erfolgreich angewendet wurden
- Bei Fehlern wird die Ausführung gestoppt und Fehlerausgabe angezeigt

**Migrationsstatus prüfen:**

```bash
docker-compose -f docker-compose.prod.yml exec nest-backend npx prisma migrate status
```

Dies zeigt welche Migrationen noch ausstehend sind.

---

## Frontend-Hooks und API-Konfiguration

### 9. OpenAPI-Hooks generieren und WITH_CREDENTIALS setzen

Der Frontend nutzt auto-generierte React Query Hooks basierend auf der OpenAPI-Spezifikation des Backends. Diese müssen vor dem Build generiert werden.

**Hooks generieren:**

```bash
cd frontend
npm run openapi:gen
```

Dieser Befehl generiert die React Query Hooks automatisch basierend auf der Backend-API.

**OpenAPI.ts Konfiguration anpassen:**

Überprüfe dass `src/api/generate/core/OpenAPI.ts` die korrekte Production-URL und `WITH_CREDENTIALS: true` enthält:

```typescript
export const OpenAPI: OpenAPIConfig = {
  BASE: 'https://eah.confeed.de/api',
  WITH_CREDENTIALS: true,
  VERSION: '1.0',
  TITLE: 'Confeed API',
  DESCRIPTION: 'API documentation',
  LICENSE_NAME: 'MIT',
  CONTACT_NAME: 'Support',
  SERVERS: undefined,
  CREDENTIALS: 'include',
  TOKEN: undefined,
  USERNAME: undefined,
  PASSWORD: undefined,
  HEADERS: undefined,
  ENCODE_PATH: undefined,
};
```

**Wichtig:** `WITH_CREDENTIALS: true` ist erforderlich damit die JWT-Cookies mit den API-Requests versendet werden.

---

## Post-Deployment Validierung

### 10. Funktionsprüfung durchführen

Nach dem Deployment sollten die folgenden Tests durchgeführt werden um sicherzustellen dass alles korrekt funktioniert:

- [ ] Frontend ist erreichbar unter `https://eah.confeed.de`
- [ ] API ist erreichbar unter `https://eah.confeed.de/api`
- [ ] Swagger API-Dokumentation funktioniert unter `https://eah.confeed.de/api`
- [ ] Admin-Login funktioniert und setzt JWT-Cookies korrekt
- [ ] Benutzer-Voting funktioniert (Presentations laden und Ratings erstellen)
- [ ] AdminPasswordTest-Tabelle wurde erfolgreich entfernt
- [ ] Reverse Proxy leitet HTTP auf HTTPS weiter
- [ ] SSL-Zertifikat ist gültig

### 11. Logs prüfen

Bei Problemen können die Container-Logs überprüft werden:

```bash
# Backend-Logs
docker-compose -f docker-compose.prod.yml logs nest-backend

# Frontend-Logs
docker-compose -f docker-compose.prod.yml logs react-frontend

# Datenbank-Logs
docker-compose -f docker-compose.prod.yml logs postgres

# Alle Logs anzeigen
docker-compose -f docker-compose.prod.yml logs

# Live-Logs folgen (mit -f Flag)
docker-compose -f docker-compose.prod.yml logs -f
```

---

## Zusammenfassung: Development vs. Production

| Aspekt | Development | Production |
|--------|-------------|------------|
| **Docker Compose Datei** | `docker-compose.yml` | `docker-compose.prod.yml` |
| **Frontend Code Volume** | Ja - `./frontend:/app` (Hot-Reload) | Nein - Nur containerisiertes Image |
| **Backend Code Volume** | Ja - `./backend:/app` (Hot-Reload) | Nein - Nur containerisiertes Image |
| **PostgreSQL Port** | Exponiert `5432:5432` | Nicht exponiert (nur intern) |
| **Image Quelle** | Lokal gebaut mit `build: ./backend` | Von Registry gezogen |
| **Environment URLs** | Development URLs (localhost) | Production URLs (eah.confeed.de) |
| **AdminPasswordTest Tabelle** | Vorhanden | Entfernt via Migration |
| **JWT Secret** | Dev-Secret aus `.env.example` | Starkes Secret aus Secrets Vault |
| **Database Connection** | Lokal (localhost:5432) | Remote/Vault-referenziert |
| **SSL/TLS** | Nicht konfiguriert | Erforderlich (Let's Encrypt) |
| **Reverse Proxy** | Nicht erforderlich | Nginx/Apache erforderlich |

---

## Checkliste für Deployment

Vor dem Go-Live sollten folgende Schritte abgeschlossen sein:

1. AdminPasswordTest-Tabelle Migration erstellt und getestet
2. docker-compose.prod.yml erstellt und getestet
3. Docker Images gebaut und in Registry hochgeladen
4. Reverse Proxy (Nginx) konfiguriert
5. SSL-Zertifikat beschafft und konfiguriert
6. .env-Datei mit Production-Werten erstellt
7. Secrets-Management eingerichtet (z.B. Docker Secrets oder Vault)
8. Images auf Production-Server heruntergeladen
9. Services mit docker-compose.prod.yml gestartet
10. Prisma-Migrationen ausgeführt
11. Frontend-Hooks generiert mit `npm run openapi:gen`
12. WITH_CREDENTIALS in OpenAPI.ts überprüft
13. Post-Deployment Tests durchgeführt
14. Logs überprüft auf Fehler
15. Backups eingerichtet

**Nach erfolgreichem Deployment:**
- Monitoring einrichten
- Log-Aggregation konfigurieren (z.B. ELK Stack, Loki)
- Automatische Backups testen
- Disaster Recovery Plan vorbereiten

### Datenbank

1. **Migrations versionieren:** Aussagekräftige Namen verwenden
   ```bash
   prisma migrate dev --name add_conference_table
   ```

2. **Indizes auf häufig abgefragte Felder:** Performance optimieren
   ```prisma
   code String @unique              // Automatisch indexed
   email String @unique             // Automatisch indexed
   ```

3. **Cascade-Delete nutzen:** Beziehungen konsistent halten
   ```prisma
   admin Admin @relation(..., onDelete: Cascade)
   ```

# Lessons Learned — Confeed (technisch & organisatorisch)

Kurzfassung
-----------
Gutes API- und System-Design sowie klare Kapselung sparen später erheblich Zeit. Technische Fehler entstehen oft aus Missverständnissen; regelmäßige Abstimmung reduziert diese. Kleinere, häufige Commits und klare Aufgabenverteilung erhöhen Nachvollziehbarkeit.

Technisch — Was gut war
-----------------------
- API-/System-Design: Eine saubere API-First-Strategie (OpenAPI) ermöglichte parallele Entwicklung von Frontend und Backend und reduzierte Integrationsfehler.
- Kapselung & Struktur: Services, Controller und modulare Verantwortlichkeiten halfen, Fehlerquellen zu isolieren und Tests einfacher zu schreiben.
- Automatisierung: Prisma-Migrations, generierte Hooks und Docker-Compose-Setups beschleunigten Entwicklung und reduzierten "Works-on-my-machine"-Probleme.
- Sicherheit und Infrastruktur: HttpOnly JWT-Cookies, Backup- und Migration-Workflows sowie containerisierte Umgebungen haben die Stabilität erhöht.
- React & Komponenten: React-basierte Entwicklung mit Komponenten machte das Projekt modular und effizienter. Die Verwendung von Komponenten erhöhte die Produktivität deutlich.
- Hooks & Frontend-Backend-Integration: Umgang mit Hooks und saubere Verbindungen zwischen Frontend und Backend (automatisch generierte Hooks über OpenAPI) ermöglichten sichere, wartbare Integration.
- Routing & Struktur: Ein gutes Routing-Setup (React Router) ermöglichte die saubere Verschachtelung von verschiedenen Pages und klare Navigation.

Technisch — Herausforderungen
-----------------------------
- Aufwandsschätzung: Für einige vermeintlich kleine Features wurde der Zeitaufwand unterschätzt.
- Hot-Reload & Neubau: Bei Änderungen im Frontend & Backend musste das Projekt häufig neu gebaut werden. Entwicklungs-Reload in Containern war nicht immer zuverlässig; `docker-compose up --build` half als Workaround.
- Testing-Lücken: Frontend-E2E und umfassende Integrationstests waren unterrepräsentiert. Das Testing wurde parallel zur Entwicklung durchgeführt — ein fortlaufender Prozess, der Probleme früh aufdeckte.
- Fehlersuche: Kleine Fehler konnten längere Fehlersuche verursachen. Debugging war teilweise schwierig, insbesondere über mehrere Schichten hinweg (Frontend-Backend-Datenbank).
- Struktur-Änderungen: Änderungen an der Struktur (z. B. Sessions) erforderten Review aller Nutzungsstellen. Viele Seiten mussten kritisch betrachtet werden, um festzustellen, welche Funktionen hinzugefügt oder entfernt werden mussten. Dies führte zu erheblichem zusätzlichen Aufwand.
- UI vs. Programmierung: Prozesse und Abläufe waren teilweise schwer zu modellieren. UI-Anforderungen waren optisch klar, aber programmtechnisch manchmal schwer umzusetzen; Workarounds waren nötig.
- WindUI-Komponenten: Das Importieren von Komponenten aus WindUI war schwierig, da die Komponenten komplett statisch waren. Sie mussten grundlegend umgebaut werden, um sie für das Projekt nutzbar zu machen (Props, State-Management). Dies verursachte erhebliche zusätzliche Arbeit.

Organisatorisch — Was gut war
-----------------------------
- Kleine Commits: Häufige, kleine Commits erwiesen sich als nachvollziehbarer und erleichterten Code-Reviews.
- Iterative Kommunikation: Regelmäßige Standups und Retrospektiven verbesserten die Teamkoordination deutlich.
- Rollenteilung: Klare Module/Features (Feature-Branches) reduzierten Merge-Konflikte und erlaubten paralleles Arbeiten.
- Zusammenarbeit & Pair-Programming: Regelmäßige Treffen über Discord, Austausch über Code-Probleme und gelegentliches Pair-Programming verbesserten Vertrauen und gegenseitiges Lernen.
- Technische Synchronisation: Programmierer blieben auf gleichem Stand und informierten sich gegenseitig über Änderungen und Herangehensweisen. Dies verhinderte Überraschungen bei Integrationen.
- AI-Unterstützung: GitHub Copilot half beim Programmieren und machte gute Vorschläge — diese wurden aber immer kritisch auf Fehler überprüft.
- Struktur & Rollen: Ein klar strukturiertes Team mit klaren Rollen und Aufgaben erleichterte die Arbeit erheblich.

Organisatorisch — Herausforderungen
----------------------------------
- Unterschiedliche Erfahrungslevel: Unterschiedliche Kenntnisse im Team verlangten mehr Mentoring und abgestufte Aufgabenverteilung.
- Aufteilung in Rechereche- bzw. Dokumentations- und Entwicklungteams aus Zeit- und Entwicklungsgründen sinnvoll, doch die technischen Details und getroffen Entscheidungen der Entwickler immer zu durchdringen und sauber nieder zu schreiben, ist nicht einfach.
- Kommunikationsprobleme: Missverständnisse über Anforderungen führten zu Nacharbeit.
- Zeitliche Abstimmung: Synchronisation von Terminen und ungleiche Arbeitsverteilung waren teilweise problematisch.

Teamdynamik
------------
- Anfängliche Probleme in der Teamdynamik wurden durch häufigere Treffen und offenere Kommunikation größtenteils gelöst. Regelmäßige kurze Syncs, klarere Aufgabenbeschreibungen und gelegentliches Pair-Programming verbesserten Zusammenarbeit und Vertrauen.

Fazit & Empfehlungen
--------------------
- Wir sind als Team gewachsen und haben viel gelernt — technisch und organisatorisch. Alle Mitglieder haben sich weiterentwickelt und Überblick im Umgang mit größeren, längeren Projekten gewonnen.
- Gute Vorplanung und detailliert strukturierte Abläufpläne ermöglichen deutlich einfachere Arbeit. Prozesse und Anforderungen müssen möglichst genau und exakt dokumentiert sein.
- Für künftige Projekte empfehlen wir: API-First-Ansatz, kleine Commits, verpflichtende Code-Reviews, klare Schätzung/Planning-Sessions mit detaillierten Ablaufplänen, regelmäßige Standups, klar strukturierte Teams mit definierten Rollen und automatisierte Tests/Migrations in die CI-Pipeline.

---

## Zusätzliche Ressourcen

- [NestJS Dokumentation](https://docs.nestjs.com)
- [Prisma Dokumentation](https://www.prisma.io/docs/)
- [React Query Dokumentation](https://tanstack.com/query/latest)
- [Tailwind CSS Dokumentation](https://tailwindcss.com/docs)
- [OpenAPI Spezifikation](https://spec.openapis.org/oas/v3.1.0)


---

**Dokumentation Version:** 1.0  
**Zuletzt aktualisiert:** 26. November 2025  
**Status:** Vollständig
