## AI agents (MCP)

Since 3.15.0 Databucket has a built-in **MCP server** (Model Context Protocol), so AI agents and assistants - Claude Code, Claude Desktop, Cursor, GitHub Copilot in VS Code and others - can work with your test data: find a test account that fits a scenario, reserve it for a test, change it, check its history, prepare new data.

The agent works **as a Databucket user**: with the user's role, in the project the user signed in to, and only in the buckets the user has access to. Everything it changes is recorded under that user's name in the [data history](https://github.com/databucket/databucket-server/wiki/Data-history), as with the [API](https://github.com/databucket/databucket-server/wiki/Get-started-with-API).

### Enable the MCP server
The MCP server is off by default. Switch it on in the configuration (see [Installation](https://github.com/databucket/databucket-server/wiki/Installation)):

```yaml
databucket:
  mcp:
    enabled: true
```

or with the environment variable `DATABUCKET_MCP_ENABLED=true`. The server is then available at:

```
<databucket url>/mcp
```

It uses the **Streamable HTTP** transport and is stateless: every call stands on its own, so it works behind a load balancer and with several Databucket instances.

### A user for the agent
Create a dedicated user for the agent (see [Manage users](https://github.com/databucket/databucket-server/wiki/Manage-users)), assign it to the project and give it access to the buckets the agent should see. Choose its role:

* **AGENT** - reads, searches, inserts, modifies, reserves and releases data, reads the history; **can't delete data or clear the history**. The safe choice for an assistant that works next to people.
* **ROBOT** or higher - can also delete data.
* **ADMIN** - can also create new buckets (`create_bucket`, since 3.19.0). Give it only to an agent that prepares test environments.

See [Roles & permissions](https://github.com/databucket/databucket-server/wiki/User-roles-&-permissions). Like ROBOT, an AGENT user can't use the web application.

### Get a token
The agent sends a token in the header `Authorization: Bearer <token>`, like any API client.

**An API token** (since 4.3.0, recommended): an admin of the project creates it in **Settings → Users →** *the agent's user* **→ API tokens**, valid for up to a year, and copies it (it is shown only once) - see [API tokens](https://github.com/databucket/databucket-server/wiki/Users#api-tokens). The agent works with it until it expires or is revoked, without signing in again every day.

**A sign-in token**: sign in with the agent's user and the project (see [Get started with API](https://github.com/databucket/databucket-server/wiki/Get-started-with-API#sign-in)):

```bash
curl -s -H "Content-Type: application/json" \
     -d '{"username": "my-agent", "password": "secret", "projectId": 1}' \
     <databucket url>/api/public/signin
```

Copy the `token` from the response. With single sign-on and the password sign-in switched off, get the token with a client token from the provider instead (see [Single sign-on → Robots](https://github.com/databucket/databucket-server/wiki/Single-sign-on#robots)).

A sign-in token is valid for `jwt.expire.hours` (24 in the example configuration). When it expires, the agent's calls are refused (**401**): get a new token and update the client configuration - or use an API token instead. Both kinds are bound to one project; to work with another project, use a token of that project.

Keep the token out of files you commit: the examples below read it from the environment variable `DATABUCKET_TOKEN`.

### Connect the agent

**Claude Code**

```bash
claude mcp add --transport http databucket <databucket url>/mcp \
  --header "Authorization: Bearer $DATABUCKET_TOKEN"
```

(in PowerShell: `$env:DATABUCKET_TOKEN`), or in the project's `.mcp.json` (the variable is read when Claude Code starts; when it isn't set, the text `${DATABUCKET_TOKEN}` is sent and Databucket answers 401):

```json
{
  "mcpServers": {
    "databucket": {
      "type": "http",
      "url": "<databucket url>/mcp",
      "headers": { "Authorization": "Bearer ${DATABUCKET_TOKEN}" }
    }
  }
}
```

**Cursor** - `.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "databucket": {
      "url": "<databucket url>/mcp",
      "headers": { "Authorization": "Bearer ${env:DATABUCKET_TOKEN}" }
    }
  }
}
```

**GitHub Copilot in VS Code** - `.mcp.json` in the workspace root (or `~/.copilot/mcp-config.json` for all workspaces):

```json
{
  "mcpServers": {
    "databucket": {
      "type": "http",
      "url": "<databucket url>/mcp",
      "headers": { "Authorization": "Bearer ${DATABUCKET_TOKEN}" }
    }
  }
}
```

**Claude Desktop** and other clients that start local servers only - through the `mcp-remote` bridge (needs Node.js), in `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "databucket": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "<databucket url>/mcp", "--header", "Authorization:${AUTH_HEADER}"],
      "env": { "AUTH_HEADER": "Bearer <token>" }
    }
  }
}
```

Write `Authorization:${AUTH_HEADER}` without spaces, as above. For a Databucket address with `http://` on another machine, add `"--allow-http"` to `args` - better use `https://`, as the token travels in the header.

### Tools
The server tells the agent how to start and how to write rules; the agent picks the tools itself.

| Tool | What it does |
|---|---|
| `list_buckets` | The buckets the user has access to: name, description, class, history, protected data |
| `describe_bucket` | The fields of the bucket's class (title, property path such as `$.contact.email`, type, values of an enum), the tags of its rows and its saved tasks |
| `find_data` | Data matching the rules, one page at a time (up to 100 rows), with sorting; `limit: 0` only counts |
| `get_data` | Data by ids |
| `reserve_data` | Reserves free rows matching the rules for the user, so parallel tests and agents never get the same row |
| `release_data` | Releases reserved rows by ids |
| `insert_data` | Inserts rows (up to 100; all of them or none) and returns them with their ids |
| `generate_data` | Generates random rows on the server from a generator per property and inserts them (up to 10 000 per call; all of them or none) - see [Generating data](#generating-data) |
| `update_data` | Changes rows selected by ids or rules: sets or removes properties, sets the tag, reserves or releases |
| `delete_data` | Deletes rows, with their history, selected by ids or rules - **ROBOT or higher** |
| `run_task` | Runs a saved [task](https://github.com/databucket/databucket-server/wiki/Tasks) of the bucket (by id or name) on the rows of its filter and the given rules; `preview: true` only counts the rows (since 3.21.0). Tasks removing rows or clearing the history need **ROBOT or higher** |
| `run_jobs` | Runs all the [jobs](https://github.com/databucket/databucket-server/wiki/Jobs) with a keyword (e.g. `DEV cleaning`), one after another, as the user; `preview: true` only counts the rows; an unknown keyword: the error lists the keywords - **ROBOT or higher** (since 3.23.0) |
| `create_bucket` | Creates a bucket ready to use - data class, enums, columns and a view - from an example row - **ADMIN or higher**, see [Creating a bucket](#creating-a-bucket) |
| `get_activity` | Who changed the project's settings, newest first, with the values before and after; also sign-ins, task runs and bulk data operations; filters: who, object type, action, period (`@now-1d` or a date) - **ADMIN or higher**, see [Activity](https://github.com/databucket/databucket-server/wiki/Activity) (since 3.22.0) |
| `search_history` | The changes of the rows matching the rules, filtered by who and when changed them, optionally with the properties of each version (buckets with history) |

Rules are the same as in the API (see [Rules](https://github.com/databucket/databucket-server/wiki/Rules)): a list of `[left, operator, right]`, e.g. `[["$.account.status", "==", "active"], ["reserved", "==", false]]`, also with relative dates such as `["modifiedAt", "<", "@now-1d"]`. Rules given as SQL text are refused.

When a call fails, the agent gets a message that says what to do instead, e.g. *There is no bucket 'customers' you have access to; see list_buckets*.

### Generating data
For more than a few rows the agent doesn't write them itself - that would be slow and cost many tokens. With `generate_data` it describes **how** to fill each property and how many rows it needs, and Databucket makes the rows (with [Datafaker](https://www.datafaker.net/)). 10 000 rows take a few seconds.

```json
{
  "bucket": "dev-users",
  "count": 1000,
  "locale": "pl",
  "fields": {
    "$.login": "user-{n}",
    "$.firstName": "#{Name.firstName}",
    "$.contact.email": "user-{n}@example.com",
    "$.contact.phone": "#{numerify '###-###-###'}",
    "$.address.city": "#{Address.city}",
    "$.age": {"number": [18, 90]},
    "$.balance": {"number": [0, 5000], "decimals": 2},
    "$.status": {"oneOf": ["active", "blocked"], "weights": [9, 1]},
    "$.birthDate": {"date": ["1950-01-01", "2005-12-31"]},
    "$.lastLogin": {"datetime": ["2025-01-01", "2025-12-31T23:59:59Z"]},
    "$.type": "customer"
  }
}
```

| Generator | Value |
|---|---|
| `"#{Name.firstName}"` | A [Datafaker expression](https://www.datafaker.net/documentation/expressions/): `#{Name.fullName}`, `#{Address.city}`, `#{Internet.emailAddress}`, `#{Company.name}`, `#{Commerce.productName}`, `#{Finance.iban}`, `#{Lorem.sentence}`...; `#{numerify '###'}` (digits), `#{letterify '???'}` (letters), `#{regexify '[A-Z]{3}[0-9]{2}'}`. Text around it stays, e.g. `"+48 #{numerify '### ### ###'}"` |
| `"user-{n}"` | `{n}` is the number of the row - unique. By default it continues after the last id of the bucket, so a second call doesn't repeat the logins of the first; `startN` sets the first number |
| `{"number": [18, 90]}` | A whole number in the range; with `"decimals": 2` a number with 2 decimal places |
| `{"oneOf": ["a", "b"], "weights": [9, 1]}` | One of the values; with weights - here `a` in 90% of the rows |
| `{"date": ["2024-01-01", "2024-12-31"]}` | A date `yyyy-MM-dd` in the range |
| `{"datetime": ["2025-01-01", "2025-12-31T23:59:59Z"]}` | A UTC timestamp (ISO 8601) in the range |
| `"customer"`, `42`, `true`, `null` | The same value in every row |

Paths with dots build nested objects (`$.address.city` → `{"address": {"city": ...}}`). Also:

* `locale` - the language of the Datafaker values: `en` (default), `pl`, `de`, `fr-FR`...
* `seed` - the same seed (and fields) gives the same rows again: repeatable test data.
* `tagId`, `reserved` - as in `insert_data`.

The same generator is in the [web application](https://github.com/databucket/databucket-server/wiki/Data-generation) and in the [API](https://github.com/databucket/databucket-server/wiki/Get-started-with-API#generating-data) (since 3.20.0).

The rows are inserted by the agent's user, like rows imported by hand. A mistake in the fields (an unknown expression, a range from 90 to 18...) is reported before anything is written, with the name of the field.

### Creating a bucket
With `create_bucket` an agent with the **ADMIN** role creates a bucket ready to use in one step - everything you would otherwise set up in [Settings](https://github.com/databucket/databucket-server/wiki/Buckets), all named after the bucket:

* a [data class](https://github.com/databucket/databucket-server/wiki/Classes) with the fields, and an [enum](https://github.com/databucket/databucket-server/wiki/Enums) for each field with a list of values,
* the bucket (with the history of changes, unless `history: false`),
* [columns](https://github.com/databucket/databucket-server/wiki/Columns) with all the fields, and a [view](https://github.com/databucket/databucket-server/wiki/Views) for the members of the project, so the data table works in the web application right away.

The agent gives an **example row** - the types of the fields are guessed from its values - and/or a **list of fields**:

```json
{
  "name": "customers",
  "description": "Customers for the checkout tests",
  "sample": {"login": "anna", "age": 34, "active": true, "birthDate": "1990-05-01", "address": {"city": "Paris"}},
  "fields": [{"path": "$.status", "type": "enum", "values": ["active", "blocked"]}],
  "indexedProperties": [{"path": "$.login", "type": "text"}]
}
```

* Types from the example: a number → *numeric*, `true`/`false` → *boolean*, `yyyy-MM-dd` → *date*, a timestamp → *datetime*, `HH:mm` → *time*, other values → *string*. Nested objects give paths such as `$.address.city`; lists get no field (the rows can still have them).
* `fields` add fields or change those of the example, by path: `title`, `type` (`string`, `numeric`, `boolean`, `date`, `datetime`, `time`, `enum`) and `values` of an enum. The title is made from the path when not given (`$.address.postCode` → *Post code*).
* `access` - the lowest role that may use the bucket: `AGENT` (default - everyone in the project, AI agents too), `ROBOT`, `MEMBER` or `ADMIN`.
* `protectedData`, `indexedProperties` (up to 5, see [Indexed properties](https://github.com/databucket/databucket-server/wiki/Buckets#indexed-properties)) - as in the bucket's settings.

The bucket name must be free; a class or an enum with a taken name gets a number (*customers 2*). The answer describes the new bucket like `describe_bucket`, so the agent can fill it with `generate_data` right away. Change anything afterwards in the settings, as with buckets created by hand.

### Example prompts
* *Find in dev-users an active premium customer from Germany and reserve them for my test.*
* *Release all the rows I reserved in int-users.*
* *Who changed user 125 in dev-users last week, and what did they change?*
* *Add 5 test customers from Poland to dev-users, with the tag "new".*
* *Fill dev-users with 2000 customers: Polish names and addresses, 10% of them blocked, born between 1950 and 2005.*
* *Create a bucket "orders" for this JSON and fill it with 1000 random orders:* `{"orderNo": "A-1", "customer": {"email": "a@b.pl"}, "total": 99.9, "status": "new", "createdAt": "2025-03-01T10:00:00Z"}` *- the status is one of new, paid, shipped, cancelled.*

Agents make mistakes: give the agent a user with access only to what it needs, prefer the AGENT role, and keep the history on in the buckets it changes, so every change can be checked.
