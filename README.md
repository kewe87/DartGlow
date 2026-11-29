**Deutsch** | [English](#english)

<p align="center"><img src="docs/banner.png" alt="DartGlow" width="760"></p>

<p align="center">
  <b>Dein LED-Streifen spielt mit.</b><br>
  <i>Your LED strip joins the game.</i>
</p>

<p align="center">
  <a href="https://github.com/kewe87/DartGlow/releases/latest"><img src="https://img.shields.io/github/v/release/kewe87/DartGlow?label=release" alt="Release"></a>
  <img src="https://img.shields.io/badge/license-Freeware%20(privat)-blue" alt="Freeware für private Nutzung">
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0078D4" alt="Windows 10 | 11"> <img src="https://img.shields.io/badge/Linux-x64%20%7C%20ARM-FCC624" alt="Linux x64 | ARM">
</p>

<p align="center"><img src="docs/screenshot-events.png" alt="DartGlow: Events und Effekte" width="820"></p>

> _DartGlow ist kein offizielles Produkt von Govee, Nanoleaf, Autodarts oder Winmau und steht in keiner Verbindung zu ihnen. Markennamen dienen nur zur Beschreibung der Kompatibilität._

---

<a id="deutsch"></a>

## Deutsch

Eine 180 bringt den Regenbogen, ein Bust lässt es rot blinken, das Bullseye schaltet das Blaulicht an. DartGlow verbindet **Autodarts** mit deinen LEDs – **Govee**, **WLED** oder **Nanoleaf**: Jeder Wurf wird zum Lichteffekt. Gesteuert wird lokal im Heimnetz, ohne Cloud, ohne Konto und ohne Home Assistant.

### Funktionen

- **Windows und Linux:** `DartGlow-Setup.exe` installiert ohne Admin-Rechte, `DartGlow.exe` läuft ohne Installation, optional als **Windows-Dienst mit Autostart**. Unter Linux (x64, Raspberry Pi mit ARM) als systemd-Dienst, mit Installer in einer Zeile
- **Updates eingebaut:** DartGlow schaut in den GitHub-Releases nach neuen Versionen und aktualisiert sich per Klick oder automatisch, geprüft per SHA-256
- **Govee, WLED und Nanoleaf:** Govee über die LAN API, WLED über JSON-API und UDP-Echtzeit, Nanoleaf über die OpenAPI mit External Control (eine Farbe pro Panel)
- **Geräte finden per Klick:** Discovery über alle Netzwerkkarten. Ausgelesen werden Modell, IP, Device-ID, Firmware und Live-Zustand, gefundene Streifen hängst du direkt ein
- **Direkt am Board Manager:** DartGlow liest die Würfe vom lokalen Autodarts Board Manager (Port 3180), ohne Login und ohne Zusatzsoftware
- **Events und eigene Felder:** einzelne Darts (Bullseye, Single Bull, Triple 20, Double, Triple, Daneben), Aufnahmen (180, 140+, 100+, 60+, 26, 0) und Darts ziehen, dazu beliebige Felder wie T19 oder D16. Spielstand-Events (Bust, Checkout, Leg/Match gewonnen) kommen mit der geplanten Anbindung an die Autodarts-Cloud
- **Spielerfarben:** Jeder Spieler hat seine Farbe. DartGlow zählt mit: Jedes Ziehen der Darts ist ein Spielerwechsel, auf der Statusseite lässt sich korrigieren
- **15 Effekte und 25 Vorlagen:** Farbe, Blitz, Blinken, Stroboskop, Pulsieren, Herzschlag, Farbverlauf, Flackern, Regenbogen, Disco … mit Live-Vorschau. Mit dem **Baukasten** laufen mehrere Effekte nacheinander, eine **Verzögerung** passt das Licht z. B. an eine Sprachansage an
- **Segmente:** Lauflicht, Füllen und Segment-Regenbogen für RGBIC-Streifen wie den Govee Neon, für WLED (verteilt auf alle LEDs) und Nanoleaf (eine Farbe pro Panel)
- **Gruppen, Ruhezeit, Profile:** Effekte nur auf bestimmten Geräten, abends gedimmt ohne Blitze, Einstellungen als Datei teilen
- **Tray-Symbol und Englisch:** Symbol neben der Uhr (auch im Dienstmodus), Oberfläche auf Deutsch oder Englisch
- **Statusseite und Diagnose:** auf einen Blick, ob die ganze Kette arbeitet; Debug-Log und Diagnose-Datei für die Fehlersuche
- **Nur aktiv, wenn gespielt wird:** Das erste Event übernimmt den Streifen. Endet Autodarts oder kommt eine Weile nichts, stellt DartGlow den **vorherigen Zustand** wieder her
- **Lokal und sicher:** Die Oberfläche lauscht nur auf `127.0.0.1`, die API ist gegen fremde Webseiten geschützt (CSRF/DNS-Rebinding)

<p align="center">
  <img src="docs/screenshot-devices.png" alt="Geräte" width="410">
  <img src="docs/screenshot-templates.png" alt="Vorlagen" width="410">
</p>
<p align="center">
  <img src="docs/screenshot-board.png" alt="Board Manager" width="410">
  <img src="docs/screenshot-system.png" alt="System" width="410">
</p>

### Schnellstart

1. Aus den [Releases](https://github.com/kewe87/DartGlow/releases/latest) entweder **`DartGlow-Setup.exe`** ausführen (installiert nach `%LOCALAPPDATA%\Programs\DartGlow`, mit Startmenü-Eintrag und Deinstallation) oder **`DartGlow.exe`** portabel in einen festen Ordner legen, z. B. `C:\Tools\DartGlow\`
2. **Govee:** in der Govee Home App beim Streifen **LAN Control** einschalten. **WLED** braucht nichts extra. **Nanoleaf** wird nach der Suche einmal gekoppelt (Ein-Taste 5–7 s halten, dann *Koppeln*)
3. `DartGlow.exe` starten. Die Oberfläche öffnet sich als eigenes Fenster. Bei der Windows-Firewall **private Netzwerke** erlauben
4. **Geräte → Im LAN suchen**. Ein einzelner Govee-Streifen wird automatisch eingehängt, WLED und Nanoleaf hängst du per Schalter ein
5. **Board Manager:** Läuft Autodarts auf demselben PC, passt `127.0.0.1:3180` schon. Sonst die IP des Autodarts-Rechners eintragen und verbinden
6. **System → Als Windows-Dienst installieren**: Ab jetzt läuft DartGlow mit Windows, du startest nur noch Autodarts

### Linux und Raspberry Pi

DartGlow läuft auch unter Linux, ideal direkt auf dem Raspberry Pi, auf dem Autodarts läuft. Es gibt Builds für **x64** (`DartGlow-linux-amd64`), **ARM 64 Bit** (`DartGlow-linux-arm64`, Raspberry Pi 3/4/5 mit 64-Bit-System) und **ARM 32 Bit** (`DartGlow-linux-arm`, ältere Pis und 32-Bit-Systeme). Der Installer erkennt das System selbst, richtet den Dienst `dartglow` (systemd) ein und macht die Oberfläche im Heimnetz erreichbar:

```bash
curl -fsSL https://github.com/kewe87/DartGlow/releases/latest/download/install.sh | sudo sh
```

Danach die Oberfläche von einem beliebigen Gerät im Heimnetz öffnen: `http://<IP-des-Pi>:8317`. Mit `sh -s -- --local` bleibt sie nur auf dem Gerät selbst erreichbar, `sh -s -- --uninstall` entfernt DartGlow wieder. Den Befehl erneut auszuführen aktualisiert, die Einstellungen in `/opt/dartglow/DartGlow.json` bleiben erhalten. Updates gehen auch über *System › Updates*.

### So funktioniert's

```
Autodarts Board Manager ──(HTTP, :3180)──► DartGlow ──(LAN)──► Govee · WLED · Nanoleaf
```

DartGlow fragt alle 250 ms den Zustand des Board Managers ab und macht daraus Events: jeder Dart, die Aufnahme nach drei Darts und das Ziehen der Darts. Spiel-Events wie Bust oder Leg gewonnen berechnet Autodarts in der Cloud. Dafür ist als nächster Schritt eine direkte Anbindung an Autodarts geplant.

Nach jedem Effekt geht der Streifen zurück ins **Grundlicht**. Die Dauer stellst du pro Event ein (0,5–20 s). Bei Farbe/Aus bedeutet 0 „bis zum nächsten Event halten“.

### Netzwerk und Datenschutz

| Verbindung | Wohin | Wozu |
|---|---|---|
| TCP `127.0.0.1:8317` | nur lokal | Oberfläche und API |
| UDP 4001 / 4002 / 4003 | Govee-Geräte im LAN | Suche, Status, Steuerung |
| HTTP `127.0.0.1:3180` (oder eingetragene Adresse) | Autodarts Board Manager | Würfe |
| HTTP 80, UDP 21324 | WLED im LAN | Status, Farbe, Echtzeit |
| HTTP 16021, UDP 60222, SSDP 1900 | Nanoleaf im LAN | Suche, Status, Echtzeit |
| HTTPS `api.github.com`, `github.com` | GitHub | Update-Prüfung für DartGlow (abschaltbar unter *System*) |

Bei der Update-Prüfung fragt DartGlow nur die neueste Release bei GitHub ab und schickt dabei keine eigenen Daten mit. Es gibt keine Telemetrie und keinen Autodarts-Login.

### Kommandozeile

| Aufruf | Wirkung |
|---|---|
| `DartGlow.exe` | Starten und Oberfläche öffnen. Läuft schon eine Instanz oder der Dienst, öffnet sich nur die Oberfläche |
| `DartGlow.exe --background` | Starten ohne Oberfläche (Autostart) |
| `DartGlow.exe install` / `uninstall` | Dienst installieren/entfernen, inkl. Firewall-Regel (Admin) |
| `DartGlow.exe version` | Version ausgeben |

Konfiguration und Log liegen neben der EXE (`DartGlow.json`, `DartGlow.log`). Das gilt auch für die Setup-Version.

### Updates

Unter *System › Updates* siehst du, ob es eine neue Version gibt. **Jetzt aktualisieren** lädt `DartGlow.exe` aus der neuesten Release, vergleicht sie mit `SHA256SUMS.txt`, startet sie einmal zur Probe und tauscht erst dann die laufende EXE aus. Danach startet DartGlow neu, als Dienst genauso. Mit *Updates automatisch installieren* passiert das ohne Klick, aber nie während einer laufenden Session. Die Einstellungen bleiben erhalten.

### Fehlerbehebung

- **Keine Geräte gefunden:** LAN Control aktiv? Firewall erlaubt? Gleiches Netz, kein Gast-WLAN? Notfalls die IP manuell eintragen
- **„Port 4002 belegt“:** Ein anderes Govee-Tool läuft (Govee Desktop, govee2mqtt …)
- **Keine Verbindung zum Board Manager:** Läuft Autodarts? Öffnet sich `http://127.0.0.1:3180` im Browser? Läuft Autodarts auf einem anderen Rechner (z. B. Raspberry Pi), dessen IP unter *Board Manager* eintragen
- **Events kommen nicht an:** Unter *System* das *Debug-Log* einschalten, ein paar Darts werfen und die *Diagnose* exportieren
- **Effekte ruckeln:** Govee-Controller schaffen etwa 10 Befehle pro Sekunde. Dann das *Tempo* senken oder den Echtzeit-Modus einschalten
- **WLED wird nicht gefunden:** Gesucht wird im eigenen Netz (/24). Liegt WLED in einem anderen Netz, die IP manuell eintragen. Unter WLED *Sync Interfaces* muss der Empfang von UDP-Realtime erlaubt sein (Standard)
- **Nanoleaf koppelt nicht:** Die Ein-Taste am Controller 5–7 Sekunden halten, bis die LEDs blinken, dann innerhalb von 30 Sekunden *Koppeln* klicken
- **Stroboskop zu langsam oder Segment-Effekte zeigen nur eine Farbe:** Unter *Geräte* den **Echtzeit**-Modus einschalten und mit *Testen* prüfen. Zeigt der Test nichts, das Protokoll von B0 auf B4 stellen. Der Echtzeit-Modus ist der, den auch Govee DreamView nutzt, und klappt nicht bei jedem Modell

### Feedback

Fehler und Ideen gerne als [Issue](https://github.com/kewe87/DartGlow/issues). Sicherheitslücken bitte nach [SECURITY.md](SECURITY.md) melden.

---

<a id="english"></a>

## English

A 180 brings the rainbow, a bust flashes red, the bullseye switches on the police lights. DartGlow connects **Autodarts** to your LEDs – **Govee**, **WLED** or **Nanoleaf** – and turns every throw into a light effect. Everything runs locally on your home network: no cloud, no account, no Home Assistant.

### Features

- **Setup or portable:** `DartGlow-Setup.exe` installs without admin rights, `DartGlow.exe` runs without installing; no runtime needed, optionally runs as a **Windows service with autostart**
- **Built-in updates:** checks the GitHub releases and updates with one click or automatically, verified with SHA-256
- **One-click discovery** across all network adapters, reads model, IP, device ID, firmware and live state
- **Straight from the Board Manager:** reads throws from the local Autodarts Board Manager (port 3180), no sign-in, no extra software
- **Events plus custom fields** (single darts, doubles, triples, bull, three-dart scores, takeout, any field like T19; game-state events such as bust or leg won come with the planned Autodarts cloud link), **Govee, WLED and Nanoleaf** support, **15 effects and 25 templates** with a live preview, a **sequence builder** and a **delay** (e.g. to match a voice announcement)
- **Player colors:** every player has a color; DartGlow counts along (every takeout switches player), correctable on the status page
- **Segments:** chase, fill and segment rainbow for RGBIC strips such as the Govee Neon, for WLED (spread across all LEDs) and Nanoleaf (one color per panel)
- **Groups, quiet hours, profiles, tray icon** and an **English UI**
- **Status page and diagnostics:** see at a glance whether the whole chain works; debug log and diagnostics file for troubleshooting
- **Only active while you play:** the first event takes over the strip; when Autodarts stops or nothing happens for a while, the **previous state is restored**
- **Local and safe:** the UI listens on `127.0.0.1` only, the API is protected against foreign websites

### Quick start

1. From the [releases](https://github.com/kewe87/DartGlow/releases/latest), either run **`DartGlow-Setup.exe`** (installs to `%LOCALAPPDATA%\Programs\DartGlow`) or put the portable **`DartGlow.exe`** into a permanent folder
2. **Govee:** enable **LAN Control** in the Govee Home app. **WLED** needs nothing extra. **Nanoleaf:** pair once after the search (hold the power button 5–7 s, then *Pair*)
3. Start `DartGlow.exe` and allow **private networks** in the Windows firewall prompt
4. **Devices → Search LAN**; a single Govee strip is attached automatically, WLED and Nanoleaf you attach with the switch
5. **Board Manager:** if Autodarts runs on the same PC, `127.0.0.1:3180` already fits; otherwise enter the IP of the Autodarts machine
6. **System → Install as Windows service**: from now on you only start Autodarts

### Linux and Raspberry Pi

DartGlow also runs on Linux, ideally right on the Raspberry Pi that runs Autodarts. Builds for **x64**, **ARM 64-bit** (Raspberry Pi 3/4/5 with a 64-bit OS) and **ARM 32-bit**. The installer detects the system, sets up the `dartglow` systemd service and makes the UI reachable on your home network:

```bash
curl -fsSL https://github.com/kewe87/DartGlow/releases/latest/download/install.sh | sudo sh
```

Then open `http://<pi-ip>:8317` from any device on your network. `sh -s -- --local` keeps the UI local, `sh -s -- --uninstall` removes DartGlow. Running the command again updates; your settings in `/opt/dartglow/DartGlow.json` are kept.

The UI follows the Windows language (German or English). Network use: UI/API on `127.0.0.1:8317`, Govee LAN API on UDP 4001–4003, WLED (HTTP, UDP 21324), Nanoleaf (HTTP 16021, UDP 60222, SSDP), Autodarts Board Manager via HTTP on port 3180, and GitHub for the update check (can be turned off under *System*). No telemetry, no Autodarts sign-in.

Updates: *System › Updates* downloads `DartGlow.exe` from the latest release, checks it against `SHA256SUMS.txt`, test-runs it and only then replaces the running EXE and restarts, as a service too. Automatic installs never happen during a running session.

---

## Credits

Drittanbieter-Komponenten und ihre Lizenzen / Third-party components and their licenses: [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

## Gefällt dir DartGlow? / Like DartGlow?

Dann freue ich mich über einen ⭐ auf [GitHub](https://github.com/kewe87/DartGlow). Das hilft anderen, das Projekt zu finden. Fehler und Ideen gerne als [Issue](https://github.com/kewe87/DartGlow/issues).

Then I'd be happy about a ⭐ on [GitHub](https://github.com/kewe87/DartGlow). It helps others find the project. Bugs and ideas are welcome as [issues](https://github.com/kewe87/DartGlow/issues).

## Lizenz / License

Copyright © 2026 **kewe87**. Alle Rechte vorbehalten. DartGlow ist **kostenlos für private und nichtkommerzielle Nutzung**. Kommerzielle Nutzung, Verkauf, Weitergabe und Zurückentwickeln sind nicht erlaubt, Details in der [LICENSE](LICENSE). Für eine kommerzielle Lizenz bitte über ein [Issue](https://github.com/kewe87/DartGlow/issues) melden.

**Testphase:** Jede Version hat ein eingebautes Ablaufdatum (die aktuelle läuft bis zum 28.02.2027). Danach steuert sie keine Lichter mehr, bis eine neue Version installiert ist. Das eingebaute Update funktioniert auch nach Ablauf.

DartGlow is **free for personal and non-commercial use**. Commercial use, selling, redistribution and reverse engineering are not allowed, see [LICENSE](LICENSE). **Test phase:** every version has a built-in expiry date (the current one runs until 28 Feb 2027); after that it no longer controls any lights until a new version is installed. The built-in update keeps working.

## Name und Logo / Name and logo

„DartGlow“ und das Logo stehen für das Projekt von kewe87. / "DartGlow" and the logo stand for the project by kewe87.

## Haftungsausschluss / Disclaimer

**Deutsch:** DartGlow wird ohne jegliche Gewährleistung bereitgestellt (siehe [LICENSE](LICENSE)). Govee-Geräte werden über die offizielle Govee LAN API gesteuert, die Würfe kommen vom lokalen Autodarts Board Manager. Die Nutzung erfolgt auf eigenes Risiko. Soweit gesetzlich zulässig, wird keine Haftung für Schäden oder Datenverlust übernommen. Die Haftung für Vorsatz, grobe Fahrlässigkeit sowie für die Verletzung von Leben, Körper oder Gesundheit bleibt unberührt. Stroboskop- und Blinkeffekte können bei fotosensiblen Menschen Anfälle auslösen. Bitte dann auf ruhige Effekte ausweichen. Auf Wunsch installiert DartGlow einen Windows-Dienst mit Systemrechten und eine Firewall-Regel. Beides lässt sich unter *System* wieder entfernen. DartGlow ist kein offizielles Produkt von Govee, Nanoleaf, Autodarts oder Winmau und steht in keiner Verbindung zu ihnen. Marken und Produktnamen gehören ihren jeweiligen Inhabern.

**English:** DartGlow is provided without any warranty (see [LICENSE](LICENSE)). Govee devices are controlled through the official Govee LAN API; throws come from the local Autodarts Board Manager. Use at your own risk. To the extent permitted by law, no liability is accepted for damage or data loss. Liability for intent, gross negligence and injury to life, body or health remains unaffected. Strobe and flashing effects can trigger seizures in photosensitive people; please use calm effects in that case. If you ask it to, DartGlow installs a Windows service with system rights and a firewall rule; both can be removed under *System*. DartGlow is not an official product of, and not affiliated with, Govee, Nanoleaf, Autodarts or Winmau. Trademarks belong to their respective owners.
