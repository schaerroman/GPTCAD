# ChatGPT und SolidCraft (ohne Claude)
Stand: 16.12.2026

Ziel: CAD-Steuerung durch OpenAI, bevorzugt direkt in ChatGPT. SolidCraft bietet einen lokalen stdio-MCP: `solidcraft-cli mcp`. Dieser ist kein HTTPS-Endpunkt. ChatGPT kann ihn nicht direkt starten. Laut aktueller OpenAI-Dokumentation ist volle benutzerdefinierte MCP-Anbindung mit Schreibzugriff für Business und Enterprise/Edu verfügbar; ein geeigneter Remote-Endpunkt oder Secure MCP Tunnel und Workspace-Berechtigungen sind erforderlich. Keine direkte Verbindung eingerichtet.

Alternative ohne Claude: OpenAI Codex als Agent in SolidCraft (Desktop-Agent-Chat, Ctrl+Shift+A), sofern Codex installiert, authentifiziert und verfügbar ist. Das ist nicht derselbe Chat wie ChatGPT. Alternativ ChatGPT erstellt versionierte JSON-Konstruktionsskripte im Repo, die lokal per CLI ausgeführt werden: `solidcraft-cli run script.json --out part.step`. Befehle vorab mit `solidcraft-cli commands` prüfen. Keine API-Schlüssel oder Tokens in GitHub speichern. Kein ungeschützter öffentlicher MCP-Port.

Quellen:
- https://solidcraftcad.com/solidcraft-mcp
- https://solidcraftcad.com/solidcraft-cli
- https://solidcraftcad.com/solidcraft-ai
- https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt
