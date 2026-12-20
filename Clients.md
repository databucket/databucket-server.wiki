## Clients

Instead of calling the [API](https://github.com/databucket/databucket-server/wiki/Get-started-with-API) yourself, use a client library in your automated tests. The clients have the same features and version numbers:
* sign-in with a user name and password, or with a token of your identity provider ([SSO robot accounts](https://github.com/databucket/databucket-server/wiki/Single-sign-on#robots)); the token is renewed when it expires; or an [API token](https://github.com/databucket/databucket-server/wiki/Users#api-tokens) (Databucket 4.3.0+) - no password at all,
* the project by name or id,
* insert, get, find (paging, sort, count), reserve and release, update, delete, the data history and the history search,
* [rules](https://github.com/databucket/databucket-server/wiki/Rules) written in code, e.g. `Rule.property("$.account.status").eq("active")`; the rules of the **API request** tab of the rich filter (see [Filtering](https://github.com/databucket/databucket-server/wiki/Filtering#the-filter-as-an-api-request)) can be passed as they are,
* parallel tests never reserve the same row.

The current version is **2.5.0**. The clients 2.x use the safe rules: Databucket **3.13.0** or newer (the history search and the history for ROBOT accounts need **3.14.0**). Skipping the counting makes a difference from **3.16.3** for reserving (`one()`, and `withoutCount()` / `without_count()` of a reservation) and from **3.18.1** for a page of rows (`list()` and `first()`, and `withoutCount()` / `without_count()` of a search, which then returns `total` -1); older servers ignore it and count. Running jobs needs **3.23.0**. Since 2.4.0 the clients change data rows with PATCH (Databucket **3.26.0**); an older server answers 405 and the client uses PUT from then on, so they work with every 3.x (3.17.0 removed the old API version 1). Since 2.4.1 the clients always say whether to count (`count=true` or `count=false`), because Databucket **3.27.0** counts only when asked; use 2.4.1 or newer with 3.27.0, otherwise a counted search returns `total` -1 and a reservation `available` -1. Since 2.5.0 the clients know when an API token (Databucket **4.3.0**) expires and warn once 14 days before (see [The user of the tests](#the-user-of-the-tests)).

| Language | Package | Requirements | Repository |
|---|---|---|---|
| Java | Maven Central [`pl.databucket:databucket-client`](https://central.sonatype.com/artifact/pl.databucket/databucket-client) | Java 11+ | [databucket-java-client](https://github.com/databucket/databucket-java-client) |
| Python | PyPI [`databucket-client`](https://pypi.org/project/databucket-client/) | Python 3.10+ | [databucket-python-client](https://github.com/databucket/databucket-python-client) |
| JavaScript / TypeScript | npm [`databucket-client`](https://www.npmjs.com/package/databucket-client) | Node.js 20.19+ | [databucket-js-client](https://github.com/databucket/databucket-js-client) |

The README of each repository describes the whole API of the client, with examples for test frameworks (e.g. a pytest fixture).

**Runnable examples:** [databucket-examples](https://github.com/databucket/databucket-examples) - small projects with tests that reserve, change, create and find data on the DEMO dataset: reserving a user for a test and releasing it afterwards (also when the test fails), parallel tests, recording changes and checking the history, environment configuration. The same scenarios in Java (JUnit 5), Python (pytest) and JavaScript / TypeScript (Playwright Test).

### Java
```xml
<dependency>
  <groupId>pl.databucket</groupId>
  <artifactId>databucket-client</artifactId>
  <version>2.5.0</version>
</dependency>
```
```java
Databucket databucket = Databucket.builder("https://databucket.example.com")
        .password("tests-robot", System.getenv("DATABUCKET_PASSWORD"))
        .project("Acme Shop")
        .build();

Bucket<Map<String, Object>> users = databucket.bucket("dev-users");

// reserve one free active user for this test
DataRow<Map<String, Object>> user = users.reserve(Rules.where(
                Rule.property("$.account.status").eq("active"),
                Rule.property("$.address.country").in("GB", "PL")))
        .one()
        .orElseThrow();

// ... the test ...

users.release(user.getId());
```

### Python
```shell
pip install databucket-client
```
```python
import os
from databucket import Databucket, Rule, Rules

databucket = Databucket(
    "https://databucket.example.com",
    username="tests-robot",
    password=os.environ["DATABUCKET_PASSWORD"],
    project="Acme Shop",
)

users = databucket.bucket("dev-users")

# reserve one free active user for this test
user = users.reserve(
    Rules.where(
        Rule.property("$.account.status").eq("active"),
        Rule.property("$.address.country").in_("GB", "PL"),
    )
).one()
assert user, "No free active user"

# ... the test ...

users.release(user.id)
```

### JavaScript / TypeScript
```shell
npm install --save-dev databucket-client
```
```ts
import { Databucket, Rule, Rules } from 'databucket-client';

const databucket = new Databucket({
  url: 'https://databucket.example.com',
  username: 'tests-robot',
  password: process.env.DATABUCKET_PASSWORD,
  project: 'Acme Shop',
});

const users = databucket.bucket('dev-users');

// reserve one free active user for this test
const user = await users
  .reserve(Rules.where(
    Rule.property('$.account.status').eq('active'),
    Rule.property('$.address.country').in('GB', 'PL')))
  .one();
if (!user) throw new Error('No free active user');

// ... the test ...

await users.release(user.id);
```

### Running jobs
Since the clients 2.3.0 (Databucket 3.23.0) a test run can start the [jobs](https://github.com/databucket/databucket-server/wiki/Jobs) of a keyword, e.g. to clean the test data before the tests (ROBOT or higher):

| Java | Python | JavaScript |
|---|---|---|
| `databucket.runJobs("DEV cleaning")` / `previewJobs(...)` | `databucket.run_jobs("DEV cleaning", preview=False)` | `await databucket.runJobs('DEV cleaning', { preview: false })` |

The jobs run one after another as the signed-in user; the result lists each job with its status and rows, and a failed job doesn't stop the others.

### The user of the tests
Create a dedicated user for the tests, e.g. with the **ROBOT** role (see [Roles & permissions](https://github.com/databucket/databucket-server/wiki/User-roles-&-permissions)), and keep its password or client secret in the secrets of your CI, not in the code.

**API token** (Databucket 4.3.0+, recommended): an admin of the project creates one for that user in **Settings → Users → API tokens** (see [API tokens](https://github.com/databucket/databucket-server/wiki/Users#api-tokens)), valid for up to a year. Give it to the client instead of the user name and password - the token holds the project:

```java
Databucket databucket = Databucket.builder(url).token(System.getenv("DATABUCKET_TOKEN")).build();
```
```python
databucket = Databucket(url, token=os.environ["DATABUCKET_TOKEN"])
```
```ts
const databucket = new Databucket({ url, token: process.env.DATABUCKET_TOKEN });
```

The clients (2.5.0+) warn once when the token expires within 14 days (Java: a WARNING of `System.Logger`, Python: the logger `databucket` or `on_token_expiring`, JavaScript: `console.warn` or `onTokenExpiring`) and tell when with `tokenExpiresAt()` / `token_expires_at()`. A refused token (expired, revoked, the user disabled or out of the project) raises an error with the status 401 that says so: ask the admin for a new token. AI agents use the [MCP server](https://github.com/databucket/databucket-server/wiki/AI-agents) instead of a client.
