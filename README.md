# SchrankManager – korrigierte GitHub-Pages-PWA

Diese Version passt zu deinem aktuellen GitHub-Repository, in dem `icon-192.png` und `icon-512.png` direkt im Hauptverzeichnis liegen.

## Hochladen
Alle sechs Dateien direkt in das Hauptverzeichnis (`main`, `/(root)`) hochladen und vorhandene gleichnamige Dateien ersetzen:
- `index.html`
- `manifest.webmanifest`
- `sw.js`
- `icon-192.png`
- `icon-512.png`

## Danach
1. Warten, bis GitHub Pages die Änderungen veröffentlicht hat.
2. Auf Android in Chrome die Website öffnen.
3. Website-Daten/Cache für diese Seite löschen oder die Seite in einem Inkognito-Tab testen.
4. Seite neu laden und im Chrome-Menü erneut „App installieren“ prüfen.

Die Seite muss über HTTPS aufgerufen werden. Diese PWA speichert Daten lokal auf dem jeweiligen Gerät.


## Typenschild-OCR
Die Texterkennung läuft im Browser mit Tesseract.js (Deutsch + Englisch). Beim ersten Einsatz wird die OCR-Bibliothek und das Sprachmodell aus dem CDN geladen; dafür ist Internet erforderlich. Erkannte Werte werden als Vorschläge in leere Felder übernommen und müssen vom Nutzer geprüft werden. Fotos und OCR-Text werden nicht an einen eigenen Server gesendet.
