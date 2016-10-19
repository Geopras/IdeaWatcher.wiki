### Flo erklärt uns den MessageBroker<br>
Warum brauchen wir einen Messagebroker?
- Entwurfsmuster, wie der Nachrichtenaustausch zwischen unabhängigen Modulen laufen kann
- strukturiert Austausch von Daten zwischen Modulen
- definiert Schnittstellen
--> Single Response Prinzip --> jede KLasse sollte ein eigenes abgeschlossenes System sein

MB ist wie eine Poststelle mit Eingang und Ausgang --> über Methode publish können Nachrichten an die Umwelt verschickt werden. MIt subscribe kann man sich für bestimmte Nachrichten registieren.
Wir nutzen das z.B: für DAtenaustausch zwischen Backend und Frontend, z.B: Use Case Login

Login ist ein Modul, welches aus mindestens Controller und einem UserInterfaceConnector besteht. Zweiteres kümmert sich um die Benutzeroberfläche. Im LContr. steckt auch Business-Logik, was soll passieren, wenn eine Nachricht vom MB eingeht.
