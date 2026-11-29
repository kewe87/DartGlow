# Changelog

## [2.9.0] – 2026-11-29

### Neu
- **WLED und Nanoleaf:** Neben Govee steuert DartGlow jetzt auch WLED-Controller und Nanoleaf (Light Panels, Canvas, Shapes, Elements, Lines). Beide werden bei *Geräte › Im LAN suchen* gefunden oder per IP eingetragen. Nanoleaf einmal koppeln (Ein-Taste 5–7 s halten, dann *Koppeln*). Schnelle Effekte und Segment-Effekte laufen bei WLED über den UDP-Echtzeit-Modus, bei Nanoleaf über External Control mit einer Farbe pro Panel

### Geändert
- **Nur Events, die wirklich auslösen:** Spielstand-Events (Leg/Match gestartet und gewonnen, Bust, High Finish, Checkout, über dem Schnitt) sind ausgeblendet, bis die Anbindung an die Autodarts-Cloud kommt. Deine Einstellungen dafür bleiben gespeichert

### Behoben
- Eine erneute Gerätesuche hat Gruppe, Segmente und Echtzeit-Einstellungen eines bekannten Geräts zurückgesetzt. Sie bleiben jetzt erhalten

## [2.8.0] – 2026-11-29

### Neu
- **Linux und Raspberry Pi:** Builds für x64, ARM 64 Bit (Raspberry Pi 3/4/5) und ARM 32 Bit. Installation, Update und Deinstallation mit einer Zeile (`install.sh`), DartGlow läuft dann als systemd-Dienst `dartglow`. Das eingebaute Update funktioniert auch unter Linux
- **Oberfläche im Netzwerk erreichbar** (*System › Oberfläche*): für einen Raspberry Pi oder PC ohne Bildschirm. Der Linux-Installer schaltet das ein, mit `--local` bleibt es aus. Schutz gegen fremde Webseiten bleibt aktiv
- **Spielerwechsel ohne Cloud:** DartGlow zählt mit – jedes Ziehen der Darts ist ein Spielerwechsel, nach dem letzten Spieler ist wieder Spieler 1 dran. Die Anzahl der Spieler stellst du unter *System › Spielerfarben* ein, auf der Statusseite lässt sich mit ◀ ▶ korrigieren

## [2.7.0] – 2026-11-29

Erste Version als Freeware.

- **Würfe direkt vom Autodarts Board Manager** (Port 3180), ohne Login und ohne Zusatzsoftware: jeder Dart, Felder, Aufnahme-Summe, Darts ziehen
- **Govee LAN API:** Geräte-Suche, Status und Steuerung lokal im Netz, ohne Cloud und ohne Konto
- **Echtzeit-Modus** (wie Govee DreamView) für schnelle Effekte wie Stroboskop und für Segment-Effekte mit einer Farbe pro Zone, Protokoll B0/B4 mit Test-Knopf
- **15 Effekte, 25 Vorlagen, Baukasten**, Spielerfarben, Gruppen, Ruhezeit, Profile
- **Statusseite** mit großer Anzeige des letzten Events und Effekts, Debug-Log und Diagnose
- **Licht zwischen den Effekten:** feste Farbe, aus oder vorheriger Zustand
- **Setup oder portabel**, optional als Windows-Dienst, Tray-Symbol, Deutsch und Englisch
- **Eingebautes Update** mit SHA-256-Prüfung, Einstellungen bleiben erhalten (mit Sicherung)
- **Testphase:** Diese Version arbeitet bis einschließlich 28.02.2027, danach steuert sie keine Lichter mehr, bis eine neue Version installiert ist
