## Fields

To build a **rule**, you use base fields, properties or property functions.
This is the list of available fields:

### Base fields
* **id** - (Numeric) data id
* **tagId** - (Numeric) tag id
* **owner** - (String) the name of the user who reserved the data
* **reserved** - (Boolean) whether the data is reserved
* **properties** - (JSON) properties defined by users
* **createdAt** - (Datetime) date and time of creation
* **createdBy** - (String) the name of the user who created the data
* **modifiedAt** - (Datetime) date and time of the last modification
* **modifiedBy** - (String) the name of the user who last modified the data

### Properties
Data stored in the properties field. They are defined by users. Use a JSON path to refer to a property.
Examples:
* **$.name** - the **"name"** property from the **root** node
* **$.address.street** - the **"street"** property from the **"address"** subnode

### Property's functions
In the examples below, **property** stands for the name of your property.
* **$.property.exists()** - whether the property exists
* **$.property.notExists()** - whether the property does not exist
* **$.property.isNull()** - whether the property is missing or null
* **$.property.isNotNull()** - whether the property exists and is not null
* **$.property.isEmpty()** - the same as `isNull()` (left side of a rule and custom columns only)
* **$.property.isNotEmpty()** - the same as `isNotNull()` (left side of a rule and custom columns only)
* **$.property.length()** - the number of elements in the array; 0 when the property is missing

The functions return a Boolean (except `length()`), so compare them with `true` or `false`, e.g. `["$.phone.isNull()", "==", true]`.

Be aware that on the left side of a rule, and in [custom columns](https://github.com/databucket/databucket-server/wiki/Custom-columns), Databucket can't tell a missing property from a property set to `null`: there `exists()` works like `isNotNull()`, and `notExists()` like `isNull()`. The difference between them is kept only when the function is on the right side of a rule.
