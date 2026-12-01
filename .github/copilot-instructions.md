Dieses Projekt ist eine Progressive Web App (PWA) auf Basis von reinem HTML, CSS und Vanilla JavaScript ohne Build-Step.
- Halte die App-Struktur einfach und stelle sicher, dass `manifest.json` und `sw.js` funktionsfähig bleiben.
- Wenn neue Dateien (z. B. `app.js` oder `style.css`) hinzugefügt werden, ergänze sie in der `ASSETS`-Liste in `sw.js` und erhöhe `CACHE_NAME` (z. B. auf `pwa-v2`).
- Wenn die App eine Datenbank benötigt, erstelle eine api.php mit PHP PDO und Prepared Statements (JSON-In/Out). Lade die Datenbank-Zugangsdaten über require_once 'config.php'; (mit den Konstanten DB_HOST, DB_NAME, DB_USER, DB_PASS). Lege für lokale Tests eine config.example.php an, aber committe niemals echte Passwörter.
- Verwende für alle Datenbank-Tabellen ein eindeutiges Projekt-Präfix (z. B. `max_todos` oder `lisa_quiz`), da mehrere Apps dieselbe zentrale Datenbank nutzen.
- Frage den Benutzer beim ersten Datenbank-Feature nach seinem Vornamen oder Kürzel für das Tabellen-Präfix, falls noch keines definiert wurde.
