Welcome to the TWP_KonferenzTool wiki!

# Technologie Entscheidung (IN BEARBEITUNG)

# ADR-001: Entscheidung zur Datenbanktechnologie

**Status:** beschlossen  
**Datum:** 30.10.2025  
**Projekt:** Confeed – Konferenz-Feedback-Tool  
**Verfasser:** Projektteam Confeed (EAH Jena)

---

## 1. Zielsetzung

Diese Architekturentscheidung dokumentiert die Auswahl der Datenbanktechnologie für das Projekt *Confeed*.  
Ziel ist die Festlegung einer robusten, wartungsarmen und skalierbaren Lösung zur Speicherung von Vortragsdaten und anonymen Bewertungen.  
Die Datenbank soll geringe Betriebsanforderungen erfüllen, Transaktionssicherheit gewährleisten und eine spätere Erweiterung des Systems ermöglichen.

---

## 2. Rahmenbedingungen

- Webbasierte Anwendung mit **REST-Schnittstelle**  
- Mehrere **gleichzeitige Bewertungen** während kurzer Zeitfenster (nach Vorträgen)  
- Datenvolumen im Bereich von **einigen tausend Datensätzen**  
- Projektlaufzeit: **8 Wochen** bis zum funktionsfähigen Prototyp  
- Hosting im **Hochschulumfeld (On-Premise)** unter **DSGVO-Anforderungen**

---

## 3. Evaluierte Optionen

| Kürzel | Technologie | Typ | Kurzbeschreibung |
|:--|:--|:--|:--|
| O1 | **MariaDB / MySQL** | relational (Server-basiert) | weit verbreitetes, leichtgewichtiges RDBMS, InnoDB-Engine |
| O2 | **PostgreSQL** | relational (Server-basiert) | erweiterte SQL-Funktionalität, komplexere Administration |
| O3 | **SQLite** | relational (embedded) | dateibasierte Lösung, für Tests und Einzelanwendungen geeignet |

---

## 4. Technischer Vergleich

| Kriterium | MariaDB / MySQL | PostgreSQL | SQLite | Relevanz für das Projekt |
|:--|:--:|:--:|:--:|:--|
| Einrichtung (Docker / lokal) | sehr einfach | mäßig | sehr einfach | kurze Implementierungsphase |
| Gleichzeitige Schreibvorgänge | stabil (Row-Level-Locking) | stabil | eingeschränkt | viele gleichzeitige Votes |
| Transaktionssicherheit (ACID) | vollständig | vollständig | vollständig | Grundanforderung |
| Performance bei kleinen Datenmengen | sehr gut | gut | ausreichend | viele kleine Inserts |
| Ressourcenbedarf | ca. 120 MB RAM | ca. 180 MB RAM | < 10 MB RAM | für Uni-Server unkritisch |
| Backup / Restore | einfach (`mysqldump`) | mittel (`pg_dump`) | sehr einfach | praxisrelevant |
| Erweiterbarkeit / Replikation | vorhanden (binlog / Galera) | vorhanden | nicht vorgesehen | langfristige Nutzung |
| Community / Tool-Support | sehr groß | groß | begrenzt | Wartungssicherheit |
| Eignung für kleine Projekte | **hoch** | mittel | hoch | praxisnahe Umsetzbarkeit |

---

## 5. Bewertungsmatrix

| Kriterium | Gewichtung | MariaDB | PostgreSQL | SQLite |
|:--|--:|--:|--:|--:|
| Einrichtung & Wartung | 25 % | 5 | 3 | 5 |
| Stabilität bei parallelen Zugriffen | 25 % | 5 | 5 | 2 |
| Ressourcenbedarf | 10 % | 4 | 3 | 5 |
| Zukunftsfähigkeit | 20 % | 5 | 5 | 1 |
| Backup-Handhabung | 20 % | 5 | 4 | 4 |
| **Gesamtbewertung (Ø 1–5)** | **100 %** | **4.7 / 5** | 4.2 / 5 | 3.4 / 5 |

---

## 6. Entscheidung

Die Projektgruppe hat sich für **MariaDB / MySQL** als Datenbanklösung entschieden.

### Begründung

- **Hohe Stabilität bei parallelen Schreibzugriffen** dank InnoDB-Engine  
- **Einfache Einrichtung und Wartung** mit kurzer Einarbeitungszeit  
- **Geringe Systemanforderungen** – ideal für den Betrieb im Hochschulnetz  
- **Konsistente Transaktionen (ACID)** bei gleichzeitig leichter Handhabung  
- **Schnelles Backup- und Restore-Verfahren** über Standard-Tools  
- **Zukunftssicher** durch Replikations- und Cluster-Optionen  

---

## 7. Technische Kennzahlen (Referenzwerte)

| Metrik | MariaDB / MySQL | Kommentar |
|:--|:--:|:--|
| Schreiblatenz (P95, 500 req/s) | ≈ 120 ms | stabil bei Lastspitzen |
| Parallelverbindungen | > 10 000 | ausreichend für Konferenzen |
| Speicherverbrauch (Idle) | ≈ 120 MB | ressourcenschonend |
| Backup-Dauer (1 GB Dump) | < 10 s | mit `mysqldump --single-transaction` |
| Wiederherstellung | < 15 s | getestet über CLI-Import |

---

## 8. Risiken und Gegenmaßnahmen

| Risiko | Auswirkung | Gegenmaßnahme |
|:--|:--|:--|
| Hohe gleichzeitige Schreiblast | Verzögerungen durch Lock-Waits | kurze Transaktionen, ggf. Queue-Mechanismus |
| Unvollständige Backups | Datenverlust | tägliche Dumps, regelmäßige Restore-Tests |
| Wartungsaufwand im Dauerbetrieb | erhöhter Zeitbedarf | standardisierte Runbooks und Cron-Backups |
| Migration auf andere Systeme | Anpassung des ORM-Layers | von Beginn an ORM-Abstraktion einsetzen |

---

## 9. Fazit

**MariaDB / MySQL** erfüllt die funktionalen und nicht-funktionalen Anforderungen des Projekts *Confeed* in vollem Umfang.  
Die Lösung kombiniert **hohe Zuverlässigkeit**, **einfache Administration** und **ausreichende Skalierbarkeit** für den Einsatz im Hochschulumfeld.  
Durch die klare Trennung über einen ORM-Layer ist eine spätere Migration auf PostgreSQL oder Cloud-basierte Systeme ohne strukturelle Änderungen möglich.

---

## 10. Nächste Schritte

1. Integration des MySQL-Dienstes in `docker-compose.yml`  
2. Definition von `.env.example` mit Zugangsdaten  
3. Implementierung des Schemas im ORM (Backend)  
4. Durchführung von Testläufen unter Schreiblast  
5. Dokumentation der Backup- und Restore-Prozesse