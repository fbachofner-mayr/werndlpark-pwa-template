Dieses Projekt ist eine Progressive Web App (PWA) auf Basis von reinem HTML, CSS und Vanilla JavaScript ohne Build-Step.
- Halte die App-Struktur einfach und stelle sicher, dass `manifest.json` und `sw.js` funktionsfähig bleiben.
- Wenn neue Dateien (z. B. `app.js` oder `style.css`) hinzugefügt werden, ergänze sie in der `ASSETS`-Liste in `sw.js` und erhöhe `CACHE_NAME` (z. B. auf `pwa-v2`).
