# Defining enums in the project
### Required user role: ADMIN

Creating enums is optional. With enums, you can strictly define the values that a property takes. In addition, each enum item has a representative text or icon.

![Enums](https://github.com/databucket/databucket-server-wiki-resources/blob/master/resources/settings/enums.PNG)

### Enum fields: 
* **Name** - enum name (*)
* **Description** - explanatory description (*)
* **Icons enabled** - if **true**, the icon is shown instead of the text
* **Items** - number of items defined for the enum
* **Created by** - creator name
* **Created at** - creation date and time
* **Modified by** - last modifier (*)
* **Modified at** - last modification date and time (*)

(*) Displayed in the enums selection window.

An enum can't be removed while it is used by other items (columns, filters or tasks).

### Enum item fields: 
* **Value** - value stored in the data properties
* **Text** - text that the user sees
* **Icon** - icon that the user sees: a built-in icon or a custom SVG icon (see [Icons](https://github.com/databucket/databucket-server/wiki/Icons))
