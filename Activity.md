# Activity
### Required user role: ADMIN

Since 3.22.0 **Settings → Activity** shows who changed what in the project, and when: every bucket, class, view, task, job, team... created, changed or deleted, with the values before and after. It also shows the sign-ins to the project, the task runs and the bulk operations on data. The whole Databucket (all projects and the users) is in [Management → Audit log](https://github.com/databucket/databucket-server/wiki/Audit-log).

![Activity](https://github.com/databucket/databucket-server-wiki-resources/blob/master/resources/settings/activity.png)

### The table
* **When**
* **Who** - the user; the tooltip shows the role
* **Source** - `WEB` (the web application), `API` (a test, a script, a client library), `MCP` (an [AI agent](https://github.com/databucket/databucket-server/wiki/AI-agents)), `SCHEDULER` (the cron of a [job](https://github.com/databucket/databucket-server/wiki/Jobs) or a nightly job), `SYSTEM` (the server itself, e.g. a dataset import)
* **Action** - `CREATE`, `UPDATE`, `DELETE`, or an operation such as `auth.signin`, `data.delete`, `task.run` (see below)
* **Object** - the type: Bucket, Class, Columns, Enum, Filter, Group, Icon, Tag, Task, Job, Team, View, Project, User; Account (sign-ins), Data (bulk operations)
* **Name** - the name of the object
* **Changed** - the properties that changed, or the details of an operation

The newest changes are on top. The filter button (top right) shows the filters in the table header: **Who**, **Action**, **Object**, and the period under **When** (From, To, or Last hour / 24 hours / 7 days / 30 days); the button is colored while something is filtered, turning it off clears the filters. Click a row to see its changes, property by property:

| Property | Before | After |
|---|---|---|
| description | Test users | Test users of the DEV environment |
| historyLimit | | 50 |
| users | anna, tom | anna, tom, zoe |

* Links to other objects (the users of a team, the groups of a bucket, the buckets of a task, the roles of a user...) are shown as the lists of names before and after. A name that more objects have (e.g. teams of different projects) gets its id: `QA team #22`.
* Passwords, secrets and tokens are shown as `***`: you see that they changed, not the value.
* Fields that change by themselves (e.g. the next run of a job) are left out, and saving an object without a change adds nothing.
* A very long value (e.g. an icon) is shown by its length.

**⬇** exports the changes matching the filters (up to 10 000) as a CSV file.

### Operations
Next to the changes of objects, the table holds these operations, with their details (e.g. the number of rows):
* `auth.signin`, `auth.signin-failed` (with the reason), `auth.sso-*`, `auth.robot-signin`, sign-up, password change and reset, change of the project,
* `data.create` (a bulk insert: import, generation, many rows in one call), `data.delete`, `data.history-clear`, `data.history-limit` - one row per operation with the count; single inserts, changes and reservations of rows are in the [history of the bucket](https://github.com/databucket/databucket-server/wiki/Data-history), not here,
* `task.run` (a task run from the web application, the API or an agent, also by a job's Run or keyword; the cron runs of a job are in its own history), `task.schedule-disabled`, `task.keyword-run` (the jobs of a keyword, since 3.23.0),
* `bucket.index-create`, `bucket.index-drop`, `access.request`, `project.clear`, `project.dataset-import`, `project.dataset-export`, `audit.cleanup`.

### How long changes are kept
365 days by default; older ones are removed every night. The table shows *Kept for N days*. The administrator of the server sets it (see [Installation](https://github.com/databucket/databucket-server/wiki/Installation)):
```yaml
databucket:
  audit:
    enabled: true         # false: nothing is recorded
    retention-days: 365   # 0: kept for ever
    cleanup-cron: "0 45 2 * * *"
```

### Not recorded
* changes made outside Databucket, directly in the database,
* changes of the data rows themselves (see [Data history](https://github.com/databucket/databucket-server/wiki/Data-history)).

An AI agent of an ADMIN can read the same list with the MCP tool `get_activity` (see [AI agents](https://github.com/databucket/databucket-server/wiki/AI-agents)).
