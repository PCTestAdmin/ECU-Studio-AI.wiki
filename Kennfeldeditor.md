# Kennfeldeditor – kontrolliert bearbeiten und vergleichen

[← Wiki-Startseite](https://github.com/PCTestAdmin/ECU-Studio-AI/wiki) · [Kennfelderkennung](https://github.com/PCTestAdmin/ECU-Studio-AI/wiki/Kennfelderkennung) · [Checksummen und Integrität](https://github.com/PCTestAdmin/ECU-Studio-AI/wiki/Checksummen-und-Integritaet)

Mit dem Kennfeldeditor kannst du erkannte oder per Definition geladene Tabellen untersuchen und im Projekt bearbeiten. **Die ursprünglich geöffnete BIN-Datei bleibt unverändert.** Änderungen sind zunächst Teil des Arbeitsstands und müssen bewusst als separate Datei exportiert werden.

> Für die ersten Schritte nutze bitte die [synthetischen Beispieldaten](https://github.com/PCTestAdmin/ECU-Studio-AI/tree/main/examples/demo). Diese Anleitung ersetzt keine fachliche Validierung der ECU-Funktion.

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

## 4. Definition bearbeiten und exportieren

Der Definitionseditor unterstützt die Arbeit mit Adressen, Dimensionen, Datentypen und Skalierungsangaben. Prüfe Änderungen zunächst in der Vorschau. Eine exportierte XDF sollte nach dem Rückimport denselben beabsichtigten Inhalt beschreiben.

Falls eine neue Datei geladen wird, dürfen weder alte Formularfelder noch ausstehende Scan-Ergebnisse auf die neue Datei übertragen werden. Dieser Fehler wurde in 1.20.0 behoben.

## 5. Gemeinsame Achsen, Kopien und Softwarestände

- **Gemeinsame Achsen:** Mehrere Tabellen können sich Stützstellen teilen. Eine Achsänderung kann deshalb mehr als einen Fund betreffen.
- **Zwillingskennfelder:** Die Preflight-Prüfung kann auf Kopien/Überwachungstabellen hinweisen, die konsistent bleiben müssen.
- **Softwarestand-Vergleich:** Namensübertragung und ähnliche Werte sind **Vorschläge**, keine Bestätigung identischer Kalibrierfunktionen an neuen Adressen.

## 6. Häufige Probleme

**Die Tabelle sieht unplausibel aus.** Prüfe zuerst Adressbasis, Zelltyp, Byte-Reihenfolge, X-/Y-Zuordnung und Skalierung.

**Der Editor ist leer oder deaktiviert.** Wähle ein gültiges Kennfeld aus. Nach Dateiwechsel oder ohne Auswahl ist das beabsichtigt.

**Eine erkannte Achse ist nur 1×N.** Das kann eine Kennlinie, gemeinsame Achse oder eine Fehleinordnung sein. Mit Definition/Struktur abgleichen.

**Die Exportprüfung meldet unvollständige Integrität.** Das ist bei vielen Familien der bekannte Normalfall. Nicht als „sicher zum Flashen“ interpretieren.

**Weiterlesen:** [Kennfeldpakete](https://github.com/PCTestAdmin/ECU-Studio-AI/blob/main/docs/MAP_PACK.md) · [ECU-Unterstützung](https://github.com/PCTestAdmin/ECU-Studio-AI/blob/main/docs/ECU_SUPPORT.md) · [Release Notes 1.20.0](https://github.com/PCTestAdmin/ECU-Studio-AI/blob/main/docs/RELEASE_NOTES_1.20.0.md)

*Stand: ECU Studio AI 1.20.1 · 14.11.2026 (Kennfeldeditor gegenüber 1.20.0 unverändert)*