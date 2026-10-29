## Rules

Rules are used to filter data. To create a rule, you can use [base fields, properties](https://github.com/databucket/databucket-server/wiki/Fields), [operators](https://github.com/databucket/databucket-server/wiki/Operators) and [functions](https://github.com/databucket/databucket-server/wiki/Functions). You can combine rules to create more sophisticated filters.

An atomic rule is a three-element array: left side, operator, right side, e.g. `["id", ">", 0]`.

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
Each side of a rule must be a field, a property (starting with `$.`) or a function (starting with `#func:`). When both sides are constants, the server answers with **400 Bad Request**. This usually happens when a property name is missing the `$.` prefix, e.g. `["name", "==", "John"]` instead of `["$.name", "==", "John"]`.

### Rules as text (legacy)
A rule can also be a string with a native SQL condition, e.g. `"id > 0"`. This is an old format and it is not recommended:
* the condition goes to the database almost as is; only the base field names (`id`, `tagId`, `owner`, `createdBy`, ...) and `@currentUser` are replaced by simple text substitution, which can also change other words containing them,
* properties have to be written in PostgreSQL JSON syntax, e.g. `properties->>'name'`.

Use the three-element arrays instead.

To see more examples, go to the [Rule examples page](https://github.com/databucket/databucket-server/wiki/Rule-examples).
