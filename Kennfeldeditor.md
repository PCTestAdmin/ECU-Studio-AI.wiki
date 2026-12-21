# Kennfeldeditor – kontrolliert bearbeiten und vergleichen

[← Wiki-Startseite](https://github.com/PCTestAdmin/ECU-Studio-AI/wiki) · [Kennfelderkennung](https://github.com/PCTestAdmin/ECU-Studio-AI/wiki/Kennfelderkennung) · [Checksummen und Integrität](https://github.com/PCTestAdmin/ECU-Studio-AI/wiki/Checksummen-und-Integritaet)

Mit dem Kennfeldeditor kannst du erkannte oder per Definition geladene Tabellen untersuchen und im Projekt bearbeiten. **Die ursprünglich geöffnete BIN-Datei bleibt unverändert.** Änderungen sind zunächst Teil des Arbeitsstands und müssen bewusst als separate Datei exportiert werden.

> Für die ersten Schritte nutze bitte die [synthetischen Beispieldaten](https://github.com/PCTestAdmin/ECU-Studio-AI/tree/v1.21.0/examples/demo). Diese Anleitung ersetzt keine fachliche Validierung der ECU-Funktion.

## 1. Ein Kennfeld öffnen

1. Wähle **Datei → BIN öffnen …** und lade deine Datei.
2. Lade nach Bedarf eine passende XDF-, A2L/DAMOS-, RomRaider- oder CSV-Definition oder nutze die automatische [Kennfelderkennung](https://github.com/PCTestAdmin/ECU-Studio-AI/wiki/Kennfelderkennung).
3. Wähle im Katalog ein Kennfeld aus. Erst danach werden dessen Eigenschaften und Bearbeitungsfunktionen sinnvoll nutzbar.
4. Vergleiche Tabellenansicht, Heatmap, Kurve und 3D-Darstellung. Sie zeigen dieselben Werte aus unterschiedlichen Blickwinkeln.

Wenn nach einem Dateiwechsel kein Kennfeld ausgewählt ist, muss der Definitionseditor **leer und deaktiviert** sein. Seit 1.20.0 wird das beim Wechsel der geöffneten Datei ausdrücklich zurückgesetzt.

## 2. Eigenschaften vor der Bearbeitung kontrollieren

| Eigenschaft | Prüffrage |
| --- | --- |
| **Adresse** | Zeigt sie wirklich auf die beabsichtigten Daten? |
| **Dimensionen** | Passen X-/Y-Länge und Zellenanzahl zum Datensatz? |
| **Datentyp** | `u8`, `u16`, vorzeichenbehaftet – stimmt die Interpretation? |
| **Byte-Reihenfolge** | Sind Little-/Big-Endian und Werte plausibel? |
| **Achsen** | Sind X und Y richtig zugeordnet und passen die Stützstellen? |
| **Skalierung/Einheit** | Gibt es eine belastbare Definition? Fehlt sie, sind Rohwerte keine physikalischen Werte. |

**Wichtig:** Erkennung von Tabellenform und Datenwerten ist nicht dasselbe wie Erkennung ihrer Funktion. ECU Studio AI soll keine Kennfeldnamen, Einheiten oder Fahrzeugzuordnungen erfinden.

## 3. Sicherer Bearbeitungsablauf

1. Bewahre das Original getrennt auf.
2. Dokumentiere den Ausgangszustand (Dateiname, Softwarekennung und gegebenenfalls SHA-256).
3. Kontrolliere den ausgewählten Bereich und bearbeite nur die beabsichtigten Zellen.
4. Überprüfe die Änderung in mehreren Ansichten.
5. Nutze **Undo/Redo**, wenn du eine Änderung korrigieren möchtest.
6. Vergleiche bei Bedarf **ORI/MOD**, um alle geänderten Stellen zu sehen.
7. Speichere deinen Projektstand, damit Auswahl, Notizen und Änderungen nachvollziehbar bleiben.
8. Prüfe vor dem Export [Checksummen und Integrität](https://github.com/PCTestAdmin/ECU-Studio-AI/wiki/Checksummen-und-Integritaet). Eine gültige Teilprüfung ist kein Nachweis der Flashfähigkeit.

Speichere bearbeitete Firmware **als separate Kopie**. Vermeide es, das einzige Original als Ausgabeziel zu benutzen.

### Zentrale Schreibprüfung in v1.21.0

Alle Byteänderungen (auch Hexansicht, Stapel, Rezepte und Übertragungen) passieren eine zentrale Prüfung. Berührt eine Änderung andere Kennfelder oder gespeicherte Achsen, zeigt das Programm die Betroffenen und verlangt eine Bestätigung. Bei unklarer Identität einer gemeinsamen Achse wird das Schreiben abgelehnt, bis die Identität technisch geklärt ist. Die Prüfung bezieht sich auf den konkreten Stand; geänderte Firmware, Layout oder Zellbreite können eine erneute Klärung erfordern.

Die Freigabe im Programm ist keine Bestätigung der fachlichen Richtigkeit und keine Flashfreigabe.

## 4. Definition bearbeiten und exportieren

Der Definitionseditor unterstützt die Arbeit mit Adressen, Dimensionen, Datentypen und Skalierungsangaben. Prüfe Änderungen zunächst in der Vorschau. Eine exportierte XDF sollte nach dem Rückimport denselben beabsichtigten Inhalt beschreiben. Seit 1.21.0 setzt auch eine geänderte Einheit den Prüfstatus zurück; eine Bestätigung gilt nur für den jeweils geprüften Stand.

Falls eine neue Datei geladen wird, dürfen weder alte Formularfelder noch ausstehende Scan-Ergebnisse auf die neue Datei übertragen werden. Dieser Fehler wurde in 1.20.0 behoben.

## 5. Gemeinsame Achsen, Kopien und Softwarestände

- **Gemeinsame Achsen:** Mehrere Tabellen können sich Stützstellen teilen. Eine Achsänderung kann deshalb mehr als einen Fund betreffen.
- **Zwillingskennfelder:** Die Preflight-Prüfung kann auf Kopien/Überwachungstabellen hinweisen, die konsistent bleiben müssen.
- **Softwarestand-Vergleich:** Namensübertragung und ähnliche Werte sind **Vorschläge**, keine Bestätigung identischer Kalibrierfunktionen an neuen Adressen.

### Smart Map Transfer und Versionsvergleich

- **Smart Map Transfer**: Übertrage physikalische Zelländerungen nur zwischen bestätigten, kompatiblen Kennfeldern. Prüfe die Vorschau und die Achsrollen; unterschiedliche oder vertauschte Achsrollen blockieren die direkte Übertragung.
- Der Versionsvergleich unterscheidet geänderte Definitionsfelder (z. B. Skalierung, Byte-Reihenfolge, Achsen) von reinen Notizen und Prüfstatusänderungen. Mehrdeutige Zuordnungen müssen geprüft werden.
- Übertragene Namen bleiben ungeprüfte Vorschläge. Das Original und seine Sicherung separat aufbewahren.

## 6. Häufige Probleme

**Die Tabelle sieht unplausibel aus.** Prüfe zuerst Adressbasis, Zelltyp, Byte-Reihenfolge, X-/Y-Zuordnung und Skalierung.

**Der Editor ist leer oder deaktiviert.** Wähle ein gültiges Kennfeld aus. Nach Dateiwechsel oder ohne Auswahl ist das beabsichtigt.

**Eine erkannte Achse ist nur 1×N.** Das kann eine Kennlinie, gemeinsame Achse oder eine Fehleinordnung sein. Mit Definition/Struktur abgleichen.

**Die Exportprüfung meldet unvollständige Integrität.** Das ist bei vielen Familien der bekannte Normalfall. Nicht als „sicher zum Flashen“ interpretieren.

**Weiterlesen:** [Kennfeldpakete](https://github.com/PCTestAdmin/ECU-Studio-AI/blob/v1.21.0/docs/MAP_PACK.md) · [ECU-Unterstützung](https://github.com/PCTestAdmin/ECU-Studio-AI/blob/v1.21.0/docs/ECU_SUPPORT.md) · [Release Notes 1.21.0](https://github.com/PCTestAdmin/ECU-Studio-AI/blob/v1.21.0/docs/RELEASE_NOTES_1.21.0.md)

*Stand: ECU Studio AI 1.21.0 · 21.12.2026*