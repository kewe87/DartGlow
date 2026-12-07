# Changelog

Alle nennenswerten Änderungen an DartGlow (bis 2.5.x: GoveeDarts). Format nach [Keep a Changelog](https://keepachangelog.com/de/1.1.0/), Versionen nach [SemVer](https://semver.org/lang/de/).

## [0.2.0] – 2026-12-07

### Neu
- **Fehlerbericht in drei Klicks** (*System › Fehlerbericht*): Aufzeichnung starten, Problem nachstellen, Bericht erstellen. Vorschau vor dem Teilen, dann speichern, kopieren oder direkt ein vorausgefülltes Issue auf GitHub öffnen
- **Anonymisierte Berichte:** Zugangsdaten (Home-Assistant-Token, Nanoleaf-Tokens, Lizenzschlüssel, Bestätigungs-ID) werden geschwärzt, der Benutzername verschwindet aus Pfaden, Geräte-IDs, MAC- und Seriennummern sowie IP-Adressen werden durch einheitliche Platzhalter ersetzt (Heimnetz-IPs bleiben als `[netz-1].23` nachvollziehbar)

### Geändert
- *Debug-Log* und *Diagnose speichern* sind im Fehlerbericht aufgegangen: Die Aufzeichnung schaltet das Debug-Log ein und nach dem Bericht wieder aus. Auch eine gespeicherte Diagnose ist jetzt anonymisiert

## [0.1.0] – 2026-12-01

### Geändert
- **Neue Versionszählung für die Entwicklungsphase:** DartGlow zählt ab jetzt mit 0.x. Die 1.0 wird die fertig entwickelte Version, die dann mit Lizenzschlüssel und kurzer Testphase aktiviert wird. Inhaltlich entspricht 0.1.0 der 2.11.0
- **Umstieg ohne Zutun:** Bereits installierte Versionen wechseln über das eingebaute Update automatisch auf 0.x (über die Umstiegsversion 2.11.1), die Einstellungen bleiben erhalten. Wer DartGlow bis dahin nicht startet, installiert 0.x einmal von Hand
- **Updater:** liest die Liste der Releases statt nur „Latest“ und kennt die alte und die neue Zählung, eine 0.x fällt nie auf eine 2.x zurück. `install.sh` installiert immer genau die Version seiner Release

*Versionen bis 2.11.1 stammen aus der alten Zählung.*

## [2.11.1] – 2026-12-01

### Geändert
- **Umstieg auf die neue Versionszählung:** In der Entwicklungsphase zählt DartGlow ab jetzt mit 0.x, die 1.0 wird die fertige Version. Diese Version enthält nur den dafür angepassten Updater und installiert danach automatisch die aktuelle 0.x – deine Einstellungen bleiben erhalten. Sonst identisch mit 2.11.0

## [2.11.0] – 2026-12-01

### Neu
- **X01 lokal mitrechnen** (*Spiel*): DartGlow zählt aus den einzelnen Darts den Rest und erkennt Bust, Double-Out, Checkout-Spannung und Leg/Match – rein lokal aus dem Board Manager, ohne Cloud und ohne Login. Start 301/501/701, Double-Out und First-to-N einstellbar. Bei aktivem X01-Modus sind die Spielstand-Events (Bust, Leg/Match gewonnen, High Finish, Checkout) wieder frei. Auf der Statusseite zeigt ein kleines Scoreboard Rest und Legs je Spieler
- **Streak-Effekte:** Drei 180er in Folge, High Finish und der Nine-Darter (501 in 9) lösen eine eigene Effekt-Sequenz aus
- **Ambient-Modus** (*Spiel*): statt statischem Grundlicht läuft im Leerlauf eine ruhige Animation (Regenbogen, Atmen, Kerzen). Endet sofort beim ersten Dart oder in der Ruhezeit
- **Home-Assistant-Brücke** (*Geräte › Home Assistant*): `light.*`-Entities aus Home Assistant einhängen und wie Govee/WLED/Nanoleaf ansteuern. Nötig sind Adresse und ein langlebiger Zugriffstoken
- **Entwicklungsversion mit begrenzter Laufzeit:** Während der Entwicklung läuft jede Version bis zu einem festen Datum – diese **bis einschließlich 28.02.2027**. Neue Versionen verlängern die Laufzeit und kommen über das eingebaute Update. Hinweis-Banner und Tageszähler erscheinen erst zwei Wochen vor Ablauf. Die Eingabe eines Lizenzschlüssels ist vorerst eingeklappt (*System › Laufzeit*); Schlüssel und kurze Testphase kommen mit der fertigen Version
- **Haftungsausschluss beim ersten Start:** DartGlow zeigt einmalig einen Haftungsausschluss (Gewährleistung, Haftung, Lichtempfindlichkeit bei Blitzeffekten, Dienst/Firewall, keine offizielle Software, Lizenz), dem zugestimmt werden muss. Bis dahin steuert DartGlow keine Lichter – auch bestehende Installationen fragen nach dem Update einmal nach

### Behoben
- **Schnell aufeinanderfolgende Events:** Löst ein Effekt den nächsten ab (z. B. Dart 3, Aufnahme und Checkout fast gleichzeitig), bleibt der Echtzeit-Modus jetzt an, statt dazwischen aus- und wieder eingeschaltet zu werden – dieses Hin und Her hat die Govee-Firmware oft verschluckt, der Streifen hing oder zeigte den falschen Effekt. Events, die innerhalb von ~80 ms kommen, werden zusammengefasst: Es läuft nur der letzte statt jeder kurz an
- Der Fortschrittsbalken beim Update war unsichtbar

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

### Geändert
- **Testphase mit Ablaufdatum:** Diese Version arbeitet bis einschließlich 28.02.2027. 14 Tage vorher erscheint ein Hinweis, danach steuert DartGlow keine Lichter mehr. Oberfläche, Einstellungen und das eingebaute Update funktionieren weiter, damit eine neue Version installiert werden kann
- **Neue Lizenz:** DartGlow ist jetzt Freeware für private und nichtkommerzielle Nutzung (siehe LICENSE)

### Behoben und neu (seit 2.6.1)
- **Segment-Effekte über den Echtzeit-Modus:** Lauflicht, Füllen und Segment-Regenbogen zeigen mit eingeschaltetem Echtzeit-Modus eine eigene Farbe pro Zone
- **Sicherung der Einstellungen vor jedem Update:** Das Update tauscht nur die EXE. Zusätzlich liegt danach eine Kopie `DartGlow.json.vor-<alte Version>` neben der Konfiguration

## [2.6.1] – 2026-11-29

### Behoben
- **Echtzeit-Modus kam nicht an:** Die Govee-Firmware verwirft Befehle, die zu dicht aufeinander folgen. Ein- und Ausschalten des Echtzeit-Modus laufen jetzt mit Pausen, der Ausschaltbefehl geht doppelt raus (sonst blieb der Streifen im Echtzeit-Modus hängen und reagierte auf nichts mehr), der Modus wird alle zwei Sekunden erneuert und es gehen höchstens ~20 Bilder pro Sekunde raus. Die Farbe wird auf die eingestellte Segmentanzahl verteilt (sonst 10 Zonen wie bei Govee DreamView)

### Neu
- **Echtzeit-Protokoll pro Gerät:** B0 (DreamView) oder B4 (DreamView 2, neuere Modelle), dazu ein **Testen**-Knopf unter *Geräte*: Rot, Grün, Blau, dann ein kurzes Stroboskop, jeder Schritt im Log

## [2.6.0] – 2026-11-29

### Geändert
- **Neuer Name: DartGlow** (vorher GoveeDarts). Repository, Programm, Setup, Dienst und Dateien heißen jetzt DartGlow. Bestehende Installationen werden übernommen: Das eingebaute Update funktioniert wie gewohnt, `GoveeDarts.json` wird beim Start zu `DartGlow.json`, Autostart und Dienst laufen weiter (ein vorhandener Dienst behält intern seinen Namen und wird erst beim nächsten Einrichten ersetzt). Das Setup aktualisiert eine vorhandene Installation im bisherigen Ordner und räumt alte Verknüpfungen auf
- **„Licht zwischen den Effekten“ ist jetzt eine globale Einstellung unter *System*** statt im Editor der einzelnen Events

## [2.5.2] – 2026-11-29

### Neu
- **Statusseite zeigt groß, was gerade passiert ist:** erkanntes Event (z. B. „Triple 20 (60)“), der gespielte Effekt mit seiner Farbe, die laufende Aufnahme und wie lange es her ist – gut lesbar auch von Weitem, auf Deutsch oder Englisch
- **Grundlicht „Vorheriger Zustand“:** Nach jedem Effekt kehrt der Streifen wahlweise zu einer festen Farbe zurück, geht aus oder nimmt den Zustand von vor der Session wieder an (*Events & Effekte › Grundlicht zwischen den Events*)

## [2.5.1] – 2026-11-29

Erste öffentliche Version (folgt auf die Testversionen bis 2.5.0).

### Funktionen
- **Würfe direkt vom Autodarts Board Manager:** GoveeDarts liest den lokalen Board Manager (Port 3180) ohne Login und ohne Zusatzsoftware und erkennt jeden Dart (Feld, Double, Triple, Bull, Daneben, eigene Felder wie T19), die Summe der Aufnahme (180, 140+, 100+ …) und das Ziehen der Darts. Gelesen werden das Format von Board Manager 1.x/2.0 und das flache Format von 2.1 (`segmentName`, `segmentNumber`, `bed`). Das Debug-Log zeigt den kompletten Rohzustand und was GoveeDarts daraus liest. Spielstand-Events (Bust, Checkout, Leg/Match gewonnen, Spielerwechsel) sind angelegt und kommen mit der geplanten Anbindung an die Autodarts-Cloud
- **Govee LAN API:** Geräte-Suche über alle Netzwerkkarten, Status, Steuerung per UDP, ohne Cloud und ohne Konto
- **15 Effekte, 25 Vorlagen, Baukasten:** mehrere Effekte nacheinander, Verzögerung, Live-Vorschau, eigene Vorlagen
- **Echtzeit-Modus (experimentell):** schnelle Effekte wie Stroboskop über den LAN-Echtzeit-Modus, Farben wechseln ohne Überblenden
- **Segmente (experimentell):** Lauflicht, Füllen und Segment-Regenbogen für RGBIC-Streifen wie den Govee Neon
- **Spielerfarben, Gruppen, Ruhezeit, Profile** (Export/Import)
- **Session-Logik:** Das erste Event übernimmt den Streifen, am Ende wird der vorherige Zustand wiederhergestellt
- **Statusseite:** Gesamturteil und die ganze Kette mit Ampeln (Board Manager, Events, Govee-Geräte, Session), dazu die laufende und die letzte Aufnahme
- **Debug-Log und Diagnose-Datei** für die Fehlersuche
- **Setup und portabel**, optional als **Windows-Dienst** mit Autostart, **Tray-Symbol**, Oberfläche auf **Deutsch und Englisch**
- **Eingebauter Updater:** prüft die GitHub-Releases, verifiziert per SHA-256 und tauscht die EXE nach einem Probelauf aus
