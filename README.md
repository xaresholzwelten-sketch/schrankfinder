1. Auf Android in Chrome die Website öffnen.
2. Website-Daten/Cache für diese Seite löschen oder die Seite in einem Inkognito-Tab testen.
3. Seite neu laden und im Chrome-Menü erneut „App installieren“ prüfen.

Die Seite muss über HTTPS aufgerufen werden. Diese PWA speichert Daten lokal auf dem jeweiligen Gerät.


## Typenschild-OCR
Die Texterkennung läuft im Browser mit Tesseract.js (Deutsch + Englisch). Beim ersten Einsatz wird die OCR-Bibliothek und das Sprachmodell aus dem CDN geladen; dafür ist Internet erforderlich. Erkannte Werte werden als Vorschläge in leere Felder übernommen und müssen vom Nutzer geprüft werden. Fotos und OCR-Text werden nicht an einen eigenen Server gesendet.
