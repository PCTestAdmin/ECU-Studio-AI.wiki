# ECU Studio AI – Dokumentation

[Deutsch](#ecu-studio-ai--dokumentation) · [English](#english) · [Projekt auf GitHub](https://github.com/PCTestAdmin/ECU-Studio-AI)

**ECU Studio AI** ist eine kostenlose, quelloffene Kalibrier-Workbench für Motor- und Getriebesteuergeräte unter Windows. Sie hilft dabei, Kennfelder zu finden, zu untersuchen, zu vergleichen und nachvollziehbar zu bearbeiten – auch ohne vollständige Steuergeräte-Definition.

| | |
| --- | --- |
| **Stabile Version** | [v1.21.0](https://github.com/PCTestAdmin/ECU-Studio-AI/releases/tag/v1.21.0) · veröffentlicht am 03.12.2026 |
| **Download** | [Offizielle Windows-Releases](https://github.com/PCTestAdmin/ECU-Studio-AI/releases/latest) · Installer oder portable ZIP |
| **System & Sprachen** | Windows 10/11 x64 · Deutsch / English |
| **Lizenz** | [GNU GPL-3.0](https://github.com/PCTestAdmin/ECU-Studio-AI/blob/v1.21.0/LICENSE) · kein Passwort, Lizenzschlüssel, Konto oder Abonnement zur Nutzung erforderlich |

> **Wichtig:** ECU Studio AI erteilt **keine Flashfreigabe**. Automatisch erkannte Kennfelder, Achsen und Datentypen sind ungeprüfte Vorschläge. Eine erfolgreiche Checksummen-Teilprüfung bedeutet nicht, dass eine bearbeitete Datei flashbereit ist.

## 📖 Anleitungen im Wiki

- [🔎 Kennfelderkennung – Funde, Datentypen und X-/Y-Achsen prüfen](https://github.com/PCTestAdmin/ECU-Studio-AI/wiki/Kennfelderkennung)
- [✏️ Kennfeldeditor – Daten kontrolliert bearbeiten und vergleichen](https://github.com/PCTestAdmin/ECU-Studio-AI/wiki/Kennfeldeditor)
- [🛡️ Checksummen & Integrität – Status, Korrektur und Preflight](https://github.com/PCTestAdmin/ECU-Studio-AI/wiki/Checksummen-und-Integritaet)

## 🚀 Schnellstart

1. Lade die gewünschte Datei **direkt von den [offiziellen Releases](https://github.com/PCTestAdmin/ECU-Studio-AI/releases/latest)** herunter:
   - **Setup EXE:** reguläre Installation.
   - **Windows-x64-ZIP:** entpacken und `ECU-Studio-AI.exe` starten.
2. Prüfe den SHA-256-Wert des Downloads gegen die veröffentlichte `.sha256`-Datei. Die Herkunft des Builds kann zusätzlich mit `gh attestation verify <Datei> --repo PCTestAdmin/ECU-Studio-AI` geprüft werden.
3. Starte die Anwendung und wähle **Datei → BIN öffnen …**.
4. Zum Kennenlernen ohne Änderung echter Steuergeräte-Dateien nutze die [synthetischen Demo-Dateien](https://github.com/PCTestAdmin/ECU-Studio-AI/tree/v1.21.0/examples/demo).
5. Starte einen Scan, überprüfe die Belege und speichere Änderungen als separates Projekt bzw. separate Kopie.

Für die fertigen Windows-Pakete ist **keine Python-Installation** erforderlich. Die EXE und der Installer sind nicht Authenticode-signiert; Windows SmartScreen kann deshalb warnen. Nutze keine unbekannten oder passwortgeschützten Drittanbieter-Archive anstelle der offiziellen Downloads.

## 🔎 Was ist neu in v1.21.0?

- **Kennfelderkennung:** zusätzliche TriCore-Codebelege, Kennlinien und Datensätze mit gemischten Achsbreiten; neue TriCore-Codefunde sind als experimentell gekennzeichnet.
- **Datentypen und Achsen:** Wertebreite, Vorzeichen und Byte-Reihenfolge mit getrennten Belegen; offene Fälle tragen „?“. Achsenidentität und gemeinsame Achsen werden separat ausgewiesen.
- **Bearbeitung:** zentrale Schreibprüfung vor jeder Byteänderung; Überschneidungen und betroffene Achsen werden geprüft, unklare gemeinsame Achsen bleiben gesperrt.
- **Smart Map Transfer:** nachvollziehbare Übertragung von Änderungen zwischen bestätigten, kompatiblen Kennfeldern. Unterschiedliche oder vertauschte Achsrollen blockieren die Übertragung.
- **Stabilität:** gekennzeichneter eingeschränkter Start bei beschädigten lokalen Daten, verbesserte Projektprüfung und Wiederherstellung.
- **ECU-Unterstützung:** unter **Hilfe → Unterstützte Steuergeräte …** findest du die Übersicht pro Familie und Funktion.

Die vollständigen [Release Notes für 1.21.0](https://github.com/PCTestAdmin/ECU-Studio-AI/blob/v1.21.0/docs/RELEASE_NOTES_1.21.0.md) erklären Änderungen und bekannte Grenzen auf Deutsch und Englisch.

## 🧭 Belege statt Trefferwahrscheinlichkeiten

| Stufe | Bedeutung |
| --- | --- |
| Code-Beleg | Programmcode verweist auf Daten; neue TriCore-Codebelege bleiben experimentell. |
| Strukturbeleg | Datensatzkopf, Achsenstruktur oder andere zusammenhängende Merkmale. |
| Datenmuster-Vermutung | Auffällige Datenanordnung ohne stärkere Belege; besonders sorgfältig prüfen. |

Namen, Einheiten, Skalierungen und Funktionen kommen aus passenden Definitionen oder fachlicher Prüfung, nicht aus Vermutungen. Funktionshypothesen sind experimentell und standardmäßig ausgeschaltet. Die [ECU-Unterstützungsmatrix](https://github.com/PCTestAdmin/ECU-Studio-AI/blob/v1.21.0/docs/ECU_SUPPORT_MATRIX.md) erläutert den Messstand und seine Grenzen; die bisherigen Referenzmessungen sind nicht unabhängig validiert.

## 🛡️ Checksummen, Signaturen und Grenzen

Die Unterstützung bleibt auf ausgewählte, belegte Verfahren begrenzt. Weitere ME7-Prüfsummen (ROMSYS, CRC-Tabelle, Hauptdaten, Hauptprogramm) werden seit 1.20.1 geprüft, aber nicht automatisch korrigiert; EDC16-/EDC17-Korrekturen bleiben ohne erforderlichen OEM-Nachweis gesperrt. Keine untersuchte Originaldatei erreicht bislang vollständige Checksummenabdeckung. Digitale OEM-Signaturen werden getrennt ausgewiesen und nicht umgangen oder verändert.

Siehe [Checksummen & Integrität](https://github.com/PCTestAdmin/ECU-Studio-AI/wiki/Checksummen-und-Integritaet) und [technische Dokumentation](https://github.com/PCTestAdmin/ECU-Studio-AI/blob/v1.21.0/docs/CHECKSUMMEN.md).

## 🔄 Updates und Datenschutz

- Updates: **Einstellungen → Jetzt nach Updates suchen**. Automatische Update-Suche ist ab Werk aus.
- Der stabile Kanal bietet keine Vorabversionen an; Testversionen sind nur auf ausdrücklichen Wunsch über den Testkanal verfügbar.
- Update nach Prüfung bestätigen oder ablehnen. Bei Bedarf **Vorherige Version wiederherstellen …** nutzen.
- Von 1.20.0 aus empfiehlt sich ein Update über den aktuellen offiziellen Installer statt des alten In-App-Updaters. Den Programmordner nicht pauschal manuell löschen, da eigene oder veränderte Dateien darin liegen können. Historische Details: [Release Notes 1.20.1](https://github.com/PCTestAdmin/ECU-Studio-AI/blob/v1.20.1/docs/RELEASE_NOTES_1.20.1.md).
- In der stabilen Version 1.21.0 laufen Analyse und KI lokal. Keine automatische Telemetrie, keine Firmware-Uploads. Der lokale Tester-Assistent exportiert nach Zustimmung nur zusammengefasste Zählwerte.

## 🧪 Mitmachen und Feedback

| Du möchtest … | Hier entlang |
| --- | --- |
| Eine Frage stellen oder eine Idee diskutieren | [GitHub Discussions](https://github.com/PCTestAdmin/ECU-Studio-AI/discussions) |
| Einen Fehler melden | [GitHub Issues](https://github.com/PCTestAdmin/ECU-Studio-AI/issues) |
| Die Erkennung lokal prüfen | [Tester-Anleitung (DE)](https://github.com/PCTestAdmin/ECU-Studio-AI/blob/v1.21.0/docs/BETA_TESTER_ANLEITUNG.md) · [Tester guide (EN)](https://github.com/PCTestAdmin/ECU-Studio-AI/blob/v1.21.0/docs/BETA_TESTER_GUIDE.md) |
| Eine Sicherheitslücke vertraulich melden | [SECURITY.md](https://github.com/PCTestAdmin/ECU-Studio-AI/blob/main/SECURITY.md) |

Bitte keine Firmware, proprietären Definitionsdateien, persönlichen Daten oder Zugangsdaten in öffentlichen Meldungen teilen.

## 🗺️ Vorschau auf v1.22 · noch nicht veröffentlicht

Die [stabile Version v1.21.0](https://github.com/PCTestAdmin/ECU-Studio-AI/releases/tag/v1.21.0) enthält die folgenden Neuerungen noch nicht. Ein Veröffentlichungstermin steht aus.

| In Entwicklung | Was die Vorschau zeigt |
| --- | --- |
| [Community Center](https://github.com/PCTestAdmin/ECU-Studio-AI/blob/main/docs/PREVIEW_1.22.de.md#community-center) | Meldungen lokal entwerfen, die Zeichenlimits beachten und vor dem Teilen die vollständige JSON-Vorschau prüfen. Die GitHub-Anmeldung ist freiwillig. Öffentliche Issues dürfen keine vertraulichen Daten enthalten. |
| [Experimentelle Kennfelderkennung](https://github.com/PCTestAdmin/ECU-Studio-AI/blob/main/docs/PREVIEW_1.22.de.md#synthetischer-vergleich) | Lesart-Suche und Tiefenscan sind in der Vorschau standardmäßig deaktiviert. v113 bleibt das Standardmodell. |
| [Russische Oberfläche](https://github.com/PCTestAdmin/ECU-Studio-AI/blob/main/ROADMAP.md) | Die Oberfläche und der Installer werden ins Russische übersetzt. Die maschinell vorbereiteten Texte benötigen eine fachliche Prüfung durch Muttersprachler. Die stabile Ausgabe unterstützt Deutsch und Englisch. |

**So liest du die Messwerte**

Der Tiefenscan in dev2 fand 482 von 1.357 künstlich erzeugten Kennfeldern exakt und lieferte 486 Fehlfunde. Das entspricht 22 zusätzlichen exakten Treffern gegenüber dev1. Alle zusätzlichen Treffer stammen aus einem der beiden Generatoren. Diese Messung erlaubt keine Aussage zur Trefferquote auf realen Steuergeräten.

**Neuer Vergleich auf anderen Testdaten**

Auf 96 weiteren synthetischen Abbildern mit 1.436 Referenzen erzielten dev3 und dev4 jeweils 515 exakte Treffer und 490 Fehlfunde. Die Kalibrierung der Schätzwerte im Tiefenscan verbesserte sich im Offline-Test. Die Achsenzuordnung blieb gleich. Die beiden Testreihen verwenden unterschiedliche Referenzen und sind deshalb nur innerhalb derselben Reihe vergleichbar.

## 📚 Weiterführende Dokumentation

| Thema | Dokumentation |
| --- | --- |
| Funktionsübersicht | [Deutsch](https://github.com/PCTestAdmin/ECU-Studio-AI/blob/main/README.de.md) · [English](https://github.com/PCTestAdmin/ECU-Studio-AI#readme) |
| Stabile Release Notes | [v1.21.0](https://github.com/PCTestAdmin/ECU-Studio-AI/blob/v1.21.0/docs/RELEASE_NOTES_1.21.0.md) |
| ECU-Unterstützung und Messgrenzen | [Support-Matrix](https://github.com/PCTestAdmin/ECU-Studio-AI/blob/v1.21.0/docs/ECU_SUPPORT_MATRIX.md) |
| KI-Modelle und Datengrundlage | [Modellkarte](https://github.com/PCTestAdmin/ECU-Studio-AI/blob/v1.21.0/docs/MODELLKARTE.md) |
| Fortschritt | [Roadmap](https://github.com/PCTestAdmin/ECU-Studio-AI/blob/main/ROADMAP.md) · [Progress](https://github.com/PCTestAdmin/ECU-Studio-AI/blob/main/docs/PROGRESS.md) · [Changelog](https://github.com/PCTestAdmin/ECU-Studio-AI/blob/main/CHANGELOG.md) |

---

## English

ECU Studio AI is a free, GPL-3.0 open-source ECU/TCU calibration workbench for Windows. No password, licence key, activation or account is required to use the stable version. Download the [official release](https://github.com/PCTestAdmin/ECU-Studio-AI/releases/latest), read the [English documentation](https://github.com/PCTestAdmin/ECU-Studio-AI#readme) and [v1.21.0 release notes](https://github.com/PCTestAdmin/ECU-Studio-AI/blob/v1.21.0/docs/RELEASE_NOTES_1.21.0.md#english). Map detections are unreviewed hypotheses. Checksum support is partial, OEM signatures are not verified, and **no flashing approval is provided**.

**Version 1.22 is in development and has not been released.** The [English preview](https://github.com/PCTestAdmin/ECU-Studio-AI/blob/main/docs/PREVIEW_1.22.md) covers the optional Community Center, Russian localization under review and experimental map detection. The benchmarks use synthetic images. They cannot predict results on real firmware.

*Dokumentationsstand: 22. Dezember 2026 · stabile Version 1.21.0*