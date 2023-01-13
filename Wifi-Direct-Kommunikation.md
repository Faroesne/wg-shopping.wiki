# Erläuterung zur Wifi P2P Kommunikation
## Überblick
Die App enthält zwei Klassen, welche die Kommunikation über Wifi Direct und Sockets zwischen Android Geräten ermöglicht. Die Klasse erstellt entweder einen Server-Socket oder Client-Socket, welche auf eine Verbindung von einem Sockets warten und anschließend Daten synchronisieren. Die Daten werden in Form von JSONs gesendet und empfangen. Die Klasse "DbJSONWrapper" dient dazu, die Datenbank des Geräts in JSONs umzuwandeln, um diese über den Socket zu senden. Dieser Wiki-Eintrag soll einen tieferen Einblick in die Funktionsweise des Codes geben und die Struktur der gesendeten JSONs erklären.

## Genauerer Ablauf der Kommunikation
Die App nutzt Wifi P2P, um eine Verbindung zwischen Geräten herzustellen und Daten über Sockets zu synchronisieren. Die Klasse [WifiP2pServerSocket](https://github.com/Faroesne/wg-shopping/blob/main/app/src/main/java/com/example/communityshopping/communication/WifiP2pServerSocket.kt) erstellt einen Server-Socket, der an Port 8888 gebunden wird und auf eine eingehende Verbindung von einem Client-Socket, von der Klasse [WifiP2pClientSocket](https://github.com/Faroesne/wg-shopping/blob/main/app/src/main/java/com/example/communityshopping/communication/WifiP2pClientSocket.kt), wartet. Sobald eine Verbindung hergestellt wurde, sendet der Server eine "CONNECTED"-Nachricht an den Client. Diese Nachricht dient dazu, den Client darüber zu informieren, dass die Verbindung erfolgreich hergestellt wurde und die beiden Geräte jetzt verbunden sind.

Der ClientThread wartet dann auf eingehende Nachrichten und reagiert entsprechend darauf. Wenn die empfangene Nachricht "SYNC_ALL" ist, sendet der ClientThread eine Nachricht, die alle Daten aus der Datenbank des Geräts enthält. Diese Nachricht dient zur Synchronisierung der Daten zwischen den beiden Geräten. Der ClientThread aktualisiert dann seine eigene Datenbank mit den empfangenen Daten, welche die Daten des anderen Geräts sind.

Sobald die Daten aktualisiert sind, wird der UpdateThread erstellt. Dieser Thread überprüft ständig, ob die globale Variable "resend" auf true gesetzt ist oder nicht. Wenn sie auf true gesetzt ist, sendet der UpdateThread die aktuellen Daten aus der Datenbank des Geräts an das andere Gerät. Dies dient dazu, die Daten zwischen den Geräten immer auf dem aktuellsten Stand zu halten.

Zusätzlich verwendet die App auch ein "MessageType"-Feld in den gesendeten JSON-Daten, um den Typ der gesendeten Nachricht zu identifizieren. Dies wird vom ClientThread verwendet, um zu bestimmen, wie die eingehende Nachricht verarbeitet werden soll.

## Erzeugung der JSON

Die Klasse [DbJSONWrapper](https://github.com/Faroesne/wg-shopping/blob/main/app/src/main/java/com/example/communityshopping/communication/DbJSONWrapper.kt) wird verwendet, um JSON-Objekte zu erstellen, die die Daten aus der Datenbank enthalten. Die Methode "createCompleteDbJSON" erstellt ein JSON-Objekt, das alle Tabellen der Datenbank enthält. Es enthält auch den Schlüssel "MessageType" mit dem Wert "SYNC_ALL", der anzeigt, dass die Nachricht zur Synchronisierung der Daten verwendet wird.
Die Methoden "writeShoppingListDbJSON", "writeArchiveListDbJSON", "writeArchiveItemListDbJSON" und "writeUserListDbJSON" werden verwendet, um JSON-Arrays für jede Tabelle zu erstellen, indem sie Daten aus der Datenbank abfragen und sie in JSON-Objekten verpacken. Jedes JSON-Objekt enthält Schlüssel-Wert-Paare für jede Spalte der Tabelle.

### Beispiel JSON
```json
{
    "MessageType": "SYNC_ALL",
    "ShoppingList": [
        {
            "item_id": "1",
            "item_name": "Milch",
            "item_timestamp": 1609372400,
            "item_deleted": 0
        }
    ],
    "ArchiveList": [
        {
            "archive_id": "1",
            "archive_full_price": "2.99",
            "archive_username": "Max",
            "archive_date": 1609372400,
            "archive_paid": 1
        }
    ],
    "ArchiveItemList": [
        {
            "archive_item_id": "1",
            "archive_item_name": "Brot",
            "archive_item_price": "0.99",
            "archive_item_quantity": "1",
            "archive_item_list_id": "1"
        }
    ],
    "UserList": [
        {
            "user_id": "1",
            "user_name": "Max",
        }
    ]
}

```
## Verschiedene Zustände während der Kommunikation
Die Enum Klasse [SocketStatus](https://github.com/Faroesne/wg-shopping/blob/main/app/src/main/java/com/example/communityshopping/communication/SocketStatus.kt) wird verwendet, um den aktuellen Zustand der Verbindung zwischen dem Server und dem Client zu beschreiben. Es gibt insgesamt 5 Zustände, die beschrieben werden: NOT_CONNECTED, CONNECTED, UN_SYNCHRONIZED, SYNCHRONIZED und SYNC_ALL.

Im Zustand "NOT_CONNECTED" ist keine Verbindung zwischen dem Server und dem Client hergestellt. Sobald eine Verbindung hergestellt wurde, wechselt der Zustand in "CONNECTED". In diesem Zustand werden die Datenbanken des Clients und des Servers überprüft, um sicherzustellen, dass sie synchronisiert sind. Wenn sie nicht synchronisiert sind, wechselt der Zustand in "UN_SYNCHRONIZED", und der SYNC_ALL Prozess wird gestartet. Wenn die Datenbanken synchronisiert sind, wechselt der Zustand in "SYNCHRONIZED". Der Server sendet dann regelmäßig Updates an den Client, wenn Änderungen an der Datenbank des Servers vorgenommen werden, und der Zustand bleibt "SYNCHRONIZED", bis eine weitere Überprüfung der Synchronisierung durchgeführt wird.

* _**NOT_CONNECTED**_: Der Socket hat noch keine Verbindung zu einem anderen Gerät aufgebaut.
* _**CONNECTED**_: Der Socket hat eine Verbindung zu einem anderen Gerät aufgebaut.
* _**UN_SYNCHRONIZED**_: Der Socket hat eine Verbindung aufgebaut, aber die Daten sind noch nicht synchronisiert.
* _**SYNCHRONIZED**_: Der Socket hat eine Verbindung aufgebaut und die Daten sind synchronisiert.

## Zusammenfassung
Zusammenfassend verwendet die App Wifi P2P, um eine Verbindung zwischen Geräten herzustellen und Daten über Sockets zu synchronisieren. Die App verwendet mehrere Nachrichten und Threads, um die Kommunikation zu verwalten und die Daten zwischen den Geräten synchron zu halten. Die Nachricht "CONNECTED" dient dazu, den Client darüber zu informieren, dass die Verbindung erfolgreich hergestellt wurde, die Nachricht "SYNC_ALL" dient zur Synchronisierung der Daten zwischen den beiden Geräten und der UpdateThread dient dazu, die Daten ständig zwischen den Geräten zu aktualisieren.

Alle genannten Klassen befinden sich im Package:
 [wg-shopping.app.src.main.java.com.example.communityshopping.communication](https://github.com/Faroesne/wg-shopping/tree/main/app/src/main/java/com/example/communityshopping/communication)