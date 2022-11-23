TODO: 
- [ ] Neue Geräte verbinden 
- [ ] Verbundene Geräte finden
- [ ] Verbindung zu gefunden Geräten automatisch aufbauen
- [ ] Daten übertragen

## Die Bluetooth Kommunikation erfolgt über ein Scatternet. 

![Scatternet](uploads/2c264af154d5fe7a3e17a1ca664983d6/Scatternet.png)

Hierfür wird jedes Device, das zu einer Gemeinschaft hinzugehört, sowohl als Master als auch als Slave agieren können.
Bauen zwei Geräte eine Verbindung auf wird eines als Master gewählt. Jedes weitere Gerät bindet sich als Slave in das Netzwerk ein. 
Sollte eine weitere Master/Slave Gruppe in Reichweite kommen verständigen sich die Master-Clients welcher in dieser Beziehung die Rolle des Slave übernimmt. 

Daten werden beim ersten Kontakt synchronisiert.
Ändern sich Daten der Einkaufsliste löst dies ebenfalls eine Synchronisation aus. 

## Synchronisierung der Einkaufsliste:

`{
   "data":[
      {
         "uuid":"",
         "item":"",
         "timestamp":0
      }
   ]
}`

Übertragen wird die komplette Einkaufsliste, die auf dem Gerät vorhanden ist. Über die UUID der Artikel sowie den Zeit Stempel kann entscheiden werden in welchem Zustand sich der Artikel befindet. 
Wird ein Artikel gelöscht bleibt der Artikel in der Einkaufsliste als "tombstone". Hierfür wird der Artikelname auf null gesetzt.

## Synchronisierung des Archives:

`{
   "data":[
      {
         "uuid":"",
         "timestamp":0,
         "user":"",
         "expanse":0.00,
         "items":[
            {
               "item":"",
               "price":0.00
            }
         ]
      }
   ]
}`

Bei der Synchronisation des Archives werden die gezeigten Daten gesendet. 
Beim Kauf sollen die Artikel über einen normalen Delete aus der Einkaufsliste gelöscht werden da so keine Abhängigkeit und keine neue Funktionalität an die Archive-Nachricht gekoppelt wird.

-----------
Quelle:[developer.android.com](https://developer.android.com/guide/topics/connectivity/bluetooth) 

[rfwireless-world](https://www.rfwireless-world.com/Tutorials/Bluetooth_tutorial.html)
