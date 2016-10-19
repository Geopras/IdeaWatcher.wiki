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

Wir haben ein Login-Modul, welches aus mindestens Controller und einem UserInterfaceConnector besteht. Zweiteres kümmert sich um die Benutzeroberfläche. Im LoginController steckt auch Business-Logik. Diese definiert, was passieren soll, wenn eine Nachricht vom MessageBroker eingeht.

Zum Beispile füllen wir das LoginFenster aus und drücken einen Knopf im Login_view. login_view hat Methoden, mit denen auf die View zugegriffen werden kann. EventListener im Controller, wenn Event in View passiert --> Aufruf eines Events im Controller --> Daten übergeben.
LContr. sendet DAten an Model (synchrone Methode) --> Model macht request draus --> sendet zurück an Controller. Controller ruft Publish am MB auf mit der Nachricht.
Flo nutzt Bibliothek am LContr., welche zuständig ist, die Nachricht an Websocket Modul zu schicken --> das ist mit dem Backend verbunden und empfängt dessen Nachricht. Jetzt muss Nachricht an loginModul weiterverschickt werden. Dazu schickt das WS Modul die Nachricht an den MessageBroker (publish Methode) --> dieser schaut nach, wer sich am MessageBroker für diesen Nachrichtentyp angemeldet hat und schickt die Nachricht nacheinander an alle diese.
Controller bekommt Nachricht mit der Methode, mit der er sich für den Nachrichtentyp registiert hatte --> 
Methode wird ausgeführt.

Aufbau MessageBroker: --> Liste<br>
["loginResponse"
* ->[ID des Subscribers, Methode, die aufgerufen werden soll]
* ->[ID des Subscribers, Methode, die aufgerufen werden soll]

Wir wollen, dass sich alle unsere Views beim Aufbau der Internetseite beim MessageBroker registrieren.

Navigation funktioniert auch auf Basis des MessageBrokers --> Menüklick schickt Nachricht an publish vom MessageBroker --> dieser generiert Nachricht, dass bestimmte Seite gezeigt werden soll und Nachricht, dass auslösende View nicht mehr angezeigt wird