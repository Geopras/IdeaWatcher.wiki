##Namenskonventionen

### *id* bzw *class* für Zugriff auf HTML-Element:

* `<div id = "viewName_specialIdentifier_controlName" >`
 * Bsp. *id* Label in Profile-View: `<div id = "profileEdit_emailBlaBla_label" >`
* `<div class = "[viewName_]specialIdentifier_elementName" >`
 * `[viewName_]`bedeutet, dass der View-Name optional angegeben werden kann, wenn es sich um eine viewspezifische Klasse handelt
 * Bsp. *class* für Profile-View: `<div class = "profileEdit_view" >`

### Variablennamen

* JavaScript, Less: camelCase
 * Bsp.: `var irgendEinName`
* Java: Klassennamen: CamelCase
 * Bsp.: `class KlassenName`
* Java: Methodennamen: camelCase
 * Bsp.: `void methodenName()`