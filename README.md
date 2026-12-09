# Diario Machine · aggiornamenti

Da qui l'app Diario Machine (versione BETA, Android) controlla se c'è una versione nuova.

- `version.json` – numero dell'ultima versione (`build`), nome, note e file da scaricare
- `DiarioMachine-BETA.apk` – l'ultima versione dell'app

Per pubblicare un aggiornamento: sostituire l'APK e aumentare `build` in `version.json`
(deve essere uguale al `versionCode` dell'APK e a `BUILD` in app.js).
