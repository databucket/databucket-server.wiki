## Rule examples

The examples are in two parts:
* [Test data scenarios](#test-data-scenarios) - rules that find the data a test needs, written for the users of the built-in **DEMO** dataset,
* [One rule at a time](#one-rule-at-a-time) - short examples of the fields, operators and property functions.

### Test data scenarios
The rules below work on the bucket `dev-users` of the **DEMO** dataset (import it into an empty project from Management → Projects, see [Manage projects](https://github.com/databucket/databucket-server/wiki/Manage-projects)). Each user there has properties like these (shortened):
```json
{
  "firstName": "Emily",
  "birthDate": "1964-11-13",
  "contact": {"email": "emily.jones@outlook.com", "phone": "+1 282-076-6402", "preferredChannel": "email"},
  "address": {"city": "Chicago", "postCode": "60697", "country": "US"},
  "company": {"name": "AlphaTrade Corp.", "address": {"city": "Boston", "country": "US"}},
  "payment": {
    "method": "card", "balance": 2168.37, "creditLimit": 10000,
    "card": {"brand": "mastercard", "expiry": "2028-08"},
    "lastPayment": {"date": "2026-06-18T15:32:12.690Z", "amount": 1984.73, "status": "paid"}
  },
  "account": {"type": "premium", "status": "active", "verified": true, "lastLoginAt": "2026-04-14T17:22:12.376Z", "loyaltyPoints": 2164},
  "auth": {"login": "ejones", "password": "Demo!7790z", "role": "MEMBER"}
}
```
Send the rules to `/get` to find data, or to `/reserve` to take it for a test (see [Get started with API](https://github.com/databucket/databucket-server/wiki/Get-started-with-API)).

#### A user to sign in with
A free (not reserved), active and verified user. Reserve it, so that a test running in parallel doesn't get the same one:
```json
{
  "rules": [
    ["reserved", "==", false],
    ["$.account.status", "==", "active"],
    ["$.account.verified", "==", true]
  ]
}
```
```bash
curl -X POST "<databucket url>/api/bucket/dev-users/reserve?limit=1" \
  -H "Authorization: Bearer $TOKEN" -H "Databucket-Api-Version: 2" -H "Content-Type: application/json" \
  -d '{"rules": [["reserved", "==", false], ["$.account.status", "==", "active"], ["$.account.verified", "==", true]]}'
```
With `limit=0`, `/reserve` reserves nothing and only says how many such users are free (`available`) - a quick check before a test run.

#### A user who pays with a valid card
The card expiry is a text like `2028-08`. Such texts compare in the order of the dates, so the test computes the current month (e.g. in JavaScript `new Date().toISOString().slice(0, 7)`) and sends it:
```json
{
  "rules": [
    ["$.payment.method", "==", "card"],
    ["$.payment.card.expiry", ">=", "2026-11"]
  ]
}
```
Change `>=` to `<` to get a user with an **expired** card for a negative test.

#### An adult user
The birth date is a text like `1964-11-13`; a user is an adult when born on or before the same day 18 years ago. The test computes that day:
```json
{
  "rules": [
    ["$.birthDate", "<=", "2008-11-17"]
  ]
}
```

#### A user over the credit limit
Both sides of a rule can be properties. Numbers are compared as numbers:
```json
{
  "rules": [
    ["$.payment.balance", ">", "$.payment.creditLimit"]
  ]
}
```

#### A user who lives in another country than their company
A property compared with a nested property of the same row:
```json
{
  "rules": [
    ["$.address.country", "!=", "$.company.address.country"]
  ]
}
```

#### A user from Warsaw or Kraków with a mobile phone
`in` with a list of values, and a property function that checks that the property is set:
```json
{
  "rules": [
    ["$.address.country", "==", "PL"],
    ["$.address.city", "in", ["Warszawa", "Kraków"]],
    ["$.contact.mobile.isNotNull()", "==", true]
  ]
}
```

#### A user with a problem
An account that is suspended or locked, or whose last payment failed - for tests of error messages:
```json
{
  "rules": [
    {
      "or": [
        ["$.account.status", "in", ["suspended", "locked"]],
        ["$.payment.lastPayment.status", "==", "failed"]
      ]
    }
  ]
}
```

#### A German or French user who can be contacted
The account is not closed and the user has a preferred channel. `!` negates the whole group:
```json
{
  "rules": [
    ["$.address.country", "in", ["DE", "FR"]],
    {
      "!": {
        "or": [
          ["$.account.status", "==", "closed"],
          ["$.contact.preferredChannel", "==", "none"]
        ]
      }
    }
  ]
}
```

#### A loyal customer
A premium or VIP account with at least 2000 loyalty points who is not an administrator:
```json
{
  "rules": [
    ["$.account.type", "in", ["premium", "vip"]],
    ["$.account.loyaltyPoints", ">=", 2000],
    ["$.auth.role", "!=", "ADMIN"]
  ]
}
```

#### A user who hasn't signed in for 90 days
`lastLoginAt` is a date and time with milliseconds and `Z`, so it is compared as a timestamp. The test computes the moment 90 days ago (see [Functions](https://github.com/databucket/databucket-server/wiki/Functions#relative-dates)):
```json
{
  "rules": [
    ["$.account.lastLoginAt", "<", "2026-08-19T12:00:00.000Z"]
  ]
}
```

#### A British user with a Gmail address
`like` for a simple pattern, a regular expression (`~`) for the format of a British post code:
```json
{
  "rules": [
    ["$.contact.email", "like", "%@gmail.com"],
    ["$.address.postCode", "~", "^[A-Z]{1,2}[0-9]"]
  ]
}
```

#### Incomplete test data
Users who pay by bank transfer but have no IBAN - rules are also a quick way to check the quality of the test data:
```json
{
  "rules": [
    ["$.payment.method", "==", "transfer"],
    ["$.payment.iban.isNull()", "==", true]
  ]
}
```

#### What the robot changed in the last 24 hours
The base fields of a row: rows that `demo-robot` modified in the last 24 hours (the test computes the moment):
```json
{
  "rules": [
    ["modifiedBy", "==", "demo-robot"],
    ["modifiedAt", ">=", "2026-11-16T12:00:00.000Z"]
  ]
}
```

#### My reserved users
The users reserved by whoever sends the request - e.g. to release them after a test run:
```json
{
  "rules": [
    ["owner", "==", "@currentUser"]
  ]
}
```

### One rule at a time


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
