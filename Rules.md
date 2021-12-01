## Rules

The rules are use to filter data. To create a rule, you can use base fields, properties and functions. You can combine rules to create more sophisticated filter.

The **"rules"** node must be defined in the request body as an array of rules.
```json
{
  "rules": []
}
```
Missing the **rule** node, **null** value of the **rule** node or an empty array is treated as no rules.

By default, rules are treated as conjunction of all rules defined in the array.
```json
{
  "rules": [
    ["id", ">", 10],
    ["$.name", "==", "John"]
  ]
}
```
```
id > 10 and $.name == John
```

There is also possibility to set manifestly a logical operator:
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

You can also create nested rules:
```json
{
  "rules": [
    {
      "and": [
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
  ]
}
```
