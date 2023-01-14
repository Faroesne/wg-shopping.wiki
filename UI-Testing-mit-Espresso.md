## **Übersicht**

Espresso ist ein UI Testing Framework, welches uns erlaubt automatisierte UI Tests für unsere Android App durchzuführen. Espresso Tests laufen auf dem Gerät oder Emulator und verhalten sich als würde ein richtiger Nutzer die App bedienen.

Espresso's leichte und erweiterbare API, die automatische Synchronisation von Testaktionen und der reichen Fehlerinformation eignet sich in unserem Fall am besten um unsere App zu testen.

## **Setup**

1. Als erstes ändert man die Project Perspective im Project Fenster.

  
2. Wichtig hierbei ist es ein app/src/androidTest/java Ordner zu haben. Dies ist die Default Location für die Instrumentation Tests.

  
3. Noch ein wichtiger Punkt wäre es die "Android Support Repository" Version 15+ installiert zu haben. 
[Ganz wichtig das Kotlin Gradle Plugin muss mindestens auf Version 1.7.20 sein]

   
4. Es wird empfohlen die Animationen vom Gerät/Emulator auszuschalten. Unter der Kategorie Developer Options in den Einstellungen sollten diese 3 Funktionen deaktiviert werden.

   

5. Letztendlich sollte man die Espresso Dependencies in build.gradle setzen. 

## **Ablauf der Tests**

Alle Tests werden der Reihenfolge nach ausgeführt und überprüfen ob die Basis Funktionalität der App korrekt funktioniert.

Der erste Test führt eine simple Abfrage und vergleicht ob die View die gezeigt wird der richtigen entspricht.

Der zweite Test fügt einen Item der Liste hinzu mit dem Namen "Eier" und bestätigt dies.

Der dritte Test überprüft ob die Funktionalität des Entfernens eines Items korrekt abläuft.

Der vierte Test fügt wieder einen Item hinzu, bestätigt den Einkauf und schaltet in die nächste Ansicht weiter.

Der fünfte und letzte Test überprüft ob die Funktionalität des Archivs implementiert wurde und checkt ob die Werte korrekt angezeigt werden.

  