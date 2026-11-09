## Rules

Rules are used to filter data. To create a rule, you can use [base fields, properties](https://github.com/databucket/databucket-server/wiki/Fields), [operators](https://github.com/databucket/databucket-server/wiki/Operators) and [functions](https://github.com/databucket/databucket-server/wiki/Functions). You can combine rules to create more sophisticated filters.

An atomic rule is a three-element array: left side, operator, right side, e.g. `["id", ">", 0]`.

> **API version 2** (since 3.13.0). Send the header `Databucket-Api-Version: 2` with the data requests (`/get`, `/reserve`, modifying and removing by rules, clearing the history by rules). The rules keep the format described here; the server checks them and builds the SQL safely. Version 2 refuses (with **400 Bad Request**) only the rules given as SQL text and the `#func:` prefix (see [below](#rules-as-text-and-func-version-1-only)), and the old `conditions` item. Without the header the old version 1 answers; it will be marked as deprecated and later removed, so move your tests to version 2. The web application already uses version 2.

The **"rules"** item must be defined in the request body as an array of rules.
```json
{
  "rules": []
}
```
_A missing **rules** item, a **null** value or an empty array means no rules, i.e. all data matches._<br />
By default, all rules in the array are combined with **and**.<br />
The following rules:
```json
{
  "rules": [
    ["id", ">", 10],
    ["$.name", "==", "John"]
  ]
}
```
are interpreted as:
```
id > 10 and $.name == "John"
```

You can also set the logical operator explicitly:
```json
{
  "rules": [
    {
      "and": [
        ["id", ">", 10],
        ["$.name", "==", "John"]
      ]
    }
  ]
}
```
The above rules are also interpreted as:
```
id > 10 and $.name == "John"
```

You can also create nested rules:
```json
{
  "rules": [
    ["id", ">", 10],
    ["$.name", "==", "John"],
    {
      "or": [
        ["$.age", ">", 18],
        ["$.address.city", "like", "New%"]
      ]
    }
  ]
}
```
The above rules are interpreted as:
```
id > 10 and $.name == "John" and ($.age > 18 or $.address.city like "New%")
```

To negate a group of rules, use the **"!"** operator:
```json
{
  "rules": [
    {
      "!": {
        "or": [
          ["$.status", "==", "blocked"],
          ["$.status", "==", "deleted"]
        ]
      }
    }
  ]
}
```
The above rules are interpreted as:
```
not ($.status == "blocked" or $.status == "deleted")
```

### The current user
The `@currentUser` value is replaced with the name of the user who sends the request. For example, the following rule selects data reserved by the current user:
```json
{
  "rules": [
    ["owner", "==", "@currentUser"]
  ]
}
```

### Invalid rules
Each side of a rule must be a field, a property (starting with `$.`), a property function (e.g. `$.items.length()`, see [Functions](https://github.com/databucket/databucket-server/wiki/Functions)) or a constant. When both sides are constants, the server answers with **400 Bad Request**. This usually happens when a property name is missing the `$.` prefix, e.g. `["name", "==", "John"]` instead of `["$.name", "==", "John"]`.

Both sides are read the same way, so a rule can compare two properties, e.g. `["$.price", "<", "$.limit"]`. The other way round, a **text value that starts with `$` or equals a field name** (`id`, `tagId`, `owner`, `reserved`, `properties`, `createdBy`, `createdAt`, `modifiedBy`, `modifiedAt`) is read as a property or a field, not as text: `["$.price", "==", "$10"]` fails with **400** (unknown field `$10`), and `["$.role", "==", "owner"]` compares `$.role` with the owner of the row. To compare with such a text, use the [rich filter format](#the-rich-filter-format-logic), where a constant is always a constant: `{"==": [{"var": "$.role"}, "owner"]}`.

### The rich filter format (logic)
Instead of `rules`, a request can send `logic`: the [JsonLogic](https://jsonlogic.com) the rich filter of the web application saves, e.g. `{"and": [{"==": [{"var": "$.name"}, "John"]}]}`. With version 2 both can be sent; they are combined with **and**.

### Rules as text and #func: (version 1 only)
With API version 1 a rule can also be a string with a native SQL condition, e.g. `"id > 0"`, and a side of a rule can be SQL with the `#func:` prefix. **Version 2 refuses both.** This is an old format and it is not recommended:
* the condition goes to the database almost as is; only the base field names (`id`, `tagId`, `owner`, `createdBy`, ...) and `@currentUser` are replaced by simple text substitution, which can also change other words containing them,
* properties have to be written in PostgreSQL JSON syntax, e.g. `properties->>'name'`.

Use the three-element arrays instead; they work with both versions.

To see more examples, go to the [Rule examples page](https://github.com/databucket/databucket-server/wiki/Rule-examples).
