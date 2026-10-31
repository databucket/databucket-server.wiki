## Rules operators

This is the complete list of operators you can use to create [rules](https://github.com/databucket/databucket-server/wiki/Rules).

### Logical operators
* **and**
* **or**
* **!** - not

### Comparison operators
* **<** - less than
* **>** - greater than
* **<=** - less than or equal to
* **>=** - greater than or equal to
* **==** or **=** - equal
* **<>** or **!=** - not equal

* **is** - equal, where null counts as a value: `["$.age", "is", null]` matches data without age, `["reserved", "is", true]` reserved data
* **is not** - not equal, where null counts as a value: `["$.age", "is not", 30]` also matches data without age (`!=` doesn't)

To check for null, use **==** or **!=** with `null`, e.g. `["owner", "!=", null]`. Databucket turns such a rule into SQL `IS NULL` / `IS NOT NULL`. Other operators, except **is** and **is not**, can't be used with `null`. To check whether a property exists or is null, you can also use the [property functions](https://github.com/databucket/databucket-server/wiki/Fields#propertys-functions).

### Additional comparison operators
* **in** - is one of the values
* **!in** - is none of the values

The right side of `in` can be:
* a list of values, e.g. `["createdBy", "in", ["userA", "userB"]]` or `["$.color", "in", ["red", "blue"]]`,
* a property holding a JSON array. Then the rule checks whether the array contains the value from the left side, e.g. `["admin", "in", "$.roles"]` matches data with `"roles": ["user", "admin"]`. A missing property is treated as an empty array.

Both sides of `in` can't be properties.

### Pattern matching operators [(see)](https://www.postgresql.org/docs/current/functions-matching.html)
* **like** - matches the pattern
* **!like** - does not match the pattern
* **similar** - matches the SQL regular expression (`SIMILAR TO`)
* **!similar** - does not match the SQL regular expression (`NOT SIMILAR TO`)
* **~** - matches the regular expression, case sensitive
* **~*** - matches the regular expression, case insensitive
* **!~** - does not match the regular expression, case sensitive
* **!~*** - does not match the regular expression, case insensitive

The pattern matching operators compare text: properties are compared by their text value, and base fields are converted to text.
