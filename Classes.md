# Defining classes in the project
### Required user role: ADMIN

Creating classes is optional. A class is a set of defined properties. A class definition makes it easier to define columns, filters or tasks.

![Classes](https://github.com/databucket/databucket-server-wiki-resources/blob/master/resources/settings/classes.PNG)

### Class fields: 
* **Name** - class name (*)
* **Description** - explanatory description (*)
* **Properties** - number of defined properties
* **Created by** - creator name
* **Created at** - creation date and time
* **Modified by** - last modifier (*)
* **Modified at** - last modification date and time (*)

(*) Displayed in the class selection window.

A class can't be removed while it is used by other items (buckets, tags, columns, filters or tasks); the tab **Used in** shows them.

### Properties fields:
* **Title** - column title that users see in the web application
* **Path** - JSON path of the property value
* **Type** - value type (String, Numeric, Datetime, Date, Time, Boolean, Enum)
* **Enum** - selected [enum](https://github.com/databucket/databucket-server/wiki/Enums) (available for the Enum type)
