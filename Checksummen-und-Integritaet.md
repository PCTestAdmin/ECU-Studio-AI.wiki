# Checksummen & Integrität – prüfen, verstehen, sicher exportieren

[← Wiki-Startseite](https://github.com/PCTestAdmin/ECU-Studio-AI/wiki) · [Kennfelderkennung](https://github.com/PCTestAdmin/ECU-Studio-AI/wiki/Kennfelderkennung) · [Kennfeldeditor](https://github.com/PCTestAdmin/ECU-Studio-AI/wiki/Kennfeldeditor)

Seit **ECU Studio AI 1.20.0** gibt es eine gemeinsame Prüfung für ausgewählte Prüfsummenverfahren. Die hier beschriebenen Funktionen gelten für die stabile Version **1.21.0**. Sie zeigt ausdrücklich, **welche Bereiche tatsächlich geprüft sind und welche nicht**.

> ⚠️ **Keine Flashfreigabe:** Keine der bisher untersuchten Originaldateien erreicht eine vollständige Checksummenabdeckung. Digitale Herstellersignaturen werden nicht kryptografisch geprüft. Eine korrigierte Datei ist **nicht automatisch flashbereit**.

## 1. So prüfst du eine Datei

1. Öffne die BIN-Datei über **Datei → BIN öffnen …**.
2. Im Eigenschaften-Panel findest du **„Checksummen & Integrität“** mit dem Status und den Schaltflächen **„Checksummen prüfen“** und **„Korrekturvorschau“**.
3. Die Prüfung läuft im Hintergrund mit Fortschritt und Abbruch. Nach Dateiänderungen wird sie automatisch erneut angestoßen.
4. Öffne für Details den Prüfbericht: Verfahren, betroffene Bereiche, gespeicherte und berechnete Werte, Fehleradressen und Signaturhinweise. Der Bericht kann als **JSON** exportiert werden.
5. Vergleiche den Integritätsstatus mit den getrennten Angaben des **Preflight** und Exportdialogs.

## 2. Die fünf Integritätsstatus

| Status | Bedeutung |
| --- | --- |
| **Unterstützt und gültig** | Vollständige, belegte Abdeckung ohne offenen Bereich. Derzeit nur mit ausdrücklich vollständig geprüftem Profil möglich. |
| **Unterstützt und ungültig** | Mindestens eine nachgewiesene Prüfsumme stimmt nicht mit den aktuellen Bytes überein. |
| **Unvollständige Prüfung** | Geprüfte Bereiche stimmen, aber weitere Verfahren/Bereiche sind offen oder nicht bestätigt. |
| **Nicht unterstützt** | Steuergerätefamilie erkannt, aber kein passendes nachgewiesenes Prüfverfahren. |
| **Unbekannt** | Weder ein verlässliches Verfahren noch die Familie wurden sicher bestimmt. |

**„Unvollständig“ bedeutet nicht „fehlerfrei“ und nicht „ungültig“.** Es bedeutet, dass die vorliegenden Prüfungen für eine Gesamtaussage nicht reichen.

## 3. Was wird unterstützt?

| Verfahren/Familie | Prüfung | Korrektur |
| --- | --- | --- |
| **Bosch-Multipoint** (ME7.x, ME9, MED9) | Unabhängig belegte Tabellenwerte; 199 von 199 Referenzwerten reproduziert. | Unter klaren Freigaberegeln möglich. |
| **Weitere ME7-Prüfsummen** (ab 1.20.1) | ROMSYS, CRC-Tabelle, Hauptdaten-Prüfsumme, Hauptprogramm; am Original gemessen, nicht unabhängig validiert. | Nur Prüfung, keine automatische Korrektur. |
| **EDC16** | Einzelne belegte Bereiche. | Ohne signierten OEM-Nachweis gesperrt. |
| **MED17 / EDC17** | Einzelne Blockprüfungen; EDC17CP09: 8 von 11 Strukturen bestätigt, 3 offen. | Ohne signierten OEM-Nachweis gesperrt. |
| **Geprüftes, SHA-256-gebundenes Profil** | Nur ausdrücklich deklarierte Prüffelder. | Unter Profilbedingungen möglich. |
| **Andere/generische Kandidaten** | Höchstens als experimenteller Hinweis. | Keine automatische Korrektur. |
| **Digitale Herstellersignaturen** | Nicht kryptografisch validiert. | Werden nicht erzeugt, umgangen oder verändert. |

Für ME7 fehlen weiterhin unter anderem Hauptdaten-CRC32 und indirekte CRC-Blöcke; die oben genannten zusätzlichen ME7-Prüfsummen werden dagegen seit 1.20.1 geprüft. Für Siemens/Continental, MG1/MD1 und weitere Familien fehlen validierte Prüfverfahren ganz oder teilweise. Maßgeblich sind die [technische Prüfsummen-Dokumentation](https://github.com/PCTestAdmin/ECU-Studio-AI/blob/v1.21.0/docs/CHECKSUMMEN.md) und die [Support-Matrix](https://github.com/PCTestAdmin/ECU-Studio-AI/blob/v1.21.0/docs/ECU_SUPPORT_MATRIX.md).

## 4. Was passiert bei einer Korrektur?

Eine Korrektur wird **nicht allein aufgrund eines zufälligen Tabellenfundes** angeboten. Bei Bosch-Multipoint verlangt ECU Studio AI eine eindeutige Identifikation als ME7/ME9/MED9 **oder**, wenn die Familie unbekannt bleibt, starke belegte Tabellenstruktur (mindestens 32 bestätigte Einträge, eine Tabelle mit mindestens 16, nichts nur abgeleitet). Diese Grenzwerte sind eine Sicherheitsentscheidung, kein Herstellerstandard.

Wenn eine Korrektur zugelassen ist:

1. **Korrekturvorschau** zeigt jede geplante Byteänderung.
2. Du musst ausdrücklich bestätigen.
3. Das Programm überprüft die geplanten Änderungen unabhängig und verwirft veraltete Pläne.
4. Du kannst die Korrektur **„In Sitzung übernehmen“** oder **„Korrigierte Kopie speichern“** wählen.
5. Beim Export entsteht eine separate Kopie sowie ein Änderungsprotokoll `<ziel>.korrektur.json`; ein vorhandenes Ziel wird als `.bak` gesichert. Fehler und Abbruch sollen die bisherigen Dateien wiederherstellen.

Die ursprünglich geöffnete Firmware bleibt unverändert.

## 5. Preflight ist nicht Flashfreigabe

Der Export-/Preflight-Bericht trennt sechs Dinge:

1. Profil-Prüffelder
2. Bekannte Prüfsummen
3. Vollständigkeit der Checksummenabdeckung
4. Digitale Signaturen (getrennt ausgewiesen; ohne vertrauenswürdigen Schlüssel **nicht verifiziert**)
5. Preflight-Ergebnis
6. Flashfreigabe (**immer: keine**)

Auch wenn alle Prüffelder eines **Teilprofils** stimmen, darf daraus kein grüner Gesamtstatus abgeleitet werden. Ohne vollständige Abdeckung bleibt eine geänderte Datei entsprechend gekennzeichnet.

## 6. Weiterentwicklung seit 1.20.1

Veröffentlicht am 14.11.2026 mit [Release v1.20.1](https://github.com/PCTestAdmin/ECU-Studio-AI/releases/tag/v1.20.1) ([Release Notes](https://github.com/PCTestAdmin/ECU-Studio-AI/blob/v1.21.0/docs/RELEASE_NOTES_1.20.1.md)). Einzelheiten und Nachweise stehen in den Pull Requests.

- **Weitere ME7-Prüfsummen, nur Prüfung** ([PR #26](https://github.com/PCTestAdmin/ECU-Studio-AI/pull/26)): ROMSYS, CRC-Tabelle, Hauptdaten-Prüfsumme und Hauptprogramm. Sie sind an einem Original gemessen, nicht unabhängig validiert, und werden **nie automatisch korrigiert**. Der Status bleibt „Unvollständige Prüfung“.
- **Korrektur nie auf Kosten stimmender Prüfsummen:** Würde eine Korrektur eine bisher stimmende Prüfsumme falsch machen, wird sie verweigert. Bleiben nicht korrigierbare Prüfsummen falsch, warnt die Vorschau, und die Datei bleibt „Unterstützt und ungültig“.
- **Signaturstatus** ([PR #27](https://github.com/PCTestAdmin/ECU-Studio-AI/pull/27)): sechs klar getrennte Zustände. „Gültig“ gibt es nur nach einer echten kryptografischen Prüfung mit einem vertrauenswürdigen Schlüssel, nie mit einem Schlüssel aus der Datei selbst. Für keine Steuergerätefamilie liegt bisher ein solcher Schlüssel vor. Deshalb ändert sich an der Anzeige echter Dateien nichts.

### Zentrale Schreibprüfung in 1.21.0

Auch eine Checksummenkorrektur durchläuft die zentrale Schreibprüfung vor einer Byteänderung. Betroffene Kennfelder und gespeicherte Achsen werden dabei berücksichtigt. Die technischen Freigaberegeln für Prüfsummenkorrekturen und die getrennte Anzeige der Signaturen bleiben bestehen. Die neue Anwendungsversion stellt keine zusätzlich validierte OEM-Signatur oder vollständige Checksummenabdeckung in Aussicht.

## 7. Häufige Fragen

**Warum ist meine unveränderte Originaldatei „unvollständig“?** Weil das Programm weitere Prüfungen dieser Familie noch nicht abdeckt. Übereinstimmende Einzelprüfsummen genügen nicht.

**Warum fehlt „Korrekturvorschau“ oder ist sie gesperrt?** Verfahren, Identifikation oder Originalbeleg reichen für eine sichere Korrektur nicht aus; bei EDC16/EDC17 fehlt der erforderliche OEM-Nachweis.

**Sind Signaturen dasselbe wie Checksummen?** Nein. Prüfsummen erkennen bestimmte Änderungen/Fehler. Digitale Signaturen belegen kryptografische Authentizität. ECU Studio AI weist sie getrennt aus; verifiziert ist bisher keine, weil für keine Steuergerätefamilie ein vertrauenswürdiger Schlüssel vorliegt.

**Darf ich die Datei nach der Korrektur flashen?** Diese Entscheidung kann das Programm nicht treffen. Eine zusätzliche fachliche, technische und gegebenenfalls rechtliche Prüfung bleibt erforderlich.

**Technische Details und Nachweise:** [docs/CHECKSUMMEN.md](https://github.com/PCTestAdmin/ECU-Studio-AI/blob/v1.21.0/docs/CHECKSUMMEN.md) · [ECU-Unterstützung](https://github.com/PCTestAdmin/ECU-Studio-AI/blob/v1.21.0/docs/ECU_SUPPORT.md) · [Release Notes 1.20.1](https://github.com/PCTestAdmin/ECU-Studio-AI/blob/v1.21.0/docs/RELEASE_NOTES_1.20.1.md) · [Release Notes 1.20.0](https://github.com/PCTestAdmin/ECU-Studio-AI/blob/v1.21.0/docs/RELEASE_NOTES_1.20.0.md)

[Release Notes 1.21.0](https://github.com/PCTestAdmin/ECU-Studio-AI/blob/v1.21.0/docs/RELEASE_NOTES_1.21.0.md)

*Stand: ECU Studio AI 1.21.0 · 21.12.2026*