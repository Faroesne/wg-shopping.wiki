Die Github-Aktion [CreateAPKandRelease.yml](https://github.com/Faroesne/wg-shopping/blob/main/.github/workflows/CreateAPKandRelease.yml) wurde entwickelt, um den Prozess zum Erstellen eines Android-APK (Android Package Kit) aus dem vorhandenen Android-Projekt und zum Hochladen als Version in ein Github-Repository zu automatisieren. Die Aktion wird ausgelöst, wenn bestimmte Ereignisse im Repository auftreten, z. B. das Übertragen neuer Codeänderungen oder das Erstellen eines neuen Tags. Wenn die Aktion ausgeführt wird, verwendet sie die Dateien und die Konfiguration im Repository, um das APK zu erstellen, und lädt es dann als Release-Asset in das Repository hoch, damit andere es herunterladen und verwenden können.

Die YAML-Datei [CreateAPKandRelease.yml](https://github.com/Faroesne/wg-shopping/blob/main/.github/workflows/CreateAPKandRelease.yml) führt folgende Aufgaben aus:
1. Die Aktion wird durch einen Push in den **'main'** -Branch oder die Erstellung eines neuen Tags, das mit **'v'** beginnt, ausgelöst.
2. Die Aktion besteht aus insgesamt zwei Jobs: **'apk'** und **'release'**
3. Der Job **'apk'** erledigt vier Schritte:

   1. Der Schritt **'Checkout'** prüft den Repository-Code auf dem Commit aus, der die Aktion ausgelöst hat.
   2. Der Schritt **'Setup JDK'** setzt die Java Development Kit (JDK) Version 11 auf dem Ubuntu-Rechner ein, der die Aktion ausführt.
   3. Der Schritt **'Build APK'** führt einen Befehl aus. um die Android APK mit dem **'gradlew'**-Skript im Repository zu erstellen.
   4. Der Schritt **'Upload APK'** lädt die generierte APK als Artefakt hoch.

4. Der Job **'release'** hängt vom Job **'apk'** ab und wird nur ausgeführt, wenn der Job **'apk'** erfolgreich ist. Er besteht aus drei Schritten:
   1. Der Schritt **'Download APK from build'** lädt das APK-Artifakt vom Job **'apk'** herunter.
   2. Der Schritt **'Create Release'** erstellt ein neues Release im Repository mit dem in der **'with'**-Sektion angegebenen **'tag_name'** und **'release_name'**.
   3. Der Schritt **'Upload Release APK'** lädt die APK-Datei als Asset des neu erstellten Releases hoch.


(Vgl.: [Minimal Android CI Workflow](https://gist.github.com/alexanderbazo/227476190ef5ab655795e34ec0d314d6))
