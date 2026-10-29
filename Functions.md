## Functions

You can use the database native functions in a **rule**.<br />
You can read about PostgreSQL native functions [(here)](https://www.postgresql.org/docs/current/functions.html).

For example, the `NOW()` function returns the current time as a timestamp, so we can create a simple rule using this function.
In JSON, the function has to be written as a string. To distinguish the function from regular text, add the `#func:` prefix before the function name. The Databucket server reads such a string as a function.

```json
{
  "rules": [
    ["createdAt", "<", "#func:NOW()"]
  ]
}
```
The above example is correct, but it doesn't make much sense, because it is always true.
How can we modify this example to get all data created at least one day ago?
To create this rule, we can use the **INTERVAL** expression:

```json
{
  "rules": [
    ["createdAt", "<", "#func:NOW() - INTERVAL '1 DAY'"]
  ]
}
```
You can check such a function in an SQL query:
```sql
select NOW() - INTERVAL '1 DAY';
```
If the SQL query works, the rule should also work.

Let's analyze an example with a JSON property. In the previous example, we used the `createdAt` field, which is a standard table column with a defined type, so the database knows how to interpret rules with it. What happens when we use a property, e.g. `$.birthDate`? It is stored in JSON, and there is no information that it is a date and time. When you compare such a property with a date and time constant, Databucket casts the property to a timestamp before comparing:
```json
{
  "rules": [
    ["$.birthDate", "<", "2000-11-18T20:00:00.000Z"]
  ]
}
```
The constant must have exactly the format `yyyy-MM-ddTHH:mm:ss.SSSZ`, e.g. `2000-11-18T20:00:00.000Z`, with milliseconds and the `Z` at the end. A value in any other format, e.g. `2000-11-18` or `2000-11-18T20:00:00Z`, is compared as text.

When you compare a property with the result of a function, you need to force the cast to a timestamp by adding `::timestamp` to the property, like in the following example:

```json
{
  "rules": [
    ["$.birthDate::timestamp", "<", "#func:NOW() - INTERVAL '5 YEARS'"]
  ]
}
```
