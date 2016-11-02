##Namenskonventionen

### *id* für Zugriff auf HTML-Element:

* `<div id = "viewName_specialIdentifier_controlName" >`
* Bsp. Label in Profile-View: `<div id = "profileEdit_emailBlaBla_label" >`
 
### *class* für Klassifizierung von HTML-Elementen

* damit *class* eindeutig von *id* unterscheidbar ist, beginnt bei *class* der Name mit einem Punkt, 
* `<div id = ".viewName_specialIdentifier_controlName" >`
* Bsp. Button in Profile-View: `<div class = ".profileEdit_emailBlaBla_button" >`

### Variablennamen

* JavaScript, Less: camelCase
 * Bsp.: `var irgendEinName`
* Java: Klassennamen: CamelCase
 * Bsp.: `class KlassenName`
* Java: Methodennamen: camelCase
 * Bsp.: `void methodenName()`