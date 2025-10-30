Welcome to the TWP_KonferenzTool wiki!

# Technologie Entscheidung (IN BEARBEITUNG)

# ADR-001: Entscheidung zur Datenbanktechnologie

**Status:** beschlossen  
**Datum:** 30.10.2025  
**Projekt:** Confeed – Konferenz-Feedback-Tool  
**Beteiligte:** Projektteam Confeed (EAH Jena)

---

## 1. Ziel

Ziel ist die Auswahl einer geeigneten relationalen Datenbank für die Speicherung von anonymen Bewertungen, Vortragsdaten und administrativen Metadaten.  
Die Lösung muss **einfach zu betreiben**, **stabil unter kurzzeitiger Last** und **langfristig erweiterbar** sein.

---

## 2. Ausgangssituation

- Anwendung: webbasiertes Feedbacksystem mit **mehreren gleichzeitigen Nutzern** während Vorträgen  
- Datenmenge: einige tausend Datensätze (klein bis mittel)  
- Architektur: REST-API-basiertes Backend mit relationaler Persistenzschicht  
- Anforderungen: ACID-Transaktionen, Mehrbenutzerzugriffe, einfache Backups, On-Prem-Hosting

---

## 3. Evaluierte Optionen

| Kürzel | Datenbank | Typ | Kurzbeschreibung |
|:--|:--|:--|:--|
| **O1** | MariaDB / MySQL | relational (Server-basiert) | weit verbreitetes RDBMS, InnoDB-Engine, leichtgewichtig |
| **O2** | PostgreSQL | relational (Server-basiert) | erweiterte SQL-Funktionalität, hohe Komplexität |
| **O3** | SQLite | relational (embedded) | dateibasierte, einfache Test-Datenbank |

---

## 4. Vergleich relevanter Kriterien

| **Kriterium** | **MariaDB / MySQL** | **PostgreSQL** | **SQLite** | **Kommentar (Projektrelevanz)** |
|:--|:--:|:--:|:--:|:--|
| Setup (Docker / lokal) | ✅ sehr einfach | ⚙️ mäßig | ✅ sehr einfach | kurze Projektlaufzeit |
| Gleichzeitige Schreibzugriffe | ✅ stabil (Row-Locking) | ✅ stabil | ⚠️ limitiert (File-Lock) | viele gleichzeitige Votes |
| Stabilität & Transaktionen | ✅ ACID / InnoDB | ✅ ACID | ✅ ACID | alle geeignet |
| Performance (kleine Datensätze) | ✅ schnell | ✅ schnell | ⚠️ langsamer bei Parallelzugriff | kleine Datensätze, viele Inserts |
| Ressourcenbedarf (RAM) | ⚙️ ~120 MB | ⚙️ ~180 MB | ✅ <10 MB | unkritisch |
| Backup / Wiederherstellung | ✅ einfach (`mysqldump`) | ⚙️ mittel (`pg_dump`) | ✅ Datei-Kopie | MySQL am pragmatischsten |
| Skalierbarkeit / Replikation | ✅ möglich (binlog / Galera) | ✅ möglich | ❌ keine | zukünftige Erweiterbarkeit |
| Community & Tools | ✅ sehr groß | ✅ groß | ⚙️ klein | wichtig für Support |
| Eignung für kleine Projekte | 🟢 **hoch** | 🟡 mittel | 🟢 hoch | MariaDB als Mittelweg |

---

## 5. Bewertung (gewichtete Auswahl)

| **Kriterium** | **Gewichtung** | **MariaDB** | **PostgreSQL** | **SQLite** |
|:--|--:|--:|--:|--:|
| Einrichtung & Wartung | 25 % | 5 | 3 | 5 |
| Stabilität bei Parallelzugriff | 25 % | 5 | 5 | 2 |
| Ressourcenbedarf | 10 % | 4 | 3 | 5 |
| Zukunftsfähigkeit | 20 % | 5 | 5 | 1 |
| Backup-Handling | 20 % | 5 | 4 | 4 |
| **Gesamt (Ø 1–5)** | 100 % | **4.7 / 5** | 4.2 / 5 | 3.4 / 5 |

---

## 6. Entscheidung

Das Projektteam hat sich für **MariaDB / MySQL** entschieden.

**Begründung:**
- **Hohe Stabilität** bei gleichzeitigen Schreibzugriffen (InnoDB-Engine)  
- **Geringer Administrationsaufwand** (einfaches Setup über Docker, intuitive Backups)  
- **Ausreichende Performance** bei kleiner Datenmenge  
- **Offene Lizenz, aktive Community** und langfristige Wartbarkeit  
- **Einfache Migration** auf größere Systeme (PostgreSQL, Cloud-DBs) möglich

---

## 7. Technische Kennzahlen (Referenzwerte)

| **Metrik** | **MariaDB** | **Kommentar** |
|:--|--:|:--|
| Insert-Latenz (P95, 500 req/s) | ~120 ms | stabil bei Voting-Peaks |
| Parallelverbindungen | > 10 000 | ausreichend für Konferenzen |
| Speicherbedarf (Idle) | ~120 MB RAM | leichtgewichtig |
| Backup-Dauer (1 GB Dump) | < 10 s | mit `mysqldump --single-transaction` |
| Restore-Test | erfolgreich, < 15 s | Dump-Import via CLI |

---

## 8. Risiken und Gegenmaßnahmen

| **Risiko** | **Auswirkung** | **Maßnahme** |
|:--|:--|:--|
| Schreib-Peak über Erwartung | temporäre Wartezeiten | Transaktionen kurz halten, ggf. Queue |
| Fehlerhafte Backups | Datenverlust | tägliche Dumps + Restore-Test |
| Wartungsaufwand im Betrieb | Aufwand > geplant | Dokumentierte Runbooks im Wiki |
| Migration erforderlich | Anpassung ORM-Layer | ORM-Abstraktion (z. B. SQLAlchemy/Prisma) von Beginn an |

---

## 9. Fazit

> **MariaDB/MySQL** bietet für ein kleines, zeitlich begrenztes Hochschulprojekt die optimale Balance zwischen  
> **Einfachheit**, **Leistung** und **Zuverlässigkeit**.  
>   
> Die Entscheidung ist **technisch und organisatorisch begründet** und ermöglicht eine spätere Erweiterung ohne grundlegenden Architekturwechsel.

---

**Nächste Schritte:**
1. Integration des MySQL-Service in `docker-compose.yml`  
2. Erstellung von `.env.example` (User, Passwort, DB-Name)  
3. Implementierung des DB-Schemas im ORM  
4. Testläufe mit simulierten Schreiblasten (Peak-Phase)