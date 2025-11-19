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

