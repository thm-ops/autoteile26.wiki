# Datenbank Requirements
 ### System Vision
Die Systemvision soll ist die Beschreibung die der Lead-Requiremtns-Engineer vorträgt um mit dem Stakeholder 


Bewertungsskala: 1 (schlecht) bis 5 (sehr gut). Gewichtung in Prozent, Summe = 100 %. Gewichteter Wert = Punkte × Gewicht.

| Kriterium | Gewicht | PostgreSQL | MySQL/MariaDB | SQLite | MongoDB |
|---|---|---|---|---|---|
| ACID-/Transaktionssicherheit (Payment) | 25 % | 5 | 4 | 3 | 2 |
| Kosten / Lizenz (Open Source) | 15 % | 5 | 5 | 5 | 4 |
| Eignung für Mehrbenutzerbetrieb | 20 % | 5 | 5 | 2 | 4 |
| Lernkurve / Einarbeitung im Team | 15 % | 3 | 4 | 5 | 3 |
| Verbreitung & Dokumentation | 15 % | 4 | 5 | 4 | 4 |
| Integration mit Tech-Stack | 10 % | 4 | 4 | 4 | 3 |
| Gewichtete Gesamtpunktzahl | 100 % | 4,45 | 4,50 | 3,45 | 3,15 |

Begründung der Bewertungen
Bei der Transaktionssicherheit liegt PostgreSQL vorn, weil es durchgängig strikte ACID-Garantien und starke Constraints bietet – kritisch bei Geldflüssen. MySQL/MariaDB ist mit InnoDB ebenfalls gut, historisch aber etwas nachsichtiger. SQLite kann Transaktionen, ist aber dateibasiert. MongoDB unterstützt Multi-Document-Transaktionen erst seit neueren Versionen und ist für stark relationale Zahlungsdaten weniger natürlich.

Bei Mehrbenutzerbetrieb fällt SQLite klar ab, da es nicht für viele parallele Schreibzugriffe ausgelegt ist – ein echtes Problem für einen Shop. Bei der Lernkurve ist SQLite am einfachsten, MySQL gilt als etwas zugänglicher als PostgreSQL.

Hinweis zum Ergebnis
In dieser Default-Gewichtung liegen PostgreSQL und MySQL/MariaDB fast gleichauf. Das ist realistisch – beide sind valide Wahlen. Den Ausschlag gibt typischerweise der Projektkontext: Wenn maximale Transaktionssicherheit für das Payment-Modul Priorität hat, erhöht das Gewicht des ersten Kriteriums, und PostgreSQL zieht vorbei. Diese bewusste Gewichtungsentscheidung sollte im Issue dokumentiert werden, statt die Zahlen nachträglich auf ein Wunschergebnis hinzubiegen.