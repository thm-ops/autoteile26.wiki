# Datenbank Requirements (ADR)

## Use Case

Auswahl einer geeigneten Datenbank für den Onlineshop **AutoTeile26** sowie Dokumentation der Entscheidungsgrundlage.

---

## Status

**Vorgeschlagen**

---

## Assigned

- volknichtx (Maurice Volkening)
- andre-ehret

---

# Kontext

Das Projekt **AutoTeile26** ist ein webbasierter Onlineshop für Autoteile.  
Kundinnen und Kunden sollen verschiedene Autoteile durchsuchen, in einen Warenkorb legen und anschließend über eine Online-Payment-Lösung (PayPal) bezahlen können.

Für das System wird eine persistente Datenhaltung benötigt, insbesondere für:

- Benutzerkonten
- Warenkörbe
- Produktdaten
- Bestellungen
- Zahlungsinformationen
- Bestellstatus

Da Zahlungsprozesse verarbeitet werden, ist eine **transaktionssichere und konsistente Speicherung** der Daten essenziell. Fehlerhafte oder inkonsistente Datenstände (z. B. doppelte Bestellungen oder verlorene Zahlungsinformationen) müssen vermieden werden.

Zusätzlich soll die Datenbank:

- mehrere gleichzeitige Benutzer unterstützen,
- gut dokumentiert sein,
- einfach in den bestehenden Tech-Stack integrierbar sein,
- sowie für zukünftige Erweiterungen skalierbar bleiben.

---

# Betrachtete Optionen

Folgende Datenbanksysteme wurden betrachtet:

- PostgreSQL
- MySQL/MariaDB
- SQLite
- MongoDB

---

# Entscheidungsgrundlage

Die Auswahl erfolgte anhand einer gewichteten Entscheidungsmatrix.  
Besonderer Fokus lag auf:

- ACID- und Transaktionssicherheit,
- Mehrbenutzerfähigkeit,
- Stabilität im Payment-Kontext,
- Wartbarkeit und Dokumentation.

Bewertungsskala:

- **1 = schlecht**
- **5 = sehr gut**

Gewichteter Wert = Punkte × Gewichtung.

---

# Entscheidungsmatrix

| Kriterium | Gewicht | PostgreSQL | MySQL/MariaDB | SQLite | MongoDB |
|---|---|---|---|---|---|
| ACID-/Transaktionssicherheit (Payment) | 30 % | 5 | 4 | 3 | 2 |
| Kosten / Lizenz (Open Source) | 15 % | 5 | 5 | 5 | 4 |
| Eignung für Mehrbenutzerbetrieb | 20 % | 5 | 5 | 2 | 4 |
| Lernkurve / Einarbeitung im Team | 15 % | 2 | 4 | 5 | 3 |
| Verbreitung & Dokumentation | 10 % | 5 | 5 | 4 | 5 |
| Integration mit Web-/Backend-Technologien | 10 % | 5 | 4 | 4 | 3 |
| Gewichtete Gesamtpunktzahl | 100 % | 4,55 | 4,45 | 3,60 | 3,25 |
<img width="678" height="451" alt="datenbank_entscheidung_plot" src="https://github.com/user-attachments/assets/4c11d681-875a-41d6-b0ec-ac2d98141d6b" />

---

# Begründung der Bewertungen

## PostgreSQL

PostgreSQL bietet sehr starke ACID-Garantien und eine hohe Stabilität bei Transaktionen.  
Gerade im Bereich von Zahlungsprozessen ist dies ein wichtiger Faktor, da Daten jederzeit konsistent bleiben müssen.

Zusätzlich bietet PostgreSQL:

- starke Constraint-Mechanismen,
- gute Unterstützung relationaler Daten,
- hohe Stabilität im Mehrbenutzerbetrieb,
- sowie sehr gute Dokumentation und Community-Unterstützung.

Da ein Onlineshop stark relationale Daten verwendet (Benutzer, Produkte, Warenkörbe, Bestellungen, Zahlungen), eignet sich PostgreSQL besonders gut.

---

## MySQL/MariaDB

MySQL/MariaDB ist ebenfalls weit verbreitet und gut dokumentiert.  
Mit der InnoDB-Engine werden ACID-Transaktionen unterstützt.

Im Vergleich zu PostgreSQL bietet das System jedoch etwas weniger strikte Standardmechanismen und geringere Flexibilität bei komplexeren relationalen Anforderungen.

Für klassische Webanwendungen ist MySQL/MariaDB dennoch eine solide Lösung.

---

## SQLite

SQLite ist sehr einfach einzurichten und benötigt keinen separaten Datenbankserver.

Für kleinere Anwendungen oder lokale Entwicklungsumgebungen ist SQLite gut geeignet.  
Da SQLite dateibasiert arbeitet, bestehen jedoch Einschränkungen bei gleichzeitigem Mehrbenutzerzugriff und Skalierbarkeit.

Für einen produktiven Onlineshop mit mehreren parallelen Zugriffen ist SQLite daher nur bedingt geeignet.

---

## MongoDB

MongoDB ist eine dokumentenorientierte NoSQL-Datenbank.

Sie bietet hohe Flexibilität bei unstrukturierten Daten, eignet sich jedoch weniger für stark relationale Datenmodelle mit komplexen Transaktionen.

Da Zahlungs- und Bestellprozesse konsistente relationale Datenstrukturen benötigen, wurde MongoDB als weniger geeignet bewertet.

---

# Konsequenzen

## Positiv

- Hohe Transaktionssicherheit für Zahlungsprozesse
- Sehr gute Konsistenz der Daten
- Gute Skalierbarkeit
- Open-Source-Lösung ohne Lizenzkosten
- Sehr gute Dokumentation und Community-Unterstützung
- Gute Integration in moderne Webanwendungen

## Negativ / Zu beachten

- Höhere Einarbeitung im Vergleich zu SQLite
- Einrichtung und Administration etwas komplexer
- Teammitglieder benötigen Grundkenntnisse in PostgreSQL und relationalem Datenbankdesign

---

# Entscheidung

Für das Projekt **AutoTeile26** wird **PostgreSQL** als Datenbanksystem gewählt.

PostgreSQL erfüllt die Anforderungen des Projekts am besten, insbesondere im Bereich:

- Transaktionssicherheit,
- konsistente Zahlungsabwicklung,
- Mehrbenutzerbetrieb,
- sowie relationale Datenmodellierung.

Da im Projekt Zahlungsprozesse über PayPal verarbeitet werden und Bestellungen zuverlässig gespeichert werden müssen, ist eine stabile ACID-konforme Datenbank notwendig.

PostgreSQL bietet hierfür die beste Gesamtlösung und wird daher als bevorzugte Datenbank vorgeschlagen.