# Defining columns in the project
### Required user role: ADMIN

Definitions of columns are required to create views. Use **Duplicate** (over the list, next to **Add**) to create a new definition from the chosen one.

![Columns](https://github.com/databucket/databucket-server-wiki-resources/blob/master/resources/settings/columns.PNG)

### Columns fields: 
* **Name** - columns name (*)
* **Description** - explanatory description (*)
* **Class** - class name (links columns in the view definition with the same class name)
* **Columns** - number of defined column items
* **Created by** - creator name
* **Created at** - creation date and time
* **Modified by** - last modifier (*)
* **Modified at** - last modification date and time (*)

(*) Displayed in the columns selection window.

### Column item fields: 
* **Title** - column title (taken from the property title)
* **Hidden** - the column is hidden at first; users can show it in the menu **Columns** of the table
* **Width** - the width the column starts with, in pixels (e.g. `120`); empty: as wide as its content. A width a user sets by dragging takes precedence.
* **Editable** - when the data in the column can be edited (Always, Never, On add, On update)
* **Sorting** - if checked, sorting by the column is enabled
* **Filtering** - if checked, filtering by the column is enabled
