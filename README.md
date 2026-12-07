**English** | [Deutsch](#deutsch)

<p align="center"><img src="docs/banner.png" alt="DartGlow" width="760"></p>

<p align="center">
  <b>Your LED strip joins the game.</b><br>
  <i>Dein LED-Streifen spielt mit.</i>
</p>

<p align="center">
  <a href="https://github.com/kewe87/DartGlow/releases/latest"><img src="https://img.shields.io/github/v/release/kewe87/DartGlow?label=version" alt="Version"></a>
  <img src="https://img.shields.io/badge/license-free%20for%20personal%20use-blue" alt="Free for personal use">
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0078D4" alt="Windows 10 | 11"> <img src="https://img.shields.io/badge/Linux-x64%20%7C%20ARM-FCC624" alt="Linux x64 | ARM">
</p>

<p align="center"><img src="docs/screenshot-events.png" alt="DartGlow: events and effects" width="820"></p>

> _DartGlow is not an official product of, and not affiliated with, Govee, WLED, Nanoleaf, Home Assistant, Autodarts or Winmau. Brand names are only used to describe compatibility._

---

<a id="english"></a>

## English

A 180 brings the rainbow, a bust flashes red, the bullseye switches on the police lights. DartGlow connects **Autodarts** to your LEDs – **Govee**, plus **WLED**, **Nanoleaf** and **Home Assistant** (experimental) – and turns every throw into a light effect. Everything runs locally on your home network: no cloud, no account.

### Features

- **Windows and Linux:** `DartGlow-Setup.exe` installs without admin rights, `DartGlow.exe` runs without installing, optionally as a **Windows service with autostart**. On Linux (x64, Raspberry Pi with ARM) as a systemd service, installed with one line
- **Development build:** while DartGlow is still being developed, every version runs for a limited time – the current one **until February 28, 2027**. New versions extend the runtime and arrive via the built-in update
- **Built-in updates:** checks the GitHub releases and updates with one click or automatically, verified with SHA-256
- **Govee, WLED, Nanoleaf and Home Assistant** (see [supported devices](#supported-devices)): Govee via the LAN API, WLED via its JSON API and UDP realtime, Nanoleaf via the OpenAPI with External Control (one color per panel), Home Assistant lights (`light.*`) via the REST API with a long-lived access token
- **One-click discovery** across all network adapters: model, IP, device ID, firmware and live state; attach what you find right away
- **Straight from the Board Manager:** reads throws from the local Autodarts Board Manager (port 3180), no sign-in, no extra software
- **Events and custom fields:** single darts (bullseye, single bull, triple 20, double, triple, miss), three-dart scores (180, 140+, 100+, 60+, 26, 0) and takeout, plus any field like T19 or D16.
- **Local X01 scoring:** 301/501/701 with double-out and first-to-N legs, counted from the individual darts – no cloud. Unlocks bust, checkout, high finish, leg/match won, nine-darter and three 180s in a row; a small scoreboard shows the remaining score per player
- **Player colors:** every player has a color. DartGlow counts along – every takeout switches to the next player – and you can correct it on the status page
- **15 effects and 25 templates:** color, flash, blink, strobe, pulse, heartbeat, fade, flicker, rainbow, disco … with a live preview. The **sequence builder** chains effects, a **delay** matches the light to a voice announcement, for example
- **Segments:** chase, fill and segment rainbow for RGBIC strips such as the Govee Neon, for WLED (spread across all LEDs) and Nanoleaf (one color per panel)
- **Ambient mode:** a calm animation (rainbow, breathe, candles) instead of a static light while nobody is playing
- **Groups, quiet hours, profiles:** effects on selected devices only, dimmed without flashes in the evening, share your settings as a file
- **Tray icon, English and German UI**
- **Status page and diagnostics:** see at a glance whether the whole chain works; debug log and diagnostics file for troubleshooting
- **Only active while you play:** the first event takes over the strip; when Autodarts stops or nothing happens for a while, DartGlow restores the **previous state**
- **Local and safe:** the UI listens on `127.0.0.1` by default (optionally on your home network for a headless Raspberry Pi); the API is protected against foreign websites (CSRF/DNS rebinding)

<p align="center">
  <img src="docs/screenshot-devices.png" alt="Devices" width="410">
  <img src="docs/screenshot-templates.png" alt="Templates" width="410">
</p>
<p align="center">
  <img src="docs/screenshot-board.png" alt="Board Manager" width="410">
  <img src="docs/screenshot-system.png" alt="System" width="410">
</p>

### Supported devices

| Device | Status | Connection |
|---|---|---|
| **Govee** strips with LAN Control (e.g. Govee Neon) | ✅ tested | LAN API; strobe and segment effects via real-time mode |
| **WLED** | 🧪 experimental | JSON API and UDP real-time |
| **Nanoleaf** (Light Panels, Canvas, Shapes, Elements, Lines) | 🧪 experimental | OpenAPI with External Control, one color per panel |
| **Home Assistant** lights (`light.*`) | 🧪 experimental | REST API with a long-lived access token |

*Experimental* means: built according to the official interface documentation and covered by automated tests, but not yet tested on real hardware. If you use one of them, a short note in the [issues](https://github.com/kewe87/DartGlow/issues) whether it works helps a lot – see [Help develop DartGlow](#help-develop-dartglow).

### Quick start

1. From the [releases](https://github.com/kewe87/DartGlow/releases/latest), either run **`DartGlow-Setup.exe`** (installs to `%LOCALAPPDATA%\Programs\DartGlow` with a start menu entry and uninstaller) or put the portable **`DartGlow.exe`** into a permanent folder, e.g. `C:\Tools\DartGlow\`
2. **Govee:** enable **LAN Control** in the Govee Home app. **WLED** needs nothing extra. **Nanoleaf:** pair once after the search (hold the power button 5–7 s, then *Pair*)
3. Start `DartGlow.exe`. The UI opens in its own window. Allow **private networks** in the Windows firewall prompt
4. **Devices → Search LAN**. A single Govee strip is attached automatically; attach WLED and Nanoleaf with the switch
5. **Board Manager:** if Autodarts runs on the same PC, `127.0.0.1:3180` already fits; otherwise enter the IP of the Autodarts machine
6. **System → Install as Windows service**: from now on DartGlow starts with Windows and you only start Autodarts

### Linux and Raspberry Pi

DartGlow also runs on Linux, ideally right on the Raspberry Pi that runs Autodarts. There are builds for **x64** (`DartGlow-linux-amd64`), **ARM 64-bit** (`DartGlow-linux-arm64`, Raspberry Pi 3/4/5 with a 64-bit OS) and **ARM 32-bit** (`DartGlow-linux-arm`, older Pis and 32-bit systems). The installer detects the system, sets up the `dartglow` systemd service and makes the UI reachable on your home network:

```bash
curl -fsSL https://github.com/kewe87/DartGlow/releases/latest/download/install.sh | sudo sh
```

Then open `http://<pi-ip>:8317` from any device on your network. `sh -s -- --local` keeps the UI on the device itself, `sh -s -- --uninstall` removes DartGlow. Running the command again updates; your settings in `/opt/dartglow/DartGlow.json` are kept. Updates also work via *System › Updates*.

### Development build and runtime

DartGlow is still in development. During this phase **every version runs for a limited time**: the current version works **until February 28, 2027 (inclusive)**. Before that, a new version with a new runtime is released – the built-in update installs it with one click or automatically. A notice appears in DartGlow two weeks before a version expires.

If a version has expired, DartGlow stops controlling the lights; the interface, settings and update keep working, so you can install the current version right away.

Once DartGlow is finished, it will be activated with a license key after a short trial. Until then you don't need a key.

### How it works

```
Autodarts Board Manager ──(HTTP, :3180)──► DartGlow ──(LAN)──► Govee · WLED · Nanoleaf · Home Assistant
```

DartGlow polls the Board Manager every 250 ms and turns its state into events: every dart, the turn after three darts and the takeout. With X01 mode on, DartGlow also computes the score locally – bust, checkout, leg and match won – without the cloud.

After each effect the strip returns to the **base light** (a color, off or the previous state). You set the duration per event (0.5–20 s); for color/off, 0 means "hold until the next event".

### Network and privacy

| Connection | Where | Why |
|---|---|---|
| TCP `127.0.0.1:8317` | local only (optionally LAN) | UI and API |
| UDP 4001 / 4002 / 4003 | Govee devices on the LAN | discovery, status, control |
| HTTP `127.0.0.1:3180` (or configured address) | Autodarts Board Manager | throws |
| HTTP 80, UDP 21324 | WLED on the LAN | status, color, realtime |
| HTTP 16021, UDP 60222, SSDP 1900 | Nanoleaf on the LAN | discovery, status, realtime |
| HTTP(S) to your Home Assistant (e.g. port 8123) | Home Assistant | light control (only if set up) |
| HTTPS `api.github.com`, `github.com` | GitHub | update check (can be turned off under *System*) |

The update check only asks GitHub for the newest release and sends no data of yours. No telemetry, no Autodarts sign-in. The runtime is checked offline; DartGlow does not phone home for it. The Home Assistant token is stored only in the local configuration.

### Command line

| Command | Effect |
|---|---|
| `DartGlow.exe` | start and open the UI; if an instance or the service is already running, only the UI opens |
| `DartGlow.exe --background` | start without UI (autostart) |
| `DartGlow.exe install` / `uninstall` | install/remove the service incl. firewall rule (admin) |
| `DartGlow.exe version` | print the version |

Configuration and log are stored next to the EXE (`DartGlow.json`, `DartGlow.log`), also for the setup version.

### Updates

*System › Updates* shows whether a new version is available. **Update now** downloads the file for your system from the newest release, checks it against `SHA256SUMS.txt`, test-runs it and only then replaces the running program and restarts, as a service too. With *Install updates automatically* this happens without a click, but never during a running session. Your settings are kept, and a backup copy is stored before each update.

### Troubleshooting

- **No devices found:** LAN Control enabled? Firewall allowed? Same network, no guest Wi-Fi? Enter the IP manually if needed
- **"Port 4002 in use":** another Govee tool is running (Govee Desktop, govee2mqtt …)
- **No connection to the Board Manager:** is Autodarts running? Does `http://127.0.0.1:3180` open in the browser? If Autodarts runs on another machine (e.g. a Raspberry Pi), enter its IP under *Board Manager*
- **Events don't arrive:** create a bug report under *System › Bug report* (start recording, throw a few darts, create report) and share it in an [issue](https://github.com/kewe87/DartGlow/issues)
- **Effects stutter:** Govee controllers handle about 10 commands per second. Lower the *speed* or enable real-time mode
- **WLED not found:** the search covers your own /24 network. If WLED is in another network, enter the IP manually. UDP realtime must be allowed under WLED *Sync Interfaces* (default)
- **Nanoleaf won't pair:** hold the power button on the controller for 5–7 seconds until the LEDs flash, then click *Pair* within 30 seconds
- **Strobe too slow or segment effects show only one color:** enable **Real-time** under *Devices* and check with *Test*. If the test shows nothing, switch the protocol from B0 to B4. Real-time mode is what Govee DreamView uses; not every model supports it

### Help develop DartGlow

DartGlow gets better with every real setup – especially with the experimental devices (WLED, Nanoleaf, Home Assistant). Test it and share your experience and bug reports in the [issues](https://github.com/kewe87/DartGlow/issues). **If your feedback helps move DartGlow forward, you get a free lifetime license for the finished version as a thank-you.**

Creating a bug report takes three clicks:

1. *System › Bug report › Start recording* – DartGlow now writes all details to the log
2. Reproduce the problem, e.g. throw a few darts or test a device
3. *Create report* – check the preview, then *Open issue on GitHub* and drag the saved file into the issue

Personal data is removed automatically: credentials (Home Assistant token, Nanoleaf tokens, license key) are blanked, your user name disappears from paths, and device IDs, MAC and serial numbers as well as IP addresses are replaced by placeholders. The same device keeps the same placeholder throughout the report, so the flow stays traceable.

### Feedback

Bugs and ideas are welcome as [issues](https://github.com/kewe87/DartGlow/issues). Please report security problems as described in [SECURITY.md](SECURITY.md).

---

<a id="deutsch"></a>

## Deutsch

_English version above._

Eine 180 bringt den Regenbogen, ein Bust lässt es rot blinken, das Bullseye schaltet das Blaulicht an. DartGlow verbindet **Autodarts** mit deinen LEDs – **Govee**, dazu experimentell **WLED**, **Nanoleaf** und **Home Assistant**: Jeder Wurf wird zum Lichteffekt. Gesteuert wird lokal im Heimnetz, ohne Cloud und ohne Konto.

### Funktionen

- **Windows und Linux:** `DartGlow-Setup.exe` installiert ohne Admin-Rechte, `DartGlow.exe` läuft ohne Installation, optional als **Windows-Dienst mit Autostart**. Unter Linux (x64, Raspberry Pi mit ARM) als systemd-Dienst, mit Installer in einer Zeile
- **Entwicklungsversion:** Solange DartGlow noch entwickelt wird, ist die Laufzeit jeder Version begrenzt – die aktuelle läuft **bis 28.02.2027**. Neue Versionen verlängern sie und kommen über das eingebaute Update
- **Updates eingebaut:** DartGlow schaut in den GitHub-Releases nach neuen Versionen und aktualisiert sich per Klick oder automatisch, geprüft per SHA-256
- **Govee, WLED, Nanoleaf und Home Assistant** (siehe [Unterstützte Geräte](#unterstützte-geräte)): Govee über die LAN API, WLED über JSON-API und UDP-Echtzeit, Nanoleaf über die OpenAPI mit External Control (eine Farbe pro Panel), Home-Assistant-Lichter (`light.*`) über die REST-API mit langlebigem Zugriffstoken
- **Geräte finden per Klick:** Discovery über alle Netzwerkkarten. Ausgelesen werden Modell, IP, Device-ID, Firmware und Live-Zustand, gefundene Streifen hängst du direkt ein
- **Direkt am Board Manager:** DartGlow liest die Würfe vom lokalen Autodarts Board Manager (Port 3180), ohne Login und ohne Zusatzsoftware
- **Events und eigene Felder:** einzelne Darts (Bullseye, Single Bull, Triple 20, Double, Triple, Daneben), Aufnahmen (180, 140+, 100+, 60+, 26, 0) und Darts ziehen, dazu beliebige Felder wie T19 oder D16.
- **X01 lokal mitgerechnet:** 301/501/701 mit Double-Out und First-to-N-Legs, gezählt aus den einzelnen Darts – ohne Cloud. Damit gibt es Bust, Checkout, High Finish, Leg/Match gewonnen, Nine-Darter und drei 180er in Folge; ein kleines Scoreboard zeigt den Rest je Spieler
- **Spielerfarben:** Jeder Spieler hat seine Farbe. DartGlow zählt mit: Jedes Ziehen der Darts ist ein Spielerwechsel, auf der Statusseite lässt sich korrigieren
- **15 Effekte und 25 Vorlagen:** Farbe, Blitz, Blinken, Stroboskop, Pulsieren, Herzschlag, Farbverlauf, Flackern, Regenbogen, Disco … mit Live-Vorschau. Mit dem **Baukasten** laufen mehrere Effekte nacheinander, eine **Verzögerung** passt das Licht z. B. an eine Sprachansage an
- **Segmente:** Lauflicht, Füllen und Segment-Regenbogen für RGBIC-Streifen wie den Govee Neon, für WLED (verteilt auf alle LEDs) und Nanoleaf (eine Farbe pro Panel)
- **Ambient-Modus:** ruhige Animation (Regenbogen, Atmen, Kerzen) statt statischem Licht, solange niemand spielt
- **Gruppen, Ruhezeit, Profile:** Effekte nur auf bestimmten Geräten, abends gedimmt ohne Blitze, Einstellungen als Datei teilen
- **Tray-Symbol und Englisch:** Symbol neben der Uhr (auch im Dienstmodus), Oberfläche auf Deutsch oder Englisch
- **Statusseite und Diagnose:** auf einen Blick, ob die ganze Kette arbeitet; Debug-Log und Diagnose-Datei für die Fehlersuche
- **Nur aktiv, wenn gespielt wird:** Das erste Event übernimmt den Streifen. Endet Autodarts oder kommt eine Weile nichts, stellt DartGlow den **vorherigen Zustand** wieder her
- **Lokal und sicher:** Die Oberfläche lauscht standardmäßig nur auf `127.0.0.1` (für den Raspberry Pi optional im Heimnetz), die API ist gegen fremde Webseiten geschützt (CSRF/DNS-Rebinding)

<p align="center">
  <img src="docs/screenshot-devices.png" alt="Geräte" width="410">
  <img src="docs/screenshot-templates.png" alt="Vorlagen" width="410">
</p>
<p align="center">
  <img src="docs/screenshot-board.png" alt="Board Manager" width="410">
  <img src="docs/screenshot-system.png" alt="System" width="410">
</p>

### Unterstützte Geräte

| Gerät | Status | Anbindung |
|---|---|---|
| **Govee**-Streifen mit LAN Control (z. B. Govee Neon) | ✅ getestet | LAN API, Stroboskop und Segment-Effekte über den Echtzeit-Modus |
| **WLED** | 🧪 experimentell | JSON-API und UDP-Echtzeit |
| **Nanoleaf** (Light Panels, Canvas, Shapes, Elements, Lines) | 🧪 experimentell | OpenAPI mit External Control, eine Farbe pro Panel |
| **Home Assistant**-Lichter (`light.*`) | 🧪 experimentell | REST-API mit langlebigem Zugriffstoken |

*Experimentell* heißt: nach der offiziellen Schnittstellen-Doku gebaut und mit automatischen Tests abgesichert, aber noch nicht an echter Hardware ausprobiert. Wenn du eins davon nutzt, hilft eine kurze Rückmeldung in den [Issues](https://github.com/kewe87/DartGlow/issues), ob es klappt – siehe [DartGlow mitentwickeln](#dartglow-mitentwickeln).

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

### Entwicklungsversion und Laufzeit

DartGlow ist noch in Entwicklung. In dieser Phase ist **die Laufzeit des Programms zeitlich begrenzt**: Die aktuelle Version läuft **bis einschließlich 28.02.2027**. Vorher erscheint eine neue Version mit neuer Laufzeit – das eingebaute Update installiert sie per Klick oder automatisch. Zwei Wochen vor Ablauf weist DartGlow darauf hin.

Ist eine Version abgelaufen, steuert DartGlow keine Lichter mehr. Oberfläche, Einstellungen und das Update funktionieren weiter, damit du direkt die aktuelle Version installieren kannst.

Wenn DartGlow fertig entwickelt ist, wird es nach einer kurzen Testphase mit einem Lizenzschlüssel aktiviert. Bis dahin brauchst du keinen Schlüssel.

### So funktioniert's

```
Autodarts Board Manager ──(HTTP, :3180)──► DartGlow ──(LAN)──► Govee · WLED · Nanoleaf · Home Assistant
```

DartGlow fragt alle 250 ms den Zustand des Board Managers ab und macht daraus Events: jeder Dart, die Aufnahme nach drei Darts und das Ziehen der Darts. Mit aktivem X01-Modus rechnet DartGlow zusätzlich den Spielstand lokal mit – Bust, Checkout, Leg und Match gewonnen – ohne Cloud.

Nach jedem Effekt geht der Streifen zurück ins **Grundlicht**. Die Dauer stellst du pro Event ein (0,5–20 s). Bei Farbe/Aus bedeutet 0 „bis zum nächsten Event halten“.

### Netzwerk und Datenschutz

| Verbindung | Wohin | Wozu |
|---|---|---|
| TCP `127.0.0.1:8317` | nur lokal | Oberfläche und API |
| UDP 4001 / 4002 / 4003 | Govee-Geräte im LAN | Suche, Status, Steuerung |
| HTTP `127.0.0.1:3180` (oder eingetragene Adresse) | Autodarts Board Manager | Würfe |
| HTTP 80, UDP 21324 | WLED im LAN | Status, Farbe, Echtzeit |
| HTTP 16021, UDP 60222, SSDP 1900 | Nanoleaf im LAN | Suche, Status, Echtzeit |
| HTTP(S) zu deinem Home Assistant (z. B. Port 8123) | Home Assistant | Lichtsteuerung (nur wenn eingerichtet) |
| HTTPS `api.github.com`, `github.com` | GitHub | Update-Prüfung für DartGlow (abschaltbar unter *System*) |

Bei der Update-Prüfung fragt DartGlow nur die neueste Release bei GitHub ab und schickt dabei keine eigenen Daten mit. Es gibt keine Telemetrie und keinen Autodarts-Login. Die Laufzeit wird offline geprüft, DartGlow meldet sich dafür nirgends. Der Home-Assistant-Token liegt nur in der lokalen Konfiguration.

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
- **Events kommen nicht an:** Unter *System › Fehlerbericht* einen Bericht erstellen (Aufzeichnung starten, ein paar Darts werfen, Bericht erstellen) und in einem [Issue](https://github.com/kewe87/DartGlow/issues) teilen
- **Effekte ruckeln:** Govee-Controller schaffen etwa 10 Befehle pro Sekunde. Dann das *Tempo* senken oder den Echtzeit-Modus einschalten
- **WLED wird nicht gefunden:** Gesucht wird im eigenen Netz (/24). Liegt WLED in einem anderen Netz, die IP manuell eintragen. Unter WLED *Sync Interfaces* muss der Empfang von UDP-Realtime erlaubt sein (Standard)
- **Nanoleaf koppelt nicht:** Die Ein-Taste am Controller 5–7 Sekunden halten, bis die LEDs blinken, dann innerhalb von 30 Sekunden *Koppeln* klicken
- **Stroboskop zu langsam oder Segment-Effekte zeigen nur eine Farbe:** Unter *Geräte* den **Echtzeit**-Modus einschalten und mit *Testen* prüfen. Zeigt der Test nichts, das Protokoll von B0 auf B4 stellen. Der Echtzeit-Modus ist der, den auch Govee DreamView nutzt, und klappt nicht bei jedem Modell

### DartGlow mitentwickeln

DartGlow wird mit jedem echten Aufbau besser – gerade bei den experimentellen Geräten (WLED, Nanoleaf, Home Assistant). Teste mit und teile deine Erfahrungen und Fehlerberichte in den [Issues](https://github.com/kewe87/DartGlow/issues). **Trägt deine Rückmeldung zur Weiterentwicklung bei, bekommst du als Dankeschön eine kostenlose Lifetime-Lizenz für die fertige Version.**

Ein Fehlerbericht braucht drei Klicks:

1. *System › Fehlerbericht › Aufzeichnung starten* – DartGlow schreibt jetzt alle Details ins Log
2. Das Problem nachstellen, z. B. ein paar Darts werfen oder ein Gerät testen
3. *Bericht erstellen* – Vorschau prüfen, dann *Issue auf GitHub öffnen* und die gespeicherte Datei ins Issue ziehen

Persönliche Daten werden dabei automatisch entfernt: Zugangsdaten (Home-Assistant-Token, Nanoleaf-Tokens, Lizenzschlüssel) werden geschwärzt, dein Benutzername verschwindet aus den Pfaden, und Geräte-IDs, MAC- und Seriennummern sowie IP-Adressen werden durch Platzhalter ersetzt. Dasselbe Gerät behält im ganzen Bericht denselben Platzhalter, so bleibt der Ablauf nachvollziehbar.

### Feedback

Fehler und Ideen gerne als [Issue](https://github.com/kewe87/DartGlow/issues). Sicherheitslücken bitte nach [SECURITY.md](SECURITY.md) melden.

---

## Credits

Third-party components and their licenses / Drittanbieter-Komponenten und ihre Lizenzen: [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

## Like DartGlow? / Gefällt dir DartGlow?

Then I'd be happy about a ⭐ on [GitHub](https://github.com/kewe87/DartGlow). It helps others find the project.

Dann freue ich mich über einen ⭐ auf [GitHub](https://github.com/kewe87/DartGlow). Das hilft anderen, das Projekt zu finden.

## License / Lizenz

Copyright © 2026 **kewe87**. All rights reserved. DartGlow is **free for personal and non-commercial use**. Commercial use, selling, redistribution and reverse engineering are not allowed, see [LICENSE](LICENSE). During development every version runs for a limited time (currently until February 28, 2027). For a commercial license, please open an [issue](https://github.com/kewe87/DartGlow/issues).

Copyright © 2026 **kewe87**. Alle Rechte vorbehalten. DartGlow ist **kostenlos für private und nichtkommerzielle Nutzung**. Kommerzielle Nutzung, Verkauf, Weitergabe und Zurückentwickeln sind nicht erlaubt, Details in der [LICENSE](LICENSE). Während der Entwicklung ist die Laufzeit jeder Version begrenzt (aktuell bis 28.02.2027). Für eine kommerzielle Lizenz bitte über ein [Issue](https://github.com/kewe87/DartGlow/issues) melden.

## Name and logo / Name und Logo

"DartGlow" and the logo stand for the project by kewe87. / „DartGlow“ und das Logo stehen für das Projekt von kewe87.

## Disclaimer / Haftungsausschluss

**English:** On first start DartGlow shows this disclaimer and only controls lights once you have accepted it. DartGlow is provided without any warranty (see [LICENSE](LICENSE)). Devices are controlled through their local network interfaces; throws come from the local Autodarts Board Manager. Use at your own risk. To the extent permitted by law, no liability is accepted for damage or data loss. Liability for intent, gross negligence and injury to life, body or health remains unaffected. Strobe and flashing effects can trigger seizures in photosensitive people; please use calm effects in that case. If you ask it to, DartGlow installs a Windows service with system rights and a firewall rule; both can be removed under *System*. DartGlow is not an official product of, and not affiliated with, Govee, WLED, Nanoleaf, Home Assistant, Autodarts or Winmau. Trademarks belong to their respective owners.

**Deutsch:** Beim ersten Start zeigt DartGlow diesen Haftungsausschluss und steuert erst Lichter, wenn du zugestimmt hast. DartGlow wird ohne jegliche Gewährleistung bereitgestellt (siehe [LICENSE](LICENSE)). Die Geräte werden über ihre lokalen Netzwerk-Schnittstellen gesteuert, die Würfe kommen vom lokalen Autodarts Board Manager. Die Nutzung erfolgt auf eigenes Risiko. Soweit gesetzlich zulässig, wird keine Haftung für Schäden oder Datenverlust übernommen. Die Haftung für Vorsatz, grobe Fahrlässigkeit sowie für die Verletzung von Leben, Körper oder Gesundheit bleibt unberührt. Stroboskop- und Blinkeffekte können bei fotosensiblen Menschen Anfälle auslösen. Bitte dann auf ruhige Effekte ausweichen. Auf Wunsch installiert DartGlow einen Windows-Dienst mit Systemrechten und eine Firewall-Regel. Beides lässt sich unter *System* wieder entfernen. DartGlow ist kein offizielles Produkt von Govee, WLED, Nanoleaf, Home Assistant, Autodarts oder Winmau und steht in keiner Verbindung zu ihnen. Marken und Produktnamen gehören ihren jeweiligen Inhabern.
