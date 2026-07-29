# hidslcfg
Stand: 2026-07-29, geprüft gegen Commit 87b7db6

## Zweck
„HOMEINFO Digital Signage Linux configurator". Wird auf allen Arch-Linux-basierten
Signage-Systemen installiert und richtet sie per CLI und GUI als Digital-Signage-
System ein — inkl. Integration in das Systems-Management-VPN (WireGuard).

## Stack & Einstiegspunkte
Python 3; GUI via GTK (`pygobject`/`pygtk`). Package `hidslcfg` mit Subpackages
`cli`, `gui`, `gui.windows*`, `wireguard`. Module u. a. `api.py`, `configure.py`,
`network.py`, `wifi.py`, `pacman.py`, `reset.py`, `system.py`, `magic_usb.py`.
Console-Scripts: `hidslcfg` (CLI-Setup), `hidslreset`, `hidslcfg-gui` (GTK-App),
`hidslcfg-create-index`.

## Schnittstellen
### Konsumiert
- **Dependencies:** `requests`, `netifaces`, `pygobject`/`pygtk`, `wgtools`
  (WireGuard-Konfiguration).
- **Backend-API** zur Registrierung/Konfiguration der Systeme (`api.py`);
  Arch-Werkzeuge (`pacman`), Netzwerk/WLAN, USB.

### Bietet an
- CLI- und GUI-Programme zum Einrichten/Zurücksetzen eines Signage-Systems und
  zum Einbinden in das Management-VPN. Läuft auf dem Gerät selbst.

## Deployment / Laufzeit
Auf jedem Arch-Signage-System installiert; interaktiv (CLI/GUI) beim Setup
ausgeführt. Der Service-Name `hidslcfg.service` markiert bei anderen Komponenten
(`digsigctl`) den Konfigurationsmodus. ⚠️ ANNAHME: Ziel ist HIDSL/DDB-OS.

## Ersetzbarkeit
Kopplungsgrad: **mittel–hoch**. Eng an die Arch-/HIDSL-Umgebung, das
Backend-Registrierungs-API und WireGuard gebunden. Fachlich abgegrenzt, aber
tief in den Geräte-Onboarding-Prozess integriert.

## Weitere Doku
- `README.md` (Zweck, CLI/GUI).
- Verwandt: `wgtools`, `hidsltools`, `digital-signage`, `digsigctl`.
- ⚠️ ANNAHME: Zentrales Repo `homeinfo-architektur` (Ordner `komponenten/`) noch
  nicht geprüft.
