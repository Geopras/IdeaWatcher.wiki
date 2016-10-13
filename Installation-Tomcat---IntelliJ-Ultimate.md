getestet mit IntelliJ Ultimate 2016_2_4.

Zuerst den Tomcat hier runterladen: http://tomcat.apache.org/download-90.cgi --> Binary Distributions --> Core --> je nach Betriebssystem.
Entpacken.

In IntelliJ:

Menü --> File --> Settings --> Build, Excecution, Deployment --> Application Servers

Auf das "+" Klicken.
![](https://github.com/Geopras/IdeaWatcher/blob/master/Doku/Bilder/Tomcat/Backend_Tomcat-IntelliJ1.png)

Tomcat-Server auswählen.<br>
![](https://github.com/Geopras/IdeaWatcher/blob/master/Doku/Bilder/Tomcat/Backend_Tomcat-IntelliJ2.png)

Pfad auswählen, wo Tomcat entpackt liegt.
![](https://github.com/Geopras/IdeaWatcher/blob/master/Doku/Bilder/Tomcat/Backend_Tomcat-IntelliJ3.png)

So siehts fertig aus.
![](https://github.com/Geopras/IdeaWatcher/blob/master/Doku/Bilder/Tomcat/Backend_Tomcat-IntelliJ4.png)

Zum Starten des Servers muss eine Run Configuration für den Server angelegt werden.
![](https://github.com/Geopras/IdeaWatcher/blob/master/Doku/Bilder/Tomcat/Backend_Tomcat-IntelliJ5.png)

Dann auf das "+" Klicken.
![](https://github.com/Geopras/IdeaWatcher/blob/master/Doku/Bilder/Tomcat/Backend_Tomcat-IntelliJ6.png)

Anschließend wieder den TomcatServer wählen.
![](https://github.com/Geopras/IdeaWatcher/blob/master/Doku/Bilder/Tomcat/Backend_Tomcat-IntelliJ7.png)

Einen Namen eingeben. Die restlichen Einstellungen habe ich erstmal so gelassen, weil ich nicht weiß, welchen Einfluss das auf das Projekt haben wird.
![](https://github.com/Geopras/IdeaWatcher/blob/master/Doku/Bilder/Tomcat/Backend_Tomcat-IntelliJ8.png)

Und wenn die Konfiguration gespeichert ist, dann öffnet sich unten eine Leiste. Dort auf den grünen Pfeil drücken um den Server zu starten.
![](https://github.com/Geopras/IdeaWatcher/blob/master/Doku/Bilder/Tomcat/Backend_Tomcat-IntelliJ9.png)

Und dann sollte folgende Meldung kommen.
![](https://github.com/Geopras/IdeaWatcher/blob/master/Doku/Bilder/Tomcat/Backend_Tomcat-IntelliJ10.png)

https://www.jetbrains.com/help/idea/2016.1/run-debug-configuration-tomcat-server.html