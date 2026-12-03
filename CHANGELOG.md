# Changelog

- 2026-12-03 — Tobias Erlacher: hidslcfg.service schreibt die Ausgabe von Cage ins Journal statt auf tty7 (StandardOutput/StandardError=journal)
- 2026-12-03 — Tobias Erlacher: hidslcfg.service startet erst nach dem Stopp von chromium.service (After=chromium.service)
- 2026-12-03 — Tobias Erlacher: remove_chromium_profile überspringt das Stoppen, wenn chromium.service nicht installiert ist
- 2026-12-03 — Tobias Erlacher: hidslcfg.service bekommt Conflicts=chromium.service (Chromium blockierte tty7 im Konfigurationsmodus)
- 2026-12-03 — Tobias Erlacher: hidslreset löscht ebenfalls das Chromium-Profil
- 2026-12-03 — Tobias Erlacher: Chromium-Profil (~digsig/.config/chromium) wird beim Anlegen/Ändern eines Systems gelöscht
- 2026-07-29 — Tobias Erlacher: CHANGELOG eingeführt (Claude-Onboarding)
