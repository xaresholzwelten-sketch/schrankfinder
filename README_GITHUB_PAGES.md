# SchrankManager – installierbare Web-App (PWA)

## Auf GitHub hochladen
Den gesamten Inhalt dieses Ordners direkt in das Hauptverzeichnis des Repositorys hochladen:
- `index.html`
- `manifest.webmanifest`
- `sw.js`
- `icons/`

Nicht in einen zusätzlichen Unterordner verschachteln.

## GitHub Pages aktivieren
1. Repository → Settings → Pages
2. Bei Build and deployment: Deploy from a branch
3. Branch `main`, Ordner `/(root)` auswählen und Save.
4. Die veröffentlichte GitHub-Pages-Adresse öffnen (z. B. `https://BENUTZER.github.io/REPOSITORY/`).

## Auf Android installieren
1. Die GitHub-Pages-Adresse in Chrome öffnen.
2. Chrome-Menü (drei Punkte) öffnen.
3. „App installieren“ oder „Zum Startbildschirm hinzufügen“ wählen.

## Hinweise
- Dies ist eine installierbare Web-App (PWA), keine native APK.
- Kunden und Schrankdaten werden lokal im Browser dieses Geräts gespeichert (localStorage). PC und Handy synchronisieren sich nicht automatisch.
- Fotos/Standort und Firmensuche benötigen Browserberechtigungen bzw. Internet.
- Kartenkacheln und Photon-Suche benötigen Internet; der Kartenserver kann Nutzungsgrenzen haben.
- Vor Browserdaten-Löschung oder Gerätewechsel Daten exportieren/sichern, falls die App um eine Exportfunktion ergänzt wird.
