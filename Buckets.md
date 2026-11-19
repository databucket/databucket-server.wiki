# Defining buckets in the project
### Required user role: ADMIN

A bucket is the primary item in Databucket. It stores data and the history of its changes.

![Buckets](https://github.com/databucket/databucket-server-wiki-resources/blob/master/resources/settings/buckets.PNG)

### Bucket fields: 
* **Icon** - representative icon: a built-in icon (optionally with a colour) or a custom SVG icon (see [Icons](https://github.com/databucket/databucket-server/wiki/Icons))
* **Name** - [unique] bucket name (*)
* **Description** - explanatory description (*)
* **Class support** - class name (links columns or filters dedicated to this class)
* **Show in groups** - number of groups the bucket is shown in
* **Protect orphaned data** - a MEMBER can see only the data reserved by them (and only their history), an ADMIN sees all data
* **Collect data history** - enables/disables collecting the data history
* **Limit data history** - how many of the latest history entries of each data row are kept; older entries are removed every night, the entry of the creation of the row always stays. Empty: no limit (see [Data history](https://github.com/databucket/databucket-server/wiki/Data-history))
* **Indexed properties** - number of properties with a database index, so that rules on them are fast in a big bucket (see [Indexed properties](#indexed-properties) below)
* **Visible in Overview** - the bucket is listed in [Overview](https://github.com/databucket/databucket-server/wiki/Overview) also for users without access, who can ask for it (on by default)
* **Access for users** - number of users assigned to the bucket directly
* **Access via role** - role with access to the bucket (ADMIN or MEMBER); the role or a higher one, so MEMBER also lets in admins and SUPER users
* **Access via teams** - number of teams with access to the bucket
* **Created by** - creator name
* **Created at** - creation date and time
* **Modified by** - last modifier (*)
* **Modified at** - last modification date and time (*)

(*) Displayed in the bucket selection window.

See [User roles & permissions](https://github.com/databucket/databucket-server/wiki/User-roles-&-permissions) for how the access fields are combined.

## Indexed properties

In a bucket with many rows (hundreds of thousands and more) a rule on a property has to go through every row. A database index on the property makes such rules fast: in a bucket with 1 million rows a search took 16-20 ms instead of 350-500 ms.

A bucket can have **at most 5** indexed properties. Index the properties that tests and robots search by most often.

### Setting the indexes
In **Settings → Buckets**, edit the bucket and click the number in the **Indexed properties** column. The dialog has two tabs:
* **Indexes** - the indexed properties. Add a row and choose the property by its name; its path and type are set from the property.
* **Properties** - the properties to choose from: those of the class of the bucket and your own ones (title, path, type). Add a property here when the bucket has no class or the class doesn't describe it.

Saving the bucket builds the new indexes and removes the dropped ones. On a big bucket this takes a while (about 2 s for 3 indexes on 1 million rows); a progress bar is shown until it's done. The indexes are built without locking the data, so tests can keep working with the bucket meanwhile.

### The type of an index
The type of an index follows from the type of the property:

| Property type | Index type | Rules that use the index |
|---|---|---|
| Numeric | `number` | `==`, `<`, `<=`, `>`, `>=` (and *between* in the rich filter) |
| String, Enum, Date, Datetime, Time, Boolean | `text` | `==`, `in` and `like` with a fixed beginning |

The value in the rule has to be of the same kind as the index: a number for a `number` index (`["$.total", ">", 100]`), a text for a `text` index (`["$.status", "==", "NEW"]`).

An index on a Boolean property doesn't help: rules compare it with `true`/`false`, not with a text, and two values split the rows into two big halves anyway.

If the type of a property is changed later, its index is highlighted in the dialog with a warning. Edit the row and save it to set the type from the property again.

### `like` and the index
A `text` index helps `like` only when the pattern has a **fixed beginning**:

| Rule | Uses the index? |
|---|---|
| `["$.customer", "like", "A%"]` | yes |
| `["$.customer", "like", "customer-12%"]` | yes |
| `["$.customer", "like", "%-12"]` | no - the beginning is unknown, every row is checked |
| `["$.customer", "like", "%12%"]` | no |

Rules that don't use an index still work, they are only as slow as without it. This also applies to `!=`, `!in` and `!like`.

### Which properties can be indexed
* Nested properties can be indexed, at any depth, e.g. `$.group.name` or `$.address.city.zip`.
* Arrays can't: a path with an array element, such as `$.items[0].name` or `$.tags[*]`, is refused.
* The parts of a path may contain letters (of any language), digits, `_`, `-` and spaces; a dot separates the levels.

### In the API
The indexed properties are the field `indexedProperties` of a bucket in `/api/buckets`, e.g.:
```json
"indexedProperties": [
  {"path": "$.customer", "type": "text"},
  {"path": "$.total", "type": "number"}
]
```
A wrong path, a property given twice or more than 5 properties → `400`. AI agents see the indexed properties of a bucket in the MCP tool `describe_bucket` (see [AI agents](https://github.com/databucket/databucket-server/wiki/AI-agents)).
