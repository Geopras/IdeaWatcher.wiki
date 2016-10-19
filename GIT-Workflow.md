Ziel: 
* In der Entwicklungsphase innerhalb eines Sprints soll nur im **dev**-Branch gearbeitet werden
* Sobald eine Aufgabe fertig und erfolgreich getestet ist, wird sie in den **master**-Branch übernommen

Mit folgenden GIT-Befehlen kann dies erreicht werden:
* Zuerst in den **dev**-Branch wechseln:
  * `git checkout -b dev`
* Mit folgendem Befehl kann geprüft werden, in welchem Branch man sich befindet:
  * `git branch`
* den aktuellen Stand vom **dev**-Branch ziehen (immer bevor wieder gearbeitet wird!):
  * `git pull`
* Änderungen werden daraufhin eingecheckt:
  * `git commit`
* und in das GitHub-Repo gepusht:
  * `git push`

`git rebase nameDesZweiges` --> unsere Änderungen werden mit dem Master abgeglichen<br>
`git commit`<br>
`git push`<br>