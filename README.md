# Wetter

Android-App (Capacitor) mit Wetter und Regenradar, Daten vom Deutschen Wetterdienst.

- `web/` ist die App-Oberfläche. Sie wird über GitHub Pages veröffentlicht und ist auch als Web-App (PWA) installierbar, z. B. auf dem iPhone über „Zum Home-Bildschirm“.
- Die Android-App enthält die Oberfläche selbst (`app-shell/index.html` + Kopie von `web/`), damit sie ohne Internet startet. Beim Start holt sie die neueste `web/index.html` von GitHub (max. 2,5 s), sonst die zuletzt geladene, sonst die mitgelieferte. Änderungen an `web/index.html` kommen so ohne Neuinstallation an; neue Dateien in `web/` brauchen eine neue APK (baut sich automatisch).
- Ohne Internet zeigt die App den zuletzt geladenen Stand (aktuelles Wetter, Vorhersage, Radarbilder, Kartenausschnitt) mit Zeitangabe „Stand: …“.
- Aktuelles Wetter, DWD-Unwetterwarnungen und Vorhersage (MOSMIX) über [Bright Sky](https://brightsky.dev), Niederschlagsradar direkt vom [DWD GeoServer](https://maps.dwd.de).
- Die APK steht unter Releases → „Wetter App“ → `Wetter.apk`.
- Der zuletzt gewählte Ort liegt nur auf dem Handy (localStorage).
- `signing/app.keystore` sorgt dafür, dass jede APK dieselbe Signatur hat. So lassen sich neue Versionen über die installierte App installieren.
