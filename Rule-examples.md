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
Data where the property "$.purchaseDate" is earlier than the current date minus one day (API version 1 only, `#func:` is refused by version 2; with version 2 compute the date in the test and compare with it, e.g. `["$.purchaseDate", "<", "2026-11-03T12:00:00.000Z"]`):
```json
{
  "rules": [
    ["$.purchaseDate::timestamp", "<", "#func:NOW() - INTERVAL '1 DAY'"]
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
