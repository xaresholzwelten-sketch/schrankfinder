# SchrankManager Android v2

Aktualisierte Android-Studio-Projektversion mit:
- Schwarz-/Grau-Design (Material 3 Dark Theme)
- Kundenadresse in getrennten Feldern: Straße, Hausnummer, PLZ, Ort
- kostenlose Open-Data-Firmensuche über Photon (Photon/OSM), manuelle Korrektur vor dem Speichern
- lokale Room-Datenbank
- Schrankfelder: Seriennummer, Modell, Baujahr, Besonderheiten
- Typenschildfoto und ML Kit OCR mit manuell bestätigbaren Vorschlägen
- GPS-Erfassung für Schränke
- Kartenaufruf über installierte Karten-App sowie OpenStreetMap-Webkarte

## Start
Projektordner in Android Studio öffnen, Gradle synchronisieren und auf ein Android-Gerät/Emulator starten.
Mindestens Android 8.0 (API 26). Firmensuche benötigt Internet; Kundendaten bleiben lokal.
Photon ist ein öffentlicher Community-Dienst ohne garantierte Verfügbarkeit oder SLA. Bitte Suchanfragen maßvoll einsetzen.

## Wichtiger Datenbankhinweis
Version 2 verwendet `fallbackToDestructiveMigration()`: Bei einem Upgrade von Version 1 kann die lokale Room-Datenbank gelöscht und neu angelegt werden. Vor Installation auf einem Gerät mit echten Daten zuerst sichern/exportieren. Für einen produktiven Umstieg muss eine Datenmigration ergänzt werden.

## Status
Dies ist ein Android-Studio-Quellprojekt, keine bereits gebaute oder signierte APK. Vor dem produktiven Einsatz sind Build, Geräte- und Funktionstests erforderlich.


## Automatische APK-Erstellung mit GitHub Actions

Der Workflow liegt unter `.github/workflows/android.yml`.
Lade auch den versteckten Ordner `.github` mit dem Projekt ins GitHub-Repository hoch.
Bei Push auf `main` oder `master` sowie über `Actions -> Android APK bauen -> Run workflow`
wird eine Debug-APK gebaut.

APK herunterladen:
1. GitHub-Repository öffnen und `Actions` wählen.
2. Den erfolgreichen Lauf `Android APK bauen` öffnen.
3. Unter `Artifacts` das Archiv `SchrankManager-debug-apk` herunterladen.
4. ZIP entpacken und `app-debug.apk` auf das Android-Handy übertragen.

Hinweis: Dies ist eine Debug-APK zum Testen, keine signierte Play-Store-Version.
