Nr|Beschreibung|Status (failed, progress, succes)| Bemerkungen
---|---|---|---
/T0010/| Anzeige von Ideen: Ein Nutzer kann sich Ideen gelistet nach Hot, Trending, Fresh oder nach einer Kategorie anzeigen lassen, wenn er den entsprechenden Menüpunkt auswählt.|progress|innerhalb der Ideenliste, wird beim scrollen (Mausrad) DB abgefragt |
/T0020/| Impressum anschauen: Ein Nutzer lässt sich das Impressum anzeigen. |succes | Impressum lässt sich von jeder Kategorie aufrufen|
/T0030/| Login: Ein registrierter Benutzer meldet sich erfolgreich an. |succes | es gibt kein Feedback |
/T0040/ |Logout: Ein angemeldeter Benutzer meldet sich erfolgreich ab.|succes |es gibt kein Feedback |
/T0050/ |Idee anlegen und veröffentlichen: Ein angemeldeter Benutzer legt eine neue Idee an und veröffentlicht sie.|progress/failed | wird ein Text geschrieben und man verlässt den Textarea und wechselt zurück, ist das Feld leer|
/T0060/ |Sichtbarkeit von Idee: Eine unveröffentlichte Idee ist für andere Nutzer unsichtbar. Eine veröffentlichte Idee ist dagegen sichtbar.|failed|gespeicherte Ideen sind sichtbar //  |
/T0070/ |Idee ändern: Eine Idee, die veröffentlicht, aber nicht bewertet ist, kann geändert werden. Wurde die Idee bereits bewertet ist eine Änderung nicht mehr möglich.| progress| Eigene Ideen können von sich selbst bewertet werden // Editier-Button ohne Funktion|
/T0080/ |Idee löschen: Eine Idee kann jederzeit gelöscht werden.|failed |SCHWERWIEGEND: "Beim Behandeln..." command_key_not_exists // Führt zum Ende der Session|
/T0090/| Idee bewerten und Bewertung zurücknehmen: Ein angemeldeter Benutzer kann eine veröffentlichte Idee bewerten. Die Anzahl der Bewertungen wird für diese Idee hochgezählt. Nimmt der Nutzer die Bewertung zurück wird auch die Anzahl der Bewertungen verringert.|success | |
/T0100/| Idee folgen und aufhören zu folgen: Ein angemeldeter Benutzer kann einer veröffentlichten Idee folgen.  Dann wird sie in ihn seiner Liste verfolgter Ideen angezeigt. Wenn er aufhört ihr zu folgen, wird sie aus der Liste wieder entfernt. | failed| Ideen die markiert werden, werden nicht in der eigenen Liste aufgeführt|
/T0110/ |Idee kommentieren und Kommentar löschen : Ein angemeldeter Benutzer kann eine veröffentlichte Idee kommentieren. Der Kommentar wird in der Detailansicht der Idee angezeigt. Der Kommentar kann vom Ersteller wieder gelöscht werden. |success |Kommentar erstellen und Löschen(eigene Iddeen) OK |
/T0120/ |Eigenes Profil anzeigen: Ein Benutzer kann sein eigenes Profil ansehen.| | |
/T0130/ |Benutzerdaten editieren: Ein Benutzer ändert die Angaben in seinem Profil, wie Nachname oder Vorname.| | |
/T0140/ |Allgemeines Verhalten der Webseite: Interaktionen mit der Seite und Browser| failed | Ist mann innerhalb einer Rubrik und refresht (Browser) die Seite, dann Fehlermedlung "Objekt nicht gefunden" -> kann nicht einfach geändert werden, muss im WebServer konfigureiret werden, wird nicht mehr gefixt!// Logo sollte Startseite aufrufen -> keine Funktion |