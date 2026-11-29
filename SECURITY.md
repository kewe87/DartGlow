# Sicherheit / Security

## Unterstützte Versionen / Supported versions

Sicherheitsupdates gibt es für die jeweils neueste Version. / Security fixes are provided for the latest release only.

## Sicherheitslücke melden / Reporting a vulnerability

Bitte **kein öffentliches Issue** für Sicherheitslücken. Melde sie vertraulich über
[GitHub Security Advisories](https://github.com/kewe87/DartGlow/security/advisories/new).
Du bekommst in der Regel innerhalb weniger Tage eine Rückmeldung.

Please do **not** open a public issue for security problems. Report them privately via
[GitHub Security Advisories](https://github.com/kewe87/DartGlow/security/advisories/new).

## Sicherheitsmodell / Security model

- Oberfläche und API lauschen nur auf `127.0.0.1`. API-Aufrufe brauchen `POST`, einen eigenen Header und einen passenden `Host` (Schutz gegen CSRF und DNS-Rebinding)
- Als Dienst läuft DartGlow mit Systemrechten (LocalSystem). Die Dienst-Installation verlangt eine UAC-Bestätigung
- Die Govee LAN API ist unverschlüsseltes UDP im lokalen Netz. Jedes Gerät im selben Netz kann Govee-Lampen steuern, das liegt an Govee, nicht an DartGlow
- Die Würfe kommen vom lokalen Autodarts Board Manager (HTTP, nur lesend). Zugangsdaten zu Autodarts verarbeitet DartGlow nicht
