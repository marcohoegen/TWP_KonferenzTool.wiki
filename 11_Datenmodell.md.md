## 2.2 Datenmodell

Das Datenmodell wurde zunächst als ER-Diagramm entworfen und anschließend in ein Prisma-Schema übertragen.

### **Haupttabellen**
- **Conference** – Informationen zu einzelnen Konferenzen  
- **Presentation** – Zuordnung von Vorträgen zu Konferenzen  
- **User** – Generierte Zugangscodes für anonyme Teilnehmer  
- **Rating** – Einzelne Bewertungen (Design, Inhalt, Präsentation)

### **Beziehungen**
- Eine Konferenz hat mehrere Präsentationen  
- Ein Nutzer ist einer Präsentation zugeordnet  
- Eine Bewertung gehört zu einem Nutzer  
- Bewertungen sind anonym, da keine personenbezogenen Daten gespeichert werden

### **Technische Umsetzung**
- Datenbank: PostgreSQL  
- ORM: Prisma  
- Änderungen dokumentiert durch Migrationen (`/prisma/migrations`)  
- Automatische Generierung der Tabellen beim Start des Backends

### **Architekturübersicht (Diagramm)**
<img width="761" height="1140" alt="Screenshot 2025-11-19 at 14 38 12" src="https://github.com/user-attachments/assets/0f2283a9-10bd-4c7a-b331-d4f9f169bc46" />


