Ziel: 
* In der Entwicklungsphase innerhalb eines Sprints soll nur im **dev**-Branch gearbeitet werden
* Sobald eine Aufgabe fertig und erfolgreich getestet ist, wird sie in den **master**-Branch übernommen

`git checkout -b nameDesZweiges` --> wir erstellen uns einen Branch<br>
`git branch` --> aktueller Zweig ist grün markiert<br>

zum Pushen:<br>
Wechsel in Master: `git checkout master`<br>
`git pull`<br> --> wir holen uns den aktuellen Stand des masters
`git rebase nameDesZweiges` --> unsere Änderungen werden mit dem Master abgeglichen<br>
`git commit`<br>
`git push`<br>