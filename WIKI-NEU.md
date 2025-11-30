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

| Funktion                    | Beschreibung                                                                 |
|-----------------------------|------------------------------------------------------------------------------|
| Nutzeranmeldung             | Teilnehmende melden sich an, bevor sie Feedback abgeben können               |
| QR-Code-Zugang              | Schneller Zugang zum Formular durch Scannen eines QR-Codes                   |
| Mehrseitiges Formular       | Bereiche: Design, Inhalt, Präsentation                                       |
| Bewertungsskalen            | Skala von 1–5 + optionales Kommentarfeld                                     |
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
| **Daniel Walker** | Frontend-Entwicklung | Layout, Responsivität, Performance optimierung |
| **Erik Hinsche** | UI/UX-Design | Benutzerführung, Gestaltungskonzept, Mockups |
| **Aya Lkhalidi** | Recherche & Evaluation | Marktanalyse, Dokumentation, Testplanung, Feedbacksammlung |
| **Marlon Joerns** | Dokumentations- und Projektkoordination | Dokumentation, Tool-Vergleiche, Präsentaionen|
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
║  ┌──────────────────────────────────────────────────────────────────┐      ║
║  │  React Application (Vite + TypeScript + Tailwind)                │      ║
║  │  ✓ Admin Login Page      ✓ CRUD Management Interfaces            │      ║
║  │  ✓ User Rating Panel     ✓ Conference Management                 │      ║
║  │  ✓ Responsive UI         ✓ Real-time Updates (React Query)       │      ║
║  │                                                                  │      ║
║  │  Port: 5173              Auto-generated Hooks (OpenAPI)          │      ║
║  └──────────────────────────────────────────────────────────────────┘      ║
║                              ▲                                             ║
║                              │                                             ║
║                    HTTP Requests / JSON Response                           ║
║                    (with JWT Cookie)                                       ║
║                              │                                             ║
║                              ▼                                             ║
╠════════════════════════════════════════════════════════════════════════════╣
║                       APPLICATION LAYER                                    ║
║                     (Backend - NestJS REST API)                            ║
║                                                                            ║
║  ┌──────────────────────────────────────────────────────────────────┐      ║
║  │  NestJS Framework (TypeScript + Express)                         │      ║
║  │                                                                  │      ║
║  │  Controllers               Services            Modules           │      ║
║  │  ├─ AdminController       ├─ AdminService     ├─ AdminModule     │      ║
║  │  ├─ UserController        ├─ UserService      ├─ UserModule      │      ║
║  │  ├─ PresentationCtrl       ├─ PresentationSrv  ├─ PresentModule  │      ║
║  │  ├─ RatingController       ├─ RatingService    ├─ RatingModule   │      ║
║  │  ├─ ConferenceController   ├─ ConferenceServ   ├─ ConferModule   │      ║
║  │  └─ AuthController         └─ AuthService      └─ AuthModule     │      ║
║  │                                                                  │      ║
║  │  ✓ Request Validation (class-validator)                          │      ║
║  │  ✓ JWT Authentication (Guards)                                   │      ║
║  │  ✓ Error Handling                                                │      ║
║  │  ✓ Swagger Documentation (/api)                                  │      ║
║  │                                                                  │      ║
║  │  Port: 3000                                                      │      ║
║  └──────────────────────────────────────────────────────────────────┘      ║
║                              ▲                                             ║
║                              │                                             ║
║                      Prisma ORM Queries                                    ║
║                    (Typed Database Access)                                 ║
║                              │                                             ║
║                              ▼                                             ║
╠════════════════════════════════════════════════════════════════════════════╣
║                        DATA ACCESS LAYER                                   ║
║                  (Database - PostgreSQL + Prisma)                          ║
║                                                                            ║
║  ┌──────────────────────────────────────────────────────────────────┐      ║
║  │  PostgreSQL Relational Database                                  │      ║
║  │                                                                  │      ║
║  │  Entities              Relationships           Migrations        │      ║
║  │  ├─ Admin             ├─ Conference → Users    ├─ /migrations/   │      ║
║  │  ├─ User              ├─ User → Presentations  ├─ schema.prisma  │      ║
║  │  ├─ Conference        ├─ Presentation → Rating └─ seed.ts        │      ║
║  │  ├─ Presentation      ├─ User ↔️ Presentation (n:m)              │      ║ 
║  │  ├─ Rating            └─ Cascade Delete Rules                    │      ║
║  │  └─ AdminPasswordTest                                            │      ║
║  │                                                                  │      ║
║  │  ✓ ACID Transactions                                             │      ║
║  │  ✓ Indexes on Primary Keys & Unique Fields                       │      ║
║  │  ✓ Foreign Key Constraints                                       │      ║
║  │  ✓ Full Schema Versioning via Prisma Migrations                  │      ║
║  │                                                                  │      ║
║  │  Port: 5432           Volume: Database Persistence               │      ║
║  └──────────────────────────────────────────────────────────────────┘      ║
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
  // ✅ Query Hook: Typsichere Daten mit isLoading, error
  const { data: items, isLoading } = config.useFindAll();

  // ✅ Mutation Hooks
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
// ❌ Ohne Invalidation: UI zeigt alte Daten
createMutation.mutate(newAdmin);
// Nutzer sieht Item nicht sofort in der Liste!

