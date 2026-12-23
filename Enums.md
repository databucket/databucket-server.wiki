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

An enum can't be removed while it is used by other items (classes, columns, filters, tasks or jobs); the tab **Used in** shows them.

### Enum item fields: 
* **Value** - value stored in the data properties
* **Text** - text that the user sees
* **Icon** - icon that the user sees: a built-in icon or a custom SVG icon (see [Icons](https://github.com/databucket/databucket-server/wiki/Icons))

### Order of the items
The items are shown in their own order - also in the list for choosing a value when editing data. The **Items** tab of the enum shows all the items in one list; to change the order, **Edit** the enum and:
* drag an item onto another row - a line shows where it lands
* **Sort items** (the button with two chevrons in the toolbar) - sorts all the items by **Value** or **Text**, **A → Z** or **Z → A**, in natural order (`item2` before `item10`, upper and lower case equal)

The new order is saved with the enum (**Save**). Clicking a column header doesn't sort the items.

Rows are dragged the same way in the other lists with an order of their own: columns, class properties, properties of filters and tasks, task actions. (Up to 3.16.0 there were also Move up / Move down arrows; Sort items and dragging since 3.16.0.)
