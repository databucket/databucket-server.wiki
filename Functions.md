## Functions

The [rules](https://github.com/databucket/databucket-server/wiki/Rules) of API version 2 have no database functions: a rule compares fields, properties and constants with an [operator](https://github.com/databucket/databucket-server/wiki/Operators). What you can use instead:
* the [property functions](https://github.com/databucket/databucket-server/wiki/Fields#propertys-functions), e.g. `["$.items.length()", ">", 0]` or `["$.phone.isNull()", "==", true]`,
* `@currentUser` as a value, the name of the user who sends the request (see [Rules](https://github.com/databucket/databucket-server/wiki/Rules#the-current-user)),
* values computed by your test or script before the request, e.g. a relative date.

### Relative dates
To select data created at least one day ago, compute the date in your test and send it as a constant in the format `yyyy-MM-ddTHH:mm:ss.SSSZ`:
```json
{
  "rules": [
    ["createdAt", "<", "2026-11-15T12:00:00.000Z"]
  ]
}
```
The format needs milliseconds and the `Z` at the end. For example:
* JavaScript: `new Date(Date.now() - 24 * 60 * 60 * 1000).toISOString()`
* Java: `Instant.now().minus(1, ChronoUnit.DAYS).truncatedTo(ChronoUnit.MILLIS).toString()` (prints no milliseconds when they are 0; use `DateTimeFormatter.ofPattern("yyyy-MM-dd'T'HH:mm:ss.SSS'Z'").withZone(ZoneOffset.UTC)` to be sure)
* Python: `(datetime.now(timezone.utc) - timedelta(days=1)).strftime("%Y-%m-%dT%H:%M:%S.%f")[:-3] + "Z"`

The same works for properties. A property is stored in JSON, without a type; when it is compared with such a date constant, Databucket reads it as a timestamp:
```json
{
  "rules": [
    ["$.birthDate", "<", "2000-11-18T20:00:00.000Z"]
  ]
}
```
A value in any other format, e.g. `2000-11-18` or `2000-11-18T20:00:00Z`, is compared as text. Properties whose value doesn't start with a date (`yyyy-MM-dd`) don't match.

### Version 1
The old API version 1 (without the header `Databucket-Api-Version: 2`) accepted native SQL functions with the `#func:` prefix, e.g. `["createdAt", "<", "#func:NOW() - INTERVAL '1 DAY'"]`. Version 2 refuses them with **400 Bad Request**; compute the value in the test as shown above.
