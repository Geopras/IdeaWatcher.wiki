### Flo erklärt uns den MessageBroker<br>
Warum brauchen wir einen Messagebroker?
* Entwurfsmuster, wie der Nachrichtenaustausch zwischen unabhängigen Modulen laufen kann
* strukturiert Austausch von Daten zwischen Modulen
* definiert Schnittstellen
--> Single Response Prinzip --> jede KLasse sollte ein eigenes abgeschlossenes System sein

Der MessageBroker ist vergleichbar mit einer Poststelle, er hat einen Eingang und einen Ausgang.<br>
* Methode publish(): damit kann der MessageBroker Nachrichten an die Umwelt verschicken
* Methode subscribe(): damit kann sich ein Modul am MessageBroker registrieren. Bei der Registrierung gibt der Subscriber eine Callback-Methode an. Der Grund dafür folgt an geeigneter Stelle.

Wir können den MessageBroker zum Beispiel für den Datenaustausch zwischen Backend und Frontend nutzen.

Fallbeispiel: Use Case Login

Wir haben ein Login-Modul, welches aus einem Controller, einer View und einem Model besteht. Im LoginController steckt auch Business-Logik. Diese definiert, was passieren soll, wenn eine Nachricht vom MessageBroker eingeht.

Wir füllen die Felder der Login_view aus und drücken den Anmeldeknopf. Im Controller gibt es einen EventListener, der reagiert, wenn in der View ein Event ausgelöst wird. Die Daten der View werden dabei übergeben.

Der Login_Controller sendet Daten an das Login_Model (als synchrone Methode). Dieses macht daraus einen so genannten "Request" und sendet diesen zurück an den Controller. Der Controller ruft die publish()-Methode am MessageBroker auf und übergibt den Request als Nachricht.

Stattdessen benutzt Flo eine Bibliothek am LoginController, welche die Nachricht an ein Websocket Modul schickt. Dieses ist direkt mit dem Backend verbunden und schickt den Request dorthin. Das Backend antwortet durch eine "Response". Diese muss vom Websocket Modul an  Jetzt muss Nachricht an loginModul weiterverschickt werden. Dazu schickt das WS Modul die Nachricht an den MessageBroker (publish Methode) --> dieser schaut nach, wer sich am MessageBroker für diesen Nachrichtentyp angemeldet hat und schickt die Nachricht nacheinander an alle diese.
Controller bekommt Nachricht mit der Methode, mit der er sich für den Nachrichtentyp registiert hatte --> 
Methode wird ausgeführt.

Aufbau MessageBroker: --> Liste<br>
["loginResponse"
* ->[ID des Subscribers, Methode, die aufgerufen werden soll]
* ->[ID des Subscribers, Methode, die aufgerufen werden soll]

Wir wollen, dass sich alle unsere Views beim Aufbau der Internetseite beim MessageBroker registrieren.

Navigation funktioniert auch auf Basis des MessageBrokers --> Menüklick schickt Nachricht an publish vom MessageBroker --> dieser generiert Nachricht, dass bestimmte Seite gezeigt werden soll und Nachricht, dass auslösende View nicht mehr angezeigt wird