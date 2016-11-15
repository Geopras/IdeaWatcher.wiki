### Einrichten und benutzen eines lokalen Apach Servers für die Frontend Entwicklung

* downloaden von [XAMPP](https://www.apachefriends.org/de/index.html)
* oder reiner Apache Server reicht auch
* Installationsanweisungen der Webseite folgen
* Apache Server starten
* wird nun localhost im Browser aufgerufen wird die index.html von Apache geöffnet

Umstellen auf den IdeaWatcher:
* Im Apache Ordner den Ordner conf öffnen (zu finden unter C:/(XAMPP)/Apache/conf)
* dort die Datei httpd.conf anpassen
* folgende Zeilen:

   * `DocumentRoot "C:/xampp/htdocs"`
   * `<Directory "C:/xampp/htdocs">`

* diese kopieren und auskommentieren
* die kopierten Zeilen wie folgt anpassen:

   * `DocumentRoot "C:/Pfad/zum/git/Repo/Ideawatcher/Frontend/dist/private"`
   * `<Directory "C:/Pfad/zum/git/Repo/Ideawatcher/Frontend/dist/private">`

Apache Server neustarten
* bei Aufruf von localhost/IdeaWatcher.html wird die Webseite aufgerufen

