# Qualität
## Liste für Review's
- Code tut was er tuen soll?
- Input-Validierung & Error Handling
- Code verständlichkeit
  - Sinnvolle Variablen-, Funktionen- und Klassennamen
  - Ist der Code gut kommentiert (wo nötig) und selbst erklärend?
- Keine sensiblen Daten (Passwörter, API Keys) im Code
- Werden Berechtigungen und Zugriffskontrollen korrekt geprüft?
- Werden sensible Daten (z. B. Passwörter, Tokens) sicher gespeichert und übertragen?

# BaFIn

# PSD2
1. Starke Kundenauthentifizierung: Verbindliche Einführung der Zwei-Faktor-Authentifizierung für den Kontozugriff und elektronische Zahlungen.
2. Access to Account (XS2A): Verpflichtung der Banken, Schnittstellen (APIs) für Drittanbieter bereitzustellen, damit diese mit Kundenzustimmung auf Kontodaten zugreifen können.
3. Für Drittanbieter: Registrierung und Lizenzierung bei nationalen Aufsichtsbehörden wie der BaFin.

# PCI-DSS
PCI-DSS umfasst 12 Hauptanforderungen in 6 Kategorien:

**Aufbau und Wartung eines sicheren Netzwerks:**
1. Installation und Wartung von Firewalls zum Schutz der Karteninhaberdaten
2. Keine Verwendung von Herstellerstandards für Passwörter und Sicherheitsparameter


**Schutz der Karteninhaberdaten:**

3. Schutz gespeicherter Karteninhaberdaten
4. Verschlüsselung bei Übertragung über öffentliche Netzwerke


**Wartung eines Schwachstellen-Management-Programms:**

5. Schutz aller Systeme vor Malware und regelmäßige Updates
6. Entwicklung und Wartung sicherer Systeme und Anwendungen


**Implementierung starker Zugriffskontrollmaßnahmen:**

7. Beschränkung des Zugriffs auf Karteninhaberdaten nach "Need-to-Know"
8. Identifizierung und Authentifizierung des Zugriffs auf Systemkomponenten
9. Beschränkung des physischen Zugriffs auf Karteninhaberdaten


**Regelmäßige Überwachung und Tests:**

10. Verfolgung und Überwachung aller Zugriffe auf Netzwerkressourcen
11. Regelmäßige Tests von Sicherheitssystemen und -prozessen


**Aufrechterhaltung einer Informationssicherheitsrichtlinie:**

12. Aufrechterhaltung einer Richtlinie zur Informationssicherheit