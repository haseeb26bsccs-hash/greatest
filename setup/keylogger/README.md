# Keylogger Logs Directory

Store session `.log` / `log.txt` files inside `setup/keylogger/Windows/logs/` (for Windows) and `setup/keylogger/macos/logs/` (for macOS).

The commit agent (`.agents/skills/commit-progression-changelog-builder/`) scans `setup/keylogger/Windows/logs/` for
the most recently modified log file and writes a 3–4 line comparison into `CHANGELOG.md`.
