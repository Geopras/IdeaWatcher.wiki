##Namenskonventionen

### *id* bzw *class* für Zugriff auf HTML-Element:

* `<div id = "*[viewName_]*specialIdentifier*[_elementName]*" >`
 * Bsp. *id* Label in Profile-View: `<div id = "profileEdit_emailBlaBla_label" >`
* `<div class = "*[viewName_]*specialIdentifier*[_elementName]*" >`
 * Bsp. *class* für Profile-View: `<div class = "profileEdit_view" >`
* `*[viewName_]*` bedeutet, dass der View-Name optional angegeben werden kann, wenn es sich um eine viewspezifische Id oder Klasse handelt
* `*[_controlName]*` bedeutet, dass am Ende optional der Name eines Elements angegeben werden kann (z.B. *button*, *label*, *checkbox*, *form*, *view*) 

### Variablennamen

* JavaScript, Less: camelCase
 * Bsp.: `var irgendEinName`
* Java: Klassennamen: CamelCase
 * Bsp.: `class KlassenName`
* Java: Methodennamen: camelCase
 * Bsp.: `void methodenName()`