// ✅ Mit Auto-Invalidation: UI aktualisiert sich sofort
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

**❌ Ohne Hook-Generierung:**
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

**Architektur — Drei Schichten**

Dieses Dokument beschreibt die Drei‑Schichten‑Architektur des Projekts und wie die Schichten in Docker‑Containern abgebildet werden. Es listet nicht jede einzelne Service/Module/Controller‑Datei auf, sondern beschreibt, dass entsprechende Module vorhanden sind und wo sie sich befinden.

**Ziel:**: Klar dokumentieren, welche Schichten es gibt, welche Docker‑Container sie beherbergen, wie die Kommunikation erfolgt und welche wichtigen Start‑/Migrationsschritte nötig sind.

**Übersicht**
- **Präsentation (Frontend):** Enthält die React + Vite Oberfläche, läuft im Docker‑Container `frontend`. Stellt die Benutzeroberfläche bereit und kommuniziert per HTTP/HTTPS mit dem Backend.
- **Anwendung (Backend):** NestJS‑Backend im Docker‑Container `nest-backend`. Implementiert Geschäftslogik, Authentifizierung, API‑Endpunkte. Das Backend ist modular aufgebaut (Module, Services, Controller existieren im `backend/src`), diese werden hier nicht einzeln aufgelistet.
- **Daten (Persistence):** PostgreSQL‑Datenbank im Docker‑Container `db` (oder `postgres`). Prisma ORM verwaltet Schema und Migrationen (siehe `backend/prisma`).

**Wichtige Container / Mapping (Kurz)**
- **`frontend`**: baut aus `frontend/Dockerfile`, Port `5173` (exposed), Umgebungsvariable: `VITE_BACKEND_URL` (z.B. `http://nest-backend:3000` im Docker‑Netzwerk).
- **`nest-backend`**: baut aus `backend/Dockerfile`, Port `3000` (exposed), Umgebungsvariablen: `DATABASE_URL`, `JWT_SECRET_KEY`, weitere ENV sind in `docker-compose.yml` konfiguriert. Enthält Prisma, Migrationen und die NestJS Modules/Services/Controller (nicht einzeln aufgeführt).
- **`db` / `postgres`**: Image `postgres:<version>`, Port `5432`, persistente Volume‑Mounts für Daten.

In der vorhandenen `docker-compose.yml` sind diese Dienste über ein internes Netzwerk verbunden. Volumes sorgen für Persistenz (z. B. `db_data`) und Quellcode‑Mounts erlauben Hot‑Reload in der Entwicklung (`./backend:/app`, `./frontend:/app`).

**Kommunikation**
- Frontend → Backend: HTTP(S) (API‑Aufrufe). Frontend nutzt die generierten React‑Query Hooks (OpenAPI) — `VITE_BACKEND_URL` bestimmt die Basis.
- Backend → DB: via `DATABASE_URL` (Postgres). Prisma führt Migrationsbefehle in `backend/prisma` aus.
- Authentifizierung: Cookie‑basierte JWT (httpOnly Cookie). Backend setzt Cookies (siehe `auth`‑Modul), Frontend verwendet sie durch `fetch`/axios mit Credentials.

