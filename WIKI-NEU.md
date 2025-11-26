# Confeed - Quellcode-Dokumentation

**Projekt:** Selbst-gehostete Konferenz-Feedback-Plattform  
**Stack:** React (Vite) + NestJS + PostgreSQL + Prisma ORM  
**Team:** 8 Studenten der Ernst-Abbe-Hochschule Jena  
**Deployment:** Docker Compose  

---

## Inhaltsverzeichnis

1. [Projektüberblick](#1-projektuberblick)
2. [Architektur & Systemdesign](#2-architektur--systemdesign)
3. [Backend-Architektur](#3-backend-architektur)
4. [Frontend-Architektur](#4-frontend-architektur)
5. [Datenbank-Schema](#5-datenbank-schema)
6. [API-Dokumentation](#6-api-dokumentation)
7. [Authentifizierung](#7-authentifizierung)
8. [Setup & Entwicklung](#8-setup--entwicklung)



---

# 1. Projektüberblick

##  Projektziele:
Das Ziel des Projekts ist die Entwicklung einer **modernen Webanwendung**, mit der Teilnehmende einer Konferenz anonym Feedback zu einzelnen Vorträgen abgeben können.
Gleichzeitig soll es eine geschützte **Administrationsoberfläche** geben, über die Lehrende oder Veranstalter die Ergebnisse strukturiert auswerten können.

##  Use-case:
Die Anwendung wird im Rahmen einer Hochschulkonferenz eingesetzt.
Nach einem Vortrag scannen die Teilnehmenden einen QR-Code und erhalten Zugriff auf ein kurzes Bewertungsformular.
Sie bewerten den Vortrag in drei Kategorien (Design, Inhalt, Vortrag) und können optional Kommentare hinterlassen.
Die Veranstaltungsleitung oder der Professor loggt sich über den Hochschul-Account ein und sieht aggregierte Auswertungen, z. B. Durchschnittswerte, Anzahl der Rückmeldungen und Kommentare.
##  Hauptfunktionen:

| Funktion | Beschreibung |
|-----------|---------------|
| Anonyme Feedbackabgabe | Teilnehmende geben Bewertungen ohne Anmeldung ab |
| QR-Code-Zugang | Schnellzugriff auf das Formular durch Scannen eines QR-Codes |
| Mehrseitiges Formular | Bereiche: Design, Inhalt, Präsentation |
| Bewertungs­skalen | Skala von 1–5 + optionales Kommentarfeld |
| Datenschutz | Keine Speicherung persönlicher Daten |
| Admin-Login | Anmeldung über Hochschule-Account (Shibboleth SSO) |
| Dashboard | Übersichtliche Darstellung von Ergebnissen |
| Export | Ergebnisse als CSV oder PDF exportierbar |
| Audit-Log | Protokolliert Admin-Aktivitäten |

##  Teamstruktur

Das Projektteam besteht aus Studierenden des Studiengangs *Wirtschaftsingenieurwesen – Digitale Wirtschaft* der EAH Jena.  
Ziel ist die gemeinschaftliche Entwicklung eines webbasierten Feedbacksystems für Konferenzen.  
Die Teammitglieder übernehmen klar abgegrenzte Rollen, um Entwicklung, Dokumentation und Design effizient zu koordinieren.

| **Name** | **Rolle / Verantwortungsbereich** | **Kernaufgaben** |
|:--|:--|:--|
| **Marco Högen Daniel Walker** | Backend-Entwicklung | API-Implementierung, Datenbankanbindung, Serverlogik |
| **Simon Dittmar** | Backend-Entwicklung | Schnittstellen, Authentifizierung, Testumgebung |
| **Paul Plonka** | Frontend-Entwicklung | UI-Implementierung, Komponentenlogik, Kommunikation mit API |
| **Daniel Walker** | Frontend-Entwicklung | Layout, Responsivität, Performance optimierung |
| **Erik Hinsche** | UI/UX-Design | Benutzerführung, Gestaltungskonzept, Mockups |
| **Aya Lkhalidi** | Recherche & Evaluation | Marktanalyse, Tool-Vergleiche, Dokumentation, Testplanung, Feedbacksammlung |
| **Marlon Joerns** | Dokumentations- und Projektkoordination | Wiki-Pflege, Kommunikation mit Betreuern |
| **Maximilian Reichel** | Organisation & Qualitätssicherung | Review-Prozesse |
 
## Kommunikationsstruktur

| Kommunikationsmittel | Zweck | Häufigkeit |
|:--|:--|:--|
| **GitHub Issues & Wiki** | Aufgabenverwaltung, Versionsdokumentation | laufend |
| **Microsoft Teams / Discord** | Teamkommunikation, Abstimmung im Alltag | täglich |
| **wöchentliche Team-Meetings** | Fortschrittskontrolle, Aufgabenverteilung | 2× pro Woche |
| **Meetings mit Betreuer:innen (EAH)** | Statusbericht, technische Entscheidungen | nach Bedarf |
| **E-Mail / GitHub Discussions** | formale Kommunikation, externe Abstimmung | bei Bedarf |


# 2. Architektur & Systemdesign

##  Schichten Architektur

```
╔════════════════════════════════════════════════════════════════════════════╗
║                          PRESENTATION LAYER                                ║
║                          (Frontend - React)                                ║
║                                                                            ║
║  ┌──────────────────────────────────────────────────────────────────┐    ║
║  │  React Application (Vite + TypeScript + Tailwind)               │    ║
║  │  ✓ Admin Login Page      ✓ CRUD Management Interfaces           │    ║
║  │  ✓ User Rating Panel     ✓ Conference Management                │    ║
║  │  ✓ Responsive UI         ✓ Real-time Updates (React Query)      │    ║
║  │                                                                  │    ║
║  │  Port: 5173              Auto-generated Hooks (OpenAPI)          │    ║
║  └──────────────────────────────────────────────────────────────────┘    ║
║                              ▲                                             ║
║                              │                                             ║
║                    HTTP Requests / JSON Response                          ║
║                    (with JWT Cookie)                                       ║
║                              │                                             ║
║                              ▼                                             ║
╠════════════════════════════════════════════════════════════════════════════╣
║                       APPLICATION LAYER                                    ║
║                     (Backend - NestJS REST API)                           ║
║                                                                            ║
║  ┌──────────────────────────────────────────────────────────────────┐    ║
║  │  NestJS Framework (TypeScript + Express)                         │    ║
║  │                                                                  │    ║
║  │  Controllers               Services            Modules           │    ║
║  │  ├─ AdminController       ├─ AdminService     ├─ AdminModule    │    ║
║  │  ├─ UserController        ├─ UserService      ├─ UserModule     │    ║
║  │  ├─ PresentationCtrl       ├─ PresentationSrv  ├─ PresentModule │    ║
║  │  ├─ RatingController       ├─ RatingService    ├─ RatingModule  │    ║
║  │  ├─ ConferenceController   ├─ ConferenceServ   ├─ ConferModule  │    ║
║  │  └─ AuthController         └─ AuthService      └─ AuthModule    │    ║
║  │                                                                  │    ║
║  │  ✓ Request Validation (class-validator)                         │    ║
║  │  ✓ JWT Authentication (Guards)                                  │    ║
║  │  ✓ Error Handling                                               │    ║
║  │  ✓ Swagger Documentation (/api)                                 │    ║
║  │                                                                  │    ║
║  │  Port: 3000                                                      │    ║
║  └──────────────────────────────────────────────────────────────────┘    ║
║                              ▲                                             ║
║                              │                                             ║
║                      Prisma ORM Queries                                    ║
║                    (Typed Database Access)                                │    ║
║                              │                                             ║
║                              ▼                                             ║
╠════════════════════════════════════════════════════════════════════════════╣
║                        DATA ACCESS LAYER                                   ║
║                  (Database - PostgreSQL + Prisma)                          ║
║                                                                            ║
║  ┌──────────────────────────────────────────────────────────────────┐    ║
║  │  PostgreSQL Relational Database                                  │    ║
║  │                                                                  │    ║
║  │  Entities              Relationships           Migrations       │    ║
║  │  ├─ Admin             ├─ Conference → Users    ├─ /migrations/  │    ║
║  │  ├─ User              ├─ User → Presentations  ├─ schema.prisma │    ║
║  │  ├─ Conference        ├─ Presentation → Rating └─ seed.ts       │    ║
║  │  ├─ Presentation      ├─ User ↔️ Presentation (n:m)             │    ║
║  │  ├─ Rating            └─ Cascade Delete Rules                   │    ║
║  │  └─ AdminPasswordTest                                           │    ║
║  │                                                                  │    ║
║  │  ✓ ACID Transactions                                            │    ║
║  │  ✓ Indexes on Primary Keys & Unique Fields                     │    ║
║  │  ✓ Foreign Key Constraints                                      │    ║
║  │  ✓ Full Schema Versioning via Prisma Migrations                │    ║
║  │                                                                  │    ║
║  │  Port: 5432           Volume: Database Persistence              │    ║
║  └──────────────────────────────────────────────────────────────────┘    ║
║                                                                            ║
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
     ├─► HTTP 200/201/400/401/404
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
- Benutzer-Bewertungen (Inhalt, Stil, Folien)
- Cookie-basierte JWT-Authentifizierung

---

# 3. Backend-Architektur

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

## Swagger / OpenAPI:

# Swagger & Typensicherung im Confeed-Projekt

## Überblick

Dieses Dokument zeigt anhand des **Confeed-Projektes** (Konferenz-Feedback-System), wie **Swagger/OpenAPI** und **Typensicherheit** zusammenarbeiten, um eine **End-to-End typesichere API-Integration** zwischen Frontend (React) und Backend (NestJS) zu schaffen.

---

## 1. Typensicherung im Backend (NestJS + TypeScript + Prisma)

### 1.1 DTOs (Data Transfer Objects) mit Validierung

DTOs definieren die **Eingabeformate** und werden automatisch durch Decorators validiert.

**Beispiel: Admin-Erstellung**  
Datei: `backend/src/admin/dto/create-admin.dto.ts`

```typescript
import { IsEmail, IsNotEmpty, IsString, MinLength } from 'class-validator';

export class CreateAdminDto {
  @IsString()
  @IsNotEmpty()
  name: string;

  @IsEmail()
  email: string;

  @IsString()
  @MinLength(6)
  password: string;
}
```

**Was passiert hier?**
- `@IsString()` → Validiert, dass `name` ein String ist
- `@IsNotEmpty()` → Prüft, dass `name` nicht leer ist
- `@IsEmail()` → Validiert, dass `email` ein gültiges E-Mail-Format hat
- `@MinLength(6)` → Prüft, dass Password mindestens 6 Zeichen lang ist

**Typensicherung durch TypeScript:**
```typescript
// TypeScript erzwingt, dass alle Felder des DTOs erfüllt sind
const dto: CreateAdminDto = {
  name: "John Doe",
  email: "john@example.com",
  password: "securePassword123"
};

// ❌ Fehler zur Compile-Zeit: Property 'email' is missing
const invalid: CreateAdminDto = {
  name: "John",
  password: "securePassword123"
};
```

---

### 1.2 Entity-Klasse mit Typendefinition

Die Entity beschreibt die **Datenbankstruktur** und wird vom Prisma ORM generiert.

**Beispiel: Admin-Entity**  
Datei: `backend/src/admin/entities/admin.entity.ts`

```typescript
import { Admin as PrismaAdmin } from '@prisma/client';

export class Admin implements PrismaAdmin {
  id: number;
  name: string;
  email: string;
  password: string;

  constructor(partial: Partial<Admin>) {
    Object.assign(this, partial);
  }
}
```

**Typsicherheit:**
- Die Entity `implements PrismaAdmin` → garantiert, dass alle Felder aus der Datenbank vorhanden sind
- Der Constructor akzeptiert `Partial<Admin>` → ermöglicht optionale Felder

---

### 1.3 Service-Schicht (Business Logic mit Typensicherung)

Services implementieren die Business-Logik und sind vollständig typsicher.

**Beispiel: Admin-Service**  
Datei: `backend/src/admin/admin.service.ts` (Auszug)

```typescript
import { Injectable, NotFoundException } from '@nestjs/common';
import { CreateAdminDto } from './dto/create-admin.dto';
import { UpdateAdminDto } from './dto/update-admin.dto';
import { PrismaService } from '../prisma/prisma.service';
import * as bcrypt from 'bcrypt';

@Injectable()
export class AdminService {
  constructor(private readonly prisma: PrismaService) {}

  // ✅ Typsicher: Akzeptiert CreateAdminDto, gibt Promise<Admin> zurück
  async create(createAdminDto: CreateAdminDto) {
    const hashed = await bcrypt.hash(createAdminDto.password, 10);
    return await this.prisma.admin.create({
      data: {
        ...createAdminDto,
        password: hashed,
      },
    });
  }

  // ✅ Typsicher: findAll gibt nur öffentliche Felder zurück (password ausgeschlossen)
  async findAll() {
    return await this.prisma.admin.findMany({
      select: { id: true, name: true, email: true }, // password NOT included!
    });
  }

  // ✅ Typsicher: Parameter `id: number`, Error-Handling mit sprechenden Exceptions
  async findOne(id: number) {
    const admin = await this.prisma.admin.findUnique({
      where: { id },
      select: { id: true, name: true, email: true },
    });

    if (!admin) {
      throw new NotFoundException(`Admin with ID ${id} not found`);
    }
    return admin;
  }
}
```

**Wichtige Sicherheitsmechanismen:**
1. **Password-Hashing**: `bcrypt.hash()` - Passwörter sind irreversibel gehashed
2. **Select-Projection**: Bei `findAll()` wird das Passwort **nie** zurückgegeben (nur `id`, `name`, `email`)
3. **Exception-Handling**: `NotFoundException` wird automatisch in HTTP 404 konvertiert

---

### 1.4 Controller-Schicht (HTTP Endpoints)

Der Controller verbindet HTTP-Requests mit dem Service und dokumentiert alle Endpoints für Swagger.

**Beispiel: Admin-Controller**  
Datei: `backend/src/admin/admin.controller.ts` (Auszug)

```typescript
import {
  Controller,
  Get,
  Post,
  Body,
  Patch,
  Param,
  ParseIntPipe,
  Res,
  UseGuards,
  HttpCode,
} from '@nestjs/common';
import { AdminService } from './admin.service';
import { CreateAdminDto } from './dto/create-admin.dto';
import { UpdateAdminDto } from './dto/update-admin.dto';
import { Admin } from './entities/admin.entity';
import { LoginAdminDto } from './dto/login-admin.dto';
import { JwtAuthGuard } from 'src/auth/jwt-auth.guard';

@Controller('admin')
export class AdminController {
  constructor(
    private readonly adminService: AdminService,
    private readonly authService: AuthService,
  ) {}

  // ✅ POST /admin - Typsicher: Body ist vom Typ CreateAdminDto
  // Swagger dokumentiert automatisch: welche Felder erforderlich sind, welche Validierungen gelten
  @Post()
  async create(@Body() createAdminDto: CreateAdminDto): Promise<Admin> {
    return (await this.authService.register(createAdminDto)) as Admin;
  }

  // ✅ POST /admin/login - Setzt HttpOnly JWT-Cookie
  @Post('login')
  @HttpCode(200)
  async login(
    @Body() loginDto: LoginAdminDto,
    @Res({ passthrough: true }) res: express.Response,
  ) {
    const admin = await this.authService.validateUser(loginDto);
    const { access_token } = await this.authService.login(admin);

    // ✅ HttpOnly Cookie (nicht via JavaScript zugänglich!)
    res.cookie('jwt', access_token, {
      httpOnly: true,
      secure: process.env.NODE_ENV === 'production',
      sameSite: 'lax',
      maxAge: 1000 * 60 * 60 * 24, // 1 day
    });

    return { success: true };
  }

  // ✅ GET /admin - Typsicher: Rückgabewert ist Promise<Admin[]>
  @Get()
  async findAll(): Promise<Admin[]> {
    const admins = await this.adminService.findAll();
    // Mapping: Sicherstellen, dass Passwort nicht exponiert wird
    return admins.map(
      (admin) =>
        new Admin({
          id: admin.id,
          name: admin.name,
          email: admin.email,
        }),
    );
  }

  // ✅ GET /admin/:id - Typsicher: Param wird mit ParseIntPipe in number konvertiert
  @Get(':id')
  async findOne(@Param('id', ParseIntPipe) id: number): Promise<Admin> {
    return new Admin(await this.adminService.findOne(id));
  }

  // ✅ PATCH /admin/:id - Typsicher: Param + Body haben korrekten Typ
  @Patch(':id')
  async update(
    @Param('id', ParseIntPipe) id: number,
    @Body() updateAdminDto: UpdateAdminDto,
  ): Promise<Admin> {
    const updatedAdmin = await this.adminService.update(id, updateAdminDto);
    return new Admin({
      id: updatedAdmin.id,
      name: updatedAdmin.name,
      email: updatedAdmin.email,
    });
  }

  // ✅ DELETE /admin/:id - Typsicher: Gibt Message-Objekt zurück
  @Delete(':id')
  async remove(
    @Param('id', ParseIntPipe) id: number,
  ): Promise<{ message: string }> {
    return this.adminService.remove(id);
  }
}
```

**Typensicherung in Aktion:**
- `@Body()` mit `CreateAdminDto` → Nur Felder aus DTO werden akzeptiert
- `@Param('id', ParseIntPipe)` → String wird zu `number` konvertiert (oder HTTP 400 Error)
- `@Post(), @Get(), @Patch(), @Delete()` → HTTP-Verb wird dokumentiert und in Swagger angezeigt
- Rückgabetype `Promise<Admin>` → TypeScript und Swagger wissen exakt, was zurückkommt

---

## 2. Swagger/OpenAPI Generation im Backend

### 2.1 Swagger-Setup in main.ts

Datei: `backend/src/main.ts`

```typescript
import { NestFactory } from '@nestjs/core';
import { AppModule } from './app.module';
import { ValidationPipe } from '@nestjs/common';
import cookieParser from 'cookie-parser';
import { DocumentBuilder, SwaggerModule } from '@nestjs/swagger';

async function bootstrap() {
  const app = await NestFactory.create(AppModule);
  app.use(cookieParser());

  // ✅ CORS aktiviert für Frontend
  app.enableCors({
    origin: 'http://localhost:5173',
    credentials: true, // Wichtig: Erlaubt Cookie-Übertragung
  });

  // ✅ Swagger/OpenAPI Dokumentation
  const config = new DocumentBuilder()
    .setTitle('Confeed Backend')
    .setDescription('API-description for the Confeed Backend')
    .addServer('http://localhost:3000')
    .build();

  // ✅ Swagger generiert automatisch aus Controller-Decorators und DTOs!
  const documentFactory = () => SwaggerModule.createDocument(app, config);
  SwaggerModule.setup('api', app, documentFactory);

  // ✅ Global Validation Pipe: Validiert alle eingehenden DTOs
  app.useGlobalPipes(
    new ValidationPipe({
      whitelist: true, // Nur erlaubte Felder akzeptieren
      transform: true, // TypeScript-Typen automatisch konvertieren
      transformOptions: {
        enableImplicitConversion: true, // String "123" → number 123
      },
    }),
  );

  await app.listen(process.env.PORT ?? 3000);
}
bootstrap();
```

**Was Swagger automatisch dokumentiert:**
1. Alle Controller-Routes mit HTTP-Verben (GET, POST, PATCH, DELETE)
2. DTO-Felder mit Validierungsregeln (required, format, etc.)
3. Response-Types (z.B. `Admin[]`)
4. HTTP Status Codes (200, 400, 404, etc.)

**Zugriff auf Swagger UI:**
```
http://localhost:3000/api
```

**Rohe OpenAPI JSON:**
```
http://localhost:3000/api-json
```

---

## 3. Hook-Generierung im Frontend

### 3.1 Warum Hook-Generierung?

**Ziel:** Typsicherheit vom Backend ins Frontend übertragen.

**Ablauf:**
1. Backend exponiert OpenAPI-Spec unter `/api-json`
2. Frontend-Generator liest diese Spec
3. Automatisch werden TypeScript-Hooks generiert
4. Diese Hooks sind 100% typsicher und mit DTOs synchronisiert

---

### 3.2 Hook-Generator Script

Datei: `frontend/src/api/generate-hooks.js`

```javascript
import fs from "fs";
import path from "path";

const servicesDir = path.resolve("src/api/generate/services");
const hooksDir = path.resolve("src/api/generate/hooks");

if (!fs.existsSync(hooksDir)) {
  fs.mkdirSync(hooksDir, { recursive: true });
}

// Erkennt HTTP-Methode aus generiertem OpenAPI-Code
function detectHttpMethod(methodBody) {
  if (methodBody.includes("method: 'POST'")) return "POST";
  if (methodBody.includes("method: 'PUT'")) return "PUT";
  if (methodBody.includes("method: 'PATCH'")) return "PATCH";
  if (methodBody.includes("method: 'DELETE'")) return "DELETE";
  if (methodBody.includes("method: 'GET'")) return "GET";
  return "GET";
}

// Liest alle generierten Services
for (const file of fs.readdirSync(servicesDir)) {
  if (!file.endsWith(".ts")) continue;

  const serviceFilePath = path.join(servicesDir, file);
  const content = fs.readFileSync(serviceFilePath, "utf8");
  const serviceName = file.replace(".ts", "");

  // Findet alle Methoden in der Service-Datei
  const methodRegex = /public static (\w+)\(([^)]*)\):/g;
  let match;
  let hookExports = [];

  while ((match = methodRegex.exec(content)) !== null) {
    const methodName = match[1];

    // Extrahiert Methodenkörper
    const nextMethodMatch = content
      .slice(match.index + 10)
      .search(/public static \w+\(/);
    const methodEnd =
      nextMethodMatch === -1
        ? match.index + 1000
        : match.index + 10 + nextMethodMatch;
    const methodBody = content.slice(match.index, methodEnd);

    const httpMethod = detectHttpMethod(methodBody);
    const isMutation = httpMethod !== "GET";

    // Hook-Name: z.B. "useAdminAdminControllerCreate"
    const hookName = `use${serviceName}${methodName}`.replace("Service", "");

    // Invalidations-Keys: Bei POST/PUT/PATCH/DELETE werden Queries neu geladen
    const invalidateKey = `${serviceName}.findAll`;

    if (isMutation) {
      // ✅ Mutation Hook für POST/PUT/PATCH/DELETE
      hookExports.push(`
export function ${hookName}(options?: any) {
  return createMutationHook(
    '${serviceName}.${methodName}',
    ${serviceName}.${methodName},
    ['${invalidateKey}'] // Auto-invalidate findAll queries
  )(options);
}
      `);
    } else {
      // ✅ Query Hook für GET
      hookExports.push(`
export function ${hookName}(args?: any, options?: any) {
  return createQueryHook(
    '${serviceName}.${methodName}',
    ${serviceName}.${methodName}
  )(args, options);
}
      `);
    }
  }

  // Schreibt generierte Hooks in Datei
  const hookFileContent = `
import { createQueryHook, createMutationHook } from '../../hooksFactory';
import { ${serviceName} } from '../services/${serviceName}';

${hookExports.join("\n")}
  `;

  const hookFilePath = path.join(hooksDir, `${serviceName}.hooks.ts`);
  fs.writeFileSync(hookFilePath, hookFileContent, "utf8");
}

console.log("Hooks successfully generated!");
```

**Was dieser Generator macht:**
1. Liest alle Service-Dateien aus `src/api/generate/services/`
2. Erkennt HTTP-Methode (GET, POST, PATCH, DELETE)
3. Erzeugt Query-Hooks für GET (mit React Query `useQuery`)
4. Erzeugt Mutation-Hooks für POST/PUT/PATCH/DELETE (mit React Query `useMutation`)
5. Auto-Invalidation: Nach POST/PATCH/DELETE wird GET `findAll` neu geladen

---

### 3.3 Hook Factory (Wrapper für React Query)

Datei: `frontend/src/api/hooksFactory.ts`

```typescript
import {
  useQuery,
  useMutation,
  type UseQueryOptions,
  type UseMutationOptions,
} from "@tanstack/react-query";
import { queryClient } from "./queryClient";

/**
 * ✅ Query Hook Factory (für GET-Requests)
 */
export function createQueryHook<TData, TArgs extends any[]>(
  key: string,
  fetcher: (...args: TArgs) => Promise<TData>
) {
  return function useGeneratedQuery(
    args?: TArgs,
    options?: UseQueryOptions<TData>
  ) {
    return useQuery({
      queryKey: args ? [key, ...args] : [key],
      queryFn: () => {
        // Handle undefined args
        if (!args) {
          return fetcher(...([] as TArgs));
        }
        return fetcher(...(args as TArgs));
      },
      ...options,
    });
  };
}

/**
 * ✅ Mutation Hook Factory (für POST/PUT/PATCH/DELETE)
 */
export function createMutationHook<TData, TArgs extends any[]>(
  key: string,
  fetcher: (...args: TArgs) => Promise<TData>,
  invalidateKeys: string[] = []
) {
  return function useGeneratedMutation(
    options: UseMutationOptions<TData, unknown, TArgs | TArgs[number]> = {}
  ) {
    return useMutation({
      mutationKey: [key],
      mutationFn: (args: any) => {
        if (Array.isArray(args)) {
          return fetcher(...(args as TArgs));
        }
        return fetcher(...([args] as TArgs));
      },

      // ✅ Auto-Invalidation: Nach erfolgreicher Mutation werden Queries neu geladen
      onSuccess: (...params) => {
        invalidateKeys.forEach((k) => {
          queryClient.invalidateQueries({ queryKey: [k] });
        });

        if (options.onSuccess) {
          options.onSuccess(...params);
        }
      },

      ...options,
    });
  };
}
```

**Typensicherheit-Mechanismen:**
- `<TData>` → Typ des Response (z.B. `Admin[]`)
- `<TArgs>` → Typen der Argumente (z.B. `[CreateAdminDto]`)
- `QueryOptions` / `MutationOptions` → React Query Optionen mit vollständiger Typenzufuhr
- Auto-Invalidation → Nach `create()`, `update()`, `delete()` werden `findAll()`-Queries automatisch aktualisiert

---

## 4. Frontend-Integration: Hook-Verwendung mit Typensicherung

### 4.1 Resource Configs - Zentrale Konfiguration

Datei: `frontend/src/config/resourceConfigs.tsx` (Auszug)

```typescript
// ✅ Importiert automatisch generierte Hooks
import {
  useAdminAdminControllerFindAll,
  useAdminAdminControllerCreate,
  useAdminAdminControllerUpdate,
  useAdminAdminControllerRemove,
} from "../api/generate/hooks/AdminService.hooks";

// Typsicher: Interface definiert struktur der Konfiguration
export interface ResourceField {
  key: string;
  label: string;
  type: "text" | "email" | "password" | "number" | "date" | "textarea";
  placeholder?: string;
  required?: boolean;
}

export interface ResourceConfig {
  title: string;
  fields: ResourceField[];
  useFindAll: () => any;
  useCreate: () => any;
  useUpdate: () => any;
  useRemove: () => any;
  getCardTitle?: (item: any) => string;
}

// ✅ Admin-Konfiguration
export const adminConfig: ResourceConfig = {
  title: "Admin-Verwaltung",
  fields: [
    { key: "name", label: "Name", type: "text", required: true },
    { key: "email", label: "E-Mail", type: "email", required: true },
    { key: "password", label: "Passwort", type: "password", required: true },
  ],
  // ✅ Hooks direkt referenzieren (generiert + typsicher)
  useFindAll: useAdminAdminControllerFindAll,
  useCreate: useAdminAdminControllerCreate,
  useUpdate: useAdminAdminControllerUpdate,
  useRemove: useAdminAdminControllerRemove,
  getCardTitle: (item) => item.name,
};
```

---

### 4.2 CRUD Panel - Generische Komponente mit Hooks

Datei: `frontend/src/components/CRUDPanel.tsx` (Auszug)

```tsx
import React, { useState } from "react";
import type { ResourceConfig } from "../config/resourceConfigs";

interface CRUDPanelProps {
  config: ResourceConfig;
}

export default function CRUDPanel({ config }: CRUDPanelProps) {
  const {
    title,
    fields,
    useFindAll,
    useCreate,
    useUpdate,
    useRemove,
  } = config;

  const [formData, setFormData] = useState<Record<string, string>>({});
  const [editingId, setEditingId] = useState<number | null>(null);
  const [error, setError] = useState("");

  // ✅ Query Hook: Lädt alle Admins
  const queryResult = useFindAll();
  const items = queryResult?.data;      // ← Items sind typsicher (Admin[])
  const isLoading = queryResult?.isLoading;

  // ✅ Mutation Hooks
  const createMutation = useCreate();
  const updateMutation = useUpdate();
  const removeMutation = useRemove();

  function handleSubmit(e: React.FormEvent) {
    e.preventDefault();
    setError("");

    // Daten typsicher konvertieren
    const processedData: Record<string, string | number> = {};
    fields.forEach((field) => {
      const value = formData[field.key];
      if (field.type === "number") {
        processedData[field.key] = parseInt(value || "0", 10);
      } else {
        processedData[field.key] = value;
      }
    });

    if (editingId) {
      // ✅ Update: Mutation mit [id, data] Argumenten
      updateMutation.mutate([editingId, processedData], {
        onSuccess: () => {
          setFormData({});
          setEditingId(null);
        },
        onError: (err: Error) => {
          setError(err.message || "Fehler beim Aktualisieren");
        },
      });
    } else {
      // ✅ Create: Mutation mit data als Argument
      createMutation.mutate(processedData, {
        onSuccess: () => {
          setFormData({});
        },
        onError: (err: Error) => {
          setError(err.message || "Fehler beim Erstellen");
        },
      });
    }
  }

  function handleDelete(id: number) {
    if (!confirm("Diesen Eintrag wirklich löschen?")) return;
    
    // ✅ Remove: Mutation mit id
    removeMutation.mutate(id, {
      onError: (err: Error) => {
        setError(err.message || "Fehler beim Löschen");
      },
    });
  }

  return (
    <div>
      <h1>{title}</h1>
      
      {isLoading && <p>Lädt...</p>}
      {error && <ErrorPopup message={error} />}
      
      {/* ✅ Alle Items anzeigen (typsicher) */}
      {items?.map((item) => (
        <div key={item.id}>
          <p>{item.name || item.title || "Unnamed"}</p>
          <button onClick={() => handleDelete(item.id)}>Löschen</button>
        </div>
      ))}

      {/* Formular... */}
    </div>
  );
}
```

**Typensicherung in der Komponente:**
- `config: ResourceConfig` → Konfiguration ist typsicher
- `useFindAll()` → Hook ist generiert, Typ ist bekannt
- `items?.data` → Data hat korrekten Typ (z.B. `Admin[]`)
- `createMutation.mutate(processedData)` → Argument hat korrekten Typ
- `handleDelete(id: number)` → ID ist typsicher eine Zahl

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

ERGEBNIS: Backend-Änderungen → Hook-Regenerierung → Frontend automatisch typsicher aktualisiert! ✅
```

---

## 6. Praktisches Beispiel: Admin-Erstellung

### 6.1 Szenario: User klickt "Admin erstellen"

**Ablauf (mit Typensicherung):**

```typescript
// ===== FRONTEND =====

// 1️⃣ Formular-Daten sammeln
const formData = {
  name: "Jane Doe",
  email: "jane@example.com",
  password: "securePassword123"
};

// 2️⃣ Hook aufrufen (typsicher!)
const createAdmin = useAdminAdminControllerCreate();

// 3️⃣ Mutation aufrufen (formData wird validiert)
createAdmin.mutate(formData, {
  onSuccess: (newAdmin) => {
    console.log("Admin erstellt:", newAdmin);
    // newAdmin hat Typ Admin { id, name, email }
    // ❌ newAdmin.password ist NICHT vorhanden (Backend schließt aus!)
  },
  onError: (err) => {
    console.error("Fehler:", err.message);
  }
});
```

**Was passiert im Backend:**

```typescript
// ===== BACKEND =====

// 4️⃣ Frontend sendet POST http://localhost:3000/admin
//     mit Body: { name: "Jane Doe", email: "jane@example.com", password: "securePassword123" }

// 5️⃣ Controller empfängt & validiert
@Post()
async create(@Body() createAdminDto: CreateAdminDto): Promise<Admin> {
  // ✅ ValidationPipe prüft:
  //    - name ist String, nicht leer
  //    - email ist gültiges Email-Format
  //    - password ist mindestens 6 Zeichen
  //    ❌ Falls validierung fehlschlägt → HTTP 400 Bad Request
  
  // 6️⃣ Service wird aufgerufen
  return (await this.authService.register(createAdminDto)) as Admin;
}

// 7️⃣ Service hashes Password & speichert in DB
async create(createAdminDto: CreateAdminDto) {
  const hashed = await bcrypt.hash(createAdminDto.password, 10);
  return await this.prisma.admin.create({
    data: {
      ...createAdminDto,
      password: hashed, // ✅ Gehashed, nicht im Klartext!
    },
  });
}

// 8️⃣ Response: nur öffentliche Felder!
const admins = await this.adminService.findAll();
return admins.map(
  (admin) =>
    new Admin({
      id: admin.id,
      name: admin.name,
      email: admin.email,
      // ❌ password wird NICHT mit zurückgegeben!
    }),
);
```

**Ergebnis: Frontend erhält:**
```json
{
  "id": 1,
  "name": "Jane Doe",
  "email": "jane@example.com"
}
```

**Typensicherung-Checkliste:**
- ✅ Frontend: FormData hat korrekten Typ (CreateAdminDto)
- ✅ Backend: ValidationPipe prüft Felder
- ✅ Backend: Password wird gehashed (bcrypt)
- ✅ Backend: Response excludiert Passwort (nur id, name, email)
- ✅ Frontend: Response-Type ist typsicher `Admin` (ohne password)
- ✅ Auto-Invalidation: `findAll`-Query wird neugeladen, UI aktualisiert

---

## 7. Workflow: Backend-Änderung → Frontend-Synchronisierung

**Szenario:** Backend-Team fügt neues Feld hinzu

```typescript
// STEP 1: Backend ändert DTO
// backend/src/admin/dto/create-admin.dto.ts

export class CreateAdminDto {
  @IsString()
  @IsNotEmpty()
  name: string;

  @IsEmail()
  email: string;

  @IsString()
  @MinLength(6)
  password: string;

  // ✨ NEUES FELD HINZUGEFÜGT
  @IsString()
  @IsOptional()
  department?: string;
}

// STEP 2: Backend-Team startet Backend neu
// → Swagger/OpenAPI wird automatisch aktualisiert
// → http://localhost:3000/api zeigt neues Feld

// STEP 3: Frontend-Team führt aus
npm run openapi:gen
// → Generiert neue Hooks mit department-Feld
// → Typsicherheit automatisch synchronisiert!

// STEP 4: Frontend-Code nutzt neue Feld (typsicher)
const createAdmin = useAdminAdminControllerCreate();
createAdmin.mutate({
  name: "Jane Doe",
  email: "jane@example.com",
  password: "secure123",
  department: "Engineering" // ✅ TypeScript kennt dieses Feld jetzt!
});
```

**❌ Ohne Hook-Generierung (manueller Axios):**
```typescript
// Alte API-Struktur
const response = await axios.post('/admin', {
  name: "Jane",
  email: "jane@example.com",
  password: "secure123"
  // ❌ department-Feld vergessen!
  // ❌ Keine Type-Checking möglich!
  // ❌ Laufzeitfehler statt Compiler-Fehler
});
```

---

## 8. Sicherheits-Best-Practices im Projekt

| Sicherheits-Feature | Wie es funktioniert | Ort |
|---------------------|-------------------|-----|
| **Password Hashing** | bcrypt mit Salt (10 Rounds) | `admin.service.ts` |
| **Passwort-Ausschluss** | Prisma `select` excludiert Passwort | `admin.service.ts` |
| **Input Validation** | DTOs mit `class-validator` | `create-admin.dto.ts` |
| **JWT-Cookie (HttpOnly)** | Token nicht via JavaScript zugänglich | `admin.controller.ts` |
| **CORS mit Credentials** | `credentials: true` + `withCredentials: true` | `main.ts` + `OpenAPI.ts` |
| **Authentifizierung Guard** | `@UseGuards(JwtAuthGuard)` schützt Routes | `jwt-auth.guard.ts` |
| **Type-Safe Responses** | Entity-Klasse mit Feld-Ausschluss | `admin.entity.ts` |

---

## 9. Zusammenfassung für deinen Professor

**Typensicherung im Confeed-Projekt:**

1. **Backend** definiert DTOs → Validierung + TypeScript Types
2. **Swagger/OpenAPI** dokumentiert API automatisch
3. **Frontend** generiert Hooks aus OpenAPI-Spec
4. **React Components** nutzen typsichere Hooks
5. **Backend-Änderungen** synchronisieren automatisch ins Frontend
6. **Runtime-Validierung** verhindert ungültige Daten
7. **Password-Sicherheit** durch Hashing + Exclusion

**Vorteile:**
- ✅ **Keine manuellen API-Client Definitionen** (Hook-Generierung)
- ✅ **Backend-Änderungen = Frontend automatisch aktualisiert**
- ✅ **Compile-Zeit Fehler statt Runtime-Fehler**
- ✅ **Keine Typo-Fehler bei API-Calls möglich**
- ✅ **Sicherheit durch Validierung & Hashing**
- ✅ **IDE-Autocompletion funktioniert überall**

**Technologie-Stack:**
- **Backend:** NestJS (TypeScript), Prisma ORM, class-validator
- **Frontend:** React, TypeScript, React Query, OpenAPI Generator
- **DB:** PostgreSQL via Prisma
- **API-Dokumentation:** Swagger UI (automatisch generiert)

---

## Anhang: Befehle zum Testen

```bash
# 1️⃣ Backend + Swagger UI starten
docker-compose up --build

# 2️⃣ Swagger UI öffnen
open http://localhost:3000/api

# 3️⃣ OpenAPI JSON herunterladen
curl http://localhost:3000/api-json -o openapi.json

# 4️⃣ Frontend Hooks regenerieren
cd frontend
npm run openapi:gen

# 5️⃣ Admin über Swagger UI erstellen
# POST /admin
# Body:
# {
#   "name": "Test Admin",
#   "email": "admin@example.com",
#   "password": "securePassword123"
# }

# 6️⃣ Admin über curl erstellen (mit Cookie speichern)
curl -X POST -c cookies.txt \
  -H "Content-Type: application/json" \
  -d '{"name":"Test","email":"test@example.com","password":"securePass123"}' \
  http://localhost:3000/admin

# 7️⃣ Admins abrufen (mit Cookie)
curl -b cookies.txt http://localhost:3000/admin
```

---

## 5. Datenbank-Schema

### Prisma-Modelle

#### Admin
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

### Deployment-Checkliste

- [ ] `.env` für Production angepasst
- [ ] Database-Backups konfiguriert
- [ ] JWT_SECRET_KEY sicher generiert
- [ ] CORS-Origins angepasst
- [ ] Email-Benachrichtigungen konfiguriert (falls nötig)
- [ ] SSL-Zertifikat für HTTPS konfiguriert
- [ ] Monitoring & Logging eingerichtet
- [ ] Performance-Tests durchgeführt

---

## Best Practices

### Backend

1. **Immer `select` verwenden:** Sensible Daten (Passwörter) von Queries ausschließen
   ```typescript
   select: { id: true, name: true, email: true } // password excluded
   ```

2. **Fehlerbehandlung:** Aussagekräftige Exceptions verwenden
   ```typescript
   throw new NotFoundException(`Admin with ID ${id} not found`);
   ```

3. **DTOs für Validierung:** Alle Inputs validieren
   ```typescript
   @IsEmail()
   @MinLength(6)
   password: string;
   ```

4. **Passwörter hashen:** Immer bcrypt mit Cost Factor 10+ verwenden
   ```typescript
   const hashed = await bcrypt.hash(password, 10);
   ```

5. **Generische Fehlermeldungen:** Keine sensitiven Daten in Error-Messages

### Frontend

1. **Immer Auto-generierte Hooks verwenden:** Keine manuellen axios Calls
   ```typescript
   // Richtig
   const { data } = useAdminAdminControllerFindAll(undefined, undefined);
   
   // Falsch
   const data = await axios.get('/admin');
   ```

2. **React Query Patterns:** Mutations invalidieren automatisch Queries
   ```typescript
   const mutation = useAdminAdminControllerCreate();
   // onSuccess wird automatisch findAll invalidieren
   ```

3. **TypeScript strict Mode:** Alle Props korrekt typisieren
   ```typescript
   interface ComponentProps {
     children: ReactNode;
     onClick: () => void;
   }
   ```

4. **Tailwind über Inline-Styles:** CSS-Klassen verwenden
   ```typescript
   // Richtig
   className="bg-blue-500 hover:bg-blue-600"
   
   // Falsch
   style={{ backgroundColor: 'blue' }}
   ```

5. **Responsive Design:** Mobile-First approach mit Tailwind Breakpoints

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
