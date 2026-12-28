# Changelog

Alle nennenswerten Änderungen an der Kundida Toolbox werden in dieser Datei dokumentiert.

Das Format orientiert sich an [Keep a Changelog](https://keepachangelog.com/de/1.1.0/),
und das Projekt folgt [Semantic Versioning](https://semver.org/lang/de/).

## [Unveröffentlicht]

## [1.0.1] – 2026-12-28

### Behoben
- Apps, deren Paket anders geschrieben ist als der Download oder der Katalogname
  (Kundida Multitool, Kundida Social, Bifröst), galten nach der Installation weiter
  als nicht installiert.

## [1.0] – 2026-11-15

### Neu
- **Menüleisten-App** für alle Kundida-Apps: installierte und verfügbare Apps auf
  einen Blick, mit Suche und kurzer Beschreibung unter jedem Namen.
- **Installieren mit einem Klick** von download.kundida.de: Download mit
  Fortschritt, SHA-256-Prüfung, Entpacken und Prüfung der Developer-ID-Signatur,
  danach Ablage in „Programme“ oder „Benutzer-Programme“.
- **Updates erkennen und installieren:** Vergleich über die Build-Nummer im
  Sparkle-Appcast; laufende Apps werden auf Wunsch beendet, die alte Version
  wird erst ersetzt, wenn die neue vollständig vorliegt.
- **Neuerungen** je App aus Appcast, App Store oder GitHub-Release.
- **App-Store-Apps** (Perun, Chronorius, Bifröst) mit Version und Update-Hinweis;
  Installation und Updates über den App Store.
- **Kostenlose Tools von GitHub** (Save the Date, Schredder): Installation aus dem
  neuesten Release mit SHA-256-Prüfung gegen die Angabe von GitHub.
- **Öffnen, Im Finder zeigen, Deinstallieren** (in den Papierkorb).
- **Selbstaktualisierung** über Sparkle, wie bei Forseti.
- **Einstellungen:** Beim Anmelden starten, regelmäßige Update-Prüfung,
  Installationsort, Download-Quelle (auch lokaler Ordner).

### Behoben
- Die Menüleiste zeigte Updates an, obwohl die Apps bereits aktuell waren:
  Installierte Versionen werden jetzt beim Öffnen des Fensters, beim Starten
  und Beenden von Apps, nach dem Ruhezustand und minütlich neu eingelesen.
- Veröffentlichungsdaten in den Details auf Deutsch („21. November 2026“).
