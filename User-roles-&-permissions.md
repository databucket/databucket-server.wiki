# Two-tier permissions
Databucket has a two-tier permission architecture: **user roles** decide which parts of Databucket a user can use, and **custom permissions** decide which buckets, groups and views the user can see in a project. Each user can be assigned multiple roles.

## User roles

Roles are assigned to the user account by a SUPER user (see [Manage users](https://github.com/databucket/databucket-server/wiki/Manage-users)). They are global: a user has the same roles in every project they are assigned to.

- **SUPER** - access to the management site (creating projects and user accounts, assigning users to projects)
- **ADMIN** - access to the project settings (creating project artifacts, assigning users to teams, custom permissions)
- **MEMBER** - access to the project data in the web application and through the API (access to artifacts by custom permissions)
- **ROBOT** - API access only: reading, creating, modifying, deleting and reserving data (access to artifacts by custom permissions). A ROBOT can't read or clear the data history.

## Custom permissions

- You can assign custom access to **buckets**, **groups** and **views**.
- The access can be granted directly to a **user**, or to a user **role** and/or **team**.

A user has access when:

**`(access for user) or ((access via role) and (access via team))`**

- **access for user** - the user is on the list; an empty list gives no access
- **access via role** - the user has the selected role; when no role is selected, this part is fulfilled only if at least one team is selected
- **access via team** - the user belongs to one of the selected teams; when no team is selected, this part is fulfilled only if a role is selected

As a result, an item with no users, no role and no teams is **not visible to anyone**.

### Examples for custom permissions
"+" means that the user is on the list (Access for user) or belongs to one of the selected teams (Access via team). "-" means that teams are selected, but the user isn't in any of them.

| User role     | Result access | Access for user  | Access via role | Access via team |
| :-----------: | :-----------: | :--------------: | :-------------: | :-------------: |
| MEMBER        | 👍🏻            | + |  |  |
| ADMIN         | 👍🏻            | + |  |  |
| MEMBER        | 👍🏻            | | MEMBER | |
| ADMIN         | 👎🏻            | | MEMBER | |
| MEMBER        | 👍🏻            | | MEMBER | + |
| MEMBER        | 👎🏻            | | MEMBER | - |
| ADMIN         | 👎🏻            | | MEMBER | + |
| MEMBER        | 👍🏻            | + | MEMBER | + |
| ADMIN         | 👍🏻            | + | MEMBER | + |
| MEMBER        | 👍🏻            | | | + |
| ADMIN         | 👍🏻            | | | + |
| MEMBER        | 👎🏻            | | | - |
| any           | 👎🏻            | | | |
