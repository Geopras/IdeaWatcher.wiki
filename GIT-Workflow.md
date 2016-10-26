*Wichtige Hinweise:* 
* In der Entwicklungsphase innerhalb eines Sprints soll nur im **dev**-Branch gearbeitet werden
* Sobald am Ende des Sprints im Review die Änderungen getestet wurden, werden sie in den **master**-Branch übernommen
* Der **master**-Branch soll möglichst nur den letzten, **funktionierenden Stand** beinhalten
* Wenn testweise Dinge ausprobiert werden sollen, dann soll dies in einem **lokalen test**-Branch geschehen, der jedoch  auf GitHub **nicht gepusht** wird
* **dev**- und **master**-Branch können auf GitHub zum einen in der "Code"-Ansicht ausgewählt und zum anderen in der "Graphs"-Ansicht unter dem Menüpunkt "Network" vom Verzweigungsverlauf angesehen werden 
* in **Intellij** kann der aktuelle Branch in der Fußleiste rechts unten kontrolliert und geändert werden (z.B. "Git: dev") -> nur die "Local Branches" sind von Interesse!

*Mit folgenden GIT-Befehlen kann im __dev__-Branch gearbeitet werden:*
* zuerst in den **dev**-Branch wechseln:
  * `git checkout -b dev`
* mit folgendem Befehl kann geprüft werden, in welchem Branch man sich befindet:
  * `git branch`
* den aktuellen Stand vom GitHub-Repository ziehen (immer bevor wieder gearbeitet wird!):
  * `git pull`
* Änderungen werden daraufhin eingecheckt:
  * `git commit`
* und in das GitHub-Repo gepusht:
  * `git push`

*Sobald die Änderungen vom __dev__-Branch in den __master__-Branch übernommen werden sollen:*
* erst in den **master**-Branch wechseln:
  * `git checkout -b master`
* dann den **master**-Branch mit dem **dev**-Branch abgleichen
  * `git rebase dev`
* und den aktualisierten **master**-Branch in das GitHub-Repo pushen:
  * `git push`

*Wenn etwas testweise ausprobiert werden soll:*
* in einen lokalen **test**-Branch wechseln:
  * `git checkout -b test`
* **test**-Branch mit **dev**-Branch abgleichen:
  * `git rebase dev`
* Änderungen dort einchecken:
  * `git commit`
* wenn Änderungen aus dem **test**-Branch in den **dev**-Branch übernommen werden sollen, dann in den **dev**-Branch wechseln:
  * `git checkout dev`
* und den **dev**-Branch mit dem **test**-Branch abgleichen:
  * `git rebase test`
* und auf GitHub pushen:
  * `git push`
* um Änderungen zu verwerfen, muss nur der **test**-Branch wieder mit dem **dev**-Branch abgeglichen werden:
  * `git checkout -b test`
  * `git rebase dev`

*Hinweise zum Branch wechseln* 
* Branch erstellen und in diesen wechseln:
  * `git checkout -b neuer_branch`
* in einen vorhandenen Branch wechseln:
  * `git checkout neuer_branch`