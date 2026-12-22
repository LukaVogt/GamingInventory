# Inventory-App (Games & Displays)

Meine vierte Android-App. In diesem Projekt übe ich Kotlin und Jetpack Compose mit einer einfachen Inventar-App für Spiele und Bildschirme/TVs.

## Was die App aktuell kann

- Eine Liste mit Beispieldaten für Spiele und Displays anzeigen
- Spiele und Displays über Formulare hinzufügen
- Einträge aus den Listen löschen
- Zwischen Homescreen, Listen und Formularen wechseln

Beim Start öffnet sich derzeit direkt das Formular zum Hinzufügen eines Spiels.

## Was ich dabei umgesetzt habe

- Datenklassen für Spiele (`Game`) und Displays (`Display`)
- Zustände und Listen mit `remember` und `mutableStateListOf` verwalten
- Listen mit `LazyColumn` anzeigen
- Daten und Callback-Funktionen an die verschiedenen Screens übergeben
- Formularfelder nach dem Hinzufügen zurücksetzen

## Aktueller Stand und Einschränkungen

Die Einträge werden nur im Arbeitsspeicher gehalten und nicht dauerhaft gespeichert. Beim Neustart der App werden wieder die Beispieldaten geladen. Ungültige oder leere Zahlenfelder werden derzeit als `0` gespeichert; die Formulare prüfen außerdem nicht, ob alle Textfelder ausgefüllt sind.

## Technologien

- Kotlin
- Jetpack Compose
- Android Studio

[Zum Einstiegspunkt im Code](https://github.com/LukaVogt/GamingInventory/blob/master/app/src/main/java/com/luka/gaminginventory/MainActivity.kt)
