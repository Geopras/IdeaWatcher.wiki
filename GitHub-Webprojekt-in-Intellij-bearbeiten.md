**Ziel:**
- Es soll ein vorhandenes GitHub-Projekt als Java EE-Webprojekt mit Tomcat-Application Server und WebSocket-Verbindung in Intellij bearbeitet werden

**Schritte:**

1. GitHub-Projekt klonen
  * File -> New -> Project from Version Control -> GitHub
  * Git Repository URL auswählen 
  * Klick Clone-Button
2. Projekt vorbereiten
  * wenn die Abfrage kommt, ob ein Projekt dazu angelegt werden soll, dann **NEIN** wählen
  * Projektmappe öffnen und mit rechter Maustaste auf den Projektordner klicken und **Add Framework Support** klicken
  * unter *Java EE* **Web Applications** und **WebSocket** anhaken
3. Application Server (Tomcat) einrichten
  * unter *File -> Project Structure -> Modules* das **Web Resource Directory** festlegen, das von der Haupt-URL (z.b. *http://localhost:8080/*) abgebildet wird, sodass eine Ressource, wie eine HTML-Datei ausgehend von diesem Pfad angezeigt werden kann



