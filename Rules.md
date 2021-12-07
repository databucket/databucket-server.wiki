## Rules

The rules are use to filter data. To create a rule, you can use base fields, properties and functions. You can combine rules to create more sophisticated filter.

An atomic rule can be define as:
* three-element array e.g. `["id", ">", 0]` - this is recomendded
* string e.g. `"id > 0"` - created in case you need to use the native sql condition

The **"rules"** node must be defined in the request body as an array of rule.
```json
{
  "rules": []
}
```
_Missing the **rule** node, **null** value of the **rule** node or an empty array is treated as no rules._<br />
By default, rules are treated as conjunction of all rules defined in the array.<br />
The following rules:
```json
{
  "rules": [
    ["id", ">", 10],
    ["$.name", "==", "John"]
  ]
}
```
are interpretted as:
```
id > 10 and $.name == "John"
```

There is also possibility to set manifestly the logical operator:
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
The above rules are also interpretted as:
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
The above rules are interpretted as:
```
id > 10 and $.name == "John" and ($.age > 18 or $.address.city like "New%")
```
To see more examples go to [Rule examples page](https://github.com/databucket/databucket-server/wiki/Rule-examples)