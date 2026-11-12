# ECU Studio AI – Dokumentation

**ECU Studio AI** ist eine quelloffene Kalibrier-Workbench für Motor- und Getriebesteuergeräte unter Windows. Das Programm hilft, Kennfelder zu finden, zu untersuchen, zu vergleichen und nachvollziehbar zu bearbeiten – auch ohne vollständige Steuergeräte-Definition.

**Aktuelle Version:** [v1.20.0 herunterladen](https://github.com/PCTestAdmin/ECU-Studio-AI/releases/latest) · [Quellcode & README](https://github.com/PCTestAdmin/ECU-Studio-AI) · [Änderungen](https://github.com/PCTestAdmin/ECU-Studio-AI/blob/main/CHANGELOG.md)

> **Wichtig:** ECU Studio AI erteilt **keine Flashfreigabe**. Ein erkannter Kennfeld-Kandidat ist kein bestätigtes Kennfeld. Auch eine erfolgreiche Checksummen-Teilprüfung bedeutet nicht, dass eine bearbeitete Datei flashbereit ist.

## 📖 Anleitungen im Wiki

- [🔎 Kennfelderkennung – Funde und X-/Y-Achsen prüfen](https://github.com/PCTestAdmin/ECU-Studio-AI/wiki/Kennfelderkennung)
- [✏️ Kennfeldeditor – Daten sicher bearbeiten und vergleichen](https://github.com/PCTestAdmin/ECU-Studio-AI/wiki/Kennfeldeditor)
- [🛡️ Checksummen & Integrität – Status, Korrektur und Preflight](https://github.com/PCTestAdmin/ECU-Studio-AI/wiki/Checksummen-und-Integritaet)

## 🚀 Schnellstart

1. Lade die neueste Version auf der [Release-Seite](https://github.com/PCTestAdmin/ECU-Studio-AI/releases/latest) herunter:
   - **Setup EXE:** reguläre Installation.
   - **Windows-x64-ZIP:** portable Version, entpacken und `ECU-Studio-AI.exe` starten.
2. Vergleiche bei Bedarf die SHA-256-Prüfsumme mit der beiliegenden `.sha256`-Datei. Die Windows-EXE ist derzeit nicht Authenticode-signiert.
3. Starte ECU Studio AI und wähle **Datei → BIN öffnen …**.
4. Zum risikofreien Kennenlernen nutze die [synthetischen Demo-Dateien](https://github.com/PCTestAdmin/ECU-Studio-AI/tree/main/examples/demo) statt echter Steuergeräte-Dateien.

Für die fertige Windows-Version ist **keine Python-Installation** notwendig.

## 🔎 Was kann ECU Studio AI?

- **Kennfelderkennung:** Kandidaten für Kennfelder, Kennlinien und Achsen finden und in Tabellen-, 2D-, 3D- oder Heatmap-Ansichten untersuchen.
- **Nachvollziehbare Belegstufen:**
  - **Code-Beleg:** Programmcode verweist auf die Daten; die TriCore-Codeanalyse ist experimentell.
  - **Strukturbeleg:** Anordnung, Datensatzkopf oder Achsenstruktur liefern Hinweise.
  - **Datenmuster-Vermutung:** nur ein auffälliges Datenmuster – bitte manuell überprüfen.
- **Definitionen:** Mit vorhandenen XDF-, A2L/DAMOS-, RomRaider- oder CSV-Definitionen arbeiten.
- **Bearbeiten & Vergleichen:** Änderungen nachvollziehen, Undo nutzen, ORI/MOD-Dateien und Softwarestände vergleichen. Die Originaldatei bleibt unverändert.
- **Checksummen & Integrität (ab 1.20.0):** ausgewählte Verfahren prüfen, Ergebnisse differenziert anzeigen und Korrekturen nur unter belegten Voraussetzungen mit Vorschau als Kopie exportieren.

Die Belegstufe ist **keine Prozentwahrscheinlichkeit**. Details und Messgrenzen stehen in der [ECU-Unterstützungsmatrix](https://github.com/PCTestAdmin/ECU-Studio-AI/blob/main/docs/ECU_SUPPORT.md).

## 🛡️ Checksummen, Signaturen und Grenzen

Version 1.20.0 unterstützt bestimmte Bosch-Multipoint-Tabellen (ME7.x, ME9, MED9) sowie die teilweise Prüfung einzelner EDC16-/EDC17-Bereiche. **Keine der untersuchten Originaldateien erreicht eine vollständige Checksummenabdeckung.** Digitale Herstellersignaturen werden nicht kryptografisch geprüft; eine Korrektur ist kein Ersatz für diese Signaturen und keine Freigabe zum Flashen.

- [Checksummen und Integrität – technische Dokumentation](https://github.com/PCTestAdmin/ECU-Studio-AI/blob/main/docs/CHECKSUMMEN.md)
- [Unterstützte und nicht validierte Steuergeräte](https://github.com/PCTestAdmin/ECU-Studio-AI/blob/main/docs/ECU_SUPPORT.md)
- [Modellkarte und Herkunft der Lerndaten](https://github.com/PCTestAdmin/ECU-Studio-AI/blob/main/docs/MODELLKARTE.md)

## 🔄 Updates und bekannte Einschränkungen

Updates können in der Anwendung über **Einstellungen → Jetzt nach Updates suchen** geprüft werden. Das Programm kontrolliert beim Download die veröffentlichten Prüfsummen und unterstützt die Wiederherstellung der vorherigen Version.

Bekannt bei **1.20.0**: Nach einem In-App-Update können bei späterer Deinstallation neu hinzugekommene Programmdateien zurückbleiben. Außerdem ist die EXE nicht digital signiert. Den vollständigen Stand findest du in den [Release Notes](https://github.com/PCTestAdmin/ECU-Studio-AI/blob/main/docs/RELEASE_NOTES_1.20.0.md).

> **In Vorbereitung für 1.20.1 – noch nicht veröffentlicht:** Ein Fix für die Rückstände ist umgesetzt und auf Windows Server 2022 und 2025 getestet ([PR #24](https://github.com/PCTestAdmin/ECU-Studio-AI/pull/24)). Er wirkt erst, wenn der Installer ab 1.20.1 einmal ausgeführt wurde oder ein Update von einer bereits installierten 1.20.1 aus erfolgt. Das In-App-Update von 1.20.0 auf 1.20.1 läuft noch mit dem alten Updater, und der veröffentlichte Deinstaller von 1.20.0 bleibt unverändert. Nach einer Deinstallation können deshalb drei Programmdateien zurückbleiben: `_internal\app\ecu_studio\core\firmware_signatures.py`, `_internal\app\ecu_studio\core\me7_checksums.py` und `_internal\uninstall_cleanup.ps1`. Empfohlene Abhilfe, sobald 1.20.1 veröffentlicht ist: eine **Reparaturinstallation**. Führe dazu den Installer von 1.20.1 einmal über die bestehende Installation aus. Hast du schon deinstalliert, führe den Installer aus und deinstalliere danach erneut. **Bitte lösche den Programmordner `%LOCALAPPDATA%\Programs\ECU-Studio-AI` nicht als Ganzes von Hand:** Er kann eigene oder veränderte Dateien enthalten. Deine Projekte und Einstellungen liegen außerhalb dieses Ordners.

## 📚 Weiterführende Links

| Thema | Dokumentation |
| --- | --- |
| Installation und Funktionsübersicht | [README](https://github.com/PCTestAdmin/ECU-Studio-AI#readme) |
| Unterstützte Steuergeräte und Validierung | [ECU_SUPPORT.md](https://github.com/PCTestAdmin/ECU-Studio-AI/blob/main/docs/ECU_SUPPORT.md) |
| Entwicklung je Version | [PROGRESS.md](https://github.com/PCTestAdmin/ECU-Studio-AI/blob/main/docs/PROGRESS.md) |
| Änderungen | [CHANGELOG.md](https://github.com/PCTestAdmin/ECU-Studio-AI/blob/main/CHANGELOG.md) |
| Fragen und Ideen | [GitHub Discussions](https://github.com/PCTestAdmin/ECU-Studio-AI/discussions) |
| Fehler melden | [GitHub Issues](https://github.com/PCTestAdmin/ECU-Studio-AI/issues) |
| Sicherheitslücken | [SECURITY.md](https://github.com/PCTestAdmin/ECU-Studio-AI/blob/main/SECURITY.md) |

---

**English:** ECU Studio AI is an open-source Windows workbench for inspecting calibration maps and ECU/TCU data. Map detections are hypotheses with evidence types, not guaranteed matches. Checksum support is partial, OEM digital signatures are not verified, and **no flashing approval is provided**. Start with the [English README summary](https://github.com/PCTestAdmin/ECU-Studio-AI#readme) and the [latest release](https://github.com/PCTestAdmin/ECU-Studio-AI/releases/latest).

*Dokumentationsstand: 12. November 2026 · ECU Studio AI 1.20.0*