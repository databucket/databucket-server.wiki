## Rules examples

#### Example 1. 
Rules for data where id > 0:
```json
{
  "rules": [
    ["id", ">", 0]
  ]
}
```

#### Example 2. 
Rules for data where tagId == 5:
```json
{
  "rules": [
    ["tagId", "==", 5]
  ]
}
```

#### Example 3. 
Rules for data where owner contains "robot":
```json
{
  "rules": [
    ["owner", "like", "%admin%"]
  ]
}
```

#### Example 4. 
Rules for only reserved data:
```json
{
  "rules": [
    ["reserved", "==", true]
  ]
}
```

#### Example 5. 
Rules for data where properties does not contain "black":
```json
{
  "rules": [
    ["properties", "!like", "%black%"]
  ]
}
```

#### Example 6. 
Rules for data created by "userA" or "userB":
```json
{
  "rules": [
    ["createdBy", "in", ["userA", "userB"]]
  ]
}
```