**Wichtige Pfade im Repository**
- `frontend/` — React + Vite Anwendung, OpenAPI‑Hook‑Generator, `Dockerfile`.
- `backend/` — NestJS Backend, Prisma Schema und Migrations in `backend/prisma`, `Dockerfile`.
- `docker-compose.yml` — Orchestriert `frontend`, `nest-backend` und `postgres` sowie Volumes/Netzwerk.

**Start‑ und Migrationsbefehle (Entwicklung, zsh)**
```bash
# Aufbau und Start aller Dienste
docker-compose up --build

# Falls Migrationen manuell angewendet werden müssen (im laufenden Backend‑Container):
docker exec -it nest-backend npx prisma migrate deploy

# Beim Entwickeln: ggf. Migration lokal anwenden
docker exec -it nest-backend npx prisma migrate dev --name beschreibung

# Hooks im Frontend neu erzeugen nach API/Schema Änderungen
cd frontend && npm run openapi:gen
```

**Sicherheits- und Betriebs‑Hinweise**
- In Produktion `NODE_ENV=production` setzen und im Backend Cookies mit `secure: true` konfigurieren.
- `JWT_SECRET_KEY` und `DATABASE_URL` niemals in Repo commiten; in `.env` oder Secrets‑Store halten.
- Ports: Achte auf Konflikte für `3000`, `5173`, `5432` auf dem Host.

**Anmerkung zur Detaillierung**
Im Backend‑Verzeichnis (`backend/src`) existieren Module, Services und Controller (z. B. `auth`, `admin`, `conference`, `presentation`, `rating`, `user`, `email`). Diese sind absichtlich hier nicht einzeln dokumentiert; stattdessen beschreibt dieses Dokument die Schichten und die Container‑Zuordnung. Wenn gewünscht, kann ein ergänzendes Inventar erzeugt werden, das jede Datei/Controller/Service auflistet.

**Nächste Schritte / Vorschläge**
- Optionales Diagramm (SVG/PlantUML) ergänzen, das Container, Ports und Netzwerkverbindungen visualisiert.
- `README.md` um kurzen Abschnitt zur Architektur erweitern und auf `docs/architecture.md` verlinken.
- Automatische Migration beim Containerstart: prüfen, ob `entrypoint`/Startscript Migrationen sicher ausführen darf.

---
Datei erstellt: `docs/architecture.md`

**Schaubild (PlantUML)**

Unten befindet sich eine PlantUML‑Quelle, die die Drei‑Schichten‑Architektur im Docker‑Kontext darstellt. Die Quelldatei wurde als `docs/architecture.puml` abgelegt.

Render‑Optionen:
- Mit lokal installiertem PlantUML / Java:
```bash
plantuml -tpng docs/architecture.puml
```
- Mit dem offiziellen Docker‑Image (zsh):
```bash
docker run --rm -v "$PWD":/workspace plantuml/plantuml plantuml -tpng /workspace/docs/architecture.puml
```
- In VS Code: PlantUML Extension installieren und `docs/architecture.puml` öffnen; Vorschau anzeigen.

PlantUML‑Quelle (Kurzansicht):
```plantuml
@startuml
title Architektur: Drei Schichten & Docker
node "Docker Netzwerk" {
	component "Frontend\n(React + Vite)\nContainer: frontend\nPort: 5173" as FE
	component "Backend\n(NestJS)\nContainer: nest-backend\nPort: 3000" as BE
	component "Datenbank\n(PostgreSQL)\nContainer: db / postgres\nPort: 5432" as DB
}
FE --> BE : HTTP(S)\nVITE_BACKEND_URL
BE --> DB : TCP\nDATABASE_URL\nPrisma ORM
BE --> FE : Set-Cookie (JWT httpOnly)
@enduml
```

Wenn du möchtest, erstelle ich zusätzlich ein gerendertes PNG/SVG und füge es hier als eingebettetes Bild ein.

