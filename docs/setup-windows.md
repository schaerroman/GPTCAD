# Windows – SolidCraft ohne Adminrechte
Stand: 16.12.2026

1. Offizielle Portable ZIP (x64) von https://solidcraftcad.com/ herunterladen, sofern die IT die Ausführung erlaubt.
2. ZIP nach `%LOCALAPPDATA%\Programs\SolidCraft` entpacken. Keine systemweite Installation.
3. PowerShell: `$dir = "$env:LOCALAPPDATA\Programs\SolidCraft"`; `$cli = Get-ChildItem $dir -Recurse -Filter solidcraft-cli.exe | Select-Object -First 1`; falls gefunden: `& $cli.FullName --version` und `& $cli.FullName commands`.
4. Optional den tatsächlichen CLI-Ordner zum Benutzer-PATH hinzufügen (nicht System-PATH). Neue PowerShell öffnen.
5. Auf jedem Rechner GitHub-Repo erneut klonen oder ZIP herunterladen. Empfohlener Arbeitsordner: `%USERPROFILE%\Documents\GPTCAD`. Bei vorhandenem Git: `git clone https://github.com/schaerroman/GPTCAD.git`; später `git pull`.

Installationsstatus nicht bestätigt. Portable-Paket und CLI-Verfügbarkeit auf dem jeweiligen PC prüfen. Keine IT-Sperren umgehen. Keine EXE-Dateien, Zugangsdaten oder lokalen Benutzerpfade ins öffentliche Repo einchecken.
