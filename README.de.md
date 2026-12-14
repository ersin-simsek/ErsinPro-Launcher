[English](README.md) | [Türkçe](README.tr.md) | [Deutsch](README.de.md)

# ErsinPro

Die Benutzeroberfläche meines Android-Projektors war langsam und enthielt Werbung. Da das Gerät nur begrenzte Hardware-Ressourcen hat, wollte ich einen einfachen, schlanken und werbefreien Startbildschirm entwickeln.

So entstand ErsinPro. Ich habe die Anwendung mit meinem Yasomi Optive X5 entwickelt und getestet. Das Gerät verwendet Android 9 und verfügt über 1 GB RAM. Die wichtigsten Ziele sind eine einfache Bedienung mit der Fernbedienung, die Organisation von Apps und eine gute Nutzbarkeit auf Geräten mit begrenzter Hardware.

![ErsinPro-Startbildschirm mit Fokus in der Unterhaltungsreihe](docs/media/home-v0.2.7-1080p.png)

*Englische Oberfläche auf einem Android-13-Emulator mit 1920 × 1080. Dieselbe Ansicht mit 1280 × 720: [Screenshot in 720p](docs/media/home-v0.2.7-720p.png). Namen und Symbole von Drittanbieter-Apps in den Screenshots gehören ihren Eigentümern und bedeuten keine Zusammenarbeit.*

**Java · Android SDK · Android 9 (API 28) und neuer · v0.2.7-alpha**

## Was die Anwendung tut

- Zwei Reihen — Unterhaltung und Apps und Werkzeuge — mit installierten App-Symbolen, Favoriten, eigener Reihenfolge und einem Fokusmodus ohne Ablenkungen.
- Bedienung per Fernbedienung: Oben/Unten zwischen Kopfbereich und Reihen, Links/Rechts innerhalb einer Reihe, OK zum Öffnen einer App oder der Einstellungen. Halte OK auf einer Karte gedrückt oder nutze **Einstellungen → Apps verwalten**, um Apps ein- oder auszublenden und zu sortieren.
- Englische, türkische und deutsche Oberfläche, auch für Daten und Begrüßungen.
- Die Einstellungen werden lokal gespeichert. Die App benötigt keine Internetberechtigung und führt keinen Hintergrunddienst aus.

## Tests auf echter Hardware

Ich habe ErsinPro auf meinem physischen Yasomi Optive X5 getestet (Android 9, ARMv7, 1 GB RAM, Fernbedienung) und HOME- und ActivityManager-Ereignisse mit ADB und Logcat verfolgt. v0.2.7-alpha startet früh über `BOOT_COMPLETED` / `LOCKED_BOOT_COMPLETED`, wenn der Speicher verfügbar ist; der reguläre Boot-Abschluss ist der Ersatzweg. Im aufgezeichneten Gerätetest blieb die App 120,3 Sekunden im Vordergrund; Einstellungen, FileManager und das Fokusverhalten mit Zurück wurden geprüft. Die mit demselben Schlüssel signierte Vorgänger-APK ist der Rückweg. Details: [Kompatibilität](docs/compatibility.md).

Auf demselben X5 sank die gemessene Zeit von der ersten Darstellung des Werkslaunchers bis zur ersten Darstellung von ErsinPro von ca. 91,9 s (v0.2.6-alpha) auf 3,627 s (v0.2.7-alpha). Das ist **nicht** die gesamte Einschalt- bis Startbildschirm-Zeit; diese wurde nicht gemessen. Eine Speicherstichprobe unter v0.2.6-alpha zeigte zu diesem Zeitpunkt etwa 36 MiB Gesamt-PSS. Methode und Grenzen: [Leistung](docs/performance.md).

## Build und Installation

Benötigt werden JDK 17, PowerShell 7, Android SDK Platform 34 und Build Tools 34.0.0. Setze `ANDROID_HOME` oder übergib `-SdkRoot` (unter Windows wird auch der Standardpfad von Android Studio geprüft).

```powershell
./tools/test.ps1
./tools/build.ps1 -Lint
```

Dadurch entsteht `build/ersinpro-debug.apk` mit einem beim ersten Build lokal erzeugten Debug-Schlüssel. Schlägt der Windows-Lint-Starter an einem Pfad mit Leerzeichen fehl, übergib mit `-LintJar` die Datei `lib/lint-classpath.jar` des SDK.

Zur Installation die APK auf einen USB-Stick kopieren und über den Dateimanager des Projektors öffnen; falls gefragt, die Installation aus dieser Quelle vorübergehend erlauben. ErsinPro aus der Werks-App-Liste starten und während der Tests die aktuelle HOME-Auswahl behalten. Updates an Ort und Stelle benötigen denselben Signaturschlüssel.

Für lokale UI-Tests einen kurzlebigen Emulator mit englischer Systemsprache verwenden: `./tools/test-ui.ps1 -Serial emulator-5554`. Die CI führt Build, Modelltests, Lokalisierungsprüfungen, Lint und Fernbedienungstests auf API 28 (720p) und API 33 (1080p) aus.

## Gut zu wissen

- Die Hersteller-Firmware kann die HOME-Taste weiterhin abfangen und ihren eigenen Launcher öffnen, auch wenn ErsinPro als HOME-App bevorzugt ist. Root oder Firmware-Änderungen sind nicht nötig.
- Bereits umgesetzt: Startbildschirm, Kategorien, Favoriten, Fokusmodus, Ein-/Ausblenden und Sortieren sowie das oben beschriebene frühe Startverhalten. Später geplant: Geräteprofile, Diagnose und adaptive Leistung. Siehe das [Änderungsprotokoll](CHANGELOG.md).

## Technische Dokumentation (Englisch)

- [Architektur](docs/architecture.md) · [Kompatibilität](docs/compatibility.md) · [Leistung](docs/performance.md) · [Veröffentlichungsprozess](docs/release.md)

## Mein Beitrag

Ich habe die Anforderungen und Designentscheidungen festgelegt, bei der Entwicklung KI-gestützte Werkzeuge genutzt und die Anwendung am physischen Projektor getestet und verbessert. ErsinPro wurde mit Unterstützung von OpenAI Codex entwickelt.

[Mitwirken](CONTRIBUTING.md) · [Apache License 2.0](LICENSE)
