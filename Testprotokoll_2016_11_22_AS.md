Nr|Beschreibung|Status (open, progress, succes)| Bemerkungen
---|---|---|---
/T0010/| Anzeige von Ideen: Ein Nutzer kann sich Ideen gelistet nach Hot, Trending, Fresh oder nach einer Kategorie anzeigen lassen, wenn er den entsprechenden Menüpunkt auswählt.|in progress | Testdaten sind noch nicht nach Kategorien sortiert --> keine Ahnung, ob Kategorien die richtigen Ideen ziehen|
/T0020/| Impressum anschauen: Ein Nutzer lässt sich das Impressum anzeigen. |in progress | muss noch an eine andere Stelle gehängt werden --> Stefan schaut sich das an |
/T0021/|Registrierung|sucess||
/T0030/| Login: Ein registrierter Benutzer meldet sich erfolgreich an. Die HotView wird eingeblendet. |sucess | |
/T0040/ |Logout: Ein angemeldeter Benutzer meldet sich erfolgreich ab. Die HotView wird eingeblendet.|success | |
/T0050/ |Idee anlegen und veröffentlichen: Ein angemeldeter Benutzer legt eine neue Idee an und veröffentlicht sie.|open |André: HTML und CSS stehen, Logik steht noch aus //Backend: Flo ist dran |
/T0060/ |Sichtbarkeit von Idee: Eine unveröffentlichte Idee ist für andere Nutzer unsichtbar. Eine veröffentlichte Idee ist dagegen sichtbar.|open | wird vorerst ignoriert, bis die anderen Themen stehen.|
/T0070/ |Idee ändern: Eine Idee, die veröffentlicht, aber nicht bewertet ist, kann geändert werden. Wurde die Idee bereits bewertet ist eine Änderung nicht mehr möglich.|open | Edit-Button in MyIdeasList muss angelegt werden, führt zu CreateIdeaView|
/T0080/ |Idee löschen: Eine Idee kann jederzeit gelöscht werden.|open | Delete-Button auf MyIdeasView und Backendlogik.|
/T0090/| Idee bewerten und Bewertung zurücknehmen: Ein angemeldeter Benutzer kann eine veröffentlichte Idee bewerten. Die Anzahl der Bewertungen wird für diese Idee hochgezählt. Nimmt der Nutzer die Bewertung zurück wird auch die Anzahl der Bewertungen verringert.|in progress |dringend Testdaten benötigt |
/T0100/| Idee folgen und aufhören zu folgen: Ein angemeldeter Benutzer kann einer veröffentlichten Idee folgen.  Dann wird sie in ihn seiner Liste verfolgter Ideen angezeigt. Wenn er aufhört ihr zu folgen, wird sie aus der Liste wieder entfernt. |in progress | dringend Testdaten benötigt|
/T0110/ |Idee kommentieren und Kommentar löschen : Ein angemeldeter Benutzer kann eine veröffentlichte Idee kommentieren. Der Kommentar wird in der Detailansicht der Idee angezeigt. Der Kommentar kann vom Ersteller wieder gelöscht werden. | in progress|Kommentar kann annähernd gespeichert werden. Löschen eines Kommentars wird nur falls noch Zeit ist umgesetzt.|
/T0120/ |Eigenes Profil anzeigen: Ein Benutzer kann sein eigenes Profil ansehen.|in progress |profileEditView funktioniert, myIdeas und followedIdeas noch nicht --> Georg kriegt das hin. |
/T0130/ |Benutzerdaten editieren: Ein Benutzer ändert die Angaben in seinem Profil, wie Nachname oder Vorname.| in progress| Änderungen möglich, leider funktioniert speichern nicht. --> Stefan debuggt das.|

** Wie kann der Nutzer seinen Kommentar wieder löschen?**<br>
Vorschlag: IdeeDetailansicht --> Kommentarliste, eigene Kommentare mit klickbarem Kreuz