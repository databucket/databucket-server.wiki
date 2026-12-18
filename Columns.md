# Defining columns in the project
### Required user role: ADMIN

Definitions of columns are required to create views. Use **Duplicate** (over the list, next to **Add**) to create a new definition from the chosen one.

![Columns](https://github.com/databucket/databucket-server-wiki-resources/blob/master/resources/settings/columns.PNG)

### Columns fields: 
* **Name** - columns name (*)
* **Description** - explanatory description (*)
* **Class support** - class name (links columns in the view definition with the same class name)
* **Columns** - number of defined column items
* **Created by** - creator name
* **Created at** - creation date and time
* **Modified by** - last modifier (*)
* **Modified at** - last modification date and time (*)

(*) Displayed in the columns selection window.

### Column item fields: 
* **Enabled** - data for the column is loaded (checked) or not (unchecked)
* **Title** - column title (taken from the property title)
* **Hidden** - data for the column is loaded but not visible
* **Width** - column width as a percentage of the whole table width (it may not work precisely, but e.g. 1% gives the minimum possible width for the column)
* **Editable** - when the data in the column can be edited (Always, Never, On add, On update)
* **Sorting** - if checked, sorting by the column is enabled
* **Filtering** - if checked, filtering by the column is enabled
