## Functions

There is possibility to use in a **rule** the database native functions.<br />
About PostgreSQL native functions, you can read [(here)](https://www.postgresql.org/docs/14/functions.html).

For example, the `NOW()` function, returns the current time as timestamp. So we can create a simple rule using this function.
The JSON structure forces us to write the function name as a string. So, to distinguish the name of the function from the regular text, add the `#func:` prefix before the function name. Databukcet server read such a string as a function.

```json
{
  "rules": [
    ["createdAt", "<", "#func:NOW()"]		
  ]
} 
```
The above example is correct, but it does not make much sense, because it is always true. 
How can we modify this example, to get all data created at least one day ago?
To create this rule, we can use another function named **"INTERVAL"**:

```json
{
  "rules": [
    ["createdAt", "<", "#func:NOW() - INTERVAL '1 DAY'"]		
  ]
} 
```
We can also verify the correctness of such a function structures through SQL query:
```sql
select NOW() - INTERVAL '1 DAY';
```
If the SQL query works, the rule also should work.

Let's analyze example with JSON property. In the previous example, we use `createAt` field which is the standard table column with defined timestamp type. The database engine knows how to interprett rules with such a field. What happens when we need to use property, e.g. `$.birthDate`. This is keeping in the JSON, but JSON has no dedicated 

