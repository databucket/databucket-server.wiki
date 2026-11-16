## Rule examples

#### Example 1.
Data where id > 0:
```json
{
  "rules": [
    ["id", ">", 0]
  ]
}
```

#### Example 2.
Data where tagId == 5:
```json
{
  "rules": [
    ["tagId", "==", 5]
  ]
}
```

#### Example 3.
Data where the owner contains "robot":
```json
{
  "rules": [
    ["owner", "like", "%robot%"]
  ]
}
```

#### Example 4.
Only reserved data:
```json
{
  "rules": [
    ["reserved", "==", true]
  ]
}
```

#### Example 5.
Data where the properties do not contain "black":
```json
{
  "rules": [
    ["properties", "!like", "%black%"]
  ]
}
```

#### Example 6.
Data created by "userA" or "userB":
```json
{
  "rules": [
    ["createdBy", "in", ["userA", "userB"]]
  ]
}
```

#### Example 7.
The date "execution" is on or after the first of January 2000, 14:30 (Zulu time expected):
```json
{
  "rules": [
    ["$.execution", ">=", "2000-01-01T14:30:00.000Z"]
  ]
}
```

#### Example 8.
Data where the property "$.onboarded" is true:
```json
{
  "rules": [
    ["$.onboarded", "==", true]
  ]
}
```

#### Example 9.
Data where the property "$.name" matches a regular expression, case insensitively:
```json
{
  "rules": [
    ["$.name", "~*", "j.*n"]
  ]
}
```

#### Example 10.
Data where the property "$.name" does not contain the a, b or c character:
```json
{
  "rules": [
    ["$.name", "!similar", "%(a|b|c)%"]
  ]
}
```

#### Example 11.
Data where the property "$.purchaseDate" is earlier than the current date minus one day. The rules have no SQL functions: the test computes the date (here on 4 November 2026, 12:00 UTC) and sends it as a constant, see [Functions](https://github.com/databucket/databucket-server/wiki/Functions#relative-dates):
```json
{
  "rules": [
    ["$.purchaseDate", "<", "2026-11-03T12:00:00.000Z"]
  ]
}
```

#### Example 12.
Data reserved by the user who sends the request:
```json
{
  "rules": [
    ["owner", "==", "@currentUser"]
  ]
}
```

#### Example 13.
Data where the array property "$.roles" contains "admin":
```json
{
  "rules": [
    ["admin", "in", "$.roles"]
  ]
}
```

#### Example 14.
Data where the property "$.phone" is missing or null:
```json
{
  "rules": [
    ["$.phone.isNull()", "==", true]
  ]
}
```

#### Example 15.
Data where the status is neither "blocked" nor "deleted":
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

#### Example 16.
Data where the property "$.price" is the text "$10" and the property "$.role" is not the text "owner". A text starting with `$` or equal to a field name would be read as a property or a field, so it is given in the list of `in` / `!in` (see [Rules](https://github.com/databucket/databucket-server/wiki/Rules#text-that-looks-like-a-field-or-a-property)):
```json
{
  "rules": [
    ["$.price", "in", ["$10"]],
    ["$.role", "!in", ["owner"]]
  ]
}
```
