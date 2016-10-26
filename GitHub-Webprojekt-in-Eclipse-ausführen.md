**Ziel:**
Es soll 
- ein vorhandenes GitHub-Projekt 
- als Webprojekt 
- mit WebSocket-Verbindung 
- in Eclipse
- über den Tomcat-Application Server 
ausgeführt werden 

**Schritte:**

0. EGit installieren und View über *Window -> Show View -> Other... -> Git -> Git Repository* hinzufügen
1. Dort GitHub-Projekt klonen mit Klick auf *Clone a Git Repository and add the clone to this view*
  * URI des GitHub-Projekts und Logindaten angeben -> *Next*
  * branches wählen -> *Finish*
2. Projekt vorbereiten
  * *File -> New -> Dynamic Web Project
  * *Project name:* Git Repository Name
  * UNCHECK *Use default location*
  * *Location:* den Pfad zum lokalen Git-Repository auswählen
  * *Target runtime* -> Apache Tomcat Version auswählen
  * Quellordner der Java-Dateien angeben (z.B. **src**) -> *Next* -> *Finish*
3. Projekt erstellen
  * Rechtsklick im *Project Explorer* auf das Projekt -> 

3. Application Server (Tomcat) einrichten
  * unter *File -> Project Structure -> Modules* das **Web Resource Directory** vom Webserver festlegen, das von der Haupt-URL (z.b. *http://localhost:8080/*) abgebildet wird, sodass eine Ressource, wie eine HTML-Datei, ausgehend von diesem Pfad angezeigt werden kann
4. Ausgabe WAR-Datei für den Tomcat-Server definieren
  * damit der Tomcat-Server die Webanwendung erstellen und anzeigen kann, muss eine WAR-Datei erstellt werden
  * dazu unter *File -> Project Structure -> Artifacts* auf das **+**-Symbol klicken und **Web Application: Archive -> <Projectname>: war exploded** auswählen
  * das *Output Directory* ggf. ändern
5. Run Configurations einrichten
  * um die Anwendung auf dem Webserver im Tomcat-Application Server automatisch erstellen und im Browser ausführen zu lassen
  * *Run -> Edit Configurations...* -> auf **"+"** links oben klicken und **Tomcat -> Local** auswählen
  * im Tab *Server* kann der gewünschte Browser gewählt werden und die URL vom localhost mit dem relativen Pfad (ausgehend vom Web Resource Directory siehe 3.) zur HTML-Datei angegeben werden (Bsp: *http://localhost:8080/index.html*)

Jetzt kann die Webanwendung über den Run-Button erstellt und direkt im Browser ausgeführt werden.



