## Custom columns

This option works only with the `POST /api/bucket/{bucketName}/get` endpoint (see [Get started with API](https://github.com/databucket/databucket-server/wiki/Get-started-with-API)).
Sometimes you may want to get only particular properties or fields of the data.
In such cases, you can use the `columns` item in the request body.
The `columns` item is an array of objects with two items:
* **field** - a [base field](https://github.com/databucket/databucket-server/wiki/Fields), a property path or a property path with a function, e.g. `id`, `tagId`, `$.name`, `$.name.exists()`, `$.tags.length()`
* **title** - any string, used as the name of the value in the response

When the `columns` item is not defined, the response contains the full data structure.

Request:

```json
{
  "rules": [
    ["id", ">", 0]
  ]
}
```

Response:

```json
{
  "page": 1,
  "limit": 1,
  "sort": "id",
  "total": 504,
  "totalPages": 504,
  "data": [
    {
      "id": 1,
      "tagId": 3,
      "reserved": true,
      "owner": "user",
      "properties": {
        "company": "Example company",
        "contact": {
          "email": "jl@mail.com",
          "phone": "111-111-8927"
        },
        "eyeColor": "blue",
        "lastName": "Lennon",
        "firstName": "John"
      },
      "createdBy": "user",
      "createdAt": "2021-10-05T10:09:41.512Z",
      "modifiedBy": "user",
      "modifiedAt": "2021-10-05T10:09:41.512Z"
    }
  ]
}
```

Let's define `columns` to get only `id` and `$.firstName`:

Request:

```json
{
  "rules": [
    ["id", ">", 0]
  ],
  "columns": [
    {
      "field": "id",
      "title": "ID"
    },
    {
      "field": "$.firstName",
      "title": "First name"
    }
  ]
}
```

Response:

```json
{
  "page": 1,
  "limit": 1,
  "sort": "id",
  "total": 504,
  "totalPages": 504,
  "customData": [
    {
      "ID": 1,
      "First name": "John"
    }
  ]
}
```

Be aware that for a request with `columns`, the response data is returned in the `customData` item, not in `data`.

The data id is always returned: when `columns` doesn't contain the `id` field, Databucket adds it as an `Id` column.
