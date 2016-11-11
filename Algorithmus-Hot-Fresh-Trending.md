
### Pseudocode

`hotRatingLikes:= 0.5;`
`hotRatingFollows:= 0.3;`
`hotRatingAge:= 0.2;`
`trendingRatingLikes:= 0.3;`
`trendingRatingFollows:= 0.1;`
`trendingRatingAge:= 0.6;`

`maxLikes:= MAX(ideas.numberLikes);`
`maxFollows:= MAX(ideas.numberFollower);`
`maxAge:= Date.Now - MIN(ideas.publishDate);`

`for each idea in ideas{`
   `likeRatio:= idea.numberLikes / maxLikes;`
   `followRatio:= idea.numberFollower / maxFollows;`
   `ageRatio:= (maxAge - (Date.Now - ideas.publishDate)) / maxAge;`
   `<br>`
   `idea.hotRank:= likeRatio * hotRatingLikes + followRatio * hotRatingFollows + ageRatio * hotRatingAge;`
   `idea.trendingRank:= likeRatio * trendingRatingLikes + followRatio * trendingRatingFollows + ageRatio * trendingRatingAge;`
`}`

------------------------------------------------------------------------------
(alt, von Adré)
### Algorithmus für Hot Fresh Trending

Was soll erreicht werden?
* schnelle übersicht über relevante / gute Ideen
* es soll vermieden werden das die älteste Idee immer oben steht und nur dadurch likes bekommt
* neue Ideen müssen eine Chance bekommen an die Spitze zu kommen
Was ist zu beachten
* die Zeit -> Erstellungsdatum der Idee sowie das derzeitige Datum
* Likes In einem gewissen Zeitraum (letzter Tag / Woche / Monat ...)

### Mögliche Umsetzung

Evtl Filter
* meist geliked ablolute
* neuste
* meist geliked relativ

Was ist mit relativ gemeint
* Wie lange gibt es die Idee bereits
* Wie viele likes bekommt sie in einer Woche / Monat ...

Ab wievielen Likes ist eine Idee Hot / Fresh / Trending
* Vorschlag:
* Hot > 50 Likes
* Fresh > 20 Likes
* Trending < 20 Likes

Wegfallen von schlechten Ideen? 
* Vorschlag:
* Weniger als 20 Likes absolut nach 3 Monaten?