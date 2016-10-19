Ziel: 
* In der Entwicklungsphase innerhalb eines Sprints soll nur im **dev**-Branch gearbeitet werden
* Sobald eine Aufgabe fertig und erfolgreich getestet ist, wird sie in den **master**-Branch übernommen

Mit folgenden GIT-Befehlen kann dies erreicht werden:
* Zuerst in den **dev**-Branch wechseln:
  * `git checkout -b dev`
* Mit folgendem Befehl kann geprüft werden, in welchem Branch man sich befindet:
  * `git branch`

zum Pushen:<br>
Wechsel in Master: `git checkout master`<br>
`git pull`<br> --> wir holen uns den aktuellen Stand des masters
`git rebase nameDesZweiges` --> unsere Änderungen werden mit dem Master abgeglichen<br>
`git commit`<br>
`git push`<br>