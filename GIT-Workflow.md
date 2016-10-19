Master ist da, wir wollen lokal arbeiten:
git checkout -b nameDesZweiges
git branch --> aktueller Zweig ist grün markiert

zum Pushen:
Wechsel in Master: git checkout master
git pull
git checkout nameDesZweiges
git rebase master --> unsere Änderungen werden mit dem Master abgeglichen
git push