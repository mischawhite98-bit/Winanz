# Winanz

Winanz ist ein deutsches Haushalts- und Finanzprogramm. Du planst deinen Monat, liest Kontoauszüge ein und siehst, ob Plan und Wirklichkeit zusammenpassen. Deine Daten bleiben verschlüsselt auf deinem Rechner.

![Das Dashboard von Winanz mit erfundenen Beispieldaten](bilder/winanz.png)

## Herunterladen

Such dein Gerät und klick auf den Link daneben. Der Download startet sofort.

| Dein Gerät | Download | Anleitung |
| --- | --- | --- |
| **Windows** 10 oder 11 | [**Winanz für Windows laden**](https://github.com/mischawhite98-bit/Winanz/releases/download/v0.95.1/Winanz-0.95.1-Installation.exe) (106 MB) | [So geht es unter Windows](#windows) |
| **Mac** mit Apple-Chip (M1 oder neuer), ab macOS 14 | [**Winanz für den Mac laden**](https://github.com/mischawhite98-bit/Winanz/releases/download/v0.95.1/Winanz-0.95.1-Mac.dmg) (93 MB) | [So geht es auf dem Mac](#mac) |
| **iPhone und iPad** | Kein eigener Download, sie öffnen Winanz im Browser | [So geht es auf iPhone und iPad](#iphone-und-ipad) |

Die Anleitung gibt es auch [als PDF zum Speichern und Weitergeben](https://github.com/mischawhite98-bit/Winanz/raw/main/Winanz-Anleitung.pdf).

Beim ersten Start warnen Windows und Mac vor Winanz. Das ist normal: Winanz ist kostenlos und hat kein gekauftes Zertifikat. Lade es deshalb nur von dieser Seite.

## Windows

1. Lade [Winanz für Windows](https://github.com/mischawhite98-bit/Winanz/releases/download/v0.95.1/Winanz-0.95.1-Installation.exe). Hält der Browser Edge die Datei zurück, klick in der Liste der Downloads neben der Datei auf die drei Punkte, dann auf „Beibehalten“, „Mehr anzeigen“ und „Trotzdem beibehalten“.
2. Öffne die Datei im Ordner „Downloads“ mit einem Doppelklick.
3. Zeigt Windows „Der Computer wurde durch Windows geschützt“, klick auf „Weitere Informationen“ und dann auf „Trotzdem ausführen“.
4. Klick dich durch die Installation. Du brauchst keine Administratorrechte und musst nichts ändern.
5. Lass am Ende den Haken bei „Winanz starten“ und klick auf „Fertig stellen“. Später findest du Winanz im Startmenü.

Weiter geht es mit [dem ersten Start](#der-erste-start).

**Es gibt keinen Knopf „Trotzdem ausführen“?** Dann blockiert die „Intelligente App-Steuerung“ von Windows 11 das Programm. Schalte diesen Schutz bitte nicht ab. Winanz lässt sich auf diesem Rechner zurzeit nicht installieren.

## Mac

Ob dein Mac passt, siehst du oben links im Apple-Menü unter „Über diesen Mac“. Dort muss bei „Chip“ Apple M1 oder neuer stehen. Auf Macs mit Intel-Prozessor läuft Winanz nicht.

1. Lade [Winanz für den Mac](https://github.com/mischawhite98-bit/Winanz/releases/download/v0.95.1/Winanz-0.95.1-Mac.dmg) und öffne die Datei im Ordner „Downloads“ mit einem Doppelklick.
2. Ein Fenster geht auf. Zieh Winanz dort auf den Ordner „Programme“ daneben.
3. Öffne den Ordner „Programme“ und starte Winanz mit einem Doppelklick. Der Mac meldet, dass er das Programm nicht prüfen kann. Klick auf „Fertig“, nicht auf „In den Papierkorb legen“.
4. Öffne die Systemeinstellungen, wähle „Datenschutz & Sicherheit“ und blättere nach unten. Klick bei Winanz auf „Dennoch öffnen“ und bestätige mit deinem Mac-Passwort.
5. Zeigt Winanz oben „Einrichten und neu starten“, klick darauf. Danach funktionieren auch Updates.

Weiter geht es mit [dem ersten Start](#der-erste-start).

**„Dennoch öffnen“ ist nicht zu sehen?** Der Knopf erscheint erst, nachdem du Winanz einmal zu starten versucht hast. Wiederhole Schritt 3 und sieh dann noch einmal nach.

## iPhone und iPad

Für iPhone und iPad gibt es Winanz Web. Es läuft auf einem eigenen kleinen Server bei dir zu Hause, und deine Geräte öffnen es im Browser. Dafür brauchst du einen Rechner mit Ubuntu Server und jemanden, der sich damit ein wenig auskennt. Alles Weitere steht bei [Winanz Web](https://github.com/mischawhite98-bit/Winanz-Web).

Für einen einzelnen Windows-Rechner oder Mac brauchst du das nicht.

## Der erste Start

1. **Erst ausprobieren:** Klick auf „Demo ansehen“. Dort siehst du alle Funktionen mit erfundenen Daten, ohne Passwort.
2. **Eigenen Haushalt anlegen:** Klick auf „+ Neuer Haushalt“, gib ihm einen Namen und ein gutes Passwort.
3. **Notfallblatt erstellen:** Öffne „Einstellungen“, dann „Sicherheit“ und „Notfallblatt erstellen …“. Druck es aus und bewahre es sicher auf. Vergisst du dein Passwort und hast kein Notfallblatt, kommt niemand mehr an deine Daten, auch nicht der Entwickler.

Hilfe findest du in Winanz links unten unter „Fragen und Hilfe“.

## Updates

Auf Wunsch sieht Winanz einmal am Tag hier nach, ob es eine neue Version gibt. Installiert wird nur mit deiner Zustimmung und nur mit gültiger Unterschrift. Aus deinem Haushalt wird dabei nichts übertragen. Abschalten kannst du die Suche in den Einstellungen.

Alle Versionen stehen unter [Releases](https://github.com/mischawhite98-bit/Winanz/releases). Die Dateien `.winanz-update`, `.winanz-info` und `.tar.gz` braucht nur Winanz selbst.

Hier liegen die fertigen Programme. Der Quellcode von Winanz ist nicht öffentlich.

## Freie Software in Winanz

Winanz enthält freie Komponenten. Ihre Lizenztexte liegen jedem Paket bei, unter Windows im Ordner `Programm\lizenzen`, auf dem Mac in `Winanz.app/Contents/Resources/licenses`. Den Quellcode der wichtigsten Komponenten in den verwendeten Versionen findest du hier:

| Komponente | Lizenz | Quellcode |
| --- | --- | --- |
| Poppler 26.12.0 (liest PDF-Dateien, läuft als eigenes Programm) | GPL 2 oder 3 | [poppler.freedesktop.org](https://poppler.freedesktop.org/poppler-26.12.0.tar.xz) |
| Qt 6.12.1 (dynamisch gebunden) | LGPL 3 | [download.qt.io](https://download.qt.io/official_releases/qt/6.12/6.12.1/single/) |
| qpdf 12.4.4 | Apache 2.0 | [github.com/qpdf](https://github.com/qpdf/qpdf/releases/tag/v12.4.4) |
| libsodium | ISC | [github.com/jedisct1](https://github.com/jedisct1/libsodium) |
| OpenSSL 3.6.5 (ab Winanz 0.93.0) | Apache 2.0 | [github.com/openssl](https://github.com/openssl/openssl/releases/tag/openssl-3.6.5) |
| cpp-httplib 0.72.0 (ab Winanz 0.93.0) | MIT | [github.com/yhirose](https://github.com/yhirose/cpp-httplib/releases/tag/v0.72.0) |
| SQLite | gemeinfrei | [sqlite.org](https://sqlite.org/src) |

Die Bibliotheken unter Windows stammen aus MSYS2, Quellpakete und Bauanleitungen stehen je Komponente auf [packages.msys2.org](https://packages.msys2.org) und in `Windows-Komponenten.txt` im Paket. Die Bibliotheken für den Mac stammen aus conda-forge, die Bauanleitungen liegen unter [github.com/conda-forge](https://github.com/conda-forge).
