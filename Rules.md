## Rules

Rules select data rows: in the data requests of the API (`/get`, `/reserve`, modifying and removing by rules, the data history) and in the tools of the [MCP server](https://github.com/databucket/databucket-server/wiki/AI-agents). A rule uses [base fields, properties](https://github.com/databucket/databucket-server/wiki/Fields) and [operators](https://github.com/databucket/databucket-server/wiki/Operators); rules can be combined into more sophisticated filters.

> The server checks the rules and builds the SQL safely: values go into the query only as parameters. An invalid rule is refused with **400 Bad Request** and a message saying what is wrong. Rules given as SQL text are refused (see [Rules as SQL text](#rules-as-sql-text)).

### A rule
A rule is a three-element array: left side, operator, right side, e.g. `["id", ">", 0]`.

Each side is one of:
* a base field: `id`, `tagId`, `owner`, `reserved`, `properties`, `createdBy`, `createdAt`, `modifiedBy`, `modifiedAt`,
* a property, written as a path starting with `$.`, e.g. `$.name`, `$.address.city`,
* a property function, e.g. `$.items.length()`, `$.phone.isNull()` (see [Fields](https://github.com/databucket/databucket-server/wiki/Fields#propertys-functions)),
* a constant: text, a number, `true`/`false`, `null`, or a list of constants (for `in`).

The operators are listed on the [Operators](https://github.com/databucket/databucket-server/wiki/Operators) page.

### Combining rules
The **"rules"** item of the request body is an array of rules.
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

### Ignoring case
`like` and `!like` distinguish upper and lower case. `ilike` and `!ilike` (since 3.30.2) take the same patterns and ignore it: `["$.name", "ilike", "john%"]` finds *John* and *JOHN* too.

### The current user
The `@currentUser` value is replaced with the name of the user who sends the request. For example, the following rule selects data reserved by the current user:
```json
{
  "rules": [
    ["owner", "==", "@currentUser"]
  ]
}
```

### Dates
A constant in the format `yyyy-MM-ddTHH:mm:ss.SSSZ` (with milliseconds and the `Z`, e.g. `2026-11-01T00:00:00.000Z`) is a date and time: a property compared with it is read as a timestamp, e.g. `["$.birthDate", "<", "2000-01-01T00:00:00.000Z"]`. A value in any other format is compared as text. A date relative to now is written as `@now-1d`, `@now-2h`, `@now+1w`... (since 3.21.0), e.g. `["modifiedAt", "<", "@now-1d"]`, see [Functions](https://github.com/databucket/databucket-server/wiki/Functions#relative-dates).

### Text that looks like a field or a property
Both sides of a rule are read the same way, so a rule can compare two properties, e.g. `["$.price", "<", "$.limit"]`, or a property with a field, e.g. `["$.assignee", "==", "owner"]`. The other way round, a **text constant that starts with `$` or equals a field name** (`id`, `tagId`, `owner`, `reserved`, `properties`, `createdBy`, `createdAt`, `modifiedBy`, `modifiedAt`) is not read as text:
* `["$.price", "==", "$10"]` is refused with **400** (unknown field `$10`),
* `["$.role", "==", "owner"]` compares `$.role` with the owner of the row, not with the text `owner`.

The values in the list of `in` are always constants, so compare with such a text using `in` and a one-element list, and `!in` instead of `!=`:
```json
{
  "rules": [
    ["$.price", "in", ["$10"]],
    ["$.role", "!in", ["owner"]]
  ]
}
```
For a pattern, escape the `$` at the start with a backslash (in JSON written as `\\`), e.g. `["$.price", "like", "\\$1%"]`.

### Invalid rules
When both sides of a rule are constants, the server answers with **400 Bad Request**. This usually happens when a property is missing the `$.` prefix, e.g. `["name", "==", "John"]` instead of `["$.name", "==", "John"]`. Unknown fields, operators and property functions are refused the same way.

### Rules as SQL text
Until 3.17.0 the old API version 1 also accepted SQL from the request. Since 3.17.0 these formats are refused with **400**:
* a rule given as a string with a native SQL condition, e.g. `"id > 0"` - write `["id", ">", 0]`,
* a side of a rule given as SQL with the `#func:` prefix, e.g. `"#func:NOW() - INTERVAL '1 DAY'"` - see [Functions](https://github.com/databucket/databucket-server/wiki/Functions).

The oldest filter format, the `conditions` item, still works: the server translates it like the rules (a `function` without `$.` is refused). Write new filters as rules.

The header `Databucket-Api-Version`, which selected version 2 from 3.13.0 to 3.16.x, is no longer needed and is ignored.

To see more examples, go to the [Rule examples page](https://github.com/databucket/databucket-server/wiki/Rule-examples): test data scenarios on the DEMO dataset (a user to sign in with, a valid or expired card, an adult, over the credit limit, a problem account…) and one rule at a time.
