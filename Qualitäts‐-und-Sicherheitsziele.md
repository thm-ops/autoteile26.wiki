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

***

# Sicherheitsziele
## IT-Grundschutz
- Wird der Webserver von einem Konto mit minimalen Rechten ausgeführt?
- Sind Uploadfunktionen so weit wie möglich eingeschränkt?
- Ist der Webserver so konfiguriert, dass nur Dateien ausgeliefert werden, die sich innerhalb des WWW-Wurzelverzeichnisses befinden?
- Sind Grenzwerte für fehlgeschlagene Anmeldeversuche auf Webservern/Webanwendungen festgelegt?
- Werden Patches und Änderungen vorab getestet?
## PSD2
1. Nutzung von verifizierten/seriösen Zahlungsanbietern und sicheren Zahlungsmethoden zertifizierte Payment Provider wie PayPal, Stripe oder Banken mit PSD2-Konformität.
2. Confidentiality: Sichere Speicherung sensibler Daten Passwörter nur gehasht und gesalzen speichern (Hash + Salt), Verschlüsselung sensibler Kundendaten, keine Speicherung unnötiger Zahlungsdaten.
3. Availability: Schutz vor Überlastung und Angriffen Rate Limiting für API-Calls an Zahlungsdienstleister, Schutz vor DDoS-Angriffen, redundante Systeme und Monitoring.
4. Strong Customer Authentication (SCA) / Zwei-Faktor-Authentifizierung Umsetzung der PSD2-Pflicht zur starken Kundenauthentifizierung bei Online-Zahlungen, z. B. Passwort + TAN oder Biometrie.
5. Sichere und dokumentierte API-Kommunikation (XS2A/Open Banking) Nutzung abgesicherter APIs mit TLS/HTTPS, Zugriff nur mit Kundeneinwilligung, sichere Token-Verwaltung und Protokollierung der Zugriffe.

## PCI-DSS
- **Keine Speicherung von Kreditkartendaten**  
    Kartendaten sollten direkt über einen externen Zahlungsanbieter verarbeitet werden, damit sensible Daten nicht auf dem eigenen Server landen.
- **Sichere Verschlüsselung (HTTPS/TLS)**  
    Der gesamte Online-Shop, besonders der Checkout, muss verschlüsselt sein, um Daten vor Abfangen oder Manipulation zu schützen.
- **Zugriffsschutz & MFA**  
    Adminzugänge sollten mit Multi-Faktor-Authentifizierung (MFA) und individuellen Benutzerkonten abgesichert werden.
- **Regelmäßige Updates & Sicherheitsprüfungen**  
    Shopsoftware, Plugins und Server müssen aktuell gehalten und regelmäßig auf Schwachstellen überprüft werden.
- **Logging & Monitoring**  
    Sicherheitsrelevante Aktivitäten sollten protokolliert und überwacht werden, damit Angriffe oder ungewöhnige Zugriffe früh erkannt werden können.

## BaFin