##Namenskonventionen

### *id* bzw *class* für Zugriff auf HTML-Element:

* `<div id = "viewName_specialIdentifier_elementName" >`
 * Bsp. *id* Label in Profile-View: `<div id = "profileEdit_emailBlaBla_label" >`
* `<div class = "[viewName_]specialIdentifier[_elementName]" >`
 * Bsp. *class* für Profile-View: `<div class = "profileEdit_view" >`
 * bei Klassen muss der Name nicht zwingend View- oder Element-abhängig sein! Deswegen können sie auch weggelassen werden

### Variablennamen

* JavaScript, Less: camelCase
 * Bsp.: `var irgendEinName`
* Java: Klassennamen: CamelCase
 * Bsp.: `class KlassenName`
* Java: Methodennamen: camelCase
 * Bsp.: `void methodenName()`