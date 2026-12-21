# Kennfelderkennung – Funde richtig beurteilen

[← Wiki-Startseite](https://github.com/PCTestAdmin/ECU-Studio-AI/wiki) · [Kennfeldeditor](https://github.com/PCTestAdmin/ECU-Studio-AI/wiki/Kennfeldeditor) · [Checksummen und Integrität](https://github.com/PCTestAdmin/ECU-Studio-AI/wiki/Checksummen-und-Integritaet)

ECU Studio AI sucht in einer geöffneten Steuergeräte-Datei nach **Kennfeldern, Kennlinien und Achsen**. Die Suche liefert **Kandidaten**, keine automatisch bestätigten Kalibrierfunktionen.

> **Grundregel:** Eine plausible 3D-Fläche ist noch kein nachgewiesenes Kennfeld. Adressen, Größe, Datentyp, Achsen und Skalierung müssen zum konkreten Softwarestand passen.

## 1. Ersten Scan durchführen

1. Öffne eine BIN-Datei über **Datei → BIN öffnen …**. Zum Kennenlernen eignen sich die [synthetischen Demo-Dateien](https://github.com/PCTestAdmin/ECU-Studio-AI/tree/v1.21.0/examples/demo).
2. Starte die Kennfelderkennung über die Scan-Funktion. Während des Scans wird die aktuelle Bearbeitungsstufe angezeigt.
3. Öffne den Kennfeldkatalog und wähle einen Fund aus. Prüfe **Adresse, Abmessungen, Werte, Datentyp und Achsen**.
4. Nutze Tabellen-, 2D-, 3D- oder Heatmap-Ansicht, um ungewöhnliche Muster zu erkennen.
5. Öffne die **Prüfliste**: Sie ordnet Funde nach Prüfbedarf und nennt Gründe. Bestätigte oder abgelehnte Entscheidungen lassen sich zurücknehmen und werden im Projekt gespeichert.

Ein abgebrochener Scan übernimmt keine unfertigen Ergebnisse. Bei manchen Dateien kann das Reagieren auf **Abbrechen** mehrere Sekunden dauern.

## 2. Was bedeuten die Belegstufen?

| Anzeige | Bedeutung | Was du noch prüfen musst |
| --- | --- | --- |
| **Code-Beleg** | Ein erkannter Programmcode-Verweis spricht für die Tabelle. | Ist die Prozessorarchitektur richtig erkannt? Passen Aufruf, Adresse, Achsen und Zellbreite? TriCore bleibt experimentell. |
| **Strukturbeleg** | Datensatzkopf, Achsen-Array oder andere zusammenhängende Struktur weist auf eine Tabelle hin. | Sind Dimensionen und Stützstellen plausibel? Stimmen Werte und Datentyp? |
| **Datenmuster-Vermutung** | Werte bilden ein raster- oder rampenähnliches Muster, ohne starken zusätzlichen Beleg. | Besonders sorgfältig kontrollieren; hier sind viele Fehlfunde möglich. |

**Die Belegstufe ist keine Trefferwahrscheinlichkeit.** Seit 1.19.0 zeigt die Anwendung für solche Funde keine nicht ausreichend abgesicherten Prozentwerte mehr an. Reine Datenmuster-Vermutungen liegen in der Prüfliste in einer eigenen Gruppe nach den belegten Funden. Sie ist beim Öffnen sichtbar und lässt sich einklappen; darin können auch echte Kennfelder sein.

## 3. X- und Y-Achse verstehen

Bei einem zweidimensionalen Kennfeld beschreiben X und Y die beiden Richtungen der Tabelle – beispielsweise Spalten und Zeilen. Sie können unterschiedliche Größen und Adressen haben. **Dass ECU Studio AI etwas als „Achse X“ oder „Achse Y“ bezeichnet, beweist weder die physikalische Bedeutung noch die richtige Zuordnung.**

Achte auf:

- Anzahl der Stützstellen gegenüber der angegebenen Tabellenbreite/-höhe.
- Rohdatenformat (`u8`, `u16`, vorzeichenbehaftet usw.) und Byte-Reihenfolge.
- Monotone oder fachlich sinnvolle Stützstellen; Ausnahmen sind möglich.
- Wiederverwendete Achsen: Eine gemeinsame Achse kann zu mehreren Kennfeldern gehören.
- Auffällige **1×N**-Strukturen: Das kann eine Kennlinie sein – oder eine falsch erkannte Achse.

### Datentyp und Achsenidentität in v1.21.0

- Wertebreite, Vorzeichen und Byte-Reihenfolge besitzen jeweils eigene Belege und einen Status: bestätigt, abgeleitet, alternativ oder unbestimmt. Ein „?“ markiert offene Lesarten. Die Detailansicht zeigt die betreffenden Bytes als Rohwerte in den möglichen Lesarten.
- Achsen können gespeichert, fest oder ungeklärt sein. Gleiche Stützstellenwerte allein beweisen nicht, dass zwei Kennfelder dieselbe gespeicherte Achse nutzen.
- Filter und Prüfliste helfen, unbestätigte Typen, Überschneidungen und ungeklärte Achsen zu finden. Die Zahl der Prüfgründe ist keine Trefferwahrscheinlichkeit.
- Auch ein Datentyp ohne „?“ ist noch kein fachlich bestätigter Fund. Skalierung und Einheit müssen aus passenden Definitionen oder eigener Prüfung stammen.

## 4. Definitionen richtig einsetzen

Eine passende **XDF-, A2L/DAMOS-, RomRaider- oder CSV-Definition** kann Adressen, Namen, Typen und Skalierung liefern. Prüfe die **Softwarekennung und den Softwarestand**, bevor du Aussagen auf andere Dateien überträgst.

ECU Studio AI kombiniert mehrere Ebenen: vorliegende Definitionen, Code-/Strukturbelege und Datenmuster. Stimmen Belege nicht überein, gehört der Konflikt in die Prüfung – eine Vermutung darf die Definition nicht stillschweigend überschreiben.

### Experimentelle Funktionen

Version 1.21.0 findet zusätzliche Kennlinien und Achsen über TriCore-Programmcode sowie Datensätze mit gemischten Achsbreiten. Neue TriCore-Codebelege sind ausdrücklich als experimentell markiert. Funktionshypothesen sind ab Werk deaktiviert; sie lassen sich unter **Werkzeuge → Funktionshypothesen anzeigen (experimentell)** einschalten. Ein Funktionsvorschlag ist kein Nachweis und keine Schreibfreigabe.

## 5. Typische Fehlfunde

- ASCII-Texte oder Stringtabellen als vermeintliche `u8`-/`u16`-Kennfelder.
- Zeigertabellen, Interrupt-Vektoren oder Programmcode als gleichmäßige Datenfelder.
- Falsche Bytebreite, Vorzeichenlesart oder Achsenrichtung.
- Zufällig glatte Datenblöcke ohne Bezug zur Steuergerätefunktion.

Die Architektur-, Text- und Zeigerfilter reduzieren bestimmte Fehlfunde, können aber nicht alle unklaren Kandidaten entscheiden. Unterstützungs- und Messangaben gelten **nicht automatisch für jeden Softwarestand**.

## 6. Vor dem Bearbeiten

- Original sichern und dessen SHA-256 notieren.
- Kandidat anhand von Code/Definition/Werten verifizieren.
- Achsen, Dimensionen, Datentyp, Skalierung und Einheit kontrollieren.
- Änderungen im [Kennfeldeditor](https://github.com/PCTestAdmin/ECU-Studio-AI/wiki/Kennfeldeditor) nachvollziehbar durchführen.
- Anschließend [Checksummen und Integrität](https://github.com/PCTestAdmin/ECU-Studio-AI/wiki/Checksummen-und-Integritaet) prüfen. **Das ist keine Flashfreigabe.**

## 7. Erkennung lokal überprüfen

Über **Werkzeuge → Kennfelderkennung überprüfen (lokaler Test) …** lässt sich die Erkennung mit einer eigenen Firmware und passender Definition vergleichen. Die Anwendung zeigt den Export vorab an; es werden in v1.21.0 nur gerundete Zählwerte nach ausdrücklicher Auswahl eines Dateinamens lokal gespeichert. Sie übermittelt nichts. Nutze nur Daten, für die du die erforderlichen Nutzungsrechte hast.

- [Tester-Anleitung (Deutsch)](https://github.com/PCTestAdmin/ECU-Studio-AI/blob/v1.21.0/docs/BETA_TESTER_ANLEITUNG.md) · [Tester guide (English)](https://github.com/PCTestAdmin/ECU-Studio-AI/blob/v1.21.0/docs/BETA_TESTER_GUIDE.md)
- [Support-Matrix mit gemessenem Status je Familie und Funktion](https://github.com/PCTestAdmin/ECU-Studio-AI/blob/v1.21.0/docs/ECU_SUPPORT_MATRIX.md)

**Referenzen:** [ECU-Unterstützung](https://github.com/PCTestAdmin/ECU-Studio-AI/blob/v1.21.0/docs/ECU_SUPPORT.md) · [Messungen und Fortschritt](https://github.com/PCTestAdmin/ECU-Studio-AI/blob/v1.21.0/docs/PROGRESS.md) · [Modellkarte](https://github.com/PCTestAdmin/ECU-Studio-AI/blob/v1.21.0/docs/MODELLKARTE.md)

[Release Notes 1.21.0](https://github.com/PCTestAdmin/ECU-Studio-AI/blob/v1.21.0/docs/RELEASE_NOTES_1.21.0.md)

*Stand: ECU Studio AI 1.21.0 · 21.12.2026*