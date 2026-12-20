# Two-tier permissions
Databucket has a two-tier permission architecture: **user roles** decide which parts of Databucket a user can use, and **custom permissions** decide which buckets, groups and views the user can see in a project. Since 3.12.0 each user has **one role**.

## User roles

The role is assigned to the user account by a SUPER user (see [Manage users](https://github.com/databucket/databucket-server/wiki/Manage-users)). It is global: a user has the same role in every project they are assigned to.

The roles form a hierarchy, **SUPER > ADMIN > MEMBER > ROBOT > AGENT**: each role can do everything the roles below it can.

| Role | Can do | Plus everything of |
|---|---|---|
| **AGENT** | For AI agents (since 3.15.0): the API and the [MCP server](https://github.com/databucket/databucket-server/wiki/AI-agents): reading, creating, modifying and reserving data, reading and searching the data history; sign-in with a client token from the SSO provider. **No deleting data, no clearing the history**, no web application. | - |
| **ROBOT** | For tests and other automation: also deleting data and clearing the data history through the API and MCP; Swagger. No web application. | AGENT |
| **MEMBER** | The project data in the web application, incl. the data history | ROBOT, AGENT |
| **ADMIN** | The project settings: creating project artifacts, assigning users to teams, custom permissions, [API tokens](https://github.com/databucket/databucket-server/wiki/Users#api-tokens) of the users (since 4.3.0); protected data; the activity of the project (who changed what) | MEMBER, ROBOT, AGENT |
| **SUPER** | The management site: creating projects and user accounts, assigning users to projects; the audit log of everything | ADMIN, MEMBER, ROBOT, AGENT |

Access to buckets, groups and views still depends on the custom permissions below, also for ADMIN and SUPER users.

Accounts created before 3.12.0 could have several roles; they work with the highest one, and saving the user in Management keeps only that one.

## Custom permissions

- You can assign custom access to **buckets**, **groups** and **views**.
- The access can be granted directly to a **user**, or to a user **role** and/or **team**.

A user has access when:

**`(access for user) or ((access via role) and (access via team))`**

- **access for user** - the user is on the list; an empty list gives no access
- **access via role** - the user's role is the selected role **or higher** (e.g. the role MEMBER lets in members, admins and SUPER users); when no role is selected, this part is fulfilled only if at least one team is selected. Before 3.12.0 the user needed exactly the selected role.
- **access via team** - the user belongs to one of the selected teams; when no team is selected, this part is fulfilled only if a role is selected

As a result, an item with no users, no role and no teams is **not visible to anyone**.

### Examples for custom permissions
"+" means that the user is on the list (Access for user) or belongs to one of the selected teams (Access via team). "-" means that teams are selected, but the user isn't in any of them.

| User role     | Result access | Access for user  | Access via role | Access via team |
| :-----------: | :-----------: | :--------------: | :-------------: | :-------------: |
| MEMBER        | 👍🏻            | + |  |  |
| ADMIN         | 👍🏻            | + |  |  |
| MEMBER        | 👍🏻            | | MEMBER | |
| ADMIN         | 👍🏻            | | MEMBER | |
| MEMBER        | 👎🏻            | | ADMIN | |
| MEMBER        | 👍🏻            | | MEMBER | + |
| MEMBER        | 👎🏻            | | MEMBER | - |
| ADMIN         | 👍🏻            | | MEMBER | + |
| MEMBER        | 👍🏻            | + | MEMBER | + |
| ADMIN         | 👍🏻            | + | MEMBER | + |
| MEMBER        | 👍🏻            | | | + |
| ADMIN         | 👍🏻            | | | + |
| MEMBER        | 👎🏻            | | | - |
| any           | 👎🏻            | | | |
