Damit unsere Anwendung lokal funktioniert, muss zuvor die MongoDB installiert und ausgeführt sowie eine Datenbank importiert werden.

1. Installieren der MongoDB:
 * [MongoDB Installation](https://docs.mongodb.com/getting-started/shell/installation/)
2. Zum Einrichten der Datenbank das Tool MongoBooster installieren 
 * [MongoBooster] (http://mongobooster.com/downloads/)
3. MongoDB über Kommandozeile starten:
 * Ubuntu: `sudo service mongod start`
 * Windows: `"C:\Program Files\MongoDB\Server\3.2\bin\mongod.exe"`
4. MongoBooster starten und Verbindung einrichten (muss nichts extra eingegeben werden, es wird automatisch nach Klick auf Button "Connect" localhost ausgewählt
5. unter localhost existiert jetzt *local* -> darauf mit Rechtsklick **Import Collections** auswählen und die JSON-Datei mit den Testdaten angeben, die verwendet werden soll
6. Nach Doppelklick auf die eingerichtete Datenbank, die so heißt, wie der Dateiname, können die Daten gesehen und direkt verändert werden
7. Wenn die Daten in die JSON-Datei übernommen werden sollen, müssen die veränderten Daten über den Button **Export** in die JSON-Datei exportiert werden
8. Wenn die MongoDB geschlossen werden soll, geht das per Kommando so:
 * Ubuntu: `sudo service mongod stop`
 * Windows: 

### Weitere Links

* [MongoDB (Java)Driver] (http://mongodb.github.io/mongo-java-driver/3.3/driver/getting-started/quick-tour/)
* [Spring Data] (http://spring.io/guides/gs/accessing-data-mongodb/)