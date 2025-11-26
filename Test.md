📋 Home
├── 📖 Getting Started
├── 🔧 Backend
├── 🎨 Frontend
├── 💾 Datenbank
├── 📡 API
├── 🔐 Sicherheit
├── 🚀 Deployment
└── ✨ Contributing# Confeed - Quellcode-Dokumentation

**Projekt:** Selbst-gehostete Konferenz-Feedback-Plattform  
**Stack:** React (Vite) + NestJS + PostgreSQL + Prisma ORM  
**Team:** 8 Studenten der Ernst-Abbe-Hochschule Jena  
**Deployment:** Docker Compose  

---

## Inhaltsverzeichnis

> **Hinweis:** Diese Dokumentation ist für die GitHub Wiki optimiert. Jeder Abschnitt kann als separate Wiki-Seite verwendet werden.

### 📖 Hauptkapitel

1. **[Projektüberblick](#projektüberblick)** - Start here
2. **[Architektur](#architektur)** - Technische Struktur
3. **[Backend-Entwicklung](#backend-entwicklung)** - NestJS & TypeScript
4. **[Frontend-Entwicklung](#frontend-entwicklung)** - React & API Integration
5. **[Datenbank](#datenbank)** - PostgreSQL & Prisma
6. **[API Reference](#api-reference)** - Alle Endpoints
7. **[Authentifizierung & Sicherheit](#authentifizierung--sicherheit)** - JWT & Auth
8. **[Development](#development)** - Setup & Deployment
9. **[Best Practices](#best-practices)** - Code Patterns

---

### 📍 Projektüberblick
**Für:** Neue Entwickler, Projekt-Überblick  
**Lesung ca.:** 5-10 Minuten

- [Zweck](#zweck)
- [3-Schichten Architektur](#3-schichten-architektur)
- [Hauptfunktionen](#hauptfunktionen)

---

### 🏗️ Architektur
**Für:** Systemverständnis, Deployment  
**Lesung ca.:** 10-15 Minuten

**Struktur & Overview:**
- [3-Schichten Architektur](#3-schichten-architektur)
- [Kommunikationsfluss](#kommunikationsfluss)

---

### 🔧 Backend-Entwicklung
**Für:** Backend-Entwickler  
**Lesung ca.:** 30-45 Minuten

#### Grundlagen
- [Technologie-Stack (Backend)](#technologie-stack)
- [Modulstruktur Übersicht](#modulstruktur)

#### Module & Services
- [Admin-Modul](#1-admin-modul-backendsrcadmin)
- [Auth-Modul](#2-auth-modul-backendsrcauth)
- [Conference-Modul](#3-conference-modul-backendsrcconference)
- [User-Modul](#4-user-modul-backendsrcuser)
- [Presentation-Modul](#5-presentation-modul-backendsrcpresentation)
- [Rating-Modul](#6-rating-modul-backendsrcrating)
- [Prisma-Modul](#7-prisma-modul-backendsrcprisma)

#### NestJS Patterns & Konzepte
- [Dependency Injection](#dependency-injection)
- [Validierung & DTOs](#validierung--dtos)
- [Error Handling](#error-handling)
- [Password Hashing](#password-hashing)

#### Typensicherheit
- [Warum Typensicherheit wichtig ist](#warum-typensicherheit-wichtig-ist)
- [Swagger/OpenAPI Decorators](#swaggeropenapi-decorators)
- [DTO Pattern (Data Transfer Object)](#dto-pattern-data-transfer-object)
- [Entity Classes](#entity-classes)
- [Type-Safe Query Building mit Prisma](#type-safe-query-building-mit-prisma)

#### Erweiterte Konzepte
- [Module & Dependency Injection Detail](#module--dependency-injection)
- [Validierungs-Pipeline](#validierungs-pipeline)
- [Class-Validator Decorators](#class-validator-decorators-übersicht)
- [Exception Handling Detail](#error-handling--exception-handling)
- [Prisma Best Practices](#prisma-best-practices)

---

### 🎨 Frontend-Entwicklung
**Für:** Frontend-Entwickler  
**Lesung ca.:** 25-35 Minuten

#### Grundlagen
- [Technologie-Stack (Frontend)](#technologie-stack-1)
- [Projektstruktur](#projektstruktur)

#### Navigation & Routing
- [Routing Overview](#routing)

#### API-Integration
- [Auto-generierte Hooks - Workflow](#hook-generierungs-workflow)
- [Hook-Naming-Konvention](#hook-naming-konvention)
- [Hook Details & Tipps](#wichtige-hook-details)
- [Hooks regenerieren](#hooks-nach-backend-api-änderungen-regenerieren)

#### UI & Components
- [Responsive Design](#responsive-design)
- [Common Components](#common-components-wiederverwendbar)
- [Custom Components](#custom-components)
- [Page Components](#page-components)

---

### 💾 Datenbank
**Für:** Datenbankentwickler, Datenbank-Admin  
**Lesung ca.:** 15-20 Minuten

#### Schema & Modelle
- [Prisma-Modelle Übersicht](#prisma-modelle)
  - [Admin Model](#admin)
  - [Conference Model](#conference)
  - [User Model](#user)
  - [Presentation Model](#presentation)
  - [Rating Model](#rating)

#### Relationships
- [Entity Relationship Diagram (ERD)](#entity-relationship-diagram-erd)
- [Datenbankbeziehungen](#datenbankbeziehungen)

#### Best Practices
- [Schema Versioning & Migrations](#schema-versioning--migrations)
- [Query Optimization](#query-optimization)
- [Cascade Delete Safety](#cascade-delete-safety)

---

### 📡 API Reference
**Für:** Frontend-Entwickler, API-Integration  
**Lesung ca.:** 20-30 Minuten

#### Basis-Informationen
- [Basis-URL & Swagger UI](#basis-url)

#### Endpoint-Dokumentation
- [Admin-Endpoints](#admin-endpoints) (8 Endpoints)
- [Conference-Endpoints](#conference-endpoints) (5 Endpoints)
- [User-Endpoints](#user-endpoints) (6 Endpoints)
- [Presentation-Endpoints](#presentation-endpoints) (5 Endpoints)
- [Rating-Endpoints](#rating-endpoints) (5 Endpoints)

---

### 🔐 Authentifizierung & Sicherheit
**Für:** Backend-Entwickler, Security-Review  
**Lesung ca.:** 10-15 Minuten

- [JWT & Cookie-basierter Flow](#jwt--cookie-basierter-flow)
- [Sicherheits-Features](#sicherheits-features)
- [JWT-Payload Struktur](#jwt-payload)

---

### 🚀 Development
**Für:** Developer Environment Setup  
**Lesung ca.:** 20-30 Minuten

#### Setup
- [Systemanforderungen](#systemanforderungen)
- [Repository klonen bis Datenbank initialisieren](#entwicklungs-setup)

#### Development Workflow
- [Hot-Reload Setup](#hot-reload)
- [Prisma-Befehle](#prisma-befehle)
- [Frontend Hook-Regenerierung](#frontend-hook-regenerierung)

#### Testing & Quality
- [Testing](#testing)
- [Debugging](#debugging)

#### Deployment
- [Build für Production](#build-für-production)
- [Häufige Probleme & Lösungen](#häufige-probleme)
- [Windows-Spezifische Befehle](#windows-spezifische-befehle-powershell)
- [Deployment-Checkliste](#deployment-checkliste)

---

### ✨ Best Practices
**Für:** Alle Entwickler  
**Lesung ca.:** 10-15 Minuten

- [Backend Best Practices](#backend)
- [Frontend Best Practices](#frontend)
- [Datenbank Best Practices](#datenbank)

---

### 📚 Zusätzliche Ressourcen
**Für:** Weitere Information  

- [External Links & Dokumentationen](#zusätzliche-ressourcen)

---

## 🗂️ Wiki-Struktur (Empfohlene Aufteilung)

Für GitHub Wiki können diese Seiten erstellt werden:

```
📋 Home
├── 📖 Getting Started
│   ├── Projektüberblick
│   ├── Architektur
│   └── Entwicklungs-Setup
│
├── 🔧 Backend
│   ├── Backend Übersicht
│   ├── Module & Services
│   ├── Typensicherheit & Swagger
│   ├── Validierung & DTOs
│   ├── Error Handling
│   └── Prisma Guide
│
├── 🎨 Frontend
│   ├── Frontend Übersicht
│   ├── Routing & Navigation
│   ├── API Integration (Hooks)
│   ├── Components Guide
│   └── Responsive Design
│
├── 💾 Datenbank
│   ├── Schema Übersicht
│   ├── Models & Relationships
│   ├── Migrations
│   └── Query Optimization
│
├── 📡 API
│   ├── API Übersicht
│   ├── Admin-Endpoints
│   ├── Conference-Endpoints
│   ├── User-Endpoints
│   ├── Presentation-Endpoints
│   └── Rating-Endpoints
│
├── 🔐 Sicherheit
│   ├── Authentifizierung
│   ├── JWT & Cookies
│   └── Sicherheits-Features
│
├── 🚀 Deployment
│   ├── Docker & Docker-Compose
│   ├── Lokale Entwicklung
│   ├── Production Build
│   ├── Debugging & Troubleshooting
│   └── Windows Setup
│
└── ✨ Contributing
    └── Best Practices
```

---

---

## Projektüberblick

### Zweck
Confeed ist eine Web-Plattform, mit der Konferenzbesucher Präsentationen bewerten können. Das System aggregiert die Bewertungen und identifiziert die top-bewerteten Sprecher.

### 3-Schichten Architektur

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

**Kommunikationsfluss:**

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

### Hauptfunktionen
- 👥 Admin-Verwaltung (Authentifizierung, CRUD-Operationen)
- 📋 Konferenz-Verwaltung (Erstellen, Bearbeiten, Löschen)
- 🎤 Präsentationen mit mehreren Sprechern (n:m-Beziehung)
- ⭐ Benutzer-Bewertungen (Inhalt, Stil, Folien)
- 🔐 Cookie-basierte JWT-Authentifizierung

---

## Backend-Architektur

### Technologie-Stack
- **Framework:** NestJS
- **ORM:** Prisma
- **Datenbank:** PostgreSQL
- **Authentifizierung:** JWT + Cookie
- **Passwort-Hashing:** bcrypt
- **Validierung:** class-validator
- **API-Dokumentation:** Swagger/OpenAPI

### Modulstruktur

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

**Workflow:**
```
HTTP Request
    ↓
Global Validation Pipe (main.ts)
    ↓
DTO Validierung (@IsEmail, @IsString, etc.)
    ├─ class-validator decorators
    ├─ Transformation (enableImplicitConversion: true)
    ├─ Type Coercion (String → Number, etc.)
    │
    ▼
✓ Validierter & Transformierter Request
    ├─ Service erhält typsicheren Input
    ├─ Keine Runtime-Type-Fehler
    │
    ▼
Service Processing
```

**DTOs mit Validierungs-Decorators:**

```typescript
// create-admin.dto.ts
export class CreateAdminDto {
  @IsString()              // Type Guard
  @IsNotEmpty()            // Nicht null/undefined
  name: string;

  @IsEmail()               // RFC 5322 Email-Format
  email: string;

  @IsString()
  @MinLength(6)            // Passwort mind. 6 Zeichen
  password: string;
}
```

**PartialType für Updates:**

```typescript
// update-admin.dto.ts
export class UpdateAdminDto extends PartialType(CreateAdminDto) {}
// Ergebnis: Alle Felder optional für PATCH-Requests
```

**TypeScript Type Safety:**

```typescript
// Service - 100% typsicher
async create(createAdminDto: CreateAdminDto) {
  // createAdminDto hat garantiert: name (string), email (string), password (string)
  // TypeScript Compiler verhindert:
  // - createAdminDto.invalidField
  // - createAdminDto.email.toLowerCase() wenn email nicht existiert
  // - Ungültige Property-Zugriffe
}
```

#### Error Handling

```typescript
if (!admin) {
  throw new NotFoundException(`Admin with ID ${id} not found`);
  // HTTP 404 + JSON: { "message": "Admin with ID 1 not found", "error": "Not Found" }
}
```

**NestJS Exception Hierarchy:**
- `BadRequestException` → 400
- `UnauthorizedException` → 401
- `ForbiddenException` → 403
- `NotFoundException` → 404
- `InternalServerErrorException` → 500

#### Password Hashing

```typescript
import * as bcrypt from 'bcrypt';

const hashed = await bcrypt.hash(password, 10);  // Cost factor: 10
// Speichere `hashed` in der Datenbank, NIE das Passwort selbst

// Beim Login:
const match = await bcrypt.compare(inputPassword, hashedPasswordFromDB);
// Vergleiche sicher ohne das Passwort auszugeben
```

---

## Typensicherheit & Swagger/OpenAPI

### Warum Typensicherheit wichtig ist

**Problem ohne Typensicherheit:**
```javascript
// ❌ JavaScript - zur Laufzeit Fehler
const admin = getAdmin();
admin.email.toLowerCase();  // Error wenn email undefined!
admin.invalidField;         // undefined - Code bricht später zusammen
```

**Lösung mit TypeScript + Decorators:**
```typescript
// ✓ TypeScript - Compiler-Fehler vor Laufzeit
class Admin {
  id: number;
  email: string;
}

const admin: Admin = getAdmin();
admin.email.toLowerCase();   // ✓ Kompiliert
admin.invalidField;          // ✗ Compiler-Fehler - Feld existiert nicht!
```

### Swagger/OpenAPI Decorators

Swagger Decorators dokumentieren die API automatisch und ermöglichen Typensicherheit:

```typescript
import { ApiOperation, ApiResponse, ApiParam, ApiBody, ApiTags } from '@nestjs/swagger';

@ApiTags('admin')  // Gruppierung in Swagger UI
@Controller('admin')
export class AdminController {
  
  @Post()
  @ApiOperation({ summary: 'Admin registrieren' })
  @ApiBody({ type: CreateAdminDto })
  @ApiResponse({ 
    status: 201, 
    description: 'Admin erfolgreich erstellt',
    type: Admin 
  })
  @ApiResponse({ 
    status: 400, 
    description: 'Ungültige Input-Daten' 
  })
  async create(@Body() createAdminDto: CreateAdminDto): Promise<Admin> {
    return await this.authService.register(createAdminDto);
  }

  @Get(':id')
  @ApiOperation({ summary: 'Admin abrufen' })
  @ApiParam({ 
    name: 'id', 
    type: 'number',
    description: 'Admin ID'
  })
  @ApiResponse({ 
    status: 200,
    type: Admin 
  })
  @ApiResponse({ 
    status: 404,
    description: 'Admin nicht gefunden'
  })
  async findOne(@Param('id', ParseIntPipe) id: number): Promise<Admin> {
    return await this.adminService.findOne(id);
  }
}
```

**Swagger Decorator-Effekte:**

| Decorator | Funktion | Swagger UI Effect |
|-----------|----------|------------------|
| `@ApiTags('admin')` | Gruppierung | Endpoint-Kategorisierung |
| `@ApiOperation({summary})` | Beschreibung | Endpoint-Titel |
| `@ApiBody({type})` | Request-Schema | Request-Body-Beispiel |
| `@ApiResponse({status, type})` | Response-Schema | Response-Dokumentation |
| `@ApiParam({name, type})` | Path-Parameter | Parameter-Dokumentation |

**Swagger UI bei `http://localhost:3000/api`:**
```
Alle Endpoints sind sichtbar mit:
✓ Eingabefelder für Request-Body
✓ Vorgegebene Request-Schemas (aus DTO)
✓ Erwartete Response-Schemas
✓ Try-it-out Button zum Live-Testen
```

### DTO Pattern (Data Transfer Object)

**Warum DTOs?**

```typescript
// ❌ Ohne DTO - Keine Kontrolle über Input
async create(@Body() data: any) {
  // data könnte alles sein
  // Keine Validierung
  // Keine Type-Sicherheit
}

// ✓ Mit DTO - Vollständige Kontrolle
async create(@Body() createAdminDto: CreateAdminDto) {
  // createAdminDto hat garantiert die richtigen Felder
  // Validierung automatisch
  // Type-Sicherheit garantiert
}
```

**DTO-Hierarchie:**

```typescript
// Base DTO - Für Create-Operationen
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

// Update DTO - Erbt von Create, macht alle Felder optional
export class UpdateAdminDto extends PartialType(CreateAdminDto) {}

// Login DTO - Spezialisierte DTO nur für Login
export class LoginAdminDto {
  @IsEmail()
  email: string;

  @IsString()
  password: string;
}

// Response DTO - Was der Client zurückbekommt (ohne sensitive Daten)
export class AdminResponseDto {
  id: number;
  name: string;
  email: string;
  // ❌ password ist NICHT hier - wird nicht gesendet!
}
```

**DTO mit komplexen Validierungen:**

```typescript
import { IsOptional, IsArray, IsNumber, Min, Max } from 'class-validator';
import { Type } from 'class-transformer';

export class CreatePresentationDto {
  @IsString()
  @IsNotEmpty()
  title: string;

  @IsNumber()
  @Min(1)                    // Agenda Position >= 1
  agendaPosition: number;

  @IsNotEmpty()
  @IsNumber()
  conferenceId: number;

  @IsArray()
  @IsOptional()              // Optional
  @IsNumber({}, { each: true })  // Jedes Element muss Number sein
  presenterIds?: number[];

  @IsOptional()
  @IsEnum(PresentationStatus)  // Nur bestimmte Werte erlaubt
  status?: PresentationStatus;

  @IsOptional()
  @Type(() => Date)          // String → Date transformieren
  startTime?: Date;

  @IsOptional()
  @Min(0)
  @Max(100)
  completionPercentage?: number;
}
```

### Entity Classes

Entities sind typsichere Repräsentationen der Datenbank-Modelle:

```typescript
// admin.entity.ts - Implements Prisma Model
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

**Entity-Verwendung:**

```typescript
@Get(':id')
async findOne(@Param('id', ParseIntPipe) id: number): Promise<Admin> {
  const admin = await this.adminService.findOne(id);
  return new Admin(admin);  // Transformiert zu Entity
}
```

**Prisma ↔️ Entity ↔️ Response Flow:**

```
PostgreSQL Database
    ↓
Prisma Client (Type-safe)
    ↓
Raw Object { id: 1, name: "Max", email: "...", password: "..." }
    ↓
Entity Class (new Admin({...}))
    ├─ Validierung
    ├─ Type-Sicherheit
    ├─ Constructor-Logik
    │
    ▼
Serialized Response (JSON)
```

### Type-Safe Query Building mit Prisma

```typescript
// ✓ Type-safe - Compiler kennt alle verfügbaren Felder
async findAll() {
  return await this.prisma.admin.findMany({
    select: {
      id: true,           // ✓ Feld existiert
      name: true,         // ✓ Feld existiert
      email: true,        // ✓ Feld existiert
      // password: true,  // ✗ Würde auf Compiler-Fehler hinweisen wenn gewünscht
    },
  });
}

// ❌ Nicht type-safe
const query = `SELECT * FROM admin WHERE email = '${email}'`;
// SQL-Injection Anfälligkeit!
```

**Best Practice: Immer `select` verwenden:**

```typescript
// ❌ Schlecht - Passwort wird exponiert
const admin = await this.prisma.admin.findUnique({ where: { id } });
// { id: 1, name: "Max", email: "...", password: "hashedPassword" }

// ✓ Gut - Passwort ausgeschlossen
const admin = await this.prisma.admin.findUnique({ 
  where: { id },
  select: { id: true, name: true, email: true }
  // password: false ist implizit
});
// { id: 1, name: "Max", email: "..." }
```

---

## Module & Dependency Injection

### Module Pattern (NestJS)

**Modul-Struktur:**

```typescript
@Module({
  imports: [PrismaModule],           // Abhängigkeiten
  controllers: [AdminController],    // HTTP-Handler
  providers: [AdminService, AuthService],  // Business-Logik + Services
  exports: [AdminService],           // Für andere Module zugänglich
})
export class AdminModule {}
```

**Modul-Abhängigkeiten (in `app.module.ts`):**

```typescript
@Module({
  imports: [
    ConfigModule.forRoot({ isGlobal: true }),  // .env Variablen
    AdminModule,      // Admin CRUD
    UserModule,       // Benutzer
    ConferenceModule, // Konferenzen
    PresentationModule, // Präsentationen
    RatingModule,     // Bewertungen
    AuthModule,       // Authentifizierung
  ],
  controllers: [AppController],
  providers: [AppService],
})
export class AppModule {}
```

**Dependency Injection Flow:**

```
AdminModule
    ├─ imports: [PrismaModule]
    │   └─ PrismaService wird verfügbar
    │
    ├─ providers: [AdminService, AuthService]
    │   ├─ AdminService
    │   │   └─ constructor(private prisma: PrismaService) {}
    │   │       └─ NestJS injiziert PrismaService automatisch
    │   │
    │   └─ AuthService
    │       └─ constructor(private adminService: AdminService) {}
    │           └─ NestJS injiziert AdminService automatisch
    │
    ├─ controllers: [AdminController]
    │   └─ constructor(
    │       private adminService: AdminService,
    │       private authService: AuthService
    │     ) {}
    │       └─ NestJS injiziert beide Services automatisch
    │
    └─ exports: [AdminService]
        └─ Andere Module können AdminService importieren
```

---

## Validierungs-Pipeline

### Complete Validation Chain

```
1. HTTP Request ankommt
    ↓
2. Global ValidationPipe (main.ts)
   └─ Konfiguriert mit:
      ├─ whitelist: true        // Unbekannte Properties entfernen
      ├─ transform: true        // DTOs in Instanzen transformieren
      ├─ enableImplicitConversion: true  // "1" → 1, "true" → true
   │
   ▼
3. DTO-Dekoration wird gelesen
   ├─ @IsEmail() - RFC 5322 Validator
   ├─ @IsString() - Type Guard
   ├─ @IsNotEmpty() - Null/Undefined Check
   ├─ @MinLength(6) - String Länge
   ├─ @IsNumber() - Numerisch
   ├─ @IsArray() - Array Check
   ├─ @IsEnum() - Enum Validierung
   └─ @Type(() => Date) - Type Transformation
   │
   ▼
4. Validierung durchgeführt
   ├─ ✓ Alle Validatoren bestanden
   │   └─ Request geht weiter zu Controller/Service
   │
   └─ ✗ Validierung fehlgeschlagen
       └─ HTTP 400 Bad Request
          {
            "error": "Bad Request",
            "message": [
              "email must be an email",
              "password must be longer than or equal to 6 characters"
            ],
            "statusCode": 400
          }
   │
   ▼
5. Controller erhält typsicheren Input
   └─ createAdminDto: CreateAdminDto garantiert:
      ├─ name: string (nicht null, nicht undefined)
      ├─ email: valid email format
      └─ password: mindestens 6 Zeichen

6. Service-Verarbeitung
   └─ Kann sicher annehmen:
      ├─ Alle Felder haben korrekte Types
      ├─ Alle Felder wurden validiert
      └─ Keine Runtime-Type-Fehler möglich
```

### Class-Validator Decorators (Übersicht)

```typescript
// String Validierung
@IsString()              // Muss String sein
@IsNotEmpty()            // Nicht null/undefined/""
@MinLength(6)            // Mindestens N Zeichen
@MaxLength(50)           // Maximum N Zeichen
@Matches(/^[a-z]+$/)     // Regex Match
@IsEmail()               // Gültiges Email-Format

// Number Validierung
@IsNumber()              // Muss Number sein
@Min(1)                  // Minimum Wert
@Max(100)                // Maximum Wert
@IsPositive()            // > 0
@IsInt()                 // Integer (keine Dezimalzahlen)

// Type Validierung
@IsBoolean()             // true/false
@IsDate()                // Date-Objekt
@IsEnum(MyEnum)          // Nur bestimmte Werte
@IsArray()               // Array
@IsObject()              // Object

// Bedingte Validierung
@IsOptional()            // Kann fehlen, aber wenn vorhanden validieren
@IsNotEmpty()            // Muss vorhanden sein
@ValidateIf(o => o.field === 'value')  // Bedingte Validierung

// Nested Validierung
@ValidateNested()        // Nested Object validieren
@Type(() => SubDto)      // Transformation für nested DTO
```

---

## Error Handling & Exception Handling

### Exception Hierarchy

```typescript
// ✓ NestJS Built-in Exceptions
throw new BadRequestException('Invalid input');        // 400
throw new UnauthorizedException('Invalid password');  // 401
throw new ForbiddenException('Access denied');        // 403
throw new NotFoundException('Resource not found');    // 404
throw new ConflictException('Resource already exists'); // 409
throw new InternalServerErrorException('Database error'); // 500

// HTTP Response Format:
{
  "statusCode": 404,
  "message": "Resource not found",
  "error": "Not Found"
}
```

### Error Handling Pattern

```typescript
@Get(':id')
async findOne(@Param('id', ParseIntPipe) id: number): Promise<Admin> {
  const admin = await this.adminService.findOne(id);
  
  if (!admin) {
    // ✗ Falsch - nur string werfen
    throw 'Admin not found';
    
    // ✓ Richtig - NestJS Exception
    throw new NotFoundException(`Admin with ID ${id} not found`);
  }
  
  return new Admin(admin);
}

// Response bei Error:
// HTTP 404
// {
//   "statusCode": 404,
//   "message": "Admin with ID 999 not found",
//   "error": "Not Found"
// }
```

---

## Prisma Best Practices

### Schema Versioning & Migrations

```bash
# Neue Migration erstellen
docker exec -it nest-backend npx prisma migrate dev --name add_presentation_table

# Das erstellt:
# 1. SQL Migration File in migrations/
# 2. Aktualisiert schema.prisma
# 3. Regeneriert Prisma Client
```

### Query Optimization

```typescript
// ❌ N+1 Problem - Ineffizient
const users = await this.prisma.user.findMany();
for (const user of users) {
  user.presentations = await this.prisma.presentation.findMany({
    where: { presenters: { some: { id: user.id } } }
  });
}
// 1 + N Queries!

// ✓ Korrekt - Mit include/select
const users = await this.prisma.user.findMany({
  include: {
    presentations: {
      select: {
        id: true,
        title: true,
        agendaPosition: true
      }
    }
  }
});
// Nur 1 Query (mit JOIN)
```

### Cascade Delete Safety

```prisma
// ✗ Gefährlich - Admins können nicht gelöscht werden wenn Tests existieren
model AdminPasswordTest {
  id Int @id @default(autoincrement())
  admin Admin @relation(fields: [adminId], references: [id])
}

// ✓ Sicher - Tests werden automatisch gelöscht
model AdminPasswordTest {
  id Int @id @default(autoincrement())
  admin Admin @relation(fields: [adminId], references: [id], onDelete: Cascade)
}
```

---

## Frontend-Architektur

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

---

## Datenbank-Schema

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

## API-Dokumentation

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

## Authentifizierung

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

## Setup & Entwicklung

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

